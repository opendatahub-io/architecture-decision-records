# ODH-ADR-MS-0011: Upgrading MaaS to standalone Praxis

| Date | 2026-12-18 |
| :---- | :---- |
| Scope | Models-as-a-Service (MaaS), AI Gateway and KServe in the Red Hat OpenShift AI (RHOAI) 3.7 upgrade |
| Status | Draft |
| Authors | Bartosz Majsak, Jamie Land |
| Tickets | [RHAISTRAT-3857](https://redhat.atlassian.net/browse/RHAISTRAT-3857) |
| Companion | [Routing KServe models through Praxis](https://github.com/opendatahub-io/architecture-decision-records/pull/195), [Routing external models through Praxis](https://github.com/opendatahub-io/architecture-decision-records/pull/191) |
| Other docs | [MaaS policy parity](policy-parity.md) |
| Sources | [Praxis runtime configuration reports](https://github.com/praxis-proxy/enhancements/issues/46), [Limitador counter reuse](https://github.com/praxis-proxy/policy/issues/349) |

## What

All MaaS tenants on a cluster move to standalone Praxis together. The RHOAI Operator checks every `AITenant`, including the default tenant. If any check fails or is incomplete, MaaS and AI Gateway stay on 3.6 while other components can upgrade independently. Once every tenant qualifies, the Operator upgrades both components automatically. Recovery proceeds on Praxis from that point. There is no per-tenant opt-in or rollback.

New tenants on the 3.7 stack start on Praxis. Clients keep the tenant URL and model IDs.

## Why

RHOAI 3.6 uses Envoy external processors and Red Hat Connectivity Link (RHCL) for inference. Model limits attach to individual routes. Replacing those routes with a single forwarding route requires another way to enforce each model’s access rules and quota.

RHOAI 3.7 excludes both the legacy Inference Payload Processor (IPP) and Praxis as an Envoy external processor. Restoring the 3.6 routes alone cannot restore the previous data plane.

Each tenant has one standalone Praxis deployment. The **Praxis Policy Engine (PPE)** runs inside the proxy and enforces access and quota for the requested model. The Istio Gateway keeps the public URL and forwards inference and the public MaaS API to Praxis. The API retains its own permissions and incurs no inference charge.

## Goals

- Preserve the tenant URL, model IDs, credentials, permissions, scheduling priority and configured limits. Finish admitted requests and charge each billable request once.
- Preserve each subscription’s remaining token allowance and original expiry where possible. [Reusing Limitador’s Redis counters](policy-parity.md#reusing-limitador-counters) is under investigation. If balances cannot carry over, a one-time usage reset on upgrade is acceptable with [advance notice](#upgrade-eligibility).
- Move clients using `/<namespace>/<name>/v1/...` to the tenant URL with the model ID in the request body before migration.

## Non-Goals

- MaaS Gateways do not currently support Batch. Batch workloads stay on their existing Gateway API path.
- `/maas-portal` stays on RHCL. The AI Gateway Controller (AGC) retains its routes and authentication policies. Migration leaves RHCL installed for any remaining consumers.
- Non-MaaS Gateways, including the default Open Data Hub (ODH) Gateway `openshift-ai-inference`, keep their existing routes.

## How

![The Operator keeps MaaS and AI Gateway on 3.6 if any tenant is blocked. Once every tenant qualifies, both components upgrade and the controllers verify Praxis before traffic moves.](images/ODH-ADR-MS-0011-maas-praxis-migration-img-1.png)

The proposed hold keeps both 3.6 controllers reconciling while KServe upgrades. The Operator’s ability to hold both components and their compatibility with KServe 3.7 still need verification.

### Upgrade eligibility

Preflight checks whether 3.7 can serve each tenant’s models with the same access rules and configured limits. The RHOAI Operator compares the installation and tenant settings with the configurations qualified for the release. This includes the deployment type, FIPS settings, Redis and TLS requirements.

MaaS skips reconciliation for resources marked `opendatahub.io/managed=false`. Check the live filters and policies as well. Some resources carry this annotation by default, and administrators can create policies without it.

| Preflight finding | Effect on the upgrade |
|---|---|
| Known blocker | A custom or locally modified `EnvoyFilter` on a tenant Gateway blocks migration for all tenants. Remove the custom filter or restore the platform filter to its expected 3.6 configuration before retrying. |
| Policy customizations (under review) | Check custom or locally modified Kuadrant `AuthPolicy`, `TokenRateLimitPolicy` and `RateLimitPolicy` resources that affect tenant inference. Can 3.7 preserve the access rules and limits they enforce? |
| Other candidates | Examples include resources excluded from reconciliation, tenants using `payload-processing-type: ipp`, network policies that exclude the proxy and manually installed `batch-auth` or `batch-ratelimit` policies. Which of these should block the upgrade remains open. |
| Dashboard compatibility (under review) | The legacy usage dashboard and custom Prometheus queries may lose data if the `subscription` label disappears. The default MaaS dashboards read [Loki usage logs](policy-parity.md#usage-metrics-and-logs). Should preflight warn administrators and provide migration guidance, or block the upgrade? |
| Advance notice | If a one-time usage reset is necessary, preflight warns admins which subscriptions could receive extra tokens in the current window. |

The Operator reports all blockers together. Each entry names the tenant and resource, explains the incompatibility and gives the corrective action.

Until traffic moves, the platform must recheck affected configurations or prevent conflicting changes. Stops and access revocations take effect immediately. Once the upgrade starts, resolve new blockers on 3.7 and repeat the affected [readiness checks](#praxis-readiness-for-automatic-cutover) before delegating routing.

For mixed tenants, include both KServe publications and external providers. Verify provider credentials, TLS, request format and token accounting. How MaaS confirms a provider attachment after its direct route disappears remains open.

### Policy enforcement

KServe publishes backend and scheduler details. `maas-controller` writes the tenant `Policy` from MaaS access rules and subscriptions. AGC writes the tenant `Proxy` that references the policy. The Praxis Gateway Controller renders both into the [runtime configuration](policy-parity.md#policy-ownership).

Praxis resolves the requested model, verifies identity and applies the subscription rules before contacting a backend. `maas-api` continues to issue keys and select subscriptions. Only trusted callers may use its [internal endpoints](policy-parity.md#identity-and-trust). Praxis rejects the request if authentication, authorization or the quota check fails.

- **Identity.** Honor the scope and revocation of existing MaaS API keys. Enforce OpenID Connect client binding and validate Kubernetes tokens.
- **Quota.** PPE must enforce each subscription’s model limits across all replicas using shared Redis counters. Keep 3.6 policies and counters available until every billable request admitted on that path has a confirmed final charge, including streamed responses.
- **Policy reloads.** Every serving replica must apply access revocations and limit changes without a Pod restart.
- **Shared listener.** MaaS and AI Gateway must verify isolation before sharing a listener. Requests to Praxis must bypass Authorino and the Limitador service. The portal and other protected routes must retain enforcement.

See the [detailed assessment](policy-parity.md) of PPE capabilities and the remaining verification steps.

### Upgrade and recovery

The existing routes continue serving requests while the controllers prepare Praxis. The direct routes take precedence over the forwarding route. Removing a direct match sends new requests to Praxis, so all tenants must pass the [readiness checks](#praxis-readiness-for-automatic-cutover) before any route owner detaches a parent.

Before AGC attaches the forwarding route or a controller detaches a direct route under load, the platform team must verify that the effective listener drain exceeds the enforced maximum request lifetime by a safety margin or that active requests are isolated from the listener change.

| Stage | Required action | If a check fails |
|---|---|---|
| Preflight | Confirm eligibility for every tenant against the current inventory. | Keep MaaS and AI Gateway on 3.6. Report all blockers together. |
| Prepare Praxis | `maas-controller` creates the tenant’s `Policy`. AGC creates the `Proxy` that references it. The Praxis Gateway Controller creates the proxy `Deployment` and `Service`. AGC creates the forwarding `HTTPRoute` to that Service. Each `NetworkPolicy` owner allows the proxy to reach the required services. Verify routing, access, endpoint selection, charges and portal isolation on every serving replica. | Keep the direct routes in place. Correct the 3.7 configuration and repeat the checks. |
| Delegate routing | AGC records delegation in each tenant’s status. ODH KServe detaches the matching Gateway parent from each managed model route. AGC removes direct provider routes and MaaS removes its direct API route. | Retry incomplete changes on 3.7. Preserve completed assignments and never repeat a quota reset. |
| Switch and drain | Each Envoy replica forwards new inference requests to Praxis as it applies the change. Monitor active requests on every route that shares the listener. | Identify replicas still using direct routes. Reconcile the affected routes and keep the 3.6 processors and counters available. |
| Verify completion | Verify that every serving Envoy replica forwards new tenant inference requests to Praxis, all 3.6 requests have finished and each billable request has exactly one final charge. | Retain the resources needed to finish requests and record usage. Retry verification on 3.7. |

### Tenant status and route delegation

The ODH build of KServe watches `AITenant` status to determine which direct routes to manage. Model owners keep their Gateway references. Delegation requires no change to the customer’s Gateway. Upstream KServe stays independent of MaaS.

1. **Verify the claim.** `maas-controller` reports which tenant holds the exclusive claim on a Gateway. ODH KServe matches the Gateway namespace and name and checks `GatewayClaimed=True` for the current tenant generation. The claim alone never authorizes detachment.
2. **Delegate routing.** After all tenants pass the [readiness checks](#praxis-readiness-for-automatic-cutover), AGC verifies forwarding and sets the proposed `AITenant.status.dataPlane.mode` field to `Praxis`. This authorizes detachment. Gateway replicas can still be serving 3.6 traffic.
3. **Detach and verify.** ODH KServe reads tenant status and omits the matching parent on every reconciliation. AGC verifies the live routes and traffic on each Gateway replica.

KServe keeps the other parents and deletes its route only when none remain. It retains the pool and endpoint picker. Only Gateways that still route directly to the `InferencePool` must accept it.

A model can be published on the Gateway of a tenant in another namespace. On 3.6 the Gateway consents by accepting the model’s direct route under the listener’s `allowedRoutes`. Once direct routes are detached, that check has nothing to act on, for KServe models and external models alike. The proposal is a field on `AITenant` that names the namespaces a tenant accepts. AGC checks it before it writes a routing entry or copies a provider credential. When the field is unset, AGC evaluates the listener’s `allowedRoutes`, so the upgrade changes no behavior.

**Missing tenant status must never cause ODH KServe to recreate a direct route.** If KServe cannot verify the Gateway claim or determine whether the upgrade has started, it leaves the route’s Gateway parent unchanged.

After a restore, keep routes isolated until the platform verifies the upgrade state and live attachments. A replacement Gateway requires fresh verification even under the same name.

### Praxis readiness for automatic cutover

**Production cutover requires a current report from every serving Praxis process confirming the intended routes and policy.** A stale or missing report blocks delegation. Use probes for rehearsal only. Neither probes nor [rollout conditions](https://github.com/praxis-proxy/gateway-controller/blob/df4addc0bca48315155f53c073038506854eb5b6/docs/status-reference.md#non-claims) establish what every process has loaded.

[Praxis enhancements #46](https://github.com/praxis-proxy/enhancements/issues/46) proposes per-instance reports. AGC would check the active proxy and policy revisions on each serving process alongside routing, access and accounting. Ordinary policy changes must take effect without restarting Pods. Recheck after edits, restarts and scaling.

### Cleanup of obsolete resources

The tenant and Gateway remain in place, so replacing the controllers can leave orphaned 3.6 resources. After verifying forwarding, request completion and final charges, each 3.7 controller removes the obsolete resources it owns. They must stay absent on subsequent reconciliations.

Examples include the payload processors’ `EnvoyFilter` and `DestinationRule` resources and the Gateway’s `Telemetry` for [per-subscription latency metrics](policy-parity.md#usage-metrics-and-logs). Retain resources used by `/maas-portal` or other consumers. Report objects with uncertain ownership for review and leave them in place.

## Open Questions

| Area | Decision needed |
|---|---|
| Eligibility | Which [candidate findings](#upgrade-eligibility) can the Operator detect? Which should block the upgrade, and what can an administrator do about each? |
| Upgrade start | Can the Operator keep MaaS and AI Gateway on 3.6 while other components upgrade? How can it recheck or prevent conflicting changes between the final scan and upgrade start? |
| Forwarding | How can AGC verify forwarding through Envoy while direct routes take precedence? |
| Runtime confirmation | How will Praxis identify each serving process and expire reports after configuration or replica changes? |
| Drain and cleanup | How will the platform retain the 3.6 processors and counters? Who verifies that all serving Envoy replicas forward to Praxis, earlier requests have finished and final usage is recorded? |
| Recovery | After a restart or restore, how can ODH KServe distinguish a 3.6 hold from an upgrade in progress if tenant status is missing? |
| Tenant consent | Should `AITenant` name the namespaces whose models a tenant accepts, and should the field follow the shape of `allowedRoutes.namespaces`? Does AGC fall back to the listener’s `allowedRoutes` when it is unset? |

## Alternatives

| Alternative | Why it was considered | Limitation |
|---|---|---|
| Per-tenant migration with rollback | Let eligible tenants move independently. | RHOAI 3.7 omits the old processors. Both stacks would need to apply every access revocation and preserve the same subscription balance throughout a rollback. |
| Second listener or independent proxies | Rehearse or isolate traffic while keeping the client URL. | Listeners can share filters. Independent proxies require capacity and a stable entry point. |
| Planned pause | Consider an interruption if neither live approach preserves active requests. | The platform needs a tested way to stop new admissions, finish outstanding calls and confirm charges before making disruptive changes. The duration depends on the last active request. |

### Delegation options

| Delegation signal | Trade-off |
|---|---|
| Tenant status **(proposed)** | Reuses the exclusive claim. ODH KServe needs a read-only watch and a way to verify whether the 3.6 controllers still govern MaaS. |
| Gateway annotation | AGC would need permission to patch customer Gateways. If an editor removes the annotation, KServe could mistake its absence for a 3.6 hold and restore a direct route before AGC reapplies the annotation. |
| Annotation with admission checks | An admission policy can prevent removal on update. A replacement Gateway can still be created without the annotation. The platform would also need to check creation against a separate record of delegation before KServe attaches any routes. |
| Operator-managed Gateway list | Duplicates tenant claims. Every new or moved tenant would require a synchronized KServe configuration change. |
| Dedicated delegation object | Supports finer selection but introduces another API and lifecycle for a decision that covers the whole Gateway. |
| Restrict routes on the listener with `allowedRoutes` | KServe still creates a direct `HTTPRoute` for the model. The Gateway accepts the forwarding route to Praxis and rejects the direct route. Model owners see a rejected route even when inference succeeds through Praxis. |

## Security and Privacy Considerations

- ODH KServe needs read-only access to `AITenant` in the platform namespace. Only trusted controllers may update the Gateway claim and delegation. The customer’s Gateway needs no migration annotation.
- Authenticate internal calls to `maas-api`. Discard client-supplied identity headers and remove caller credentials before forwarding a request to a worker or provider.
- Keep the portal and unrelated routes protected when the inference route starts forwarding to Praxis. Verify that new routes on the Gateway still receive the intended access controls.

## Risks

Using PPE for MaaS inference avoids maintaining two implementations of access and quota enforcement in 3.7. The portal still depends on RHCL. Batch remains outside the migration. One incompatible tenant keeps MaaS and AI Gateway on 3.6 for the whole cluster.

On a MaaS Gateway, attaching the forwarding route or detaching a model route can change the Kuadrant filter configuration. Envoy drains the listener’s old filter chain. In a test with Gateway-level Kuadrant policies and a 45-second drain, each change interrupted all four 65-second streams.

In a separate test without Gateway authorization, an experimental 120-second drain let all four 95-second streams finish after route removal. The 3.6 counter still disappeared before final usage arrived. Extending the drain alone cannot protect the final charge.

## Stakeholder Impacts

| Group | Key Contacts | Date | Impacted? |
|---|---|---|---|
| RHOAI Operator | | | Check every tenant and report all blockers. Keep both 3.6 controllers running during a hold. |
| MaaS | | | Preserve access, configured limits and final charges. Warn administrators before a usage reset. |
| AI Gateway and Praxis | | | Prepare each proxy, verify runtime configuration and forwarding, and coordinate delegation. |
| Model Serving | | | ODH KServe reconciles only the route parents it still manages. Upstream KServe remains independent of MaaS. |
| Tenant administrators and clients | | | Resolve reported blockers and move legacy path clients to the tenant URL. |

## References

- [Praxis Gateway Controller status guarantees](https://github.com/praxis-proxy/gateway-controller/blob/df4addc0bca48315155f53c073038506854eb5b6/docs/status-reference.md#non-claims)
- [PPE support for MaaS authorization](https://github.com/praxis-proxy/policy/issues/195)
- [PPE support for shared Redis counters](https://github.com/praxis-proxy/policy/pull/435)

## Reviews

| Reviewed by | Date | Notes |
|---|---|---|
| | | |
