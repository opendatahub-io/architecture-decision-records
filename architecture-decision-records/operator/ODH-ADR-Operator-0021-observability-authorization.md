# Open Data Hub - Observability Authorization Architecture

|                |            |
| -------------- | ---------- |
| Date           | 2026-12-14 |
| Scope          | RHOAI Platform Observability Authentication & Authorization |
| Status         | Approved |
| Authors        | [Kevin Howell](https://github.com/kahowell), [Liel Bondy](https://github.com/bro-adm), [Tal Gitelman](tgitelman) |
| Supersedes     | N/A |
| Superseded by: | N/A |
| Tickets        | N/A |
| Other docs:    | [OWASP Authorization Patterns Cheat Sheet - Separately managed policies](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Patterns_Cheat_Sheet.html#separately-managed-policies) |

## What

See also [ODH-ADR-MS-0009](../model-serving/ODH-ADR-MS-0009-maas-usage-dashboard-oidc-authorization-and-data-scoping.md), which describes the usage-dashboard scoping this design generalizes.

This ADR documents the decision to introduce **o11y-authorizor**, a dedicated reverse proxy that is the single Policy Enforcement Point (PEP) for all platform observability data (metrics, logs, traces), evaluating authorization decisions against **separately managed policies** via an embedded OPA Policy Decision Point (PDP).

Request flow: `Browser → Perses (datasource proxy) → RHOAI API Gateway (authN) → o11y-authorizor (authZ PEP) → observability backends (Prometheus / Tempo / Thanos / Loki)`.

## Why

Observability authorization is currently enforced ad hoc per component (e.g. lokiproxy in maas-api rewrites LogQL stream selectors to force an `organization_id` matcher from a trusted gateway header; Observatorium maps tenants to IdPs with a static LokiStack config). These implementations diverge, are hard to audit, and do not extend across all observability backends. We need one consistent, deny-by-default authorization layer with policies that are managed, reviewed, and versioned like any other platform artifact, so tenants only ever see their own telemetry.

## Goals

* Single, consistent authorization layer for all observability queries regardless of backend
* Separately managed policies: policy evaluation decoupled from business code, policies versioned and reviewed like code
* Deny by default; deny on PDP error or timeout
* Role-scoped enforcement with clear PEP / PDP / PAP / PIP separation (OWASP Authorization Patterns)
* Fail-closed attribute lookups (SAR) with caching

## Non-Goals

* Custom tenant-configurable policies (future work; policies are embedded and versioned in the o11y-authorizor repo for now)
* External Policy Administration Point (e.g. OPA bundle server) - future work
* External Policy Information Point beyond the trusted gateway headers and SAR - future work
* Coarse-grained gateway-level authorization as a replacement for service-level enforcement

## How

Components and roles:

1. **RHOAI API Gateway** - acts as the authenticating proxy. Authenticates the caller and injects a small set of trusted headers: `X-RHAI-Organization-Id`, `X-RHAI-Tenant-Id`, `X-Forwarded-User`. Client-supplied copies of these headers are stripped.
2. **o11y-authorizor** - reverse proxy and sole **PEP** for observability traffic. Strips/validates trusted headers, parses the query, builds the authz input (subject, resource, action), queries the embedded PDP, and enforces the result before proxying to the backend. Supports two PDP modes:
   * **Filtering mode**: PDP returns allow + scoping matchers (e.g. `organization_id`, `tenant_name`, `user_id`); the proxy injects them into the query (LogQL/PromQL/TraceQL), generalizing the lokiproxy pattern.
   * **Decision mode**: PDP returns accept/reject only; no query rewriting.
3. **opa** - **PDP**, embedded as a library inside o11y-authorizor (not a sidecar, not a remote service). Evaluates embedded Rego policies.
4. **o11y-authorizor policy bundle** - **PAP**; embedded Rego, compiled into the release, versioned and reviewed in the o11y-authorizor repo (custom configuration and external PAP are future work).
5. **PIP** - attributes for policy evaluation come from (a) the trusted gateway headers, and (b) Kubernetes SubjectAccessReview lookups for authorization context not present in the token (e.g. tenant admin via MaaSAuthPolicy RBAC), resolved via a cached checker that fails closed on error.

Flow: `Browser → Perses → RHOAI API Gateway (authN, inject trusted headers) → o11y-authorizor (parse query → build authz input → embedded OPA evaluates → allow+scoping | allow | deny) → backends`. On deny, or on PDP error/timeout, the request is rejected (403). Decisions are logged with policy version, without sensitive attributes.

### Component diagram

```mermaid
flowchart LR
    classDef terminator fill:#B3E65F,stroke:#84AC43,color:#2F440B
    classDef general fill:#FFE86D,stroke:#CBB333,color:#574900
    classDef decision fill:#9CE6FF,stroke:#4FB1D3,color:#1C4657
    classDef policy fill:#B8ACFB,stroke:#7D6DD4,color:#231266

    browser([Browser]):::terminator
    perses[Perses<br/>datasource proxy]:::general
    gw[RHOAI API Gateway<br/>authN]:::general
    o11y["o11y-authorizor (PEP)<br/>reverse proxy"]:::general
    backends([o11y backends<br/>Prometheus / Tempo / Thanos / Loki]):::terminator
    opa{{"opa (PDP)<br/>embedded library"}}:::decision
    pap["o11y-authorizor policy bundle (PAP)<br/>embedded Rego"]:::policy
    pip["RHOAI API Gateway headers (PIP)"]:::policy
    sar["Kubernetes SubjectAccessReview (PIP)"]:::policy

    browser --> perses
    perses --> gw
    gw -->|verified identity headers| o11y
    o11y -->|forwards query if allow| backends
    o11y -->|authz query: subject resource action| opa
    opa -->|allow or deny plus scoping| o11y
    pap -.->|policies embedded at build time| opa
    pip -.->|attributes| opa
    sar -.->|attributes| opa
```

### Sequence diagram

```mermaid
sequenceDiagram
    autonumber
    actor Browser
    participant Perses as Perses (datasource proxy)
    participant GW as RHOAI API Gateway
    participant O11Y as o11y-authorizor (PEP)
    participant OPA as opa (PDP, embedded)
    participant BE as o11y backends

    Browser->>Perses: query (PromQL/LogQL/TraceQL)
    Perses->>GW: forward request
    GW->>GW: authenticate, strip client-supplied trusted headers
    GW->>O11Y: forward with X-RHAI-Organization-Id, X-RHAI-Tenant-Id, X-Forwarded-User
    O11Y->>O11Y: parse query, build authz input (subject, resource, action)
    O11Y->>OPA: evaluate embedded policy
    alt allow (Filtering mode)
        OPA-->>O11Y: allow + scoping matchers
        O11Y->>O11Y: inject organization_id / tenant_name / user_id matchers
        O11Y->>BE: proxied, scoped query
        BE-->>O11Y: results
        O11Y-->>Perses: results
    else allow (Decision mode)
        OPA-->>O11Y: allow
        O11Y->>BE: proxied query (no rewriting)
        BE-->>O11Y: results
        O11Y-->>Perses: results
    else deny or PDP error/timeout
        OPA-->>O11Y: deny (or no decision)
        O11Y-->>Perses: 403 (fail closed)
    end
    O11Y->>O11Y: log decision (policy version, no sensitive attributes)
```

Shared, domain-agnostic code (identity/trusted-header handling, cached SAR admin checker, OPA/Rego evaluation scaffolding) is extracted to **odh-platform-utilities**; observability-specific logic (query rewriting/matcher injection) stays in o11y-authorizor.

## Alternatives

**1. Status quo: per-component enforcement (lokiproxy in maas-api; Observatorium/LokiStack static config)**
- Finding: works for Loki reads only; hardcoded matcher injection; not reusable for Prometheus/Tempo/Thanos; divergent gateway designs; static config sync issues with MaaS tenant changes
- Rejected: does not generalize, high maintenance, no shared policy review

**2. Envoy ext_authz filter at the RHOAI gateway tier delegating to o11y-authorizor (coarse PEP)**
- A viable alternative topology; documented in the options matrix. Service-level enforcement is retained either way

**3. Remote OPA service as PDP (centralized policy administration)**
- Finding: central evaluation and administration, but adds a network dependency in the request path, requires authenticating PEPs and protecting responses, and deny-on-unavailable behavior must be engineered explicitly
- Rejected for now: embedded library gives the same policy separation with no extra hop and simpler failure semantics; remote PDP remains a supported alternative and a possible future evolution

**4. Sidecar/daemon OPA per instance**
- Finding: shared decision implementation near the service, but locality alone does not establish trust; API must be restricted and process failure handled
- Rejected: embedded library provides equivalent locality with fewer moving parts

**5. Component matrix (PEP × PDP)** - four options were evaluated:
| PEP \ PDP | Embedded library | Remote service |
|---|---|---|
| Reverse proxy (o11y-authorizor) | **Recommended** | Alternative |
| Envoy ext_authz → o11y-authorizor | Alternative | Alternative (highest complexity) |

**Chosen**: reverse proxy with embedded OPA and embedded policies.

**6. Authorization in application code of each observability component**
- Finding: suits small policy surfaces; scattered checks are error-prone and require redeploying components to change rules
- Rejected: inconsistent policy surface, no shared review process

## Security and Privacy Considerations

* Deny by default; PDP error/timeout and SAR failure are treated as deny (fail closed).
* Trust boundary: RHOAI API Gateway is AuthN-only; client-supplied copies of trusted headers are stripped at the proxy; o11y-authorizor is the sole AuthZ PEP; backends are reachable only via the gateway.
* Query rewriting enforces organization/tenant/user scoping so cross-tenant reads are not expressible by construction.
* Decision logging includes policy version for auditability; sensitive attributes are not logged.
* Policies are Rego, reviewed in the normal code review process.

## Risks

* New component to build, release, image-scan, and operate (image build pipeline, kustomize, docs).
* Embedded policies require rebuild/release to change rules (mitigated by future external PAP).
* SAR lookups add latency (mitigated by caching; fail-closed on error).
* Two enforcement points if Envoy ext_authz is later added (mitigated by keeping object-level checks solely in o11y-authorizor).
* Divergence from lokiproxy behavior during migration (mitigated by baseline comparison before decommissioning lokiproxy).

## Stakeholder Impacts

| Group                         | Key Contacts     | Date       | Impacted? |
| ----------------------------- | ---------------- | ---------- | --------- |
| ODH Platform / Observability  |                  | 2026-12    | Yes - new component, gateway routing |
| MaaS team                     |                  | 2026-12    | Yes - lokiproxy and the python-based usage-logs proxy are both replaced by o11y-authorizor |
| Product Security              |                  | 2026-12    | Yes - should be made aware of this design |
| QE                            |                  | 2026-12    | Yes - new test plans, tenancy-scoped authz tests |

## Open Questions

* Whether the Envoy ext_authz coarse-PEP topology is adopted later in addition to o11y-authorizor (kept as documented alternative; object-level checks remain solely in o11y-authorizor)
* Timeline/ownership for external PAP and tenant-customizable policies
* Migration sequencing of lokiproxy vs. new traffic through o11y-authorizor

## References

* Related: [ODH-ADR-MS-0009 - MaaS Usage Dashboard Authentication, Authorization, and Data Scoping](../model-serving/ODH-ADR-MS-0009-maas-usage-dashboard-oidc-authorization-and-data-scoping.md)
* [OWASP Authorization Patterns Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Patterns_Cheat_Sheet.html)
* [Observability authorization design (Miro board: gateway authZ flow, option matrix, work breakdown)](https://miro.com/app/board/uXjVEELa5cI=)
* [models-as-a-service: maas-api/internal/lokiproxy/handler.go](https://github.com/opendatahub-io/models-as-a-service/blob/main/maas-api/internal/lokiproxy/handler.go) (matcher-enforcement pattern generalized here)
* [models-as-a-service: usage-logs rewriter.py](https://github.com/opendatahub-io/models-as-a-service/blob/main/deployment/components/observability/usage-logs/dsci-managed/proxy/rewriter.py) (python-based usage-logs proxy, also replaced)
* [odh-platform-utilities](https://github.com/opendatahub-io/odh-platform-utilities/) (shared identity/header, SAR checker, OPA scaffolding)

## Reviews

| Reviewed by                   | Date       | Notes |
| ----------------------------- | ---------  | ----- |
| TBD                           | TBD        | TBD   |
