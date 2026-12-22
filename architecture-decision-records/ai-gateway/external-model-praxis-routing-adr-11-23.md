# Routing External Models through Praxis

| Date | 2026-12-22 |
| :---- | :---- |
| Scope | External models of Models-as-a-Service (MaaS) tenants in the Red Hat OpenShift AI (RHOAI) 3.7 upgrade |
| Status | Draft |
| Authors | Bartosz Majsak, Jamie Land |
| Companion | [Upgrading MaaS to standalone Praxis](https://github.com/opendatahub-io/architecture-decision-records/pull/200), [Routing KServe models through Praxis](https://github.com/opendatahub-io/architecture-decision-records/pull/195) |

## What

With standalone Praxis the tenant proxy selects the provider of an external model, injects the provider credential, translates the API format and connects to the provider over TLS. The tenant Gateway forwards every request of the tenant to the tenant proxy and holds no route per model. `ai-gateway-controller` (AGC) writes the provider configuration into the tenant `Proxy` and reports the readiness of each external model in the status of the `ExternalModel`. `maas-controller` reads readiness from that status and writes one `Policy` per tenant. The Praxis Policy Engine (PPE) enforces access and token limits inside the tenant proxy.

Model owners keep the `ExternalModel`, the `ExternalProvider`, the credential Secret and the `MaaSModelRef`. Clients keep the tenant URL and the model ID. Four decisions are pending and are listed under [Open Questions](#open-questions).

## Why

An external model is a model at a provider outside the cluster, such as OpenAI or Anthropic. A tenant gives its clients one URL for every model it publishes, whether KServe serves the model or an external provider does. The client sends the model ID in the request body. The model ID determines which access rules, accounting and upstream behavior apply.

On 3.6 the tenant Gateway serves an external model. Praxis `ext_proc` servers select the provider, Kuadrant enforces access and token limits, and Envoy connects to the provider through Istio objects that AGC writes. Standalone Praxis uses none of these objects.

AGC also writes one HTTPRoute per external model, `external-model-<model>`. This per-model route has five functions on 3.6. With standalone Praxis a tenant has one forwarding route for all models. The Gateway accepts the forwarding route once for the tenant, which shows that requests reach the tenant proxy and says nothing about a single model. Each function therefore moves to another place.

| Function of the per-model route | On 3.6 | With standalone Praxis |
|---|---|---|
| Provider selection | A header match on the per-model route returns the selection of the Praxis `ext_proc` server to Envoy. | The tenant proxy selects the provider and connects to it in one process. AGC writes the provider configuration. |
| Policy target | `maas-controller` attaches the `TokenRateLimitPolicy` of the model to the per-model route. The `AuthPolicy` is attached to the Gateway. | `maas-controller` writes [one `Policy` per tenant](#token-limits-and-usage). |
| Readiness | `maas-controller` reports a model as ready once the Gateway has accepted the per-model route. | AGC reports [conditions per Gateway](#readiness-of-an-external-model) in the status of the `ExternalModel`. |
| Consent | The Gateway consents to a model by accepting the per-model route, under the `allowedRoutes` of its listener. | The tenant gives its [consent on the `AITenant`](#consent-to-a-model-from-another-namespace), and AGC checks it. |
| Request timeout | The per-model route sets a request timeout of 300 seconds. | AGC sets the timeout for the provider in the tenant `Proxy`, and the tenant proxy enforces it. The value stays 300 seconds, the same as on 3.6. A setting for the value can follow later. The [field that carries it](#open-questions) is pending. |

For an external model the upgrade depends on the provider. If preflight finds one provider that cannot be served through Praxis, it holds the upgrade for the whole cluster. Once the upgrade has started there is no return to the 3.6 path, so a failure is repaired on Praxis.

## Goals

- Serve the KServe models and the external models of a tenant on one path, with the same access rules and accounting. Clients keep the tenant URL and the model ID.
- Keep the objects that model owners write: the `ExternalModel`, the `ExternalProvider`, the credential Secret and the `MaaSModelRef`.
- Keep the weights between providers, including a weight of zero that excludes a provider.
- Charge each request once against the published model ID, also when the model name at the provider differs.
- Copy a credential and write a provider routing entry for a model from another namespace only with the consent of the tenant.
- Let requests in progress on the 3.6 path finish. The credentials and the configuration that they depend on stay until the requests finish and their charges settle.

## Non-Goals

- Failover between providers is not required for the upgrade, because 3.6 has none. AGC ["does not add controller/ExtProc rollout coordination, health-aware selection, or retries"](https://github.com/opendatahub-io/ai-gateway-controller/blob/02aa4430a07c484a76f5dbcb338ebd726fa48863/DESIGN.md), and `intelligent_route` ["does not probe upstream health or retry another candidate when a selected upstream fails"](https://github.com/praxis-proxy/ai/blob/a59c9270258a68c68f45419ef02d3f5a0a195fdd/docs/filters/intelligent_route.md). An experimental `iterative_request_router` for provider failover exists in Praxis and is off by default.
- The `Tenant`, `ModelProvider` and `Model` API of the Praxis `gateway-controller` is not used. The 3.7 path writes `Proxy` and `Policy` only.
- Tenants do not upgrade one at a time, and no tenant returns to the 3.6 path. The [upgrade](https://github.com/opendatahub-io/architecture-decision-records/pull/200) is cluster-wide and forward only.
- Routing of KServe models is covered by the [approved KServe integration](https://github.com/opendatahub-io/architecture-decision-records/pull/195). KServe is involved only when the model is a KServe model.

## How

A Praxis filter selects the provider on 3.6 and with standalone Praxis. The component that connects to the provider changes. On 3.6 Envoy connects, and Istio objects configure the TLS. With standalone Praxis an upstream cluster of the tenant proxy connects.

![Request path of an external model on 3.6 and with standalone Praxis](images/external-model-praxis-routing-adr-11-23-img-1.png)

On 3.6 a Praxis `ext_proc` server selects the provider, and Envoy connects to it. With standalone Praxis the same filters run inside the tenant proxy, and the tenant proxy connects to the provider. The right column is not built.

### Responsibilities in 3.7

- The tenant Gateway forwards every request of the tenant to the tenant proxy, because the model name is in the request body and the tenant proxy reads it.
- The tenant proxy selects the provider, adds the credential, translates and connects, all in one process. No header has to return a selection to Envoy, and no `ext_proc` call is made.
- PPE checks access and limits inside the tenant proxy, applies the subscription to the published model ID and injects the provider credential.

### External models in 3.6

A request to an external model passes five steps in the tenant Gateway. Each step needs objects that AGC or `maas-controller` wrote.

![The five steps of a request to an external model on 3.6 and the objects each step needs](images/external-model-praxis-routing-adr-11-23-img-2.png)

The five steps of a request to an external model on 3.6 and the objects that each step needs. Standalone Praxis does not use the red objects, and the per-model route is one of them.

### Responsibilities in 3.6

- The model owner writes the `ExternalProvider`, the `ExternalModel` and the credential Secret, and publishes the model with a `MaaSModelRef` (inferred).
- AGC writes the two `EnvoyFilter` objects, the routing overlay, the credential copies, the per-model route and the Istio objects for the provider.
- `maas-controller` attaches the `TokenRateLimitPolicy` to the per-model route and the `AuthPolicy` to the Gateway, and reads the route to decide that a model is ready.
- Two Praxis `ext_proc` servers read the model name and select the provider, because Envoy cannot read the request body itself.
- Kuadrant enforces access and token limits between the two servers. The token limit is attached to the per-model route.
- Envoy selects the route a second time and connects to the provider, because the Praxis server only returns its selection in a header.

The model owner writes the same objects on 3.6 and with standalone Praxis, and the MaaS publication API accepts both kinds of model. The example assumes an existing provider and credential Secret in `research`. The client continues to request `orca`.

### External model with a provider reference

```yaml
apiVersion: inference.opendatahub.io/v1alpha1
kind: ExternalModel
metadata: {name: orca, namespace: research}
spec:
  modelName: orca
  gatewayRefs:
    - name: acme-gw
      namespace: openshift-ingress
  externalProviderRefs:
    - ref: {name: ocean}
      targetModel: orca-v2
      apiFormat: openai-chat
      path: /v1/chat/completions
      weight: 1
```

### Publication of the external model

```yaml
apiVersion: maas.opendatahub.io/v1alpha1
kind: MaaSModelRef
metadata: {name: orca, namespace: research}
spec:
  tenantRef: acme
  modelRef:
    kind: ExternalModel
    name: orca
```

AGC resolves the provider and its credential from these objects.

`ExternalModel.spec.gatewayRefs` names each Gateway to which the model is attached. While the per-model route is attached, it receives the requests for the model, because its match is more specific than the match of the forwarding route.

### Target in 3.7

With standalone Praxis the tenant proxy serves external models. The provider configuration, readiness, token limits and consent each move away from the per-model route.

AGC writes the provider configuration of every external model into the tenant `Proxy`, next to the entries for KServe models. The provider configuration is the provider routing entries and one upstream cluster per provider. No code for this exists yet. Earlier revisions of this ADR upgraded tenants one at a time and kept the provider `ServiceEntry` in the interim. Both are replaced: the upgrade is cluster-wide, and AGC deletes the mesh objects of the providers.

![Custom resources of an external model with ai-gateway-controller as the writer of the Proxy](images/external-model-praxis-routing-adr-11-23-img-3.png)

The custom resources of an external model with AGC as the writer of the tenant `Proxy`. `maas-controller` writes the `Policy`.

### Responsibilities per object

- The model owner writes the `ExternalProvider`, the `ExternalModel`, the credential Secret and the `MaaSModelRef`, as on 3.6.
- AGC resolves the providers of an `ExternalModel` into its status: the host, the port, the TLS settings, the credential reference and the weight. AGC computes this on 3.6 in a resolver that has no access to the cluster. AGC also copies the credential Secret into the tenant namespace, as on 3.6.
- AGC writes the provider routing entries and one upstream cluster per provider into the tenant `Proxy`.
- `maas-controller` writes the tenant `Policy` from the subscriptions and the auth policies.
- `gateway-controller` renders and deploys the tenant proxy, and the tenant proxy connects to the provider.

AGC is the writer for three reasons.

- A tenant `Proxy` has one writer. The filters of a chain are ordered, so two controllers that compose one chain depend on the output of each other.
- The writer is the same as for KServe models. The [decision for KServe models](https://github.com/opendatahub-io/architecture-decision-records/pull/195) names AGC as the writer of the `Proxy`.
- The provider logic stays in AGC. Weights, references to providers in other namespaces, credential copies and the API format per provider are implemented there. The entries of an external model therefore need no contract with another controller.

A new provider needs a new upstream cluster. `intelligent_route` selects an upstream cluster and does not define it, and a reload of the routing overlay cannot add one. Adding a provider is therefore a change of the tenant `Proxy` and not only of the routing overlay.

### Readiness of an external model

On 3.6 AGC writes one entry per Gateway into `ExternalModel.status.gateways[]`. The entry has a single condition, `Ready`, and names the per-model route only when that condition is true. `maas-controller` reads the entry of the tenant Gateway. When the entry is `Ready` and names a route, `maas-controller` validates the route and reports the model as ready. An entry without a route leaves the model not ready.

With standalone Praxis `maas-controller` decides from the conditions of that entry and reads no route. It does so once the `AITenant` reports the Praxis data plane. The schema already allows an entry without a route, because `httpRouteRef` is optional and the list of conditions is open. A missing `httpRouteRef` alone says nothing about consent or about the availability of the provider. The entry needs more conditions, because one `Ready` condition cannot tell `maas-controller` what the accepted route tells it on 3.6.

| What `maas-controller` needs to know | Source on 3.6 | Source with standalone Praxis |
|---|---|---|
| The model namespace may use this Gateway. | The Gateway accepted the per-model route. | `Accepted` on the entry. AGC sets it after it has checked the [consent](#consent-to-a-model-from-another-namespace), the tenant claim and the `ReferenceGrant` of each provider in another namespace. |
| The provider configuration is in place. | `Ready` on the entry, which covers the per-model route, the credential copies and the routing overlay. | `Programmed` on the entry. It is true when the provider configuration is in the tenant `Proxy` and the tenant proxy has loaded it. |
| The model can be reported as ready. | `Ready` and `httpRouteRef` on the entry, and a route that `maas-controller` validated. | `Ready` on the entry, true only when `Accepted` and `Programmed` are true. No `httpRouteRef`. |
| The status is current. | `observedGeneration` on the condition. | The same field on every condition. A missing or stale entry means not ready and never falls back to the result of another Gateway, as the type requires on 3.6. |
| The Gateway and the endpoint URL. | Route fields in the status of the `MaaSModelRef`, with the hostname of the Gateway listener as fallback. | The tenant Gateway, read from the `AITenant`. The status fields that are named after the route stay empty. |

- The condition names are a proposal. `Accepted` and `Programmed` follow the names that Gateway API uses for a route and a listener.
- `maas-controller` and AGC change in the same release. A `maas-controller` that expects a route reads an entry without `httpRouteRef` as not ready (inferred).

### Token limits and usage

On 3.6 `maas-controller` attaches the token limit of a model to the per-model route. With standalone Praxis `maas-controller` writes one `Policy` per tenant. The limit of each subscription on each model is an entry in the document of that `Policy`, and PPE enforces it in the tenant proxy.

The published model ID is the name that clients send in a request: `spec.modelName` of the `ExternalModel`, or its `metadata.name` when the field is not set. The provider can know the model under another name, `targetModel`. PPE has to apply the subscription to the published model ID and charge each billable request once against it, not against `targetModel`. A Gateway serves a published model ID once: AGC refuses an `ExternalModel` from another namespace that uses an ID already served on the Gateway and reports `ModelNameConflict`. The tenant proxy translates streamed and final usage back to the client format. `token_count` can read streaming and non-streaming usage for five providers.

Keep the 3.6 accounting available for earlier requests while PPE starts to charge new ones. Associate both with the published model ID and the correct subscription.

### Consent to a model from another namespace

A model from another namespace is an `ExternalModel` in a namespace other than the namespace of the tenant’s `MaasTenantConfig`. AGC calls the attachment of a model in the namespace of the `MaasTenantConfig` the [home attachment](https://github.com/opendatahub-io/ai-gateway-controller/blob/02aa4430a07c484a76f5dbcb338ebd726fa48863/DESIGN.md). Every other attachment brings a model from another namespace to the tenant.

On 3.6 such an attachment is deliberate. Default MaaS Gateways use `allowedRoutes.from: Same`, so a model in a user namespace needs [a namespace selector that an administrator configures](https://github.com/opendatahub-io/ai-gateway-controller/blob/02aa4430a07c484a76f5dbcb338ebd726fa48863/DESIGN.md). The Gateway gives its consent by accepting the per-model route. AGC waits for that acceptance before it copies credentials and publishes provider routing entries. With standalone Praxis the Gateway has no per-model route to accept, and the forwarding route cannot give consent for every model namespace.

With standalone Praxis the tenant gives its consent on the `AITenant`, and AGC checks it.

- The `AITenant` gets a new field that names the namespaces whose models the tenant accepts. The `AITenant` has no such field today. The field has the shape of `allowedRoutes.namespaces` in Gateway API: `Same`, `All` or a label selector. `Same` admits the home attachment only. A selector is needed, because administrators configure one on the listener on 3.6, and a fixed list of names does not admit a namespace that gets the label later. The name `spec.allowedNamespaces` is a proposal.
- When the field is not set, AGC evaluates the `allowedRoutes` of the tenant Gateway listener against the namespace of the model, as the Gateway does on 3.6. No controller writes the field during the upgrade. The upgrade therefore needs no preparation, and a tool that applies the `AITenant` from Git has nothing to revert. When the field is set, AGC uses the field and ignores the listener.
- The same check applies to a KServe model from another namespace, because its direct route disappears as well. AGC writes the entries of both kinds of model into the tenant `Proxy`, so one check covers both. The [upgrade decision](https://github.com/opendatahub-io/architecture-decision-records/pull/200) states it for both kinds.

AGC copies no credential and writes no provider routing entry into the tenant `Proxy` until the check passes, and withdraws both when the check stops passing. AGC validates the consent, the tenant claim, each `ReferenceGrant` and the current publication independently before it resolves or copies a credential.

The Praxis API design proposes a related field, [a `Tenant` with `allowedNamespaces` and `authorizedCredentials`](https://github.com/praxis-proxy/gateway-controller/blob/500718ebf0b44a7f7a08218de9b3289714e4838e/docs/design/api.md), where `allowedNamespaces` lists the namespaces that belong to the tenant. The field exists only in that design. The `Tenant` that the Praxis `gateway-controller` implements today does not have it, and its boundary is its own namespace. The 3.7 path does not use the `Tenant`, because 3.7 writes `Proxy` and `Policy` only. The proposed field on the `AITenant` takes its name from that design. The `ReferenceGrant` that permits a model to use a provider in another namespace is not affected, because AGC evaluates it without the per-model route.

### Egress

On 3.6 the Gateway Envoy connects to the provider. With standalone Praxis the tenant proxy connects, from another Pod. A cluster administrator who restricts egress for the Gateway Pods, with an egress firewall rule or an egress IP, has to admit the proxy Pods as well before the upgrade. Preflight checks the egress restrictions that it can read on the cluster. A restriction outside the cluster, such as a firewall that admits only the egress IP of the Gateway Pods, is not visible to preflight, so the upgrade documentation lists the step as well.

### Provider checks before delegation

Verify provider access separately from the health of the KServe backends, before AGC [delegates routing](https://github.com/opendatahub-io/architecture-decision-records/pull/200). The checks need a provider spike: a test with a real provider behind a tenant proxy on standalone Praxis. The spike is not scheduled. It has to cover attachment, credentials and request handling for each supported provider configuration. Include a provider that tenants share and a provider reference that crosses namespaces.

| Area | Checks |
|---|---|
| Provider references | Validate the provider references, each `ReferenceGrant`, the credentials, the trusted certificate authorities, the weights, the target model, the request path and the API format. Reject a provider reference that is not supported. |
| Credentials and trust | Confirm that the provider receives its configured credential and no caller credential. Test authentication per provider reference, rotation, egress, a private CA and the TLS identity. The CA paths of an `ExternalProvider` refer to the Gateway environment, and Praxis supports file sources in its own namespace. Verify that each credential copy is authorized, refreshed, withdrawn and cleaned up for every tenant that depends on the provider. |
| Provider behavior | Compare paths, target model, header handling, API conversion and streamed errors. Confirm that a weight of zero excludes a provider and that positive weights keep their ratios. Avoid an automatic replay of a request that may be billable. |
| Routing | Before AGC attaches the forwarding route, check which listener the per-model route is attached to and which requests it matches. After AGC detaches the per-model route, verify that the tenant proxy selects the intended provider. |
| Readiness and consent | Verify consent and routing separately for each attachment. Verify that `maas-controller` reports the model as ready and applies the correct policy without the per-model route. Verify that the status separates an authorized attachment from a pending one and from a revoked one. Revoke one `ReferenceGrant` while another tenant keeps access to the same provider. `Accepted` has to turn false for that attachment only. Verify that an `AITenant` without the consent field admits the same namespaces as the listener on 3.6, and that a field that is set replaces the listener. |
| Usage | Verify final token counts for streams and translated responses. Include a late 3.6 debit after Praxis accepts its first request. Confirm that each request is charged once against the published model ID. |
| Revocation and recovery | Change only a provider Secret, a CA or a `ReferenceGrant`. Reconcile the affected provider references and recheck each serving process. Verify that a revoked provider reference remains denied through recovery on Praxis. |
| Builds | Qualify the deployed builds for the provider configuration of each tenant. |

## Open Questions

| Area | Decision needed |
|---|---|
| Credential reference | Which object carries the reference to the provider credential that PPE injects: the tenant `Proxy` that AGC writes, or the tenant `Policy` that `maas-controller` writes? AGC writes the credential copies. |
| Private CA | Does the CA of a provider reach its upstream cluster through an inline `load_balancer` filter or through a change of the `Proxy` API? |
| Request timeout | AGC sets 300 seconds for the provider, and the tenant proxy enforces it. The `Proxy` API has connect, read, write and idle timeouts for an upstream cluster and no timeout for a whole request. Is a read timeout sufficient, or does Praxis add a request timeout? |
| Preflight | Which provider configurations make preflight hold the upgrade? |

## Alternatives

| Alternative | Why it was considered | Limitation |
|---|---|---|
| `maas-controller` as the single writer of the tenant `Proxy` | It also keeps one writer per `Proxy`. AGC would publish the resolved providers in the status of the `ExternalModel`. An earlier revision of this ADR described it. | It needs a status contract for every external model. It moves the order of the filter chain away from the controller that owns the filters. |
| The `allowedRoutes` of the listener as the only consent check | The configuration of the Gateway keeps its meaning, and nothing has to be prepared. | `allowedRoutes` describes which routes a listener accepts. With one forwarding route per tenant it describes no route that exists. It stays as the fallback for an `AITenant` without the consent field. |

## Security and Privacy Considerations

- The forwarding route cannot give every model namespace access to a tenant. AGC checks the [consent](#consent-to-a-model-from-another-namespace) of the tenant before it copies a credential or writes a provider routing entry, and withdraws both when the consent ends.
- The model owner writes the credential Secret, and AGC copies it into the tenant namespace. The provider has to receive its configured credential and no caller credential. Keep credential data out of the `MaaSModelRef` and its status.
- Praxis needs the CA of a provider with a private CA as a file in its own Pod. The mechanism is pending.
- On 3.6 a `ServiceEntry` names each provider host. With standalone Praxis the tenant proxy connects only to the upstream clusters in its `Proxy`, and AGC writes one for each validated provider (inferred). A `NetworkPolicy` cannot match hostnames, so no control outside the tenant proxy restricts the hosts.

## Risks

One provider that cannot be served through Praxis holds the upgrade for the whole cluster. Egress firewall rules and egress IPs that admit only the Gateway Pods do not admit the proxy Pods until they are changed.

Usage accounting for external models is not verified. That covers one final debit per billable request, streamed and translated responses, and a 3.6 debit that arrives after Praxis accepts its first request.

If AGC deletes a per-model route before `maas-controller` reads readiness from the status, every external model turns not ready (inferred).

[`policy#375`](https://github.com/praxis-proxy/policy/issues/375) is open. It limits how long PPE serves the last value of a credential whose source fails. Until PPE has that limit, a provider credential that is revoked at its source can stay in use (not verified).

## Stakeholder Impacts

| Group | Key Contacts | Date | Impacted? |
|---|---|---|---|
| AGC | | | Write the provider configuration into the tenant `Proxy`, set the request timeout, report readiness per Gateway, check consent, and delete the per-model routes and the mesh objects of the providers. |
| MaaS (`maas-controller`) | | | Read readiness from the status of the `ExternalModel` and write one `Policy` per tenant, in the same release as the AGC status change. Add the consent field to the `AITenant` API. |
| Praxis and `gateway-controller` | | | The deployed build has to mount Secret and ConfigMap files for an inline filter and a `Policy`. A CA on the typed upstream cluster is needed only if the pending decision selects it. |
| PPE | | | Apply the subscription to the published model ID, charge one final debit per billable request and inject the provider credential. |
| RHOAI Operator (preflight) | | | Hold the upgrade for the whole cluster when one provider cannot be served through Praxis. |
| OpenShift networking | | | Egress firewall rules and egress IPs that admit the Gateway Pods have to admit the proxy Pods. |
| Tenant administrators and model owners | | | Model owners keep their objects. A tenant administrator has nothing to prepare for the upgrade and can set the consent field on the `AITenant` afterwards. |

## References

- [Upgrading MaaS to standalone Praxis](https://github.com/opendatahub-io/architecture-decision-records/pull/200)
- [Routing KServe models through Praxis](https://github.com/opendatahub-io/architecture-decision-records/pull/195)
- [AGC design](https://github.com/opendatahub-io/ai-gateway-controller/blob/02aa4430a07c484a76f5dbcb338ebd726fa48863/DESIGN.md)
- [AGC data plane document](https://github.com/opendatahub-io/ai-gateway-controller/blob/02aa4430a07c484a76f5dbcb338ebd726fa48863/docs/praxis-dataplane-evolution.md)
- [API design of the Praxis gateway-controller](https://github.com/praxis-proxy/gateway-controller/blob/500718ebf0b44a7f7a08218de9b3289714e4838e/docs/design/api.md)
- [Provider credential injection in PPE](https://github.com/praxis-proxy/policy/issues/380)
- [Limit on serving a stale provider credential in PPE](https://github.com/praxis-proxy/policy/issues/375)
