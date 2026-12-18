# Open Data Hub - Data Connect Hub FIPS Cryptographic Backend

|                |            |
| -------------- | ---------- |
| Date           | 2026-11-03 |
| Last updated   | 2026-12-15 |
| Scope          | Data Connect Hub Rust services |
| Status         | Approved |
| Authors        | [Loic Marchal](@loicmarchal) |
| Supersedes     | N/A |
| Superseded by: | N/A |
| Tickets        | |
| Other docs:    | ODH-ADR-0001-data-connect-hub, ODH-ADR-0002-bring-your-own-connector |

## What

Data Connect Hub's `rest-service` and `flight-service` perform their supported cryptographic operations through the Red Hat Enterprise Linux (RHEL) OpenSSL provider layer, rather than through a crypto implementation statically linked into the service binaries.

The implemented design has four parts:

1. `rustls` uses `rustls-ossl`, which routes TLS cryptography through OpenSSL.
2. SQLx, Reqwest, and related client TLS paths use `native-tls`, which is backed by system OpenSSL on RHEL.
3. S3 SigV4 SHA-256 and HMAC-SHA-256 operations use the `fips-utils` EVP bindings on the same OpenSSL context as `rustls-ossl`.
4. The service images explicitly activate the RHEL `fips` and `base` providers and set `default_properties = "fips=yes"`; the unvalidated OpenSSL `default` provider is not activated.

Both binaries dynamically link the system `libssl.so.3` and `libcrypto.so.3`. TLS remains implemented by rustls, and the gRPC stack remains tonic and Arrow Flight. No bespoke TLS transport was introduced.

Data Connect Hub itself is not a FIPS-validated module. The supported, conditional operational claim is that the exact tested service images are FIPS-ready when they run on a FIPS-enabled RHEL/OpenShift host with the documented image and environment requirements. The validated cryptographic boundary is the RHEL OpenSSL FIPS provider loaded in each service container.

## Why

Data Connect Hub must be deployable on OpenShift clusters installed in FIPS mode. A container inherits the host kernel but not the host userspace, so the kernel's `/proc/sys/crypto/fips_enabled` value cannot activate a statically linked Rust crypto implementation. Such an implementation continues to use non-approved algorithms silently, producing correct handshakes and signatures while bypassing the validated provider.

Routing application cryptography through OpenSSL also does not automatically make every context use the FIPS provider. RHEL's stock OpenSSL configuration derives the default context's FIPS behavior from the kernel flag, but `rustls-ossl` creates a private library context and does not inherit that setting. Data Connect Hub therefore points `OPENSSL_CONF` at an explicit FIPS configuration that applies to both contexts. Consequently, the startup FIPS flags report the state of the configured OpenSSL contexts; they do not report the state of the host kernel.

FIPS 140-3 validates cryptographic modules, not applications. Data Connect Hub therefore consumes Red Hat's validated module rather than claiming its own certificate. This permits a precise operational claim without misrepresenting the application's status.

## Goals

* Use the RHEL OpenSSL FIPS provider supplied by the runtime image for the supported TLS and cryptographic operations of `rest-service` and `flight-service`.
* Avoid statically linked Rust or other non-OpenSSL TLS backends and non-TLS cryptographic implementations in the production service binaries.
* Keep the existing rustls, tonic, Arrow Flight, actix-web, and connector architecture.
* Fail closed when `DCH_REQUIRE_FIPS=1` is set and either OpenSSL context or the rustls configuration cannot establish FIPS operation.
* Make the property observable through startup logs, negative tests, dynamic linkage checks, dependency-policy checks, and live TLS negotiation.
* Keep host verification separate from process verification: `/proc/sys/crypto/fips_enabled` must independently report `1` for the supported FIPS-ready deployment claim.
* Ship one build containing all built-in connectors; connector-specific incompatibilities are enforced by connector configuration or rejected at connection time rather than solved by a second image.

## Non-Goals

* Claiming that Data Connect Hub is a FIPS-validated cryptographic module.
* Claiming that the Python SDK, PostgreSQL, `kube-rbac-proxy`, external data services, or the OpenShift platform are covered by this ADR. Those components require separate deployment-specific evidence.
* Replacing the Go controller's crypto architecture. `dc-controller` is built with Go's `GOEXPERIMENT=strictfipsruntime`; its evidence path is separate.
* Supporting QUIC or HTTP/3. Data Connect Hub uses HTTP/2 and HTTP/1.1.
* Providing a blanket release claim. FIPS readiness is conditional on the exact image, host, provider package, and CMVP status, and must be demonstrated per release.

## How

### Cryptographic architecture

```text
tonic / Arrow Flight / actix-web
  -> rustls or native-tls
     -> rustls-ossl or OpenSSL bindings
        -> OpenSSL 3 provider layer
           -> RHEL FIPS provider
```

The workspace configures `rustls` and `tokio-rustls` without a compiled-in crypto backend. `rustls-ossl` supplies the process-default rustls provider. SQLx uses a pinned fork with PostgreSQL password authentication omitted; other client TLS paths use `native-tls`. Neo4j uses the published `neo4rs` 0.8.1 dependency with its default Ring backend disabled, so Bolt TLS resolves the process-default rustls provider.

`rustls-ossl` 0.0.2 and `ossl` 1.5.4 are pinned to upstream Git commit `92f3562f24c7fdf0de3d37969c6c7c5ba7aa9619`. That commit contains fixes needed with RHEL's newer `libcrypto` and frozen 3.0.7 FIPS provider: configured context RNG use, provider-capability signature selection, TLS KDF FIPS reporting, FIPS exclusion of ChaCha20, provider failure propagation, uncompressed EC key shares, and context-aware signature verification FIPS status.

### Explicit FIPS provider activation

Both service images copy `config/openssl/fips.cnf` to `/etc/pki/tls/openssl-fips.cnf` and set `OPENSSL_CONF` to that file. A supported FIPS-ready deployment also sets:

```text
OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
DCH_REQUIRE_FIPS=1
```

The configuration:

* activates only the `fips` and `base` providers;
* sets `default_properties = "fips=yes"`;
* requires TLS 1.2 or newer;
* restricts cipher suites to FIPS-compatible AES-GCM choices;
* restricts key exchange to NIST P-256, P-384, and P-521;
* enables the RHEL module's TLS 1.2 Extended Master Secret check.

The `base` provider supplies only encoders and decoders that the FIPS provider deliberately omits. The OpenSSL `default` provider is omitted because it would allow `fips=no` algorithm fetches to succeed.

### Fail-closed startup

Both services call `fips_utils::install_crypto_provider()` before accepting traffic. The implementation loads the configured OpenSSL context, obtains the `rustls-ossl` provider, replaces its key-exchange groups with the supported NIST groups, and rejects an incomplete algorithm set.

It then installs the provider as the process default and verifies:

* FIPS status of the private `rustls-ossl` OpenSSL context;
* FIPS status of the OpenSSL default context used by `native-tls`;
* rustls provider, cipher-suite, key-exchange, signature-verification, secure-random, key-provider, and configuration FIPS status.

The configuration-level probe includes Extended Master Secret, which the provider-level flag does not cover. When `DCH_REQUIRE_FIPS=1` and any required check is false, the service refuses to start.

### Connector set

The production image retains all built-in connectors:

| Connector | FIPS-mode behavior |
| --- | --- |
| PostgreSQL | TLS and optional client-certificate authentication use system OpenSSL; password authentication is rejected. |
| SQLite | Local access is supported; user-requested `random()` and `randomblob()` SQL functions are denied. |
| Elasticsearch | TLS uses system OpenSSL. |
| Milvus | TLS uses system OpenSSL. |
| Neo4j | Bolt TLS uses the process-default OpenSSL-backed rustls provider. |
| S3 | TLS and SigV4 SHA-256/HMAC use system OpenSSL. |
| URI | TLS uses system OpenSSL; no request signing is required. |

Unencrypted endpoints remain available for trusted-network compatibility, but they are not a TLS configuration and do not alter the FIPS crypto boundary.

### Verification

Implemented controls include:

* `cargo deny check` bans direct use of non-OpenSSL and pure-Rust crypto implementations and fails new dependent paths.
* The Elasticsearch FIPS build uses `cargo tree` to reject `ring` and `aws-lc-rs` in that connector's production dependency graph; release evidence repeats equivalent graph checks for every service and connector.
* `cargo test -p fips-utils` covers environment parsing, both OpenSSL context checks, SHA-256, HMAC-SHA-256, and NIST key exchange.
* `make test-fips-negative-rest` and `make test-fips-negative-flight` start release binaries with only OpenSSL's algorithm-free `base` provider; startup must fail even when `DCH_REQUIRE_FIPS=0`.
* `make test-fips-policy-rest` and `make test-fips-policy-flight` verify the configured cipher and key-exchange policy.
* Container variants run the same tests against the shipped UBI images.
* `make verify-fips-cluster` independently verifies `/proc/sys/crypto/fips_enabled` on the node, then verifies strict startup, every FIPS status flag, and REST/Flight health on the exact cluster deployment.
* Release evidence must also record image digests, package versions, the FIPS provider module version and active CMVP certificate, dynamic linkage, logs, and live TLS 1.2/1.3 negotiation using approved AES-GCM suites and NIST curves.

The negative test proves routing: cryptography correctly sent through the provider layer cannot obtain an algorithm from the base-only configuration. Functional success under that configuration would demonstrate that an operation bypassed OpenSSL and must be treated as a defect.

Upstream SQLx uses MD5 for PostgreSQL password authentication. The FIPS fork gates that path, and its `md-5` dependency, behind the non-default `postgres-password-auth` feature. Data Connect Hub enables the PostgreSQL driver with default features disabled and does not enable password authentication, so `md-5` is absent from the production dependency graph.

## Alternatives

### `aws-lc-rs`

Continue using the original statically linked provider, optionally with its FIPS feature.

**Rejected:** it bypasses the RHEL provider layer in the shipped container and would assert a third-party module rather than Red Hat's platform module. Its compiled-in backend remains reachable regardless of runtime configuration.

### `rustls-openssl`

Use the alternate OpenSSL-backed rustls provider.

**Rejected as primary:** earlier versions used legacy OpenSSL APIs for some key operations, which could execute outside the provider boundary while handshakes still succeeded. It also used process-global FIPS reporting. It remains an interface-compatible fallback if `rustls-ossl` becomes unsuitable.

### Hand-built `tokio-openssl` transport

Terminate TLS directly with OpenSSL and adapt tonic streams manually.

**Rejected:** it requires owning ALPN negotiation, connection traits, and a transport implementation across tonic releases. The provider interface removes that need while preserving rustls and tonic.

### Platform or mesh TLS termination

Move all TLS to an ingress, sidecar, or mesh.

**Rejected as primary:** it moves the compliance question to another component and requires deployment-specific infrastructure. It does not provide evidence for internal service-to-service cryptography and may leave plain HTTP when no mesh is installed.

## Security and Privacy Considerations

* Permitted wording is conditional and operational: the tested images are FIPS-ready on a FIPS-enabled RHEL/OpenShift host because their supported cryptography uses the RHEL OpenSSL FIPS provider. Data Connect Hub must not be called "FIPS validated", "FIPS compliant", or "FIPS enabled".
* The claim applies to a specific image and host, not to every deployment configuration.
* FIPS mode reduces the available algorithm set. External services that cannot negotiate an approved suite fail at connection time; this is intended.
* The OpenSSL default provider is deliberately omitted. Its presence would undermine the `fips=yes` property query by permitting non-approved fetches.
* The private `rustls-ossl` context and native-TLS default context can have different FIPS states; startup checks and release evidence must cover both.
* Extended Master Secret is mandatory for approved TLS 1.2 KDF use and is checked through the config-level rustls probe.

## Risks

* The RHEL OpenSSL provider is version-frozen independently from `libcrypto`. Every release must verify the exact runtime package, module version, and active CMVP certificate; package release numbers and library versions are not substitutes for module identity.
* `rustls-ossl` is young and currently pinned to a Git commit containing FIPS fixes. The patch must be tracked and removed only when equivalent fixes are released upstream.
* Supply-chain policy is a tripwire, not proof. It cannot detect vendored crypto, standard-library hashers, or unlisted crates. Runtime and negative tests remain release gates.
* Passing `check-payload` proves linkage but does not prove that each application context enables the FIPS provider. Runtime evidence is still required.
* The explicit image configuration can activate the FIPS provider and make every startup FIPS flag report `true` even when `/proc/sys/crypto/fips_enabled` is `0`. Those flags prove the application contexts are using the FIPS provider; they do not prove that the host kernel is in FIPS mode. `DCH_REQUIRE_FIPS=1` is therefore a process-level enforcement gate, not a host-level gate, and the separate host check is required for the supported FIPS-ready claim.
* Whole-product compliance still requires separate evidence for the controller, Python SDK, database, sidecars, and external services.
* Unencrypted connector endpoints are functionally supported but expose data in transit; they are outside the TLS-related FIPS boundary and should be restricted to trusted networks.

## Stakeholder Impacts

| Group                         | Key Contacts       | Date       | Impacted? |
| ----------------------------- | ------------------ | ---------- | --------- |
| Data Connect Hub maintainers  |                    | 2026-12-15 | Yes |
| ODH operator team             |                    | 2026-12-15 | Yes |
| Red Hat compliance            | Jean-Philippe Jung | 2026-10-13 | Yes |
| Customers deploying on FIPS clusters |             | 2026-12-15 | Yes |

## References

* ODH-ADR-0001-data-connect-hub — foundational architecture for Data Connect Hub
* ODH-ADR-0002-bring-your-own-connector — custom connector deployment model
* `config/openssl/fips.cnf` (data-connect-hub) — explicit FIPS provider and TLS policy
* `libs/fips-utils/src/lib.rs` (data-connect-hub) — provider installation and fail-closed checks
* `deny.toml` (data-connect-hub) — crypto dependency boundary
* <https://access.redhat.com/compliance/fips> — Red Hat FIPS compliance status
* <https://github.com/openshift/check-payload> — OpenShift FIPS image scanner

## Reviews

| Reviewed by        | Date       | Notes |
| ------------------ | ---------- | ----- |
|                    |            |       |
