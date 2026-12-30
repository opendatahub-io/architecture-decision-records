# Open Data Hub - Architecture Decision Record

|                |            |
| -------------- | ---------- |
| Date           | 2026-12-30 |
| Scope          | Models-as-a-Service (MaaS), Observability |
| Status         | Draft |
| Authors        | [Arik Hadas](@ahadas) |
| Supersedes     | N/A |
| Superseded by: | N/A |
| Tickets        | TBD |
| Other docs:    | [ODH-ADR-MAAS-0001 logs-based showback](ODH-ADR-MAAS-0001-logs-based-showback.md), [ODH-ADR-0001 AI Gateway Tokenomics and Metering Service](../ai-gateway/ODH-ADR-0001-Tokenomics.md) |

## What

This ADR makes the delivery of MaaS usage logs reliable end to end. Logs-based showback (ODH-ADR-MAAS-0001) depends on one log line per inference call reaching its destinations, but today a record can be lost at two points: between the gateway and the usage-logs collector, and inside the collector before it reaches Loki or any other destination. This ADR closes both:

* The gateway writes usage records to a **file**, and a small shipper we own (the `usage-log-agent`, built from the maas-controller image) delivers the file to the collector with acknowledgements, offsets and retries. By default the file lives in a pod-local `emptyDir`. An opt-in **durable mode** keeps it on a ReadWriteMany volume instead, so losing the gateway's node does not lose unshipped records.
* The usage-logs collector acknowledges a record only after it is in a **persistent on-disk queue**, and every forwarding destination (the `usageLogs.exporters` map) drains from its own queue with unbounded retry. The write to Loki for showback stays best effort.

Delivery is at-least-once. Consumers deduplicate on `request_id`.

## Why

A usage record is the only source of truth for showback, and it is a prerequisite for usage-based billing. The pipeline ODH-ADR-MAAS-0001 introduced loses records in three situations:

* **The gateway cannot reach the collector.** Envoy's OpenTelemetry access logger holds records in memory and drops them when the collector is unreachable or restarting, or when the gateway pod goes away.
* **The collector forgets what it acknowledged.** The usage-logs collector is an in-memory Deployment with a `batch` processor in front of the exporters. The receiver returns success as soon as the batch processor accepts a record, so the sender discards its copy while the record exists only in collector memory. A crash, an OOM kill or a rollout loses it, and the exporters' in-memory queues give up after a default retry window, so a longer Loki outage drops data too.
* **There is nowhere to put a backlog.** Neither the gateway nor the collector has a volume.

Showback is only as accurate as the weakest hop, so each hop needs its own acknowledgement and storage. We also want the data to reach destinations other than Loki, for example the Metering Service, without those destinations weakening the guarantee.

The Tokenomics ADR (ODH-ADR-0001) makes the same pipeline the input of budget accounting: the Metering Service charges the usage events the OTEL Collector propagates to it. It does not prescribe a collector design and assumes the collector retries delivery. It was written with CloudEvents as the wire format; the decision since is that **the collector distributes the usage records to the Metering Service as OTLP logs in protobuf format** (the same records, through an OTLP exporter in `usageLogs.exporters`). A lost record there is a lost charge, so this ADR supplies the delivery guarantees that assumption needs.

## Goals

* No usage record is lost to an outage of the collector, a destination, or a pod, within bounded and documented limits.
* An acknowledgement between two hops means the record is stored on the receiving side.
* Keep Loki showback independent of slower or failing external destinations wherever possible.
* End-to-end latency from request to destination of a few seconds at 5 requests per second (the highest rate the dev cluster's auth layer sustained).
* Opt-in only for the new storage requirement on the gateway: a cluster without a ReadWriteMany storage class works unchanged.
* Work for the current Envoy gateway and be portable to Praxis: the record format and the agent are not Istio-specific.

## Non-Goals

* Exactly-once delivery. Retries produce duplicates by design.
* Durability inside Loki or LokiStack (ingester replication, object storage). That belongs to the LokiStack.
* A message-broker tier between the collector and its destinations, or replay of records.
* Making the Loki write durable.
* Draining queues stranded on a deleted PVC (future work).

## How

The flow of one usage record, with the acknowledgement that hands responsibility from one hop to the next:

```mermaid
sequenceDiagram
    autonumber
    participant Envoy as Envoy (gateway pod)
    participant Agent as usage-log-agent<br>(sidecar, or shipper in durable mode)
    participant Vol as Volume<br>(emptyDir, or RWX claim in durable mode)
    participant Recv as Collector OTLP receiver
    participant Q as Disk queue (per exporter, PVC)
    participant Loki as Loki (best effort)
    participant Dest as Forwarding destination<br>(for example the Metering Service)

    Envoy->>Vol: append record to usage.log
    loop every rotate interval (default 2 s) or at 16 MiB
        Agent->>Vol: rename usage.log to usage.log.seq.pending
        Agent->>Envoy: POST /reopen_logs (Envoy flushes its buffer)
        Agent->>Vol: usage.log reappears, promote to .jsonl
    end
    loop each queued file, oldest first
        Agent->>Recv: OTLP/gRPC batch
        Recv->>Q: persist record (fsync)
        Recv->>Loki: write (memory queue, may drop)
        Recv-->>Agent: ack (record is on disk)
        Agent->>Vol: record position in .offset
    end
    Agent->>Vol: delete file after the last ack
    loop until acknowledged, no time limit
        Q->>Dest: batch (flush_timeout 1 s)
        alt destination up
            Dest-->>Q: ok, remove from queue
        else destination down
            Dest--xQ: error, keep on disk and retry
        end
    end
    Note over Recv,Agent: Queue full: receiver returns Unavailable (503)<br>and the agent keeps the file and retries with backoff
```

### Gateway to collector: a file and a shipper we own

* Envoy writes records as JSON lines to `/usage-logs/usage.log` (file access logger, same record format as before).
* A native sidecar, `usage-log-agent`, rotates the file every 2 seconds (the `maas.opendatahub.io/usage-log-rotate-interval` Gateway annotation, 1 s to 5 min; or at 16 MiB) by renaming it and calling Envoy's `reopen_logs`. Envoy flushes its buffer on reopen, so once `usage.log` reappears the renamed file is complete and is queued as `usage.log.<seq>.jsonl`.
* The agent sends queued files to the usage-logs collector over OTLP/gRPC, oldest first. After each acknowledged batch it records its position in an `.offset` file; it deletes a file only once the collector has acknowledged all of it. It retries with exponential backoff (1 s to 30 s) and drops a batch only when the collector rejects it as invalid. When a backlog reaches 80% of the volume's size limit the oldest queued file is dropped and counted.
* **Local mode (default):** the file is on an `emptyDir` with a size limit and the agent ships it itself. A node loss loses what was not yet shipped.
* **Durable mode (opt-in):** the Gateway carries `maas.opendatahub.io/usage-log-pvc: <claim>` naming a ReadWriteMany claim. Each gateway pod writes under its own subdirectory and its sidecar only rotates and touches a heartbeat. maas-controller runs one shipper Deployment per Gateway (`maas-usage-log-shipper-<gateway>`, `Recreate` strategy) that ships every pod's finished files with the same offsets and acknowledgements. If a pod's heartbeat is stale for 10 minutes the shipper ships that pod's last file itself and removes its directory. A node loss then loses only what Envoy had not flushed to the file.
* maas-controller owns the overlay: it injects the sidecar, volume and EnvoyFilter into the gateway based on the opt-in annotations, and falls back to the existing OpenTelemetry logger until every pod of the gateway carries the file-mode label, so a misconfiguration does not stop usage logging.

### Collector to destinations: persist before acknowledging

Implemented in `odh-observability`, which renders the usage-logs collector:

* When `spec.usageLogs.exporters` is non-empty the collector runs as a **StatefulSet** with one ReadWriteOnce PVC per replica and a `file_storage` extension (`fsync: true`).
* Each forwarding exporter gets a persistent `sending_queue` on that storage (bounded `queue_size`, batching in the queue with a 1 s `flush_timeout`) and `retry_on_failure` with no time limit. The forwarding pipeline has no `batch` processor, so the receiver acknowledges the shipper only once the record is on disk.
* The `otlphttp/loki` write stays **best effort** (memory queue, `batch` processor): showback is a view, not a record of account, and a durable Loki queue would add an `fsync` per batch and let a long Loki outage fill the volume.
* With no exporters nothing changes: a Deployment with no volume.
* New optional API `spec.usageLogs.queue` (`size`, default `2Gi` per replica; `storageClassName`). There is no mode switch: whether a volume exists follows from whether exporters exist.
* The OpenTelemetryCollector `mode` is immutable, so odh-observability recreates the CR when exporters appear or disappear. The collector's name, headless Service and TLS Secret stay the same, so the agent's endpoint does not change, and the gap (about 10 s) is covered by the agent's retries.
* PVCs are retained when the collector is deleted or scaled down (the default), so recreating it does not lose a queue.
* **Destinations are entries in `exporters`.** A destination gets its own persistent queue like any other, and there is no broker tier between the collector and its destinations. This matches the Tokenomics ADR, which avoids new platform dependencies.
* **The Metering Service is such a destination.** It receives OTLP logs in protobuf format from an `otlphttp` exporter in the same map (the dev cluster's DSCI had `otlphttp/metering`), so it gets the persistent queue and unbounded retry too. No CloudEvent conversion is involved: it receives the same record Loki does.

### Backpressure and its cost

When a destination's queue is full the receiver returns `Unavailable` (gRPC code 14, HTTP 503). The agent keeps the records on its volume and retries, so a long outage fills in order the collector's PVC and then the gateway's volume (bounded by the 80% cap).

All exporters hang off one receiver, so **one dead durable destination stalls the receiver for all of them**, and the fan-out still delivers each rejected request to the healthy pipelines, so each retry adds a duplicate there. Measured: with a 5-record queue full and 10 records retried twice, the best-effort side held 35 copies of 15 distinct records while the durable side stayed exact. **Decision: rely on downstream deduplication** instead of isolating destinations behind separate receivers. The key is `request_id`, which Envoy generates and which replaces any client-supplied value. The Metering Service has to do the same: the Tokenomics ADR makes it idempotent on a unique event key (`(tenant_id, event_id)`, insert with `ON CONFLICT DO NOTHING`), and with OTLP the natural key is `request_id`. A queue-depth alert is wanted so a stalled destination is noticed.

### Measured on the dev cluster (collector 0.158, one gateway pod)

Load was a paced client at 5 requests per second (the highest rate the dev cluster's auth layer sustained), with the collector as a 2-replica StatefulSet with disk queues forwarding to a replicated destination, and a consumer reading every message.

| Run (5 rps, 5 min) | Requests sent | Succeeded | Failed at auth | Distinct records at the destination | Duplicates | Total latency p50 / p95 / max (s) |
|---|---|---|---|---|---|---|
| Local mode | 1,500 | 1,443 | 57 | 1,443 | 0 | 4.2 / 5.6 / 5.8 |
| Durable mode | 1,500 | 1,425 | 75 | 1,425 | 0 | 5.2 / 6.6 / 6.8 |
| Durable mode, second run | 1,500 | 1,461 | 39 | 1,461 | 0 | 3.8 / 5.4 / 5.6 |
| Final configuration: durable mode, TLS to the destination with a per-exporter CA | 1,500 | 1,462 | 34 | 1,462 | 0 | 4.7 / 6.1 / 6.4 |

In the final run 4 more requests failed client-side with a connection error, whose cause was not investigated; they are not counted in the columns above. The four gateway-restart rounds sent 450 requests each (90 s at 5 rps), and 1,726 of them succeeded.

* **Completeness:** in every run each successful request has exactly one record at the destination, with no duplicates and no losses. Four gateway-pod restarts under load (1,726 records) also lost and duplicated nothing. Requests that failed at auth (2 to 5% of requests, an Authorino timeout unrelated to usage logging) write no usage record.
* **Latency**, measured from Envoy's request start to the destination's receive timestamp: median 3.8 to 5.2 s, p95 5.3 to 6.6 s and maximum 6.9 s across all runs. Durable mode has no reliable latency cost over local mode, and TLS to the destination adds none. Before the defaults were tightened (10 s rotation, 5 s queue flush) it was 6.6 to 17 s.
* **Where the time goes:** the collector queue's 1 s `flush_timeout` is the whole observed-to-destination stage. The rest is waiting for the next rotation (0 to 2 s) plus two 1 s ticks in the agent and the shipper, plus the request's own duration (the timestamp is the request start). Mounting the durable volume with NFS caching disabled changed nothing. About 1 s of the floor is unexplained.
* **Resource use is small:** the agent sidecar about 1m CPU and 14 to 24 Mi, the durable shipper about 1 to 2m CPU and 15 to 18 Mi, each collector pod about 2m CPU and 83 to 95 Mi (sampled after the load).
* **Failure cases:** a collector crash with a queued backlog (force-deleted pod), a blocked destination, a collector outage and deleting the gateway pod mid-traffic were each tested without loss.
* **Destination outage under load:** with the destination's brokers down for about 6 to 7 minutes in the middle of a 10-minute run (3,000 requests at 5 rps), all 2,882 successful requests reached the destination, with no duplicates and no losses (counted by reading the whole topic). The collector logged retries and no drops. Records in that window were delayed by up to 7.1 minutes (p50 126 s over the run) while the disk queue held them, then drained in batches of at most 500. The gateway-side backlog did not grow, because the collector kept acknowledging while its queue absorbed the records.
* **A bug the outage test found:** the first attempt lost the whole run. An unreachable destination made the collector queue everything, but the backlog was then sent as batches of 1,025 records (about 1.24 MB), over the destination's 1,000,000-byte message limit. That is a permanent error, so the exporter dropped the batches instead of retrying. The injected batch is now capped (`max_size: 500`), and the section on risks lists it.
* **Not tested:** above about 5 requests per second the gateway returned 500s because Authorino timed out (it used about 7 CPU cores), so rates above that, including a 100 requests per second target, were **not** tested against the pipeline.

## Open Questions

* **Downstream dedup is unverified.** The Metering Service has to absorb redelivered records (the Tokenomics ADR makes it idempotent on a unique event key), and the Loki-based usage views must count distinct `request_id`s. Otherwise the duplicates described above inflate totals and charges. This has to be settled before the collector change ships; the fallback is a receiver or collector per durable destination.
* **Pipeline behavior above 5 requests per second.** Blocked by Authorino capacity on the dev cluster, which is outside this ADR.
* **Collector status when the PVC cannot bind.** `UsageLogsCollectorAvailable` should report it, because a cluster with exporters but no default StorageClass would otherwise leave the collector Pending and stop showback with it.
* **Praxis.** How it gets the volume and the agent into its pods.
* **Durable mode on CephFS and EFS.** Only NFS was tested. Rename atomicity for the offset files, losing a whole node, and more than one gateway replica are still untested.
* **Alerting and metrics.** The shipper serves `usage_log_agent_backlog_bytes` and related metrics, but nothing scrapes them yet.

## Alternatives

### Keep Envoy's OpenTelemetry access logger (the status quo)

**Why rejected**: it has no acknowledgement, offset or disk buffer on the gateway side. Records in its memory are lost when the collector is unreachable or the pod goes.

### The collector's `filelog` receiver on the gateway node

Run a collector on each gateway node that tails the file.

**Why rejected**: a `filelog` receiver cannot make the handoff we need. It tracks its own checkpoint, so the sender has no acknowledgement to wait for and rotation and deletion cannot be tied to delivery. A DaemonSet is also wider than the problem, and the agent gives us the same file format in both storage modes.

### A broker between the gateway and the collector (a message broker or Redis)

**Why rejected**: another stateful platform dependency to deploy and operate for every cluster, to solve a problem a local file and an acknowledgement already solve. Redis is weaker still: its collector storage extension is alpha, its keys have no per-pod prefix so replicas would overwrite each other's queues, and it has no logs components in the collector.

### A broker tier between the collector and its destinations

An ingest collector writing to a broker topic, and consumer collectors writing to Loki and each destination.

**Why rejected for now**: it adds replay and replicated buffering at the price of a broker dependency for the platform itself, consumer groups and a second collector tier. Disk queues accept one remaining window, a lost collector PVC. If that becomes unacceptable, a broker tier is the fix to reconsider.

### A `mode` switch (disk or memory) for the whole collector

**Why rejected**: durability is a property of the forwarding path, not a preference, and the Loki write no longer uses the volume. Whether a volume exists follows from whether exporters exist. A per-exporter durable or best-effort flag was left out until someone needs a lossy extra destination.

### Local mode only

**Why not enough**: losing the gateway's node loses what was not yet shipped. Durable mode closes this, and since it needs a ReadWriteMany storage class it stays opt-in.

### Durable queue for Loki too

**Why rejected**: showback is a view, not a record of account. A durable queue would put an `fsync` on every batch and let a long Loki outage fill the volume.

## Security and Privacy Considerations

* The usage-log files and the collector queues hold the same records as Loki, including user and API-key identifiers when identity gathering is enabled (see ODH-ADR-MAAS-0001), but now at rest on two additional volumes: the gateway's `emptyDir` or ReadWriteMany claim, and the collector's PVCs. They need the same access control as Loki: do not mount the claims into other workloads, and use encryption at rest where the storage class offers it.
* Retention is bounded by the backlog caps, not by time. Deleting a user's data on request is Loki's compactor delete API; queued data is transient but can sit for as long as an outage lasts.
* Durable mode needs the gateway pods and the shipper to read and write each other's files. On OpenShift they share the namespace's user and group IDs; elsewhere they need the same `fsGroup`.
* The agent sends to the collector over the platform's existing TLS-secured headless Service endpoint; nothing new is exposed.
* Destination credentials (bearer tokens, TLS CAs and client certificates) come from Secrets named per exporter in `usageLogs.exporterCredentials` and mounted into the collector as files, so rotating one reaches a running collector without a restart.

## Risks

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| A cluster with exporters and no default StorageClass leaves the new collector Pending, which stops showback too | Medium | High | Report `PVCNotBound` in `UsageLogsCollectorAvailable`, document `queue.storageClassName`, and keep the upgrade a no-op without exporters |
| One stalled durable destination stalls the receiver and duplicates records into the other pipelines | Medium | Medium | Downstream dedup on `request_id` (to be verified), a queue-depth alert, and per-destination isolation as the fallback |
| A batch the destination rejects as permanently invalid (for example over its maximum message size) is dropped, not retried, even with a persistent queue | Medium | High | The injected batch is capped at 500 records (about 600 KB); a user-supplied `batch` block must keep its `max_size` under the destination's limit; alert on dropped items from the exporter |
| A collector PVC is deleted, or a StatefulSet is scaled down, stranding unshipped records | Low | Medium | Retain PVCs by default, document "don't shrink", flag orphaned PVCs in status, build a drain job later |
| Records are lost if a rotated file is not complete when it is shipped | Low | High | Rely on the `reopen_logs` ordering the design documents; keep the one-tick promote delay; rerun the per-request completeness check whenever the rotation code changes |
| Durable mode misbehaves on a storage class other than NFS | Medium | Medium | Opt-in only; test CephFS and EFS (rename atomicity for offsets) before recommending it |
| An unbounded outage fills the gateway volume | Low | Medium | The 80% cap drops the oldest queued file and counts it; alert on the backlog metric |
| The Deployment to StatefulSet change on upgrade briefly interrupts the collector | High | Low | The CR is recreated in about 10 s; the agent retries during the gap |

## Stakeholder Impacts

| Group                | Key Contacts | Date | Impacted? |
| -------------------- | ------------ | ---- | --------- |
| Model-as-a-Service team | Jamie Land, Ishita Sequeira | TBD | Yes |
| Platform/Observability team | Kevin Howell, Chris Hambridge, Liel Bondy | TBD | Yes |
| AI Gateway / Praxis team | TBD | TBD | Yes |
| Metering Service / usage consumers (ODH-ADR-0001) | Ishita Sequeira, Jamie Land | TBD | Yes (receives OTLP logs; tolerate redelivered records) |

* **Model-as-a-Service**: owns the agent, the shipper, the controller overlay and the Gateway annotations.
* **Platform/Observability**: owns the usage-logs collector in `odh-observability`, the `usageLogs.queue` API and the recreate-on-mode-change step. `odh-observability` and `opendatahub-operator` both carry the Monitoring API, so the CRD change and the controller must ship together.
* **AI Gateway / Praxis**: must provide the same file handoff once Praxis replaces Envoy.
* **Metering Service and other consumers**: must tolerate redelivered records, which carry the same `request_id`.

## References

* [ODH-ADR-MAAS-0001: logs-based showback](ODH-ADR-MAAS-0001-logs-based-showback.md)
* [ODH-ADR-0001: AI Gateway Tokenomics and Metering Service](../ai-gateway/ODH-ADR-0001-Tokenomics.md) (the Metering Service consumes these records)
* Detailed design, verification notes and measurements: `usage-log-delivery-design.md` in the models-as-a-service repository
* Implementation: models-as-a-service branch `feat/usage-logs-durable-rwx-mode` (agent, shipper, overlay); odh-observability branch `feat/usage-logs-disk-queue` (collector)

## Reviews

| Reviewed by                   | Date       | Notes |
| ----------------------------- | ---------  | ------|
| |  |  |
