# Open Data Hub - Training as a Service in RHOAI Technical Preview

|                |                                                                                                                                                                                                      |
|----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Date           | October 26, 2026                                                                                                                                                                                     |
| Scope          | Training as a Service (TaaS), Distributed Workloads                                                                                                                                                  |
| Status         | Approved                                                                                                                                                                                             |
| Authors        | Umberto Manganiello                                                                                                                                                                                  |
| Supersedes     | N/A                                                                                                                                                                                                  |
| Superseded by: | N/A                                                                                                                                                                                                  |
| Tickets        | [RHAIRFE-3686](https://redhat.atlassian.net/browse/RHAIRFE-3686), [RHAIRFE-3751](https://redhat.atlassian.net/browse/RHAIRFE-3751), [RHAIRFE-3752](https://redhat.atlassian.net/browse/RHAIRFE-3752) |
| Other docs:    | [Module Onboarding ADR](../operator/ODH-ADR-Operator-0012-module-onboarding.md); [Gateway API Authentication ADR](../operator/ODH-ADR-Operator-0012-gateway-api-authentication-architecture.md)      |

## What

This ADR records the user-validated architecture baseline for integrating Training as a Service (TaaS) into Red Hat
OpenShift AI (RHOAI) as a Technical Preview component targeted for RHOAI 3.7. TaaS provides a project-scoped REST API
for submitting and observing training jobs; Ray is the first backend.

The baseline applies the RHOAI module-controller pattern to the TaaS API service. Operator and backend ownership are
summarized below and detailed in [Operator ownership and packaging](#operator-ownership-and-packaging). The approval
recorded here covers the decisions in the summary below; unresolved platform and security items remain release gates or
require separate owner decisions.

## Why

The current TaaS Developer Preview is delivered separately from RHOAI and has no DSC component integration. Bringing the
API into RHOAI requires a clear ownership boundary, a supported ingress and authentication path, and an identity model
that preserves the caller's permissions when the service creates RayJob resources.

These decisions are especially important for a TP: a service account with broad namespace permissions could turn an API
request into workload authority beyond the caller's intent, and the platform's 3.7 lifecycle and ingress details are not
yet publicly specified.

## Goals

- Integrate the TaaS API as a RHOAI module component for the RHOAI 3.7 Technical Preview target.
- Provide a simple REST entry point for training-job submission and observation, so callers do not need to write Python
  client code or backend-specific YAML or learn Ray/KFT submission details.
- Support Ray as the initial backend through the existing CodeFlare SDK managed RayJob path.
- Expose caller-authorized cancel, pause, resume, and delete actions for training jobs.
- Keep the TaaS operator focused on the API service lifecycle and its platform-facing resources.
- Expose caller-authorized driver logs.

## Non-Goals

- TaaS ownership of Ray, KubeRay, Kueue, or training workloads; see
  [Operator ownership and packaging](#operator-ownership-and-packaging).
- Supporting KFT/Trainer as a backend in this TP. The API reports that this backend is unsupported (HTTP 501) until a
  later decision.
- Providing worker/rank log selection or durable log storage; see the
  [database decision](#store-job-records-in-a-taas-database).
- Supporting Compute Profiles; they were removed from the project scope.
- Defining a generic cross-service job resource or stable cross-backend identifier. The public Training API resource and
  identifier remain training-specific, as in the DP contract.
- Supporting non-training job types or turning this TP into a platform-wide generic Jobs API. Any future generalization
  requires separate product and architecture decisions with EvalHub.
- Delivering a unified TaaS client SDK in this TP. The REST API is the customer-facing submission interface; the
  CodeFlare SDK remains an internal integration for the Ray backend.
- Resource estimation; it was a DP stretch goal and is out of scope for this project.

## How

### Decision summary

1. **RHOAI integration:** Ship TaaS as a RHOAI module component with a separate stateless API Deployment. See
   [Operator ownership and packaging](#operator-ownership-and-packaging) for the component names and operator scope.
   Keep controller privileges out of the API runtime.
2. **Backend ownership:** Use Ray first. See
   [DSC structure and backend enablement](#dsc-structure-and-backend-enablement) for the 3.7 Training component and
   its Ray dependency.
3. **Request identity and SDK boundary:** Use CodeFlare SDK v0.44.1 for operations it supports with the required TaaS
   behavior and use Kubernetes API calls for other operations. See [Caller RBAC contract](#caller-rbac-contract) for
   authorization and [Caller identity and CodeFlare client isolation](#caller-identity-and-codeflare-client-isolation)
   for SDK credential handling.
4. **Ingress:** Expose the API through the existing `data-science-gateway` used by MLflow and other components. Preserve
   the caller's bearer token for caller-native Kubernetes requests.
5. **Job listing and details:** List RayJob resources through the caller-authorized Kubernetes API; see the
   [Caller RBAC contract](#caller-rbac-contract) for visibility. Read job details and status through CodeFlare where
   the SDK supports the required operation.
6. **Logs:** Expose caller-authorized driver logs; response modes and content types are defined in the REST contract.
7. **Kueue:** Keep Kueue optional and retain project queue discovery in the TP contract. See
   [Queue submission behavior](#queue-submission-behavior) for queue selection, defaulting, and admission semantics.
8. **API compatibility:** Use the pinned DP OpenAPI `1.4.0-dp` as the starting contract, and explicitly review any TP
   change. Retain the project-qualified paths relative to `/api/v1` and obtain final API-owner approval before
   implementation. Use the training-job resource and identifier defined by the API
   contract; do not expose a RayJob-shaped public resource or identifier. The backend-neutral training-job identifier
   is used to look up the RayJob in the first, Ray backend.
9. **Job controls:** Add cancel, pause, resume, and delete operations to the TP API. See the REST contract operation
   table for their behavior.

### Lifecycle and ownership

```mermaid
flowchart LR
    Admin[Platform administrator] --> DSC[DSC component configuration<br/>Selected: Training with TaaS child; existing Ray and KFT entries unchanged]
    DSC --> Platform[RHOAI platform operator]
    Platform -->|Training component| Training[Training DSC component]
    Training -->|TaaS child| TaaS[TaaS operator]
    TaaS -->|owns API operands only| API[TaaS API Deployment and Service]
    Platform -->|existing top-level DSC entry| Ray[Ray module operator]
    Platform -->|existing top-level DSC entry| KFT[KFT module operator]
    Training -. DSC dependency: Ray required for TP readiness .-> Ray
    Ray --> KubeRay[KubeRay operator]
    KubeRay -->|reconciles| RayJob[RayJob and transient RayCluster]
    Admin -->|manages independently| Kueue[Kueue, optional]
    Caller[Caller] --> Gateway[data-science-gateway]
    Gateway --> API
```

The TaaS operator follows the module onboarding ADR and guide.

| Element                         | Owner                                      | Boundary                                                                                                                                                    |
|---------------------------------|--------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| TaaS operator                   | RHOAI module lifecycle                     | Reconciles API operands and reports readiness.                                                                                                             |
| TaaS API runtime                | TaaS service                               | Stateless API with no broad workload-management privileges.                                                                                                |
| TaaS API ingress                | `data-science-gateway`                      | Routes API requests to the TaaS service.                                                                                                                   |
| Ray module / KubeRay operator   | RHOAI Ray component                        | Owns Ray/KubeRay lifecycle and reconciliation of RayJob resources and transient RayClusters.                                                                |
| Kueue                           | Separately administered platform component | Optional queue admission.                                                                                                                                   |
| RayJob and transient RayCluster | Caller project and KubeRay                 | Job resource is created in the explicit caller project; KubeRay owns transient cluster reconciliation and cleanup.                                          |

### Request and backend flows

```mermaid
sequenceDiagram
    actor Caller
    participant Gateway as data-science-gateway
    participant API as TaaS API
    participant K8s as Kubernetes API
    participant CF as CodeFlare SDK
    participant KubeRay as KubeRay
    participant Kueue as Kueue (optional)
    participant RayHTTP as Ray Jobs API
    Note over API,CF: Use CodeFlare only for operations it supports with the required behavior - use caller-token Kubernetes API calls for other operations
    Note over Caller,API: Existing-job operations accept optional backend query parameter - omitted defaults to Ray in this TP
    Caller ->> Gateway: HTTPS request with caller bearer token
    Gateway ->> API: Forward request with caller token
    alt submit job
        opt queue_name supplied
            API ->> K8s: GET selected LocalQueue with caller token
            K8s -->> API: LocalQueue resource
        end
        API ->> CF: Configure client with caller token
        CF ->> K8s: Create RayJob in explicit project
        K8s -->> CF: RayJob persisted
        CF -->> API: Return RayJob reference for internal tracking
        API -->> Gateway: Submission accepted with training-job ID and Location
        Gateway -->> Caller: Submission accepted with training-job ID and Location
        par Kueue queue admission
            opt Kueue installed and configured
                Kueue ->> K8s: Watch RayJob and Workload - evaluate queue admission
                K8s -->> Kueue: Current resource and admission state
                Kueue ->> K8s: Update admission state - unsuspend RayJob when admitted
            end
        and KubeRay reconciliation
            KubeRay ->> K8s: Watch persisted RayJob and reconcile its state
            K8s -->> KubeRay: RayJob create or update event
            KubeRay ->> K8s: Create or update RayCluster and RayJob status
            K8s -->> KubeRay: Resource updates accepted
        and caller observes the submitted job after 202
            loop while the caller wants updated status
                Caller ->> Gateway: GET /api/v1/projects/{project}/training-jobs/{job_id}?backend={backend} (optional)
                Gateway ->> API: Forward GET with caller token
                API ->> CF: Get RayJob details with caller token
                CF ->> K8s: Caller-token GET RayJob
                K8s -->> CF: RayJob metadata, specification, and status
                CF -->> API: RayJob details and current status
                API -->> Gateway: 200 job details and current status
                Gateway -->> Caller: 200 job details and current status
            end
        end
    else list jobs
        Caller ->> Gateway: GET /api/v1/projects/{project}/training-jobs?backend={backend} (optional)
        Gateway ->> API: Forward GET with caller token
        API ->> K8s: Caller-token LIST RayJobs in the project
        K8s -->> API: RayJob resources visible to the caller
        API -->> Gateway: Job collection response
        Gateway -->> Caller: Job collection response
    else queue discovery
        API ->> K8s: Caller-token LIST LocalQueues in the project
        K8s -->> API: LocalQueue resources visible to the caller
        API -->> Gateway: Queue collection response
        Gateway -->> Caller: Queue collection response
    else cancel, pause, resume, or delete
        Note over API,CF: No supported SDK operation covers these namespaced RayJob mutations
        API ->> K8s: RayJob operation with caller token - Kubernetes RBAC allows or denies
        K8s -->> API: Operation result - KubeRay reconciles the RayJob as needed
        API -->> Gateway: Operation response - observe job state through GET
        Gateway -->> Caller: Operation response - observe job state through GET
    else driver logs
        API ->> K8s: Verify caller can read the RayJob and resolve its cluster
        API ->> CF: Configure client with caller bearer token
        CF ->> RayHTTP: Retrieve driver logs with caller identity
        RayHTTP -->> CF: Driver log data
        CF -->> API: Driver log data
        API -->> Gateway: Relay log response
        Gateway -->> Caller: Relay log response
    end
```

#### Caller identity and CodeFlare client isolation

Configure CodeFlare's Kubernetes client explicitly with the caller bearer token; do not use SDK auto-detection of the
in-pod service-account credential. The pinned SDK integration must isolate caller credentials
across concurrent requests so one caller cannot replace or reuse another caller's client. Do not register per-request
clients through process-global `set_api_client(...)` state unless the SDK guarantees isolation. If the original caller
credential is unavailable or invalid downstream, fail closed. Never substitute an in-pod service-account token or trust
caller-supplied identity headers.

### REST contract carried forward from DP

Paths below are relative to `/api/v1`. `{project}` is the explicit OpenShift namespace; `{job_id}` is the
backend-neutral training-job identifier, regardless of which backend runs the job. With the first, Ray backend, its
value matches the RayJob name used for lookup.
The pinned DP OpenAPI remains authoritative for request schemas and detailed response bodies.

The TaaS API uses backend-neutral training-job paths, with Ray as its first backend. Submission selects the backend
through the request's `backend` field. Algorithm discovery and list, detail, log, and control operations accept an
optional `backend` query parameter using the same values as the submission field. It selects the backend for those
operations; in this TP, it defaults to `ray` when omitted. A job response identifies its selected backend. TaaS does
not search all backends to resolve a job ID. Algorithm discovery is described in the Algorithm discovery section;
job controls follow the selected backend's lifecycle. Backend-specific execution, discovery, status mapping, and
controls belong in backend adapters. Keep the public API contract backend-agnostic and avoid backend-specific contract
elements. If an exception is ever needed, assess it separately and minimize its impact on existing client behavior.

When Ray and KFT are both enabled and supported, the caller selects the backend with `backend`.

The operation paths and public behavior below define the common TaaS contract; backend adapters implement them using
their respective resources and clients.

| Operation               | Path                                                  | Authorization and behavior                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
|-------------------------|-------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Submit training         | `POST /projects/{project}/training-jobs`              | Submit the job through the selected backend adapter using the caller's bearer token; see Queue submission behavior for queue and response semantics.                                                                                                                                                                                                                                                                                                                        |
| List jobs               | `GET /projects/{project}/training-jobs`               | List jobs in `{project}` through the selected backend adapter using the caller's authorization.                                                                                                                                                                                                                                                                                                                                                                             |
| Read job details/status | `GET /projects/{project}/training-jobs/{job_id}`      | Read job details and status through the selected backend adapter using the caller's identity; map provisioning and waiting states to `PENDING`, and expose user-requested cancel/pause/resume progress separately.                                                                                                                                                                                                                                                          |
| Read/follow job logs    | `GET /projects/{project}/training-jobs/{job_id}/logs` | Job logs only. `follow=false` returns a `text/plain` snapshot; `follow=true` streams new output as SSE. The selected backend adapter retrieves logs using the caller's identity; TaaS relays the output. `409` if logs are not ready; `410` if backend execution resources are gone.                                                                                                                                                                                     |
| Cancel job              | `POST /projects/{project}/training-jobs/{job_id}/cancel`  | Request cancellation of a queued or running job while keeping it available for status inspection. Return `202 Accepted`.                                                                                                                                                                                                                                                                                                                                                     |
| Pause job               | `POST /projects/{project}/training-jobs/{job_id}/pause`   | Request a pause while keeping the job available for status inspection. Return `202 Accepted`. Distinguish a user-requested pause from scheduler-managed suspension.                                                                                                                                                                                                                                                                                                           |
| Resume job              | `POST /projects/{project}/training-jobs/{job_id}/resume`  | Request resumption of a paused job. Checkpoint restoration is handled by the backend/workload; TaaS does not manage checkpoints. Return `202 Accepted`.                                                                                                                                                                                                                                                               |
| Discover algorithms     | `GET /algorithms`                                     | Return the configured algorithm catalog; see the Algorithm discovery section for its source and schema details.                                                                                                                                                                                                                                                                                                                                                               |
| Delete job              | `DELETE /projects/{project}/training-jobs/{job_id}`       | Caller-authorized delete in any state, including queued, running, and paused. Delete effects may differ by backend; TaaS behavior will be assessed case by case for each backend. For the current backend, deletion stops execution and cleans up managed resources; logs and status may become unavailable afterward. External checkpoints and model outputs are not deleted.                                                                                                                                                      |
| Discover project queues | `GET /projects/{project}/queues`                      | Keep the DP endpoint. List queues available in the requested project using the caller's authorization. If queue management is unavailable or not configured for the project, return `200`, `kueue_enabled: false`, `queues: []`.                                                                                                                                                                                                                                             |

#### Queue submission behavior

If `queue_name` is supplied, TaaS checks that the named LocalQueue exists and is readable with the caller's token, then
sets the Kueue `queue-name` label on the RayJob. Reject promptly if the queue is missing or unreadable, or its
`.status.conditions` contains `type: Active` with `status: "False"`. If `queue_name` is omitted, let Kueue apply its
default behavior; if Kueue is not configured for the project, submit the job without Kueue management. Do not silently
drop an explicitly requested queue or bypass platform admission policy.

After Kubernetes accepts the RayJob, return `202 Accepted` without waiting for Kueue admission. A RayJob suspended by
Kueue is reported as `PENDING`; quota and other admission delays are asynchronous and do not delay the POST.

The request requires `name`, `model`, `dataset`, `algorithm`, and `output`. Resource topology and backend settings
remain optional. Output is persistent: `destination_uri` references an existing S3 connection or PVC in the target
project (`hf://` is not a valid output scheme), and saved output remains after job cleanup. Ephemeral output is not
supported because it is lost when the training cluster is cleaned up. A missing or malformed `output` is rejected
with `422`; a well-formed `destination_uri` that names a PVC or Connection missing from the target project returns
`404`.
The DP Ray job name constraint is DNS-1035-compatible and at most 47 characters. Keep the stable JSON error format and
DP status distinctions (`400`, `401`, `403`, `404`, `409`, `410`, `415`, `422`, and `501`).

### Caller RBAC contract

Project-scoped requests include `{project}`, which selects the Kubernetes namespace. TaaS sends Kubernetes operations
with the caller's identity, and Kubernetes RBAC authorizes each request. TaaS does not perform a separate SAR preflight
or endpoint-to-resource permission mapping, select a default namespace, or use a privileged identity as a fallback.

| API operation           | Required permission or scope                                                                                    | Enforcement                                                                                                        |
|-------------------------|-----------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| Submit                  | `create` on `rayjobs.ray.io` in `{project}`                                                                     | Kubernetes API server through CodeFlare using caller identity                                                     |
| List jobs               | `list` on `rayjobs.ray.io` in `{project}`                                                                     | Kubernetes API server with the caller's token                                                                        |
| Read job                | `get` on `rayjobs.ray.io` in `{project}`                                                                        | Kubernetes API server through CodeFlare SDK with caller identity                                                   |
| Cancel job              | RayJob operation in `{project}`                                                                                  | Kubernetes API server applies the caller's RBAC                                                                      |
| Pause / resume job      | `patch` on `rayjobs.ray.io` in `{project}` if implemented through RayJob suspension                            | Kubernetes API server applies the caller's RBAC                                                                      |
| Delete job              | `delete` on `rayjobs.ray.io` in `{project}`                                                                     | Kubernetes API server applies the caller's RBAC                                                                      |
| Validate supplied queue | `get` on `localqueues.kueue.x-k8s.io` in `{project}` when `queue_name` is supplied                              | Kubernetes API server with the caller's token                                                                      |
| Discover queues         | `list` on `localqueues.kueue.x-k8s.io` in `{project}`                                                           | Kubernetes API server; absence of Kueue is handled without cluster-scoped list permission                          |
| Read logs               | Caller-authorized access to the Ray job's logs through CodeFlare                                                  | CodeFlare SDK enforces the caller's authorization; no shared credential is used                                     |

Callers with `list` permission on RayJobs in `{project}` see all RayJobs in that namespace, regardless of submitter;
TaaS does not apply a submitter filter.

The API accepts callers authenticated as OpenShift identities. For a non-human caller, the customer chooses and sets up
the identity, for example a ServiceAccount with the required project RBAC, and manages its token issuance and rotation.
TaaS accepts and forwards that caller identity through the same path as any other OpenShift caller; it does not
provision or manage customer identities or require a separate non-human authentication flow.

The TaaS operator has narrowly scoped permissions to reconcile the API service operands and
discover module dependencies. Those permissions do not grant the TaaS **API service** permission to impersonate callers
or submit jobs as its service account. The TaaS API runtime must not receive broad RayJob CRUD, Secret-read, or
cluster-wide Kueue-list permissions merely to make caller-native operations work.

### Workload authority and data handling

The TaaS request does not accept ServiceAccount names. TaaS checks project-scoped storage references as described in the
[Caller RBAC contract](#caller-rbac-contract); this authorizes reference access only. Workload storage access follows
the [storage authentication decision](#storage-authentication-and-reference-access), not the caller's identity.
Matching platform authorization and admission controls apply to TaaS and direct RayJob submissions alike. TaaS does not
install, configure, or modify Ray/KubeRay admission policy; standalone
Ray/KubeRay policy validation is outside this ADR. As described in the [database decision](#store-job-records-in-a-taas-database),
Kubernetes stores the accepted non-secret submission in RayJob metadata, and caller-authorized job details return it in
the `submission` field defined by the API contract. TaaS does not persist credentials or driver logs. Ray retains
job/log state only for its configured lifetime. Avoid logging bearer tokens or credentials; treat driver logs as
potentially sensitive user content.

### Release gates

Before TP release, owners must demonstrate:

- Verify `data-science-gateway` forwards the original bearer token to caller-native Kubernetes API calls and the
  CodeFlare Kubernetes client against the supported RHOAI 3.7 release.
- Verify [CodeFlare client isolation](#caller-identity-and-codeflare-client-isolation) under concurrent requests.
- Caller authorization for RayJob create/list/get/patch/delete, job-control actions, and namespaced LocalQueue reads.
  Verify that the Kubernetes RayJob list call uses the caller identity, and verify that project-local storage
  references are resolved with caller authorization. Separately verify that the workload uses the referenced HF/S3
  credentials or mounted PVC to access the data. Fail closed on missing or unauthorized resources, with no service-
  account fallback or cluster-scoped Kueue probe.
- Verify control operations against the API contract and supported Ray, KubeRay, CodeFlare, and Kueue versions,
  including the pause/Kueue interaction in the operation table and backend/workload checkpoint behavior.
- Verify the exact CodeFlare submission path does not require cluster-scoped Kueue, DataScienceCluster, or
  operator-version reads under the caller identity; disable or isolate any such optional probe rather than granting
  cluster-wide read to API callers.
- Verify snapshot and SSE behavior on the exact supported Ray image, including memory/latency bounds, backpressure,
  disconnect cleanup, and worker-log redirection/deduplication.
- RHOAI 3.7 Training component lifecycle and API shape against the supported release.
- Test CodeFlare SDK v0.44.1 with the supported Ray image, KubeRay version, and RayJob submission mode as one
  configuration.
- Verify the supported KubeRay status exposed while Kueue holds a RayJob suspended, and map that state to API `PENDING`
  without polling admission in the submit request.

### Detailed requirements and design

The following sections provide implementation detail and additional requirements for the selected TP architecture.

#### Operator ownership and packaging

**Decision:** The component is named `training-service` and its operator is named `training-service-operator`. The
operator owns the API Deployment, Service, configuration, `data-science-gateway` integration, operand NetworkPolicy,
monitoring resources, and release lifecycle. It does not own Ray, Kueue, or training workloads.

#### DSC structure and backend enablement

**Decision:** For RHOAI 3.7, add a top-level `Training` DSC component with TaaS as its only child; keep Ray and KFT at
their existing top-level entries. Ray remains independently enabled, and the Training component depends on Ray to
report `Ready=True`. In RHOAI 3.8 or later, reassess whether Ray and KFT should become children of Training.

#### Multi-tenancy and authorization

**Requirement:** Treat the OpenShift project/namespace named by `{project}` as the tenant; see the [Caller RBAC
contract](#caller-rbac-contract) for its authorization model. Algorithm discovery is the only non-Kubernetes endpoint
and is available to all API callers without project-specific authorization.

- **Related resources:** Logs follow their RayJob in `{project}`. MLflow workspace tenancy is deferred to the
  RHAIRFE-3752 strategy.

#### Algorithm discovery

**Requirement:** Report Training Hub algorithms and parameter schemas exposed by the `AlgorithmRegistry` in the
configured runtime image, rather than a hard-coded universal catalog.

**Proposed implementation:** Pin `trainingRuntime.image` by immutable digest and generate/version the catalog from its
Training Hub `AlgorithmRegistry` before deployment. Package the catalog in a static ConfigMap, mounted read-only by the
API for algorithm discovery and request parameter validation. Update the catalog and runtime image together. For a
future backend, reuse this method only if its image provides a compatible Training Hub registry; otherwise, define a
backend-specific discovery source and schema resolver.

#### Custom training code submission

**Requirement:** The Training API supports user-provided training code alongside predefined algorithms through packaged
code references and inline source, with an identifiable entrypoint and parameters. User-built container images are not
supported in the TP. RHAIRFE-3751 requests this custom-code path; it extends the Training API workflow without adding a
new service or backend. Supported frameworks and runtime configurations remain subject to refinement.

1. **Reference a packaged code artifact (recommended).** Accept a project-authorized PVC path or S3-compatible object
   URI, together with an entrypoint and parameters. Apply the storage authentication and authorization decision below.
   Pin the artifact with an immutable object version or digest where supported.

2. **Inline source in the REST request.** Accept source or a function definition with an entrypoint and parameters.
   Enforce request-size limits and define the supported language/function contract, dependencies, source validation, and
   versioning behavior. Retain accepted non-secret source only as specified by the API contract; do not persist
   credentials or expose them in logs or error responses.

For either input mode, user code runs within administrator-approved runtime and resource limits and must not gain access
to TaaS credentials, service-host files, or other projects' resources. Define source and non-secret parameter visibility
in job inspection and the output contract as part of the submission design.

#### Storage authentication and reference access

**Decision:** For the TP, use project-scoped RHOAI Connections for model, dataset, and output storage credentials. Use
the same Connections for packaged S3 code artifacts; packaged PVC artifacts use an authorized project claim. Add Data
Connect Hub support when that component is available. Do not accept raw storage credentials in requests. The workload
uses the configured storage credentials; project resource authorization follows the [Caller RBAC
contract](#caller-rbac-contract).

## Alternative approaches for the selected TP architecture

### TaaS operator installs or owns Ray and Kueue

Not Recommended. Ray and Kueue have independent platform modules and administrator-controlled lifecycles. Putting their
operators or CRDs under TaaS would broaden permissions, couple releases, and risk removing capabilities still used by
other components.

### Submit jobs with a TaaS service account after a SAR check

Not Recommended. This would substitute service-account permissions for the caller's authorization and create a
check/use gap. See the [Caller RBAC contract](#caller-rbac-contract) for the selected model.

### Expose TaaS directly through an OpenShift Route

Not Recommended for the TP; see the ingress decision in the Decision Summary.

### Store job records in a TaaS database

Not Recommended for this TP. RayJob CRs hold job identity and status, and the Kubernetes API provides the TP job-list
behavior.
A second database would add consistency, lifecycle, and authorization work without improving transient driver-log
availability. Durable logs or cross-backend history would require a separate retention and storage decision.

### Enable a KFT/Trainer backend first

Not recommended for this TP; see the current backend support boundary in [Non-Goals](#non-goals).

### Provide all-worker or rank-specific logs

Rejected for this TP. Ray's driver/job-entrypoint log API does not provide a generic way to select a rank-zero worker
pod for arbitrary jobs. Fan-out to all worker pods would also multiply log requests and client load. A future
rank-specific contract would require the training runtime to identify or funnel rank-zero output.

## Security and Privacy Considerations

- See the [Caller RBAC contract](#caller-rbac-contract) for Kubernetes authorization and caller identity handling.
- The Ray Jobs API is not a per-OpenShift-user API by default. Ray warns that access to the dashboard/Jobs services can
  allow arbitrary code execution; protect the Ray dashboard Route with the supported RHOAI authentication and
  kube-rbac-proxy path. Do not give the TaaS service account enhanced Ray
  permissions for logs or control. Current upstream Ray token authentication is a
  single static cluster token, not per-user identity; do not treat it as the caller's identity or expose it to API callers.
- See [Workload authority and data handling](#workload-authority-and-data-handling) for TaaS request boundaries,
  platform policy ownership, submission retention, credential handling, and driver-log treatment.
- The operator and API runtime have different permission needs; the API runtime must not inherit the module
  controller's privileges.

## Risks

- **Ray Jobs/dashboard access is privileged.** It can expose job submission and other control operations; see Security
  and Privacy for the required route protection.
- **Platform policy dependency:** TaaS relies on platform RayJob controls for its submissions; see
  [Workload authority and data handling](#workload-authority-and-data-handling).
- **Snapshot logging may consume excessive memory or latency.** The SDK fetches the full driver log before TaaS applies
  its tail limit; impose and validate bounded response behavior.
- **Streaming behavior is best-effort.** Ray's `tail_job_logs` is a WebSocket iterator; reconnect, resume cursor, and
  durable ordering are not guaranteed by the current API. Disconnect and backpressure behavior need implementation
  testing.
- **Pause/resume may not preserve training progress.** KubeRay's current upstream suspension behavior deletes the
  RayCluster and submitter; a new cluster is created on resume. Continuing from the prior training step may require
  checkpoint support in the user-provided training code. Kueue also uses the RayJob suspension field for admission.
- **3.7 platform interfaces may change.** Validate component lifecycle and API shape against the supported release;
  ingress token forwarding is covered by the release gate above.
- **Kueue defaulting depends on platform setup.** The no-queue behavior only uses the intended Kueue default if the
  supported installation provides the required LocalQueue defaulting behavior in the project.
- **Project-wide job visibility:** Namespace `list` permission exposes other submitters' jobs; see the Caller RBAC
  contract.

## Stakeholder Impacts

| Group                        | Key Contacts        | Date       | Impacted? |
|------------------------------|---------------------|------------|-----------|
| Distributed Workloads / TaaS | Umberto Manganiello | 2026-10-26 | Yes       |
| RHOAI Platform / Operator    | Lindani LD Phiri    | 2026-12-10 | Yes       |
| Product Security             | TBD                 | 2026-10-26 | Yes       |
| QE / Release Engineering     | TBD                 | 2026-10-26 | Yes       |

## References

- [TaaS DP Architecture (Confluence)](https://redhat.atlassian.net/wiki/spaces/RHODS/pages/471990958/TaaS+DP+Architecture) —
  source for the DP endpoint paths, caller-authorized RayJob operations, response semantics, and logging contract.
  Retrieved October 26, 2026; the page remains an architecture review draft with reviewer sign-off pending.
- [TaaS API OpenAPI contract](https://github.com/opendatahub-io/training-service/blob/main/docs/api/openapi.yaml) —
  API schema and operation contract, pinned to revision `7fd4821`.
- [RHAIRFE-3751 — Training API: Predictive Training with Custom Functions](https://redhat.atlassian.net/browse/RHAIRFE-3751) —
  requests custom training functions or packaged code alongside predefined algorithms; supported frameworks and runtime
  configurations are to be agreed during refinement.
- [RHAIRFE-3752 — Training API: MLflow Experiment Tracking](https://redhat.atlassian.net/browse/RHAIRFE-3752) —
  requests optional association of training jobs with authorized MLflow experiments/workspaces and recording of run
  parameters, reported metrics, and model outputs.
- [ODH Module Onboarding ADR](../operator/ODH-ADR-Operator-0012-module-onboarding.md)
  and [Module Onboarding Guide](../operator/design/module-onboarding-guide.md)
- [Gateway API Authentication ADR](../operator/ODH-ADR-Operator-0012-gateway-api-authentication-architecture.md)
- [TrustyAI Service Operator EvalHub Route reconciler](https://github.com/opendatahub-io/trustyai-service-operator/blob/5b622da8bda70884742c5c0a571d670795a7155e/controllers/evalhub/route.go)
  and [EvalHub deployment proxy configuration](https://github.com/opendatahub-io/trustyai-service-operator/blob/5b622da8bda70884742c5c0a571d670795a7155e/controllers/evalhub/deployment.go)
  — the Route targets the HTTPS Service port with reencrypt TLS; `kube-rbac-proxy` terminates backend TLS and enforces authentication/authorization.
- [RHOAI 3.6 EA.2 Component Integration guide](https://github.com/opendatahub-io/opendatahub-operator/blob/v3.6.0-ea.2/docs/COMPONENT_INTEGRATION.md) —
  latest operator guide identified during research; not a 3.7 specification.
- [RHOAI 3.6 KubeRay architecture context](https://github.com/opendatahub-io/architecture-context/blob/main/architecture/rhoai-3.6/kuberay.md) —
  describes the Ray dashboard HTTPRoute and kube-rbac-proxy access path; generated context, not a 3.7 product
  specification.
- [RHOAI 3.6 CodeFlare SDK architecture context](https://github.com/opendatahub-io/architecture-context/blob/main/architecture/rhoai-3.6/codeflare-sdk.md) —
  historical context for CodeFlare v0.39.1; the intended TP version is v0.44.1. The page also records client-scoping and
  cluster-scoped Kueue probe findings that must be rechecked against the TP version.
- [CodeFlare SDK authentication documentation](https://project-codeflare.github.io/codeflare-sdk/user-docs/authentication.html)
  and [CodeFlare SDK repository](https://github.com/project-codeflare/codeflare-sdk)
- [CodeFlare SDK RayJob documentation](https://project-codeflare.github.io/codeflare-sdk/user-docs/rayjob.html) —
  documents the SDK RayJob interface and log retrieval using the caller's identity.
- [Kubernetes Service Accounts](https://kubernetes.io/docs/concepts/security/service-accounts/)
  and [projected ServiceAccount token volumes](https://kubernetes.io/docs/concepts/storage/projected-volumes/) —
  describe ServiceAccount identity, short-lived TokenRequest credentials, token audiences, and projected-token rotation.
- [OpenShift
  `oc create token` documentation](https://docs.openshift.com/container-platform/4.22/html/cli_tools/openshift-cli-oc) —
  documents requesting a service-account token with a specified duration or audience.
- [Ray 2.55.1 JobSubmissionClient](https://docs.ray.io/en/releases-2.55.1/cluster/running-applications/job-submission/doc/ray.job_submission.JobSubmissionClient.html), [
  `get_job_logs`](https://docs.ray.io/en/releases-2.55.1/cluster/running-applications/job-submission/doc/ray.job_submission.JobSubmissionClient.get_job_logs.html),
  and [
  `tail_job_logs`](https://docs.ray.io/en/releases-2.55.1/cluster/running-applications/job-submission/doc/ray.job_submission.JobSubmissionClient.tail_job_logs.html)
- [Ray security guidance](https://docs.ray.io/en/latest/ray-security/index.html) — Ray Dashboard/Jobs access must be
  restricted because it can expose arbitrary code execution and cluster control.
- [Ray Jobs REST API](https://docs.ray.io/en/latest/cluster/running-applications/job-submission/rest.html) — documents
  the job stop operation; TaaS control requests use caller-authorized Kubernetes operations as defined in the API spec.
- [Ray token authentication design](https://docs.ray.io/en/master/core/internals/token-authentication.html) — current
  upstream documentation describes a single static cluster token; verify behavior in the exact supported TP Ray build.
- [KubeRay RayJob API reference](https://docs.ray.io/en/latest/cluster/kubernetes/references/api.html) — current API
  reference documents Kubernetes-delegated token auth as unsupported for RayJob and `spec.suspend` behavior; verify
  control and cleanup behavior against the exact TP KubeRay release.
- [KubeRay RayJob controller](https://github.com/ray-project/kuberay/blob/master/ray-operator/controllers/ray/rayjob_controller.go)
  — current upstream deletion handling requests a stop for a non-terminal Ray job before removing the RayJob finalizer;
  verify this behavior in the RHOAI TP bundle.
- [Kueue default LocalQueue setup](https://kueue.sigs.k8s.io/docs/tasks/manage/enforce_job_management/setup_default_local_queue/)
  and [Kueue RayJob integration](https://kueue.sigs.k8s.io/docs/tasks/run/rayjobs/) — upstream documents namespace-local
  `default` queue behavior and the `kueue.x-k8s.io/queue-name` label on RayJobs; verify the bundled RHOAI versions and
  policy.
- [Kueue job troubleshooting](https://kueue.sigs.k8s.io/docs/tasks/troubleshooting/troubleshooting_jobs/) — documents
  that admission/quota state is asynchronous and that a missing or misconfigured LocalQueue can leave the Workload
  inadmissible; use caller-authenticated queue validation for a fast submission error and verify RayJob status mapping
  in the supported bundle.
- [Kueue queue troubleshooting](https://kueue.sigs.k8s.io/docs/tasks/troubleshooting/troubleshooting_queues/) —
  LocalQueue `status.conditions[type=Active]` reports some queue or referenced ClusterQueue configuration problems,
  distinct from per-Workload quota admission.
- [RHOAI 3.5 Ray workload documentation](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_with_distributed_workloads/running-ray-based-distributed-workloads_distributed-workloads)
- [Kubernetes TokenReview API](https://kubernetes.io/docs/reference/kubernetes-api/authentication-resources/token-review-v1/)
  and [SubjectAccessReview API](https://kubernetes.io/docs/reference/kubernetes-api/authorization-resources/subject-access-review-v1/)
- [Kubernetes Secrets good practices](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)
- [Kubernetes RBAC authorization](https://kubernetes.io/docs/reference/access-authn-authz/rbac/) — namespaced resource
  permissions and optional `resourceNames` behavior; `list` does not provide creator-based filtering.

## Reviews

| Reviewed by       | Date       | Notes                       |
|-------------------|------------|-----------------------------|
| Ana Biazetti      | 2026-12-10 | Approved                    |
| Lukasz Cmielowski | 2026-12-11 | Approved                    |
| Lindani LD Phiri  | 2026-12-16 | Approved the final revision |
