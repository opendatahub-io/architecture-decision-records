# Routing External Models through Praxis

| Date | 2026-11-23 |
| :---- | :---- |
| Scope | Models-as-a-Service (MaaS), AI Gateway, External Models |
| Status | Draft |
| Authors | TBD |
| Companion | [ODH-ADR-MS-0010: Routing MaaS-published KServe models through Praxis](https://github.com/opendatahub-io/architecture-decision-records/pull/195) (Approved, 2026-11-20) |
| Other docs | [KServe, MaaS and Praxis integration — External models](https://bartoszmajsak.github.io/kserve-praxis-integration/external-models.html), [ai-gateway-controller DESIGN.md](https://github.com/opendatahub-io/ai-gateway-controller/blob/main/DESIGN.md), [ODH-ADR-MS-0005](https://github.com/opendatahub-io/architecture-decision-records/pull/165) (control-plane / ExtProc split) |

## What

The data plane moves from Gateway API on Istio to Praxis. This decision covers how an `ExternalModel` that maps to one or more `ExternalProvider`s is served in that setup: what the control plane publishes about the model, which component writes its routing in Praxis, and what users write.

Users keep writing `ExternalModel` and `ExternalProvider`. `ai-gateway-controller` remains the control-plane owner of those objects and becomes the single writer of the tenant `Proxy`; `maas-controller` writes the tenant `Policy`. The per-model `HTTPRoute` and Envoy route-reselection path go away. Routing (including multi-provider selection and credential injection) moves into the tenant's Praxis `Proxy` configuration. The `ModelProvider` API can be adopted later without a user-facing change.

![Request path of an external model today and with Praxis as the proxy](images/external-model-praxis-routing-adr-11-23-img-1.png)

Today two Praxis `ext_proc` servers run on the Gateway. One, before Kuadrant auth, promotes the body model name into `X-Gateway-Model-Name`. The other, after auth and one Deployment per tenant, runs `intelligent_route` over the routing overlay that `ai-gateway-controller` publishes, injects the credential, and writes the chosen provider to `X-AI-Routing-Candidate`. The provider decision is that second server's; Envoy matches the per-model HTTPRoute rule keyed on the header and opens the connection, with `ServiceEntry` / `DestinationRule` providing reachability, TLS, SNI and CA. With Praxis as the proxy the same filters run in-process, and the proxy connects to the provider through an upstream cluster per provider. The right column follows the `ai-gateway-controller` draft and what Praxis offers today. It is not built, and it marks the routing writer as open because the draft does; this ADR decides that writer (see "Proxy ownership").

**HTTPRoute removal and provider egress (SE/DR) are separate.** Today Istio `ServiceEntry` / `DestinationRule` own TLS origination, SNI, optional CA, and mesh-external allowlisting for third-party providers. If Praxis dials those providers itself, **Praxis must own TLS / SNI / CA / egress** — a larger dependency than dropping the HTTPRoute. That requirement is called out explicitly below; it is not assumed to be free.

## Why

The move to Praxis removes the per-model HTTPRoute. The KServe / MaaS ADR defines what MaaS and KServe do once it is gone: `ai-gateway-controller` writes routing into the tenant `Proxy` and `maas-controller` writes the `Policy`. External models still create an `HTTPRoute` (`external-model-<name>`) today and rely on Envoy to reselect that route after ExtProc chooses a provider. Leaving them on Gateway API while KServe models move to Praxis would split the tenant dataplane: one front door, two routing systems, and policies that still attach to routes for only half the models.

[`gateway-controller`](https://github.com/praxis-proxy/gateway-controller) is not an ingress controller. It configures a Praxis proxy behind the platform's existing ingress. A Gateway can still be the entry point and forward all traffic to Praxis. **The per-model HTTPRoute is removed.** Praxis routes on the `model` field of the request body, and ["no route is ever written"](https://github.com/praxis-proxy/gateway-controller/blob/f6a12554d9294130010ed16abea775657914bb6f/docs/design/api.md?plain=1#L311).

### Today: who does what, and why

A request to an external model takes five steps. Praxis chooses the provider; Envoy forwards the request and opens the connection.

| Step | Where | What happens |
| :---- | :---- | :---- |
| 1 | Gateway, before Kuadrant | A Praxis `ext_proc` server reads the model name from the request body into the header `X-Gateway-Model-Name`. |
| 2 | Gateway, Kuadrant | Authorino and Limitador enforce the `AuthPolicy` and `TokenRateLimitPolicy` that MaaS wrote on the HTTPRoute of the model. |
| 3 | Gateway, after Kuadrant | A second Praxis `ext_proc` server, one Deployment per tenant, runs `intelligent_route`, the API translation filters `openai_chat_completions_to_anthropic` and `openai_chat_completions_to_anthropic_stream` when the selected provider's `apiFormat` is `messages`, and `credential_inject`. Translation rewrites the request model, the path and the response format. The provider is chosen from the routing overlay that `ai-gateway-controller` publishes; the credential is read from a Secret the kubelet projects into the pod. |
| 4 | Gateway, Envoy | The filter sets the header `X-AI-Routing-Candidate` and returns `clear_route_cache`, so Envoy resolves the HTTPRoute again with the header present. A rule of the HTTPRoute `external-model-<model>` matches the header and points at an `ExternalName` Service for the provider. |
| 5 | Gateway, Envoy | Envoy opens the TLS connection to the provider. A `ServiceEntry` makes the host reachable, and a `DestinationRule` sets the TLS mode, the SNI and an optional CA. |

- The user writes `ExternalModel` and `ExternalProvider` in the tenant namespace. `ExternalModel` names the client-facing model and binds providers (`targetModel`, `apiFormat`, `path`, weights, optional auth overrides). Backend facts live on those specs (`ExternalProvider.spec.endpoint`, etc.).
- **`ai-gateway-controller`** watches those CRs (plus Secrets, Services, `AITenant`). For a Praxis-selected, Active tenant it:
  - Publishes a content-addressed **routing overlay** consumed by tenant-local ExtProc (`intelligent_route`, `credential_inject`).
  - Creates a per-model **HTTPRoute** (`external-model-<name>`) parented to the tenant Gateway from `AITenant.status.gatewayRef`.
  - Creates provider **Service** + Istio **ServiceEntry** / **DestinationRule** for the external HTTPS hop (TLS `SIMPLE`, SNI = provider hostname, optional CA, per-tenant DR isolation in a shared Gateway namespace).
  - Writes `status.httpRouteName` (intended for consumers; see MaaS below).
- **`praxis-extproc`** runs as ExtProc on the Gateway: reads the body model name, selects a provider, injects credentials from projected Secrets, sets selection headers, and clears the Envoy route cache so Envoy reselects an HTTPRoute rule.
- **Envoy / Istio** still owns the provider hop via the HTTPRoute backendRefs and SE/DR.
- **MaaS** owns the client-facing publish object **`MaaSModelRef`**. For external models it fills `MaaSModelRef.status` (`Endpoint`, `HTTPRoute*`, `Phase`) from the HTTPRoute / Gateway — the same shape as the LLMIS path. It reads only `status.httpRouteName` from `ExternalModel`, to find the route and check that it is accepted; readiness for the MaaS path is effectively “route accepted,” and endpoint/hostnames come from route/Gateway listeners, not from a KServe-style Addresses/URL contract on ExternalModel.

### With Praxis: who does what, and why

The request path collapses into the proxy. The tenant Gateway forwards; Praxis does the rest in one process, with no `ext_proc` hop and no per-model route.

| Step | Where | What happens |
| :---- | :---- | :---- |
| 1 | Tenant Gateway | Forwards model requests to the `Proxy` Service of the tenant. It carries no per-model routing. |
| 2 | Praxis proxy | Reads the model name from the body and runs routing, API translation and credential injection in-process. The provider is chosen from the routing entry that `ai-gateway-controller` wrote; weighted selection still needs the overlay until Praxis supports weights on static candidates. The credential is resolved and injected by the Praxis Policy Engine (PPE). |
| 3 | Praxis proxy | Opens the TLS connection to the provider from an upstream cluster per provider, with the SNI and CA from the cluster configuration. |

- The platform ingress only forwards. The proxy is not tied to any Gateway API implementation for per-model routing.
- **`ai-gateway-controller`** creates the tenant `Proxy`, stops creating per-model HTTPRoutes, resolves providers and credentials from `ExternalModel` / `ExternalProvider`, and writes the routing entry and one upstream cluster per provider into the tenant `Proxy`. Ready is set only after it has applied the entry at the current revision. See "Proxy ownership".
- **`maas-controller`** writes the tenant `Policy` — auth and per-model token limits — from the same subscriptions and auth policies as today. It does not write the `Proxy`.
- **`gateway-controller`** renders the Praxis config from the `Proxy` and the `Policy`. Exactly one rendered config owner.
- **Credential injection** becomes a native capability of the Praxis Policy Engine (PPE), not a praxis-ai `credential_inject` filter driven by ExtProc. **Multi-provider selection** likewise runs inside Praxis routing, not as ExtProc + Envoy reselection.
- **Provider egress:** either Praxis originates TLS to external providers (must support TLS mode, SNI, CA, and allow-listed egress — what DestinationRule + ServiceEntry do today), or Istio SE/DR remain for egress under an explicit hybrid that is *not* the preferred end state. Bundling “drop HTTPRoute” with “drop SE/DR” without that Praxis capability is a massive ask.
- Nothing requires a per-model HTTPRoute for readiness or for policy attachment. `MaaSModelRef` endpoint/hostnames come from the tenant ingress host (same fix as the companion ADR), not from route status.

## Goals

- An ExternalModel in a Praxis tenant is served through the tenant's single Praxis `Proxy`, with routing, credential injection, translation and the provider connection in-process — not through Envoy running two `ext_proc` servers, and not through a per-model HTTPRoute.
- Users keep writing `ExternalModel` / `ExternalProvider`. Clients keep the hostname, the request URL with the model in the body, and the model ID (`spec.modelName` or `metadata.name`).
- One writer per object. `ai-gateway-controller` owns the ExternalModel control plane and the tenant `Proxy`; `maas-controller` owns the tenant `Policy`, `MaaSModelRef`, and subscription-derived policy rules; `gateway-controller` owns rendered proxy config. The tenant `Proxy` has exactly **one** routing writer (see "Proxy ownership" below) — the Proxy API's atomic lists do not allow two.
- Align with the KServe ADR: same tenant cut-over unit, same ingress-forward model, `ModelProvider` available later as an alternative shape.
- Treat **routing** (HTTPRoute) and **egress TLS** (SE/DR) as separable deliverables; do not remove SE/DR until Praxis owns TLS / SNI / CA / egress.
- **Uninterrupted migration.** A model never loses its last active path: the existing `ext_proc` + HTTPRoute path keeps serving until the tenant's Praxis routing entry is applied and effective, and per-model routes are deleted only after that. The unit is the tenant, so a tenant can move in stages.

## Non-Goals

- The move to Praxis itself. It is the starting point and is decided by the platform / companion ADR.
- Changing the user-facing ExternalModel / ExternalProvider spec APIs. Status changes are in scope: resolved routing facts and readiness replace the HTTPRoute-naming fields.
- Defining the `ModelProvider` API.
- Inventing a KServe-like Addresses/URL discovery contract on ExternalModel. MaaS does read `ExternalModel` status under this ADR, but only routing facts `ai-gateway-controller` resolves from spec — providers, weights, paths, credential references, validation result.
- An ingress without Gateway API. The tenant Gateway stays in front of the proxy.
- Moving a single model. The unit of the cut-over is the tenant.
- Replacing MaaS ownership of auth subscriptions / API keys; only the attachment point moves from HTTPRoute to Praxis `Policy`.
- In-cluster KServe / `LLMInferenceService` routing (covered by the companion ADR).

## How

We propose to keep `ExternalModel` and `ExternalProvider` as the objects a user writes. `ai-gateway-controller` already knows the backends, provider bindings, weights, paths, and credential references from those specs. For Praxis-selected tenants it:

1. **Stops creating** `HTTPRoute` `external-model-*` (and Envoy reselection that depends on them) once the tenant is cut over to the proxy — see the migration gate below.
2. **Writes** the routing entry, and one upstream cluster per provider, into the tenant `Proxy` once providers and credentials resolve. It also **publishes** the resolved routing facts (providers, weights, paths, credential references, validation result, revision) on `ExternalModel` status for consumers, and sets Ready once the entry is applied **at the current revision** — `ai-gateway-controller` is the Proxy writer, so no cross-controller applied-report is needed. If a new revision fails validation, Ready is cleared for that revision: status must not report Ready from an older applied revision while the live spec is invalid. The last successfully applied revision keeps serving until a valid successor is applied (or the entry is removed).
3. **Keeps** Istio Service / ServiceEntry / DestinationRule until Praxis can express the same TLS / SNI / CA / egress semantics on the provider hop — then removes them in a follow-on.
4. Moves credential injection and multi-provider selection from ExtProc-on-Envoy into Praxis filters.

Upstream Praxis `gateway-controller` renders `Proxy` + `Policy`. No `ModelProvider` is required for the first step.

### Migration gate for HTTPRoute removal

A Praxis-selected tenant may still serve traffic through its per-model HTTPRoutes. Routes are removed only when the tenant is cut over to the standalone proxy:

- `ai-gateway-controller` keeps its Praxis-selected, Active `AITenant` gate. The tenant's `Proxy` is recorded on the `AITenant`; the companion ADR names `maas-controller` as the writer of that reference, and this ADR keeps that split rather than adding a second writer to `AITenant`. The proposed cut-over signal is the **same as the KServe path**: an annotation on the tenant Gateway, initially `serving.kserve.io/inference-routing: delegated`. One mark moves both kinds of models, and removing it moves them back. Who writes the mark is still open: the companion ADR has `ai-gateway-controller` set it from a policy object it owns, while the migration notes have the platform admin mark the Gateway. This ADR does not decide it.
- **Per-model gate:** an `external-model-*` HTTPRoute is deleted only when that model's routing entry — at the current revision — is applied in the tenant `Proxy`. "Prepared" means exactly this: the `Proxy` exists, is rendered by `gateway-controller`, and serves the entry. The cut-over mark is tenant-wide, and the migration stage has the per-model routes removed together; this ADR requires `ai-gateway-controller` to apply all external-model entries first and then delete, so a model that is not applied keeps its route and blocks the tenant-wide delete. Because `ai-gateway-controller` writes both the entry and the route, it can sequence this itself. A tenant-level Active/Proxy condition alone is not sufficient; route deletion must never remove the only active path for a model. Models created during or after cutover never receive an HTTPRoute and skip this check.
- **Authorization gate:** the per-model HTTPRoutes carry today's Kuadrant authorization. They are deleted only after the tenant's Praxis `Policy`, written by `maas-controller`, is applied and effective. Models created during or after cutover have no HTTPRoute, so the proxy must reject their requests until the `Policy` is effective — route deletion alone cannot cover them.
- Rollback removes the annotation and recreates the removed routes through the existing `modelHTTPRouteSet` behavior; the overlay publication path stays available during hybrid operation so a tenant can move back without data loss.

```
Today:    Client → Gateway/Envoy → ExtProc (choose + creds) → HTTPRoute reselection → SE/DR → provider
Step 1:   Client → Gateway (forward) → Praxis Proxy (route + creds) → SE/DR (or Praxis TLS) → provider
End state: Client → Gateway (forward) → Praxis Proxy (route + creds + TLS/SNI/CA/egress) → provider
```

**Interim provider hop (Step 1), made concrete.** ServiceEntry and DestinationRule only apply to traffic leaving an Istio-managed workload, so during the interim the Praxis proxy pod is enrolled in the mesh with an Istio sidecar that intercepts outbound provider traffic. **TLS originates once, in Praxis**. The proxy's own upstream TLS config ([`cluster.rs`](https://github.com/praxis-proxy/praxis/blob/2212314b12a4536774f41ed4e1aec1619d403459/crates/tls/src/config/cluster.rs)) provides SNI and the CA; DestinationRule is not used for TLS origination on this path. The ServiceEntry remains during the interim because it makes the provider host reachable from the mesh-enrolled proxy; the DestinationRule's TLS fields are not what keeps the hop working. Praxis also sets the provider hostname as the upstream HTTP authority, preserving the HTTPRoute hostname rewrite for HTTP/1.1 and HTTP/2.

Sidecar interception alone does **not** enforce the provider allowlist. Under Istio's default `ALLOW_ANY`, the sidecar forwards to hosts with no ServiceEntry, so a misrouted request can still leave the pod with provider credentials attached. Before cutover, outbound provider traffic must fail closed: route it through an allowlisting egress path (ServiceEntry-backed egress gateway, or equivalent), and enforce that path with NetworkPolicy (DNS and control-plane traffic allowed separately). `outboundTrafficPolicy.mode: REGISTRY_ONLY` may be defense in depth; it is not the enforcement boundary. In the end state the sidecar / interim egress hop is removed and Praxis owns egress directly (see the CONNECT-proxy dependency). For operator-approved providers that resolve to private addresses, list the exact provider DNS name in the rendered upstream cluster's `trusted_private_endpoints` and add an egress NetworkPolicy. The list relaxes only the named host and only to RFC 1918 / IPv6 unique-local addresses; loopback, link-local and cloud metadata stay refused. Write the endpoint as an FQDN with a trailing dot so resolver search domains cannot substitute another name, and prefer this over `insecureOptions.allowPrivateUpstreams`, which lifts the check for every upstream.

### Who does what, and why

- The user writes the same `ExternalModel` / `ExternalProvider` as today. Spec needs no new required field for the first step.
- **`ai-gateway-controller`** resolves providers and Secrets into `ExternalModel` status, writes / removes the routing entries and one upstream cluster per provider in the tenant `Proxy`, rejects model-ID collisions between KServe and external models, sets Ready once the entry is applied at the current revision, and retains the ServiceEntry and egress allowlist until the Praxis egress requirement is met. Before writing routing or provisioning credentials for a Gateway attachment, the controller verifies that the serving listener’s `allowedRoutes` admits the model namespace. If admission is revoked, it withdraws the attachment and its attachment-specific credential access even if that revision was previously applied.
- **`maas-controller`** writes the tenant `Policy`: auth and per-model limits that do not attach to a route, generated from the same subscriptions and auth policies as today. It does not write the `Proxy`. It fills `MaaSModelRef` endpoint from the tenant ingress host and its readiness from `ExternalModel` status, and continues to own subscriptions.
- **Upstream Praxis `gateway-controller`** renders `Proxy` + `Policy`.
- The tenant Gateway remains the entry hostname clients already use; it forwards to the proxy.

### Proxy ownership

The Proxy API's lists are atomic: a listener's `filterChains` has no `listType` marker (atomic by default), and each chain's `filters` is `+listType=atomic` ([`proxy_types.go`](https://github.com/praxis-proxy/gateway-controller/blob/68d3ce01d9e981f94b5192b125f8eceb55e18bd0/api/proxy/v1alpha1/proxy_types.go)). Kubernetes treats an atomic list as one unit owned by one manager and replaced whole. Two controllers adding entries to the same chain — or even naming each other's chains in `filterChains` — cannot partition ownership via server-side apply; one writer's apply can drop or overwrite the other's entries.

The design therefore requires **one routing writer per tenant `Proxy`**, and that writer owns chain order for the whole listener.

![Custom resources of an external model with ai-gateway-controller as the writer of the Proxy](images/external-model-praxis-routing-adr-11-23-img-2.png)

The figure labels the credential copy as `secretEnv`, which is what the `Proxy` API exposes today. This decision moves provider credentials to a Secret file mounted by the credential filter, so a rotation does not restart the proxy (see "Requirement: PPE owns provider credentials").

**`ai-gateway-controller` is the sole Proxy writer**, consistent with the KServe companion ADR, which gives it the same role for published KServe models:

- `ai-gateway-controller` already resolves the providers of an `ExternalModel` — host, port, TLS settings, credential reference, weight, API format, and references to providers in other namespaces. No other controller has to read that result.
- It writes the routing entry and one upstream cluster per provider into the tenant `Proxy`, next to the KServe entries, and removes them when the model stops.
- It rejects a KServe model and an ExternalModel that claim the same client-facing model ID — a check only the single writer can own.
- It sets `ExternalModel` Ready from its own apply, tied to a **routing revision**: each published set of routing facts carries a revision or content identity, and Ready requires an applied revision matching the *current* identity. A superseded revision — for example when provider configuration changes from entry A to entry B while B is still being applied — does not satisfy Ready, so `ExternalModel` cannot report Ready for configuration the Proxy is not yet serving.
- `maas-controller` writes the `Policy` to a separate object that the filter chain references, so it keeps its role without sharing the `Proxy`.

**Why this writer:** one writer per `Proxy` is required by the atomic lists above; the same writer as the KServe ADR avoids two writers for one tenant data plane; and the provider logic — weights, cross-namespace references, credential copies, API format — already lives in `ai-gateway-controller`, so the entries need no status contract with another controller.

Rejected shapes: **`maas-controller` as sole Proxy writer** — inverts the companion ADR's writer for KServe models, moves the order of the filter chain away from the controller that owns the filters, and needs a status contract plus an applied-revision report for every external model; **two SSA field owners in one Proxy** — unworkable given the atomic lists above. `ModelProvider` per ExternalModel remains a later step that would give each entry its own object and writer without changing this decision's user-facing outcome.

### Benefits

- **One dataplane per Praxis tenant** for model routing. External and in-cluster models share the Proxy story.
- **One writer per object, including the Proxy.** ExternalModel and the tenant `Proxy` stay with ai-gateway-controller; the `Policy` and MaaSModelRef stay with maas-controller; rendered config stays with gateway-controller; exactly one controller writes routing into the tenant `Proxy`.
- **Same writer and cut-over signal as KServe models.** One annotation on the tenant Gateway moves external and in-cluster models together, and moves them back together.
- **No applied-revision report between MaaS controllers.** The provider logic stays in the controller that resolves it, so `maas-controller` does not have to report an applied revision for every external model. It reads the result from `ExternalModel` status.
- **No dependency on the `ModelProvider` API** for the first cut.
- **Nothing changes in what users write.** Clients keep body-based model IDs.
- **Egress risk is bounded.** HTTPRoute can go away without pretending DestinationRule is optional.

### Requirement: Praxis owns TLS / SNI / CA / egress (before SE/DR removal)

Upstream TLS with SNI and a custom CA already exists in Praxis ([`cluster.rs`]). The gap is narrower than "Praxis has no TLS": what is missing is **egress through an HTTP CONNECT proxy** — the allow-listed, controlled egress path SE/DR provide today — tracked as [`praxis-proxy/praxis#1589`](https://github.com/praxis-proxy/praxis/issues/1589).

Today's DestinationRule sets at least:

- TLS mode `SIMPLE`
- SNI = provider hostname (host only, not host:port)
- optional `caCertificates`
- per-tenant isolation when multiple tenants share a Gateway namespace
- `exportTo` so the Gateway workload sees the policy

ServiceEntry makes the host `MESH_EXTERNAL` with DNS resolution. ExternalName Service gives the HTTPRoute a local backend name.

**Before** ai-gateway-controller stops creating SE/DR for Praxis tenants, Praxis upstream/egress config must provide the equivalent. Until then, keeping the ServiceEntry-backed reachability and allowlist while Praxis owns model routing and TLS origination is an acceptable interim. Removing SE/DR without that capability is out of scope for the first cut.

### Requirement: PPE owns provider credentials (before the praxis-ai auth filters retire)

The egress requirement above covers the transport to the provider; the credential side has the same shape. Today's external-model path injects a static API key (`credential_inject`), and the remaining provider auth schemes live in praxis-ai filters (`aws_sigv4_sign`, `gcp_adc`, `azure_ad`). Authentication and credential handling are moving into PPE, so serving external models through the tenant `Proxy` requires PPE to cover the same ground. None of the three capabilities below is required for PPE 1.0.0 upstream, and praxis-ai keeps providing the filters until each lands; for this ADR they are tracked requirements, not free fallout of the move:

- **Staleness bound on refreshed secrets** ([`policy#375`](https://github.com/praxis-proxy/policy/issues/375)). A secret whose source keeps failing — deleted file, revoked Vault path, unreachable source — must stop being served after a configured bound (`max_staleness_secs`), and requests that depend on it fail closed. A secret deleted at the source stops being served after a grace period; an unreachable source serves last-good bytes only up to the bound. Without this, rotating or revoking a provider credential at its source does not reliably revoke it through the gateway: the no-restart rotation this ADR relies on ([`policy#380`](https://github.com/praxis-proxy/policy/issues/380), [`policy#415`](https://github.com/praxis-proxy/policy/pull/415)) would keep stale bytes on the wire indefinitely. The time of the last successful refresh is exposed per secret in health output.
- **AWS SigV4 signing** ([`policy#381`](https://github.com/praxis-proxy/policy/issues/381)). Calls to AWS providers such as Bedrock are signed with Signature Version 4 over the final upstream request: canonical URI after any path rewrite, query, signed headers including `Host`, and the payload hash. Credentials come from `secrets:` and rotate without restart; crypto goes through the system backend so FIPS builds stay valid. Replaces praxis-ai's `aws_sigv4_sign`.
- **Cloud-provider access tokens** ([`policy#382`](https://github.com/praxis-proxy/policy/issues/382)). PPE acquires, caches (bounded by `expires_in`), refreshes and injects GCP and Azure tokens as `Authorization: Bearer`: GCP from Application Default Credentials / the metadata server, or a service-account key file (RS256 JWT assertion exchanged with the RFC 7523 JWT-bearer grant, `token_uri` pinned to Google's endpoint so a tampered key file cannot redirect it); Azure Entra ID via the client-credentials grant in `delegator/oauth`. Reaching the link-local metadata endpoint needs a narrowly scoped egress opt-in that does not reopen general link-local egress. Replaces praxis-ai's `gcp_adc` / `azure_ad`.

Credential injection itself is a dependency on Praxis: the tenant proxy must mount the provider credential Secret as a file and its credential filter must apply it without a restart ([`policy#380`](https://github.com/praxis-proxy/policy/issues/380), [`policy#415`](https://github.com/praxis-proxy/policy/pull/415)). Until that lands, external-model traffic keeps the ExtProc path.

Providers that authenticate with a static API key are covered by the Secret-backed credential filter and need none of the three. A provider whose credential strategy PPE cannot yet express — SigV4, or a cloud token — blocks its tenant's cut-over the same way the egress gap blocks SE/DR removal: the tenant keeps the ExtProc path until the matching capability lands, so the praxis-ai auth filters retire per auth scheme, not all at once.

## Changes in ai-gateway-controller

This table lists only the changes that differ for external models. The KServe companion ADR already covers the shared parts: removing the per-model HTTPRoute, the forwarding route from the tenant Gateway to the `Proxy`, the tenant cut-over annotation, the `AITenant` gate, and writing routing entries and upstream clusters into the tenant `Proxy`.

| Change | Today | Size |
| :---- | :---- | :---- |
| Publish resolved routing facts (providers, weights, paths, credential references, validation) on `ExternalModel` status for `MaaSModelRef` and other consumers. | Publishes the ExtProc overlay; other consumers read the route. | Medium / New |
| Reject a KServe model and an `ExternalModel` that claim the same client-facing model ID. | No single writer owns the check. | New |
| Redefine Ready: the entry is written after providers and credentials resolve, and Ready is set once the entry is applied at the current routing revision; no HTTPRoute condition. | Ready ≈ networking resources created; `status.httpRouteName` set. | Small |
| Retire or replace `status.httpRouteName` (MaaS reads it today to find the route; after cut-over it has no source). | CRD documents it for consumers; route naming is hardcoded on the MaaS side. | Small, API change |
| Publish only credential references; keep each binding's credential strategy and header via distinct rendered references when bindings share a Secret key but inject it differently. | ExtProc file projection + `credential_inject`. | Medium |
| Preserve weighted multi-provider selection in Praxis routing, and carry the selected binding's target model, API format and path to the request adapter. | Weights on `ExternalProviderRef`; ExtProc `intelligent_route` + header reselection. | Medium — weighted selection on static candidates is not available in Praxis today (see Open Questions) |
| **Later:** stop creating Service / ServiceEntry / DestinationRule once Praxis TLS/SNI/CA/egress is real. | `applyTransport` owns the external HTTPS hop. | Medium — blocked on Praxis (see "Requirement: Praxis owns TLS / SNI / CA / egress") |

## Open Questions

- **Shape of the `ExternalModel` status contract.** `ai-gateway-controller` is the sole Proxy writer (decided — see "Proxy ownership"); what remains open is the exact status fields for resolved routing facts, the form of the routing revision / content identity, and what `MaaSModelRef` reads from them. Decided for the failed-validation case: Ready clears for the invalid revision; the last applied revision keeps serving until a valid successor is applied or the entry is removed — status must not imply the invalid revision is Ready from an older apply alone.
- **Interim egress:** keep the ServiceEntry and the allow-listed egress path while Praxis routes, or wait to cut ExternalModel traffic over until Praxis can enforce egress itself?
- **The Gateway cut-over signal.** The annotation on the tenant Gateway (`serving.kserve.io/inference-routing: delegated`) is the same one the companion ADR uses, but who writes it and whether it is an annotation or a policy object is not settled there. It also has to be readable by both the KServe and the ExternalModel reconcilers.
- **Where the weight overlay lives.** `intelligent_route` supports `weightedRandom` only with an overlay, and inline candidates carry no weight. A `Proxy` has no top-level mounted-file field, but an inline filter can declare `files` backed by a same-namespace ConfigMap or Secret ([gateway-controller#93](https://github.com/praxis-proxy/gateway-controller/issues/93)). Whether `intelligent_route.overlay_file` can take the rewritten `praxis://files/<name>` path has to be confirmed. Until then, a weighted ExternalModel needs its overlay published as a mounted file in addition to the inline routing entry; failover between providers remains missing either way.
- **How a new provider reaches the proxy.** A provider needs an upstream cluster, and `intelligent_route` selects a cluster but does not define one. A new or changed provider is therefore a change to the generated proxy configuration, not only to the routing entry. Whether that path is a hot reload has to be confirmed before readiness can treat it like a routing apply.
- **When the proxy has loaded a routing change.** A filter-chain change hot reloads from a mounted ConfigMap without replacing pods only when the file projections and generated Policy document filenames stay the same. Adding or changing a file mount — for example the first credential Secret file — or a Policy document path changes the mount layout and rolls the proxy pods. The `Proxy` status does not report when the pods have loaded the change, so readiness is tied to the apply, not to the reload.

## Security and Privacy Considerations

- Authentication and authorization move from Kuadrant-on-HTTPRoute to Praxis `Policy`, generated from the same MaaS auth and subscription objects. Tenant cut-over waits on Kubernetes token auth in the policy engine (same gate as the companion ADR).
- Credential references must stay reference-only in any overlay or Proxy / ModelProvider config. Secret bytes must not enter etcd via routing objects (already enforced for today's overlay).
- The proxy ServiceAccount needs carefully scoped access to provider credential Secrets (or a projection path owned by ai-gateway-controller).
- Rotation and revocation must be bounded: a provider credential whose source fails or is deleted stops being served after a configured staleness bound, and requests that depend on it fail closed ([`policy#375`](https://github.com/praxis-proxy/policy/issues/375)). No-restart rotation without that bound leaves stale credentials on the wire. Signing keys and acquired cloud tokens must never appear in diagnostics, audit or traces ([`#381`](https://github.com/praxis-proxy/policy/issues/381), [`#382`](https://github.com/praxis-proxy/policy/issues/382)).
- Egress to arbitrary external provider hostnames is a trust boundary. ServiceEntry alone is not that boundary under `ALLOW_ANY`; the interim requires a fail-closed egress path (see Step 1). Praxis needs an equivalent allow-listed upstream per ExternalProvider before SE/DR go away.
- No new client data is stored. The proxy reads the request body for the model name, as ExtProc does today.

## Risks and Considerations

- All models of a tenant (KServe-published and ExternalModel) may land in one `Proxy` object; every publish/unpublish is a write to the same object (same risk as the companion ADR).
- A change to filter-chain contents hot reloads from a mounted ConfigMap and does not replace the proxy pods, so long-running streams are not interrupted by a routing apply — but only while file projections and Policy document filenames stay the same. A new credential file mount or another layout change rolls pods. Adding a provider needs a new upstream cluster, which is a change to the generated proxy configuration and not only to routing data; whether that is hot-reloaded or rolls pods has to be settled. A replacement that *does* rebuild the listener or replace a pod ends streams that run longer than the drain or termination grace period (companion ADR risk). The `Proxy` status does not report when a pod has loaded a change.
- Treating SE/DR removal as implied by HTTPRoute removal underestimates the Praxis TLS/SNI/CA/egress gap.
- When an ExternalProvider Secret rotates, the credential filter must read the mounted file again. If the credential is injected from `secretEnv` instead, an environment variable freezes the value and a pod restart is required.
- During hybrid migration, a tenant must not split a single client-facing model ID across ExtProc-on-Envoy and Praxis Proxy.
- One annotation moves both KServe and ExternalModel traffic of a tenant. A failing cut-over blocks both kinds until the annotation is removed.

## Stakeholder Impacts

| Group | Impacted? |
| :---- | :---- |
| AI Gateway (`ai-gateway-controller`) | Creates the tenant `Proxy` and becomes its sole routing writer; stops HTTPRoute for Praxis tenants; writes routing and upstream clusters per provider; publishes routing facts on ExternalModel status; keeps SE/DR until Praxis egress TLS exists; redefines Ready / status; sets the tenant cut-over annotation. |
| Models-as-a-Service (MaaS) | Writes the tenant `Policy` and not the `Proxy`; stops filling `MaaSModelRef` from ExternalModel HTTPRoutes and reads readiness from ExternalModel status; owns subscriptions and the publish object; shared cut-over with KServe path. |
| AI Gateway (Praxis) | Proxy must route ExternalModel IDs, inject credentials, select among weighted providers, and — before SE/DR removal — own TLS / SNI / CA / egress to third-party providers. |
| Dashboard / users | Keep writing ExternalModel / ExternalProvider; same hostnames and body model IDs. Per-model path URLs stop working. |
| Model Serving (KServe) | None directly; companion ADR only. |

## References

- Companion ADR: [ODH-ADR-MS-0010: Routing MaaS-published KServe models through Praxis](https://github.com/opendatahub-io/architecture-decision-records/pull/195) (Approved 2026-11-20)
- [KServe, MaaS and Praxis integration — External models](https://bartoszmajsak.github.io/kserve-praxis-integration/external-models.html): today's request path, the recommended control plane, and the state of Praxis support
- [KServe, MaaS and Praxis integration — Migration](https://bartoszmajsak.github.io/kserve-praxis-integration/migration.html): the four tenant cut-over stages and the measurement of requests in flight
- [praxis-proxy/gateway-controller design](https://github.com/praxis-proxy/gateway-controller/blob/f6a12554d9294130010ed16abea775657914bb6f/docs/design/api.md)
- ai-gateway-controller `DESIGN.md` (Phase 2 ExternalModel + praxis-extproc)
- ODH-ADR-MS-0005 — External Model / Praxis two-plane control-plane split
