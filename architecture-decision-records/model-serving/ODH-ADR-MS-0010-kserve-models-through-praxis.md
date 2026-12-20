# ODH-ADR-MS-0010: Routing MaaS-published KServe models through Praxis

| | |
|---|---|
| Date | 2026-11-20 |
| Scope | Model Serving (KServe), Models-as-a-Service (MaaS), AI Gateway |
| Status | Approved |
| Authors | Bartosz Majsak, Craig Brookes, Pierangelo Di Pilato |
| Supersedes | N/A |
| Superseded by: | N/A |
| Tickets | [RHAISTRAT-3857](https://redhat.atlassian.net/browse/RHAISTRAT-3857) |
| Other docs: | [KServe, MaaS and Praxis integration](https://bartoszmajsak.github.io/kserve-praxis-integration/), [Routing External Models through Praxis](https://github.com/opendatahub-io/architecture-decision-records/pull/191) (companion, draft) |

## What

Model owners keep publishing through `MaaSModelRef`. KServe reports the backend in `LLMInferenceService` status. The AI Gateway Controller (AGC) writes routing into the tenant’s `Proxy`. The Open Data Hub (ODH) build of KServe reads `AITenant` status to decide which Gateway parents to omit from managed routes. MaaS can adopt `ModelProvider` later without changing what model owners write.

## Why

Moving the data plane from Gateway API on Istio to Praxis changes how a KServe `LLMInferenceService` receives traffic. The move exposes problems in the integration between MaaS and KServe. A status contract on the `LLMInferenceService`, with MaaS as the owner of the routing, can help in the overall migration process.

[`gateway-controller`](https://github.com/praxis-proxy/gateway-controller) is not an ingress controller (yet?). It configures a Praxis proxy that is deployed behind the platform's existing ingress. Currently, that ingress ("any GWAPI provider, or none") "just forwards to it". A Gateway can still be the entry point and forward all traffic to Praxis. **The per-model HTTPRoute is removed**. Praxis routes on the `model` field of the request body, and ["no route is ever written"](https://github.com/praxis-proxy/gateway-controller/blob/f6a12554d9294130010ed16abea775657914bb6f/docs/design/api.md?plain=1#L311).

![Request path today and with Praxis](images/ODH-ADR-MS-0010-kserve-models-through-praxis-img-1.png)

Today the per-model routing decision is an HTTPRoute on the Gateway. KServe writes it and Istio answers with status. With Praxis it is proxy configuration keyed on the model name, and the ingress only forwards. The EPP and the pods are the same in both columns.

### Today: who does what, and why

- KServe writes the HTTPRoute, the `InferencePool`, the EPP and the Service. The route exposes the service, and KServe derives `Ready` and the URL from the route status.
- MaaS writes the `AuthPolicy` on the Gateway and a token rate limit policy on each model's HTTPRoute. Kuadrant enforces by attaching to Gateway API objects, so a per-model limit needs a per-model route.
- Istio implements the Gateway. It adds the `ext_proc` filter for rules that target a pool, and it writes the route and pool status.
- On MaaS tenant gateways `praxis-extproc` runs as an `ext_proc` server around Kuadrant. It reads the model name from the request body, among other payload processing.

### With Praxis: who does what, and why

- The platform ingress only forwards. The proxy is not tied to any Gateway API implementation.
- MaaS creates a `Proxy` and a `Policy` per tenant. The `Policy` is a separate object so MaaS can delegate edit access without exposing the `Proxy`.
- `gateway-controller` renders the Praxis config from the `Proxy` and the `Policy`. In the Praxis design a `ModelProvider` per model also feeds the routing, and its API is still open. The rendered config has exactly one owner.
- KServe still creates the EPP, the pool, the Service and the pods. Scheduling stays with the EPP.
- Nothing writes status back to the `LLMInferenceService`. KServe readiness reads route and pool status today, so that has to change.

### Shortcomings in today's integration

Currently, MaaS and KServe integrate through the HTTPRoute and not through a defined contract. MaaS looks up the route, attaches its policies to it and derives the tenant from it. KServe publishes the status MaaS needs only while a route exists. Praxis removes the route, so the items below have to be fixed before a service can be served through Praxis.

| Shortcoming | What it causes | Fix |
|---|---|---|
| MaaS reads KServe's HTTPRoute. There is no single contract on the `LLMInferenceService` status. | MaaS finds the route by label, checks its parent Gateway and takes the hostname from it. 42 places in the MaaS code depend on an HTTPRoute or a Gateway. Without the route a `MaaSModelRef` becomes `Pending` although the service is `Ready`. | MaaS reads the backend, the port, the model names and `Ready` from the service status, and nothing else. |
| KServe only publishes that status when a route exists. | Without a route `status.router` is empty, the address has no port and no model names, and a service with a scheduler never becomes `Ready`. | KServe publishes the same status with or without a route. |
| A MaaS policy is owned by a KServe object. | The per-model rate limit policy targets the HTTPRoute and has it as owner. Deleting the route deletes the limit. | MaaS generates per-model limits that do not attach to a route. The Praxis Policy Engine (PPE) supports header matching ([`policy#352`](https://github.com/praxis-proxy/policy/issues/352)). Verify token accounting independently of the route ([`policy#308`](https://github.com/praxis-proxy/policy/issues/308)). |
| Tenant identity is bound to a Gateway. | An `AITenant` fails without a Gateway, and a model's tenant is looked up from its route's parent Gateway. The proposal allows an ingress with no Gateway API. | Keep the Gateway as the tenant's entry point, resolve the tenant from the service's `gateway.refs`, and point an `AITenant` at a `Proxy`. An ingress without Gateway API would need `spec.tenantRef`. |
| The model ID is only published on gateway addresses. | The ID clients send is a contract. MaaS takes it from `status.addresses[].models`, which KServe fills from gateway URLs only. Without a route MaaS rebuilds it from the spec, and AFAICT that misses a name set through a `baseRef` and LoRA adapter names. | KServe publishes served model names without a route. MaaS uses them as the routing key. |
| Which requests go through the EPP is only defined in the HTTPRoute. | KServe's route preset sends seven inference endpoints to the `InferencePool`, which means through the EPP, and every other path, such as `/v1/models`, directly to the workload Service. The service status names the pool, the EPP and the Service, and not which request paths belong to which. The preset is configuration and a service can carry its own route spec, so the list cannot be copied into MaaS. | KServe publishes in status which request paths go through the EPP and which go to the Service directly. MaaS writes the routing from it. |
| Canary weights only exist on a route. | `group` and `weight` are fields of `spec.router.route`, and their status needs a route. `MaaSModelRef` has no weight. A service without a route cannot take part in a canary. | `group` and `weight` stay in `spec.router.route`. KServe publishes them in status when the HTTPRoute is not created, and MaaS reads them from there. |

## Goals

- A model published through MaaS is served through Praxis.
- Users and the dashboard keep writing the same objects. Clients keep the hostname, the request URL with the model in the body, and the model ID.
- MaaS discovers each backend through `LLMInferenceService` status, even when the service has no managed route.
- Upstream KServe needs no Praxis types and no tenant concept.
- The first step does not wait for APIs that are still open in Praxis, and the `ModelProvider` can be adopted later without a user-facing change.
- Delegating one Gateway preserves the service’s other route parents.

## Non-Goals

- The move to Praxis itself. It is the starting point and is not decided here.
- Services that are not published through MaaS. How they are served is open and is not decided here.
- The routing of external models. It is a MaaS concern, described in [External models](https://bartoszmajsak.github.io/kserve-praxis-integration/external-models.html) and drafted as a separate decision in [`architecture-decision-records#191`](https://github.com/opendatahub-io/architecture-decision-records/pull/191).
- Gateway API support in Praxis, or a translation of the HTTPRoute that KServe generates.
- Replacing `MaaSModelRef` as the object users write, or defining the `ModelProvider` API.
- Weighted routing between services in the first step. The weights stay on the service and KServe publishes them in status, so they are available when Praxis routes by weight.
- An ingress without Gateway API. The tenant Gateway stays in front of the proxy.
- Per-model path URLs of the form `/<namespace>/<name>/v1/...` or `/publishers/<namespace>/models/<model>/...` through Praxis.
- The upgrade sequence and recovery procedure belong to the separate [migration proposal](https://bartoszmajsak.github.io/kserve-praxis-integration/migration.html).

## How

The proposal keeps `MaaSModelRef` as the only object a user writes to publish a model. KServe publishes what it already knows about the service in its status: the backend, the port, the served model names and `Ready`, with or without a route. MaaS reads that status and writes the routing of each published model into the `Proxy` of the tenant, next to the policy slot, and `gateway-controller` renders it. No `ModelProvider` is created.

The status also has to say which request paths go through the EPP and which go to the workload Service directly. That split is only defined in the HTTPRoute today, and the routing needs both kinds of entries.

MaaS is two controllers, `maas-controller` and `ai-gateway-controller`. The `Proxy` of a tenant is written by `ai-gateway-controller`, and `maas-controller` writes the `Policy`. The split is described below the figure.

![Custom resources in the preferred option, where MaaS writes the routing and no ModelProvider exists](images/ODH-ADR-MS-0010-kserve-models-through-praxis-img-2.png)

No object represents the routing of a single model. It is part of the `Proxy`, which `ai-gateway-controller` (AGC) writes. The marks are explained in [Alternatives](https://bartoszmajsak.github.io/kserve-praxis-integration/alternatives.html).

### Who does what, and why

- The user writes the same `MaaSModelRef` as today. Its spec needs no new field, because the backend, the port and the model names come from the service status. Its `httpRoute*` status fields have no source without a route.
- KServe creates the pool, the EPP and the workload, and publishes the backend, the port, the served model names and `Ready` in status. It writes only in the model namespace.
- `maas-controller` reads that status for each `MaaSModelRef` and publishes the backend, the request paths and the model ID in the status of the `MaaSModelRef`. It creates the `Policy` from the subscriptions and the auth policies.
- `ai-gateway-controller` writes the routing of every published model of a tenant into the tenant's `Proxy`, next to the policy slot, and removes it when the service stops. The proposal allows this: when the routing slot is not delegated, "routing stays MaaS-defined".
- `gateway-controller` renders the `Proxy` and the `Policy`. It does not need the `ModelProvider` type, which is not implemented yet ([`#40`](https://github.com/praxis-proxy/gateway-controller/issues/40), [`#42`](https://github.com/praxis-proxy/gateway-controller/issues/42)).

### Route delegation in ODH KServe

Model owners keep `spec.router.gateway.refs` and `spec.router.route`, including any `group` and `weight`. In the proposed midstream implementation, ODH KServe evaluates each parent of the managed `HTTPRoute` separately. The customer’s Gateway stays unchanged.

1. **Match the claim.** `maas-controller` reports the tenant’s Gateway claim. ODH KServe matches the Gateway namespace and name against `AITenant.status.gatewayRef` and checks `GatewayClaimed=True` for the current tenant generation.
2. **Confirm delegation.** After all tenants pass the readiness checks, AGC verifies forwarding and records delegation for the current claim in the proposed `AITenant.status.dataPlane` field. The claim alone never authorizes detachment.
3. **Reconcile the route.** ODH KServe omits only the delegated parent on every reconciliation, including for new publications. It deletes the managed route only when no parents remain. AGC checks the live routes to confirm detachment.

During a confirmed upgrade hold, ODH KServe keeps managing direct routes. If the claim, delegation or upgrade state is uncertain, it leaves the affected parent unchanged. Missing status never authorizes restoring a detached parent. A replacement Gateway requires fresh verification.

### The controllers of MaaS

MaaS is deployed as two controllers. `ai-gateway-controller` installs the data plane of a tenant and reconciles external models, and `maas-controller` handles authentication, rate limits, API keys, model references and subscriptions. The `Proxy` of a tenant needs a single writer, because the filters of a chain and the list of chains of a listener are lists that a second writer would replace as a whole. That writer is `ai-gateway-controller`.

- `ai-gateway-controller` already owns the data plane of a tenant. It installs the Praxis `ext_proc` deployment next to the tenant Gateway and removes it when the tenant switches away.
- The order of a filter chain is one decision for the whole listener. The payload filters, the guardrails and the routing of external models belong to `ai-gateway-controller`, so it is the component that knows the order.
- `maas-controller` owns the `Policy` and reports the Gateway claim. Its status updates preserve the delegation recorded by AGC.
- The two controllers need a contract. `maas-controller` publishes what a routing entry needs in the status of the `MaaSModelRef`, and `ai-gateway-controller` reports when the entry is applied. The contract is an open question.

### Benefits

- **Backend discovery is independent of routing.** MaaS reads `LLMInferenceService` status even when the model has no direct `HTTPRoute`.
- **Each Praxis resource has one writer.** AGC writes the `Proxy` and `maas-controller` writes the `Policy`.
- **Upstream KServe stays independent of MaaS.** Only the ODH build reads `AITenant` status. Neither build needs Praxis types.
- **No dependency on the `ModelProvider` API.** It is open with no milestone, and this option needs the `Proxy` and the `Policy` only.
- **Nothing changes in what users and the dashboard write.** `MaaSModelRef` needs no new spec field.
- **Several tenants per service need no extra API.** One service can be published to several tenants today, with one `MaaSModelRef` each.
- **Adopting the `ModelProvider` later needs no change for users or for KServe.** The contract with KServe and the user-facing objects stay the same.

### Changes in upstream KServe

KServe creates no new objects. It has to publish complete status for a service without a route: at the commit named here such a service with a scheduler never became `Ready`, and its status did not include the pool. This is read from [`kserve/kserve`](https://github.com/kserve/kserve) master at [`cdbe986058`](https://github.com/kserve/kserve/commit/cdbe9860583e36f29d46a58179d86299e8faa41d). The sizes are estimates from reading the code. The first and the fourth change have merged since then, as read at [`34127c06b2`](https://github.com/kserve/kserve/commit/34127c06b2b7ea2c503ebea0270e51f78793e5e3). The others are not implemented.

| Change | Today | Size |
|---|---|---|
| Mark a service with a scheduler and no route `Ready`, and publish its pool in `status.router.scheduler` with the v1 API group. One PR. | Merged on 2026-12-08 and 2026-12-09 ([`#5972`](https://github.com/kserve/kserve/pull/5972), [`#6151`](https://github.com/kserve/kserve/pull/6151)). Without `gateway.refs` the service leaves `InferencePoolReady` unset and becomes `Ready`, and `status.router.scheduler` names the pool and the EPP. With `gateway.refs` it waits until a referenced Gateway accepts the pool. Both changes have to be released together because MaaS interprets "`Ready` and no pool in status" as a service without a scheduler. | Done |
| Publish which request paths go through the EPP and which go to the workload Service directly. | The split exists only in the route preset. Thirteen of its sixteen rules send seven inference endpoints, such as `/v1/chat/completions`, to the `InferencePool`, and [three catch-all rules](https://github.com/kserve/kserve/blob/cdbe9860583e36f29d46a58179d86299e8faa41d/config/llmisvcconfig/config-llm-router-route.yaml#L439-L495) send every other path, such as `/v1/models`, to the workload Service. The status names the pool, the EPP and the Service, and no paths. | Medium, API change |
| Publish served model names on the address of a service with no route. | `status.addresses[].models` is filled from gateway URLs only. | Small |
| Add the port to that address, and clear `status.url` when the route is removed. | On master since 2026-12-09. The address is the workload Service host with its port ([`#6728`](https://github.com/kserve/kserve/pull/6728)), and `status.url` is cleared for a service without a route. | Done |
| Publish `group` and `weight` in status when the HTTPRoute is not created. | They are fields of `spec.router.route`, which stays in the spec. The group status assumes a route, and `status.router` is cleared without one. | Medium |
| No change for the workload Service. | It is already in `status.workloads.service`, and a service with no scheduler and no route is already `Ready`. | None |

- Since [`kserve/kserve#5972`](https://github.com/kserve/kserve/pull/5972), a service with `gateway.refs` and no route waits for a referenced Gateway to accept its pool ([`#5986`](https://github.com/kserve/kserve/issues/5986)). A Gateway that only forwards to Praxis has no route to the pool.
- Do not make readiness wait for Praxis. The routing entry is written only after the service is `Ready`, so waiting for Praxis would create a circular dependency.

### Changes in the ODH build of KServe

- Watch `AITenant` status in the platform namespace. When a claim or delegation changes, reconcile only services that reference the affected Gateways, including the previous Gateway if the claim moved.
- Require `InferencePool` acceptance only from Gateways that still route directly to the pool. Delegated parents cannot cause `WaitingForGateway`. Keep the workload, pool and endpoint picker checks and report the declared Gateways in service status.
- Reconcile the scheduler before the Kuadrant auth check. Today the check returns first, so with the `AuthPolicy` CRD gone no EPP is created for a service with auth enabled.
- Give strict NetworkPolicy a way to allow the proxy's namespace. Today it takes the allowed namespaces from Gateway references only.

### Changes in MaaS

MaaS has the larger share of the work. It derives nearly all model information from the HTTPRoute today, so that dependency has to be removed first. Most rows are needed for any integration with Praxis. The last four are what `ai-gateway-controller` needs from `maas-controller` to write the routing. This comes from [`opendatahub-io/models-as-a-service`](https://github.com/opendatahub-io/models-as-a-service) at [`e0afdbc`](https://github.com/opendatahub-io/models-as-a-service/commit/e0afdbc2fba21070ec56e67a340f221bc448e3be).

| Change | Today | Size |
|---|---|---|
| Read the backend, the port, the model names and `Ready` from the `LLMInferenceService` status. Stop looking up the HTTPRoute. | MaaS finds the route by label and requires the tenant Gateway as its parent. No route means `Pending`, "Waiting for HTTPRoute to be created". | Medium |
| Take a model's endpoint from the tenant's ingress host, and rename the `httpRoute*` status fields. | The endpoint comes from route hostnames or Gateway listeners. `maas-api` builds the model URL from `status.httpRouteHostnames[0]`. | Medium, API change |
| Resolve the tenant from the service's `gateway.refs` when `spec.tenantRef` is empty. | It is looked up from the route's parent Gateway. The dashboard never sets `tenantRef`, so it has to stay optional. | Small |
| Write the `InferenceObjective` without checking the route. | It is only written when the model's route is on the tenant Gateway. | Small |
| Generate per-model token limits that do not attach to a route. | The rate limit policy targets the HTTPRoute and has it as owner. PPE supports [limits keyed by model](https://github.com/praxis-proxy/policy/pull/405) and [token debits](https://github.com/praxis-proxy/policy/pull/417). Verify that the generated policy preserves each subscription’s limits. | New |
| Publish in the `MaaSSubscription` status whether the limits of each model are in place, and read that in `maas-api`. | For a `Degraded` subscription, `maas-api` rejects a request to a model with a token budget unless `status.tokenRateLimitStatuses` reports its rate limit policy as ready. The list has no source once the Kuadrant policies are removed, so every such request would be rejected. | Medium, API change |
| Generate a Praxis `Policy` from `MaaSAuthPolicy`. | It becomes a Kuadrant `AuthPolicy` that targets the tenant Gateway. PPE supports Kubernetes [`TokenReview`](https://github.com/praxis-proxy/policy/issues/213). MaaS must verify the token audience and access rules in the generated policy. | New |
| Create a `Policy` for an `AITenant`, and record the `Proxy` of the tenant on it. | An `AITenant` names its Gateway and checks it. It has no field for a `Proxy`. | New |
| Publish the backend, the request paths and the model ID of each published model in the `MaaSModelRef` status, and set it `Ready` when `ai-gateway-controller` reports the routing entry as applied. | The status carries the endpoint and the `httpRoute*` fields, which come from the route. Nothing in it describes the backend. | New, API change |
| Use the current model ID as the routing key. | `ResolveModelAlias` takes it from the service's status addresses, or builds `publishers/{ns}/models/{name}` from the spec. | Small |
| Read canary weights from the service status. | `MaaSModelRef` has no weight, and two refs in one tenant with the same model ID are a conflict. | New, when Praxis routes by weight |

- MaaS has no Praxis control-plane code today. Nothing in the repository refers to `praxis.io`.
- Grid in [`odh-model-controller`](https://github.com/opendatahub-io/odh-model-controller) needs the first change too: it stops publishing a provider when `status.router` is empty.

### Changes in ai-gateway-controller

`ai-gateway-controller` writes the `Proxy` of a tenant. Today it installs the Praxis `ext_proc` deployment of a tenant and creates no Praxis object. This comes from [`opendatahub-io/ai-gateway-controller`](https://github.com/opendatahub-io/ai-gateway-controller) at [`0f2426f`](https://github.com/opendatahub-io/ai-gateway-controller/commit/0f2426f2677a11be01e0ea373daebec9353fe4b4). The rows are read from its design document and its RBAC, and the sizes are not estimated.

| Change | Today |
|---|---|
| Create the `Proxy` of a tenant, with the `Policy` of the tenant in its filter chain. | For a tenant that selects Praxis it applies a copy of the `praxis-extproc` manifests next to the tenant Gateway. Nothing in the repository refers to `praxis.io`. |
| Write a routing entry for each published model into that `Proxy` from the `MaaSModelRef` status, and remove it when the service stops or is deleted. | It has no code for this. |
| Write two kinds of entries for a model with a scheduler: the inference endpoints through the EPP, and every other path to the workload Service. | The HTTPRoute carries the split today. The paths have to come from the service status, and not from a list in a controller. |
| Create the forwarding route on the tenant Gateway. | It can create HTTPRoutes, which it does for external models. |
| Record routing delegation in `AITenant` status after verification. Preserve the Gateway claim written by `maas-controller`. | AGC already [updates `status.consumerPortal`](https://github.com/opendatahub-io/ai-gateway-controller/blob/ebf050d1f277250b654f56a41011de5a8227ceed/pkg/consumerportal/portalstatus.go#L90-L129) independently. |
| Report which revision of a model's routing entry is applied. | No such report exists. It is part of the contract with `maas-controller`, which is an open question. |
| Add RBAC and watches for the Praxis types and for `MaaSModelRef`. | It watches the tenant configuration and its own external model kinds. |

### Dependencies

The [migration procedure](https://bartoszmajsak.github.io/kserve-praxis-integration/migration.html) requires verification of the following capabilities in the integrated build.

- `gateway-controller` deploys the proxy ([`gateway-controller#82`](https://github.com/praxis-proxy/gateway-controller/pull/82)), [mounts referenced policy documents](https://github.com/praxis-proxy/gateway-controller/blob/500718ebf0b44a7f7a08218de9b3289714e4838e/pkg/controller/praxis/proxy_config.go#L381-L396) and watches for changes ([`gateway-controller#20`](https://github.com/praxis-proxy/gateway-controller/issues/20)). When only the policy content changes, the controller [updates the documents `ConfigMap` in place](https://github.com/praxis-proxy/gateway-controller/blob/500718ebf0b44a7f7a08218de9b3289714e4838e/docs/operations.md?plain=1#L58-L69). Verify that every serving process reloads it.
- For models with a scheduler, verify that Praxis selects the correct endpoint picker for each model. Open dependencies include the response phase of the EPP protocol ([`ai#2111`](https://github.com/praxis-proxy/ai/issues/2111)), support for fallback endpoints ([`praxis#1588`](https://github.com/praxis-proxy/praxis/issues/1588)) and a published build tested against the real EPP ([`ai#2112`](https://github.com/praxis-proxy/ai/issues/2112)).
- PPE supports Kubernetes authentication and authorization ([`policy#213`](https://github.com/praxis-proxy/policy/issues/213), [`policy#214`](https://github.com/praxis-proxy/policy/issues/214)), header matching ([`policy#352`](https://github.com/praxis-proxy/policy/issues/352)) and token accounting ([`policy#308`](https://github.com/praxis-proxy/policy/issues/308)). Sharing counters across replicas requires the [experimental Redis feature](https://github.com/praxis-proxy/policy/pull/435) and a host-provided connection ([`policy#127`](https://github.com/praxis-proxy/policy/issues/127)). Verify final charges for [streaming responses](https://github.com/praxis-proxy/praxis/issues/1854) and [early termination](https://github.com/praxis-proxy/praxis/issues/1856).

## Open Questions

- **Transport security between the proxy and the EPP.** KServe enables TLS on the EPP through a cluster-wide setting. At the time of writing, the EPP client in Praxis exposes no TLS configuration. The options are to add TLS support to the client or to run the EPP without TLS for traffic from Praxis, and the choice has not been made.
- **What feeds the MaaS status that Kuadrant and Istio objects feed today.** For a `Degraded` subscription, `maas-api` rejects a request to a model with a token budget unless `status.tokenRateLimitStatuses` reports its rate limit policy as ready. A `MaaSAuthPolicy` is `Degraded` unless every `AuthPolicy` generated from it is `Accepted` and `Enforced`. A tenant is `Ready` only when the payload-processing `EnvoyFilter` is in place. With Praxis the source would be the status of the `Policy` and the `Proxy`. The [`Policy` status](https://github.com/praxis-proxy/gateway-controller/blob/500718ebf0b44a7f7a08218de9b3289714e4838e/docs/status-reference.md#policy-status) reports which proxies reference the policy (`usedBy`) and which have published it (`programmedBy`). `Programmed=True` covers the rendered generation. How should MaaS report whether every serving process enforces that generation?
- **How MaaS reports that the routing of a model is in effect, and that it has been removed.** Today a `MaaSModelRef` is `Pending` until its HTTPRoute exists. With Praxis `ai-gateway-controller` writes the routing entry, and removes it when the service stops or is deleted. Which condition reports that the entry is written or removed is not decided, and the status of the `Proxy` does not report when its pods have loaded a change.
- **The contract between `maas-controller` and `ai-gateway-controller`.** Which fields of the `MaaSModelRef` status carry the backend, the request paths and the model ID, how a revision identifies them, and where `ai-gateway-controller` reports the revision it has applied are not defined.
- **The writer of the `Proxy` in the draft decision for external models.** The draft assigns the `Proxy` to `maas-controller` and has `ai-gateway-controller` publish the routing of an external model in the status of the `ExternalModel` ([`architecture-decision-records#191`](https://github.com/opendatahub-io/architecture-decision-records/pull/191), read at `dfad00fe57`). With `ai-gateway-controller` as the writer it writes those entries directly. The two documents have to name the same writer.

## Alternatives

Two other ways to integrate KServe and MaaS with Praxis were considered.

### Option 1: KServe creates the ModelProvider

Option 1 replaces the per-model HTTPRoute with a `ModelProvider` that KServe creates in the tenant namespace. MaaS completes the object by setting `status.proxyRef`, and `gateway-controller` renders the routing from it. Its advantage is that it needs no new status contract, because the component that knows the backend writes the provider. It is not preferred for these reasons.

- KServe writes into a namespace it does not manage. An `ownerReference` cannot cross namespaces, so nothing ties the lifetime of the provider to the service.
- KServe has no tenant. An `LLMInferenceService` has no tenant field, and resolving the tenant "through gatewayRef" requires a Gateway.
- One object has three writers, and two of them write its status.
- `MaaSModelRef`, `MaaSSubscription` and `MaaSAuthPolicy` have no defined role. One service can be published to several tenants today, which a single `aiTenantRef` cannot express.
- `inferencePoolRef` holds only a name, while the pool is in another namespace.
- MaaS still has to stop depending on the HTTPRoute, so the work in MaaS is not smaller.

### Option 2: MaaS creates the ModelProvider

In option 2 KServe publishes the backend in the `LLMInferenceService` status, and MaaS creates a `ModelProvider` for each `MaaSModelRef`. Every object in the tenant namespace then has one writer, and KServe writes only in the model namespace. It needs the `ModelProvider` API, which is open with no milestone ([`#40`](https://github.com/praxis-proxy/gateway-controller/issues/40), [`#42`](https://github.com/praxis-proxy/gateway-controller/issues/42)), so it is not preferred now. The preferred option uses the same contract with KServe and reaches this state when the API is adopted. These points are open in it.

- The provider references a backend in another namespace. The Praxis design leaves that access to NetworkPolicy and admission policy.
- No `ownerReference` links a `MaaSModelRef` to its provider either, because they are in different namespaces. The finalizer covers deletion.
- When a service is stopped or deleted, KServe removes the pool and the Service immediately, but the provider stays in the Praxis configuration until MaaS removes it.
- Canary weights need an owner: they are either copied from the service or defined in MaaS.

### Comparison

The table lists the relationships that change between the current setup, the two alternatives and the preferred option, which is described in [How](#how).

| Relationship | Today | Option 1 | Option 2 | Preferred |
|---|---|---|---|---|
| Routing entry for a model | HTTPRoute, created by KServe | `ModelProvider`, created by KServe | `ModelProvider`, created by MaaS | Routing inline in the tenant's `Proxy`, written by MaaS |
| Its owner | `LLMInferenceService`, through an `ownerReference` | None. The service is in another namespace | MaaS, through the finalizer on `MaaSModelRef` | The `Proxy`, which MaaS owns |
| Its writers | KServe for the spec, Istio for the status | KServe for the spec, MaaS and `gateway-controller` for the status | MaaS for the spec, `gateway-controller` for the status | MaaS for the spec, `gateway-controller` for the status |
| Source of the tenant | `MaaSModelRef.spec.tenantRef`, or the route's parent Gateway | A lookup "through gatewayRef" from the service, not defined | `MaaSModelRef.spec.tenantRef`, or the `gateway.refs` of the service | `MaaSModelRef.spec.tenantRef`, or the `gateway.refs` of the service |
| What MaaS reads from KServe | The HTTPRoute and the service status | Not specified | The service status only | The service status only |
| What KServe has to know | The tenant Gateway | The tenant, and the Praxis `ModelProvider` type | Nothing new | Only the ODH build reads the Gateway claim and delegation from `AITenant` status |
| Per-model token limit | `TokenRateLimitPolicy` owned by the HTTPRoute | Rules in the `Policy` | Rules in the `Policy` | Rules in the `Policy` |
| Writes outside the writer's own namespaces | MaaS writes policies into the model and the gateway namespaces | KServe writes the provider into the tenant namespace | MaaS writes the `InferenceObjective` into the model namespace | MaaS writes the `InferenceObjective` into the model namespace |

## Security and Privacy Considerations

- Authentication and authorization move from Kuadrant policies on the Gateway to a Praxis `Policy`, which MaaS generates from the same `MaaSAuthPolicy` and `MaaSSubscription` objects. PPE supports [`TokenReview`](https://github.com/praxis-proxy/policy/issues/213) for authentication and [`SubjectAccessReview`](https://github.com/praxis-proxy/policy/issues/214) for authorization. Before cutover, verify that the tenant’s Kubernetes callers retain the same access.
- ODH KServe needs `get`, `list` and `watch` on `AITenant` objects in the platform namespace. Delegation requires no write access to the tenant or Gateway. Upstream KServe needs no additional permissions.
- MaaS needs permissions for the Praxis types in the tenant namespace, and it keeps writing the `InferenceObjective` into the model namespace.
- The proxy of a tenant sends requests to pods in the model namespaces. The Praxis design leaves that access to NetworkPolicy and admission policy, and on the ODH build strict NetworkPolicy has to allow the namespace of the proxy.
- The TLS of the EPP is controlled by a cluster-wide KServe setting. How the connection from the proxy to the EPP is secured is an open question.
- No new data is stored. The proxy reads the request body to find the model name, as `praxis-extproc` does on MaaS gateways today.

## Risks

- A published configuration can differ from the one a serving process has loaded. The controller’s [status guarantees](https://github.com/praxis-proxy/gateway-controller/blob/500718ebf0b44a7f7a08218de9b3289714e4838e/docs/status-reference.md#non-claims) distinguish publication from runtime confirmation. A policy-only edit can leave the proxy revision unchanged. As the controller README explains, `publishedRevision` ["does not confirm that each pod has reloaded the configuration"](https://github.com/praxis-proxy/gateway-controller/blob/4daff46f4bc7400aaffcad357048fd98f4ceb2f8/README.md?plain=1#L13-L15).
- All models of a tenant are in one object, so every publish and unpublish is a write to the same `Proxy`.
- A service without a `MaaSModelRef` has no routing entry. How services that are not published through MaaS are served is open.
- When an `LLMInferenceService` is stopped or deleted, KServe removes the pool and the Service immediately, but the routing entry stays in the Praxis configuration until `ai-gateway-controller` removes it. Until then Praxis routes requests to a backend that no longer exists, so the entry has to be removed as soon as the service stops.
- Canary weights stay on the service, in `spec.router.route`, and MaaS reads them from the service status. A weight field is not added to `MaaSModelRef`, because it would compete with the weight of a `ModelProvider` later.

## Stakeholder Impacts

| Group | Key Contacts | Date | Impacted? |
|---|---|---|---|
| Model Serving (KServe) | | | KServe publishes backend and request path information even without a route. The ODH build reads tenant status and omits only delegated Gateway parents. |
| Models-as-a-Service (MaaS) | | | Reads the service status in place of the HTTPRoute, writes the routing into the `Proxy` of the tenant and generates the Praxis `Policy`. It has the larger share of the work. |
| AI Gateway (Praxis) | | | `gateway-controller` renders and deploys the proxy from the `Proxy` and the `Policy`. The EPP client and the policy engine have open work. |
| Dashboard | | | TBD |
| Users and API clients | | | They keep the objects they write, the hostname and the model IDs. Per-model path URLs stop working. |

## References

- [Decision](https://bartoszmajsak.github.io/kserve-praxis-integration/decision.html), with the impact on users and the dashboard
- [Alternatives](https://bartoszmajsak.github.io/kserve-praxis-integration/alternatives.html), with a figure of the custom resources of each option
- [Context](https://bartoszmajsak.github.io/kserve-praxis-integration/context.html), with the state of Praxis and its Gateway API support
- [Migration](https://bartoszmajsak.github.io/kserve-praxis-integration/migration.html), which is a work in progress
- [praxis-proxy/gateway-controller](https://github.com/praxis-proxy/gateway-controller) and its [design](https://github.com/praxis-proxy/gateway-controller/blob/f6a12554d9294130010ed16abea775657914bb6f/docs/design/api.md)

## Reviews

| Reviewed by | Date | Notes |
|---|---|---|
| | | |
