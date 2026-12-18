# What MaaS needs from the Praxis Policy Engine

Companion to [ODH-ADR-MS-0011](./ODH-ADR-MS-0011-maas-praxis-migration.md). Upstream capabilities reviewed on 18 December 2026.

Models-as-a-Service (MaaS) defines who can use each model and how much they can spend. In the proposed 3.7 data plane, the Praxis Policy Engine (PPE) enforces those rules inside each tenant’s proxy. Every replica must reach the same decision and share the same counters.

## Policy ownership

`maas-controller` translates `MaaSAuthPolicy` and `MaaSSubscription` into a Praxis `Policy`. The AI Gateway Controller (AGC) writes the `Proxy` that references it. The Praxis Gateway Controller [renders the policy document](https://github.com/praxis-proxy/gateway-controller/blob/500718ebf0b44a7f7a08218de9b3289714e4838e/pkg/controller/praxis/proxy_config.go#L381-L396) alongside the proxy configuration.

![MaaS writes the Policy, AGC writes the Proxy and the Praxis Gateway Controller renders both. PPE checks the subscription with maas-api and shares limits through Redis.](images/ODH-ADR-MS-0011-maas-praxis-migration-img-2.png)

Each serving process must confirm the policy it loaded. Praxis authenticates internal calls to `maas-api` separately from client requests.

Only the Praxis Gateway Controller writes the mounted configuration. A second `ConfigMap` written by MaaS could diverge from the referenced `Policy`.

Enforcement moves during the cluster upgrade. Tenants have no separate policy engine setting.

## Identity and trust

Praxis resolves the published model from the request before applying model-specific rules. For protected operations, the first applicable credential takes precedence. Check for a MaaS API key first, then an external OpenID Connect (OIDC) token, then a Kubernetes token. Reject a failed check without trying another identity. Keep `GET /maas-api/health` public.

- `maas-api` keeps issuing and validating keys. Existing keys retain their scope, expiry and revocation behavior. PPE does not issue replacement credentials.
- Authenticate the tenant proxy for internal key validation and subscription selection. Call the tenant’s `maas-api` Service directly. The public API route exposes only its documented operations.
- Reject client-supplied identity claims in reserved headers. Populate trusted identity and scheduling metadata from the verified caller and selected subscription. Strip caller credentials before contacting workers or providers.
- Reject requests when the identity provider, subscription lookup or policy required for the decision is unavailable. Verify that denied requests reach no inference backend and incur no token charge.

## Authentication and authorization

[`praxis-proxy/policy#195`](https://github.com/praxis-proxy/policy/issues/195) tracks the required AuthPolicy features. The [MaaS demo](https://github.com/praxis-proxy/policy/issues/348) uses mock services. Verify the generated policy against the deployed `maas-api` before release.

| Capability | Upstream status | What MaaS must verify |
|---|---|---|
| API keys | PPE supports an [HTTP key directory](https://github.com/praxis-proxy/policy/issues/108). | Verify a key issued on 3.6 and a newly issued key. Check bearer keys and, where enabled, `x-api-key`. Verify scope and revocation. |
| Credential precedence | [Conditional authentication](https://github.com/praxis-proxy/policy/pull/448) merged in PPE. Its MaaS test covers API keys and Kubernetes tokens. | Test API keys, external OIDC and Kubernetes tokens together. A rejected key must not select another identity. |
| Inference OIDC | PPE supports [issuer discovery](https://github.com/praxis-proxy/policy/pull/391) and [audience validation](https://github.com/praxis-proxy/policy/blob/843e84bebbabceda982dbf2616d82a560589a27d/crates/builtins/src/plugins/identity_jwt/config.rs#L1163-L1176). | Verify the issuer and inference audience. Require `azp` to match the configured client ID and enforce group name restrictions. Never disable audience validation. Check legacy configurations before migration. |
| Kubernetes identity | PPE supports [`TokenReview`](https://github.com/praxis-proxy/policy/issues/213) and [`SubjectAccessReview`](https://github.com/praxis-proxy/policy/issues/214). | Verify the cluster audience and permissions. Run access reviews where required. |
| Subscription selection | [HTTP metadata calls](https://github.com/praxis-proxy/policy/issues/184) and [cache revalidation](https://github.com/praxis-proxy/policy/pull/427) are implemented. | Check model, user and subscription against `maas-api`. Keep validation and selection endpoints private. Reject untrusted identity headers. |
| Authorization rules | PPE supports CEL and Rego v1. MaaS generates [Rego v0 rules](https://github.com/opendatahub-io/models-as-a-service/blob/129dd820801f130fa8ee22656f2e2c634d232b6a/maas-controller/pkg/controller/maas/maasauthpolicy_controller.go#L1018-L1030) for RHCL. | Generate equivalent PPE rules from MaaS resources. Compare access decisions for inference, key management, model discovery and the health endpoint. |
| Policy reloads | The controller [updates policy content in place](https://github.com/praxis-proxy/gateway-controller/blob/500718ebf0b44a7f7a08218de9b3289714e4838e/docs/operations.md?plain=1#L58-L71). PPE tracks [plugin initialization on reload](https://github.com/praxis-proxy/policy/issues/303). | Verify ordinary policy and filter changes without restarting Pods. Test a revoked grant, a changed limit and an invalid update. Check Secret rotation separately. |
| Scheduling priority | Scheduling still needs verification without a per-model `HTTPRoute`. | Derive the inference objective and fairness ID from the selected subscription. Verify both at the endpoint picker. |

AGC keeps `/maas-portal` and its sign-in flow on Red Hat Connectivity Link (RHCL). Test portal calls to the public MaaS API through Praxis. [Browser OIDC](https://github.com/praxis-proxy/policy/issues/129) is separate from inference authentication. Batch is unsupported on MaaS Gateways.

## Token accounting

PPE embeds the Limitador library. Before inference, Praxis [checks the allowance](https://github.com/praxis-proxy/praxis/blob/421b9f57453cf0d8bb7a1b2c721640c41d76f21e/crates/filter/src/builtins/http/security/policy/filter.rs#L528-L534) for the resolved model. Praxis must [report final usage](https://github.com/praxis-proxy/praxis/issues/1833) so PPE can debit that allowance once. Inference must not call the RHCL Limitador service after migration.

| Capability | Upstream status | What the integrated build must prove |
|---|---|---|
| Request and model limits | PPE supports request counts, [model-based rate limits](https://github.com/praxis-proxy/policy/pull/405) and [HTTP header matching](https://github.com/praxis-proxy/policy/pull/454). | Use the authorized model and subscription. Test aliases, unlimited plans and separate windows. Distinguish request counts from token charges. Exclude model discovery from inference quota. |
| Token debits | PPE supports [token checks and reports](https://github.com/praxis-proxy/policy/pull/417). Praxis [added settlement](https://github.com/praxis-proxy/praxis/pull/1852) for buffered, successful responses. It [requires writable body access](https://github.com/praxis-proxy/praxis/blob/421b9f57453cf0d8bb7a1b2c721640c41d76f21e/crates/filter/src/builtins/http/security/policy/filter.rs#L536-L547). | Compare reported tokens with the debit. Check missing usage, the buffer limit and [read-only body handling](https://github.com/praxis-proxy/praxis/issues/1853). Detect failed reports independently of the HTTP result. |
| Streaming and cancellation | Praxis tracks [event streams](https://github.com/praxis-proxy/praxis/issues/1854) and [early termination](https://github.com/praxis-proxy/praxis/issues/1856) separately. Both are open. | Reconcile late usage after disconnects, timeouts and resets. A completed stream alone cannot confirm the charge. |
| Shared Redis counters | [Redis support](https://github.com/praxis-proxy/policy/pull/435) requires an experimental feature and host-supplied connections. Memory is the default. | Share one allowance across replicas. Verify it survives Pod replacement even with a single replica. Deny new inference when the required store is unavailable. |
| Concurrent admissions | [Reserving tokens before inference](https://github.com/praxis-proxy/policy/issues/404) remains open. | Measure how far concurrent requests can exceed the remaining allowance before usage arrives. Redis sharing alone cannot bound that excess. |
| Quota exhaustion | PPE provides denial headers. [Forwarding the full set](https://github.com/praxis-proxy/praxis/issues/1758) remains open in Praxis. | Check HTTP 429, retry timing and the remaining balance. An exhausted request must reach no backend. |
| Usage records | [PPE accounting telemetry](https://github.com/praxis-proxy/policy/issues/308) and [Praxis metering](https://github.com/praxis-proxy/praxis/issues/1656) have separate trackers. | Identify the producer for MaaS usage logs. Trace each billable request to one subscription debit and, where enabled, one usage record and the expected dashboard update. |

## Usage metrics and logs

In 3.6, MaaS adds tenant, subscription and organization labels to Gateway metrics. Praxis metrics carry a [fixed set of labels](https://github.com/praxis-proxy/praxis/blob/6b99825c2c5bf728179198af12778997291c1a93/crates/core/src/config/metrics.rs#L15-L30), and none comes from the request or the identity. [`praxis-proxy/praxis#1656`](https://github.com/praxis-proxy/praxis/issues/1656) plans one usage event per upstream call, sent to a collector and a metering service. Any dashboard, alert or report that queries the 3.6 labels needs another source after the upgrade.

| Capability | Upstream status | What MaaS must verify |
|---|---|---|
| Latency by subscription | An Istio `Telemetry` adds [tenant, subscription and organization labels](https://github.com/opendatahub-io/models-as-a-service/blob/129dd820801f130fa8ee22656f2e2c634d232b6a/maas-controller/pkg/platform/tenantreconcile/postrender.go#L297-L325) to request duration on each tenant Gateway. Praxis has no equivalent label. | List the dashboards and alerts that query these labels. Decide whether the metering service publishes the same series or the dashboards read its data. |
| Token usage labels | A Kuadrant `TelemetryPolicy` adds [subscription, cost center, priority class and organization](https://github.com/opendatahub-io/models-as-a-service/blob/129dd820801f130fa8ee22656f2e2c634d232b6a/maas-controller/pkg/platform/tenantreconcile/postrender.go#L488-L530) and, where enabled, user, group and model. The Praxis [`cloud_events` filter](https://github.com/praxis-proxy/praxis/blob/6b99825c2c5bf728179198af12778997291c1a93/docs/filters/http/observability/cloud_events.md) sends identity claims and token counts for each request. It needs a build feature that is off by default, and its documentation describes delivery as best effort. | Carry cost center and priority class in the event. Compare event totals with PPE debits. Verify what happens to events while the receiver is unavailable. |
| Usage logs | An [`EnvoyFilter`](https://github.com/opendatahub-io/models-as-a-service/blob/129dd820801f130fa8ee22656f2e2c634d232b6a/deployment/components/observability/usage-logs/dsci-managed/envoy-otel-access-log.yaml#L52) exports OpenTelemetry access logs with identity fields when tenant telemetry is enabled. The Praxis [`access_log` filter](https://github.com/praxis-proxy/praxis/blob/6b99825c2c5bf728179198af12778997291c1a93/docs/filters/http/observability/access_log.md) renders a template with allowlisted request headers. | Record the authenticated subscription and, where enabled, the user from the PPE identity. A header supplied by the client must not set either field. |

## Reusing Limitador counters

Preserve configured limits. When 3.6 uses Redis, the preferred approach is to keep the datastore and counter format. [`praxis-proxy/policy#349`](https://github.com/praxis-proxy/policy/issues/349) asks for compatible limit definitions. Reusing live balances across the upgrade remains under investigation.

1. Compare the generated limits. Match the Redis database, key encoding, route-derived Limitador namespace, window, conditions and counter variables. Include both legacy and current subscription identifiers.
2. Run a long 3.6 stream and let a Praxis request finish first. Check that both paths use the intended allowance and apply the late charge once.
3. Detach the route under load. Limitador can [delete the associated Redis keys](https://github.com/Kuadrant/limitador/blob/v2.7.1/limitador/src/storage/redis/redis_async.rs#L351-L368) when a limit disappears. Verify the balance and original expiry at detachment, after the last debit and after cleanup.
4. Restart the controllers and repeat reconciliation. Verify partially spent, exhausted and expiring windows. A retry must preserve new charges.

Shared storage alone cannot establish compatibility or protect a counter during cleanup. If a one-time reset is necessary, warn admins in preflight. Product and MaaS still need to decide how late 3.6 debits affect a reset if counter reuse proves infeasible.

## Release qualification

The [PPE 0.9.0 prerelease](https://github.com/praxis-proxy/policy/releases/tag/v0.9.0) includes conditional authentication, HTTP header matching, token accounting and experimental Redis support. The reviewed [Praxis lockfile](https://github.com/praxis-proxy/praxis/blob/421b9f57453cf0d8bb7a1b2c721640c41d76f21e/Cargo.lock#L3354-L3356) pins 0.9.0. The [Praxis AI lockfile](https://github.com/praxis-proxy/ai/blob/195afd9d71920a1dac9d3eaa7d2c49e6adc6ca7a/Cargo.lock#L3901-L3903) still pins an [earlier revision](https://github.com/praxis-proxy/policy/compare/f66eb93f9630440235ba1c2d0ec9ac537935b21a...843e84bebbabceda982dbf2616d82a560589a27d) that predates the Redis change.

Record the image digest and enabled features. Verify that the host enables [`experimental-ratelimit-redis`](https://github.com/praxis-proxy/policy/blob/843e84bebbabceda982dbf2616d82a560589a27d/crates/ppe/Cargo.toml#L131-L134) and supplies the store. Test the [combined proxy and engine](https://github.com/praxis-proxy/policy/issues/327) with real subscriptions and the endpoint picker on connected, disconnected and FIPS-enabled installations. The source review alone cannot qualify a release image.
