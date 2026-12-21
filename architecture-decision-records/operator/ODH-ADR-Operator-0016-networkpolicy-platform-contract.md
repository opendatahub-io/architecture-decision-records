# RHOAI Module NetworkPolicy Platform Contract

|                |            |
| -------------- | ---------- |
| Date           | 2026-09-29 |
| Scope          | Open Data Hub Operator and integrated RHOAI modules |
| Status         | Accepted |
| Authors        | [Davide Bianchi](@davidebianchi) |
| Supersedes     | N/A |
| Superseded by: | N/A |
| Tickets        | [RHOAIENG-90747](https://issues.redhat.com/browse/RHOAIENG-90747) |
| Other docs:    | N/A |

## What

This ADR defines the NetworkPolicy platform contract between `opendatahub-operator`, RHOAI module operators, and components. It separates policies delivered with a module operator bundle from policies created for module-managed operands, and assigns one lifecycle manager to each class.

The contract defines required policy manifests, selector ownership, reconciliation behavior, RBAC, validation, and the boundary of platform support. The terms MUST, MUST NOT, SHOULD, and MAY are normative.

## Why

RHOAI modules need predictable, least-privilege network isolation. Module operators and their operands have different deployment lifecycles, so a single NetworkPolicy management model creates ambiguity and can cause competing reconcilers or premature cleanup.

The platform must guarantee that module-bundle policies are deployed and cleaned up with the operator bundle. Each module operator must remain responsible for policies covering its own operands, where it has the required lifecycle and endpoint context.

This contract also establishes a baseline for complying with applicable OCP 5 NetworkPolicy requirements and network-security guidance, while remaining usable on generic Kubernetes and other supported OpenShift releases.

## Goals

- Define a clear ownership and lifecycle boundary for module-bundle and operand policies.
- Require least-privilege ingress for module operators and exposed operands.
- Require explicit egress behavior for every covered workload while permitting explicit allow-all egress.
- Ensure operand policies are declaratively reconciled and recreated after deletion.
- Make NetworkPolicy RBAC part of every module's deployment contract.
- Define bundle and runtime validation responsibilities.

## Non-Goals

- Define one identical ingress rule set for every module.
- Require `opendatahub-operator` to create or reconcile operand policies.
- Permit namespace-wide or unowned allow-all ingress policies as a substitute for a component-owned policy. Workload-scoped compatibility policies are described below.
- Require restrictive egress for every component; explicit allow-all egress remains permitted.
- Define a shared API or Custom Resource for NetworkPolicy configuration.
- Define the multi-tenancy security model; the multi-tenancy ADR owns tenant identity and namespace membership. Component controllers MAY use protected platform tenant identity in policy selectors when available, but MUST NOT infer or change tenant membership.
- Define controls for secondary networks, host networking, or application-layer authorization.
- Define or modify labels on workloads not owned by the component.

## How

### Policy classes and ownership

The contract defines two policy classes:

| Policy class | Target | Accountable team | Declared by | Lifecycle manager |
| --- | --- | --- | --- | --- |
| Module-bundle policy | Module operator pods, including metrics or webhook endpoints | Component team | Module Helm chart or Kustomize bundle | `opendatahub-operator` through normal module deployment and cleanup |
| Operand policy | Module-managed operand pods and services | Component team | Module or component controller reconciliation | Responsible module or component controller |

Accountability remains with the component team in both cases. Lifecycle management describes which controller applies and removes the Kubernetes object; it does not transfer policy design responsibility.

### Module-bundle policies

Every module Helm chart or Kustomize bundle MUST contain one or more `networking.k8s.io/v1` `NetworkPolicy` objects for its module operator. Policies MAY cover ingress, egress, or both; separate policies for each direction are permitted. Collectively, the policy set MUST:

- Be rendered by the same Helm chart or Kustomize source as the module operator.
- Render into the module operator namespace.
- Select module operator pods using specific, stable labels.
- Declare explicit `policyTypes` for the direction or directions each policy governs.
- For ingress policies, declare explicit sources and ports for every allowed path.
- Include an egress policy with explicit behavior for each module operator workload, as defined below.
- Be tested in every supported product and platform variant; evidence MUST identify tested variants and document limitations or approved exceptions.

If the module operator accepts no ingress traffic, an ingress policy MUST include `Ingress` in `policyTypes` and have no ingress rules. The egress policy MAY be a separate object or combined with the ingress policy. Policies MAY also be split by endpoint, for example separate policies for metrics and webhook traffic.

This extends the module bootstrap manifests permitted by [ODH-ADR-Operator-0012](ODH-ADR-Operator-0012-module-onboarding.md) to include `NetworkPolicy` for the module operator, not its operands.

`opendatahub-operator` installs bundle policies with the module operator resources, manages their rendered state, and removes them during module-resource cleanup. The module operator MUST NOT reconcile the same bundle policy. It may read or watch the object when required, but must not compete with the platform field manager or assign a second controller owner.

### Operand policies

Every module-managed workload that accepts traffic through a Service, webhook, sidecar, user-facing endpoint, or documented pod-to-pod listener MUST be selected by an operand NetworkPolicy controlling that ingress. A module MUST NOT rely only on a default namespace policy.

Ingress policies MUST restrict the following endpoint types to their documented peers and ports:

| Endpoint | Required ports |
| --- | --- |
| Webhook | Webhook port only |
| Metrics | Explicit metrics port(s) only |
| Gateway-routed API or user endpoint | Advertised endpoint port(s) only |
| Internal API | Declared endpoint port(s) only |

Component teams MUST define and document the concrete target selectors, allowed source peers, and ports for each exposed endpoint. The target `spec.podSelector` MUST use stable labels applied to workloads owned by the component. Source selectors for pod-based callers MUST use stable labels owned by the calling service. A namespace-only peer is permitted when that namespace is dedicated to the approved caller and the broader access is documented. A CIDR peer is permitted only when the component verifies that it represents the actual traffic source in its supported deployment configuration. This ADR does not define a shared mapping for gateway or API-server peers. Placeholders and unresolved source identities are non-compliant.

Webhook policies MUST restrict enforceable ingress to the documented API-server path and webhook port. When API-server traffic is node-sourced or otherwise bypasses NetworkPolicy, the component MUST document the limitation and its complementary protection; it MUST NOT add a broad ingress rule to compensate. Controllers MUST NOT derive selectors from currently running pods or add labels to workloads they do not own.

Static operand policies placed only in a platform Kustomize overlay or Helm chart do not satisfy this contract. Modules using [ODH Platform Utilities](https://github.com/opendatahub-io/odh-platform-utilities) SHOULD use its deploy, dynamic ownership, and garbage-collection actions to implement the reconciliation and lifecycle requirements below.

The following controller-runtime snippets are illustrative. They explain the required ownership and watch semantics but do not prescribe controller setup when the shared framework provides equivalent behavior. For example, a controller responsible for the operand lifecycle could register an ownership watch with:

```go
return ctrl.NewControllerManagedBy(mgr).
    For(&Operand{}).
    Owns(&networkingv1.NetworkPolicy{}).
    Complete(r)
```

`Owns` configures the watch but does not establish the Kubernetes owner reference. When the operand can be a valid owner of the namespaced policy, equivalent low-level controller-runtime code sets that reference before creating or applying the policy and propagates any error:

```go
if err := controllerutil.SetControllerReference(operand, policy, r.Scheme); err != nil {
    return ctrl.Result{}, err
}
```

If a valid owner reference cannot be used, such as when owner and policy scopes differ, the controller MUST use an explicit watch mapping and MUST delete the policy during operand cleanup. In either case, policy deletion MUST enqueue reconciliation.

During normal operand reconciliation, the responsible module or component controller MUST:

- Create policies.
- Recreate policies after accidental deletion.
- Update policies when desired configuration changes.
- Delete policies when the owning operand is removed or disabled.
- Use declarative apply semantics so manual changes do not permanently diverge from desired state.

The operand policy lifecycle MUST follow the operand lifecycle. The platform MUST NOT create, update, or garbage-collect operand policies.

> **Note:** This contract covers traffic on the primary Kubernetes pod network.
> Components using secondary network attachments, such as SR-IOV,
> RDMA/RoCE, or Ray Clusters configured on a secondary interface, MUST document and test
> applicable network-specific controls. Standard `NetworkPolicy` coverage MUST
> NOT be assumed for that traffic.

### User-facing operands

User-facing operands are included in the operand-policy contract. The fact that a user creates the operand does not make the user responsible for its NetworkPolicy.

The component controller responsible for integrating the operand's generated workloads and platform networking MUST create and reconcile their NetworkPolicies. This may be the workload controller itself, a dedicated component controller, or a companion platform-integration controller. That controller owns the policy's desired state even when another controller creates the generated Pods, Deployments, StatefulSets, or Services.

The responsible policy controller MUST have NetworkPolicy RBAC, declare ownership or an equivalent watch relationship, and make policy cleanup follow the user-facing operand lifecycle. If an upstream workload controller cannot reconcile the required policy, the RHOAI component integration controller MUST provide that reconciliation. `opendatahub-operator` MUST NOT create or reconcile operand policies.

User-facing ingress policies MUST cover endpoint paths exposed by the operand, including approved user or gateway ingress, component-to-operand traffic, and monitoring. A policy MAY select all Pods generated by one operand, including its replicas, but policies MUST NOT be shared across independently managed operands. A namespace-wide allow policy is not sufficient. For module-to-module traffic, the destination module owns ingress and the caller owns egress behavior for its workloads; ingress and egress policies MAY be separate, and neither module manages the other's policies.

### Compatibility and restrictive profiles

Every component-managed workload MUST have a NetworkPolicy that its component controller reconciles throughout the workload's lifecycle. Disabling restrictive ingress MUST NOT delete the policy. A policy is needed even when its compatibility profile permits broad traffic, because an administrator may apply a default-deny baseline to the namespace or cluster.

When restricting ingress would break supported workload behavior, a compatibility profile MAY allow traffic from any source to the selected workload. The policy MUST select only the component-owned workload with stable, non-empty labels. Components SHOULD specify the ports required by the workload; allowing all ports MUST be justified by the workload's documented behavior.

Components MUST provide a supported administrator control for choosing a more restrictive profile. Changing profiles MUST update the component-owned policy rather than remove it or stop reconciliation. The restrictive profile MUST document its permitted callers and ports and MUST be tested against the compatibility profile.

### Policy content requirements

Every module-bundle and operand policy MUST use a non-empty `spec.podSelector` targeting its workloads, including policies with no ingress or egress rules. Each policy MUST explicitly declare `policyTypes` for the direction or directions it governs. Ingress and egress MAY be handled by separate policies; a split ingress policy MUST include `Ingress`, a split egress policy MUST include `Egress`, and a combined policy MUST include both. Each workload MUST satisfy ingress requirements where it accepts traffic and the egress requirements below. Stable `app.kubernetes.io/*` or equivalent module-owned labels SHOULD be used.

Separately, `opendatahub-operator` MAY manage namespace-wide default-deny (`podSelector: {}`) in dedicated, platform-managed namespaces. It MUST first inventory all resident workloads and verify traffic in the restricted directions. Shared application namespaces MUST NOT receive these policies. This baseline does not replace workload-specific policies.

Ingress allow rules in the restrictive profile MUST contain specific sources and ports. Pod-based callers SHOULD be restricted by both namespace and pod selectors. A workload-scoped default-deny policy MAY use `ingress: []`.

In the compatibility profile described above, a rule MAY omit `from` to allow any source to the selected workload. It MUST specify ports when the required endpoints are known. Omitting `ports` to allow all ports is permitted only when the workload requires it and the reason is documented.

An empty `from` list (`from: []`) is prohibited and MUST NOT be used to express compatibility access. An empty peer (`{}`), `namespaceSelector: {}`, and universal CIDRs (`0.0.0.0/0`, `::/0`) remain prohibited. `podSelector: {}` and namespace-only peers require a documented, dedicated caller namespace.

Ingress peers SHOULD identify approved sources wherever the supported caller set can be represented. Components using a compatibility rule with unrestricted sources MUST document the supported endpoint and why narrower sources would break functionality.

### Explicit egress behavior

Every module operator and operand workload MUST be selected by at least one policy that includes `Egress` in `policyTypes` and explicitly sets `egress`. This egress policy MAY be separate from its ingress policy. An ingress-only policy MAY omit `Egress` and `egress`; it does not satisfy the workload's egress-policy requirement. Each egress policy MUST declare one of these behaviors:

- Deny all outbound traffic with `egress: []`.
- Restrict outbound traffic to documented destinations with explicit egress rules.
- Allow all outbound traffic with an explicit empty egress rule (`egress: - {}`).

Components SHOULD choose the most restrictive behavior compatible with workload requirements: use default-deny when no egress is needed, and restrict egress to documented destinations when those destinations can be represented. Allow-all egress is permitted, but SHOULD be used only when narrower rules cannot reliably support required traffic.

An egress policy MUST include `Egress` in `policyTypes` and set the `egress` field; omission is non-compliant. An allow-all egress policy MUST document that its outbound traffic is unrestricted and SHOULD document why narrower rules are impractical and any external controls relied on. For example:

```yaml
policyTypes:
- Egress
egress:
- {}
```

For restricted egress, the policy MUST select the intended workloads with meaningful, stable labels. Each restricted egress allow rule MUST contain non-empty `to` and `ports` lists and allow only documented destinations. In-cluster destinations SHOULD use stable namespace and pod selectors, while external destinations with stable address ranges MAY use the narrowest applicable CIDRs. Standard Kubernetes NetworkPolicy cannot select DNS names or reliably represent dynamically addressed services. Components that depend on such services, including external object storage or managed databases, MAY explicitly allow all egress when narrower NetworkPolicy rules cannot reliably represent required destinations; they SHOULD use separately governed network-specific controls for narrower restrictions. The NetworkPolicy egress behavior MUST still be declared.

### Controller RBAC and configuration

The module or component controller's ClusterRole or namespace-scoped Role MUST include the NetworkPolicy permissions required for its operand-policy scope. The `opendatahub-operator` ClusterRole or namespace-scoped Role MUST include the NetworkPolicy permissions required for its module-bundle policy scope:

```yaml
- apiGroups:
  - networking.k8s.io
  resources:
  - networkpolicies
  verbs:
  - create
  - delete
  - get
  - list
  - patch
  - update
  - watch
```

Module controller RBAC MUST be present in its rendered Helm or Kustomize manifests; platform operator RBAC MUST be present in its installation manifests. Platform RBAC does not replace controller RBAC. Namespace-scoped permissions SHOULD be used when policies are confined to one namespace. Each controller using cluster-scoped permissions MUST define its NetworkPolicy authority set and reject reconciliation outside it.

Modules MAY expose policy configuration without a shared CR or schema. Only principals authorized through RBAC or admission for the affected operand MAY add rules; rules affecting shared workloads or other namespaces require administrator or platform control. Controllers MUST validate added rules against this ADR's selector, ingress, and explicit egress requirements. Rules MUST extend the controller-owned baseline without disabling required ingress protection. Components SHOULD expose effective rules through administrator-visible status or audit records. Unreconciled NetworkPolicies are environmental overrides outside the component lifecycle, not substitutes for component policies.

Required ingress policy protection MUST remain enabled throughout the operand lifecycle. Components MUST NOT offer configuration that deletes a required ingress policy or stops its reconciliation.

### Lifecycle semantics

Module-bundle policies follow the module operator resource lifecycle:

1. The platform renders and applies the policy with module operator resources.
2. Platform field management and Server-Side Apply manage rendered policy changes.
3. When a module is disabled, the platform requests removal of the module CR and keeps module operator resources available until removal completes.
4. The responsible module or component controller MUST complete operand-policy cleanup or verify garbage collection before module CR removal completes.
5. After the module CR is fully removed, the platform removes rendered module resources, including bundle policies.

Operand policies follow the module CR and operand lifecycle:

1. The responsible module or component controller creates them and establishes an owner reference or explicit lifecycle mapping for the operand.
2. The responsible controller recreates them after deletion.
3. Removing an operand removes its policies through controller cleanup or verified garbage collection.
4. The platform does not delete them by rendering the module bundle.

The two lifecycle paths MUST NOT target the same NetworkPolicy object.

### Validation contract

Validation has separate bundle and runtime gates.

#### Bundle validation in `opendatahub-operator`

The platform module-manifest compliance test MUST render every registered module Helm/Kustomize source and verify:

- Every rendered module operator workload is selected by at least one bundle policy with `Ingress` in `policyTypes`.
- Each policy uses `networking.k8s.io/v1` and kind `NetworkPolicy`.
- Policy namespace matches the rendered module operator namespace.
- Each bundle policy has a non-empty `podSelector` matching its intended workloads and no unrelated workloads.
- Each policy declares `policyTypes` explicitly for the directions it governs; ingress and egress policies MAY be separate.
- Every rendered module operator workload is selected by at least one policy with `Egress` in `policyTypes` and explicit allow-all, restricted, or default-deny behavior.
- Every ingress allow rule has explicit, approved sources and ports; empty or unrestricted peers and universal CIDRs are rejected. A policy with no ingress rules is valid when its operator requires no ingress.
- No bundle policy allows ingress to an operator workload with no documented ingress endpoint.
- Rendered module-controller RBAC grants its ServiceAccount the NetworkPolicy verbs required for its operand-policy scope through the expected Role/RoleBinding or ClusterRole/ClusterRoleBinding.

This test validates the module bundle and its controller RBAC. It MUST NOT claim to validate operand coverage or module-controller ownership. Platform operator RBAC MUST be validated separately against its installation manifests and installed ServiceAccount for module-bundle policy operations.

#### Runtime validation by component teams

Component teams own runtime validation for their traffic paths and policy lifecycle. Module or component integration tests MUST verify operand policies:

- Every documented endpoint has corresponding policy coverage.
- Test evidence identifies each workload selector, Service and port, exposure path, allowed peer, and owning NetworkPolicy. Generated and user-created workloads are checked at runtime, not only from static manifests.
- All operand policy target selectors are non-empty and match the intended workloads and no unrelated pods.
- In the restrictive profile, ingress sources and ports match documented callers and endpoints, and unauthorized cross-namespace ingress is denied.
- In the compatibility profile, required traffic succeeds under the platform's default-deny baseline, and test evidence records the source and port scope that remains open.
- Changing profiles updates the existing policy without leaving the workload without required connectivity.
- Deleting a policy causes the responsible controller to recreate it.
- On required-policy creation or restoration failure, the component controller MUST report not ready or degraded on its component CR and retry recoverable errors. When a DSC manages the module, the platform MUST propagate this status to the DSC component. Status MUST clear only after the desired policy is reconciled.
- Removing an operand leaves no policy created for that operand after reconciliation and cleanup complete.
- Manual policy changes are reconciled to desired state.
- Every operand workload has at least one policy with `Egress` in `policyTypes` and explicit allow-all, restricted, or default-deny behavior; this policy MAY be separate from ingress policies. Restricted egress peers and ports match documented destinations.

Where NetworkPolicy enforcement is available, component integration tests MUST verify that approved module, gateway, monitoring, and webhook traffic continues to work in each supported profile. Components using restricted egress MUST verify that documented egress succeeds and an unapproved destination is denied. Test evidence for allow-all egress MUST record that the policy permits unrestricted outbound traffic.

Where NetworkPolicy enforcement is available, traffic-behavior tests MUST evaluate every NetworkPolicy that selects the tested pods, regardless of lifecycle owner, because NetworkPolicies are additive. Environmental overrides MUST be recorded in the test evidence. A deny-all baseline is a preferred test strategy, not a requirement; every such qualification MUST include positive and negative traffic tests.

### Platform support boundary

The platform supports this contract by:

- Rendering and applying module-bundle policies with module operator resources.
- Validating bundle-policy presence and shape during module compliance checks.
- Allowing `NetworkPolicy` as a module-bundle resource and preserving it through Helm/Kustomize rendering and deployment.
- Passing platform namespace configuration required by module policies.
- Cleaning up bundle policies with other rendered module resources.

It does not:

- Create operand policies on behalf of modules.
- Add platform ownership to operand policies.
- Use module garbage collection to delete operand policies.
- Treat one bundle policy as sufficient operand-policy compliance.

## Alternatives

### Platform manages all NetworkPolicies

Have `opendatahub-operator` create and reconcile both module-bundle and operand policies.

This centralizes validation and lifecycle handling, but the platform operator lacks complete knowledge of module-created operands, generated endpoints, and module-specific configuration. It also expands platform RBAC and creates coupling between platform and component release cycles.

### Module operators manage all NetworkPolicies

Have each module operator also manage the policy for its own operator pods.

This gives one controller all policy context for a module, but conflicts with the platform's bundle deployment and cleanup lifecycle. It can produce competing field managers and leave operator pods unprotected when the module operator is unavailable.

### Static operand policies in the module bundle

Ship operand policies with the module Helm or Kustomize source and let `opendatahub-operator` apply them.

This is simple for fixed workloads but cannot reliably follow user-created operands, generated namespaces, endpoint configuration, or operand deletion. It also gives the platform deployer lifecycle responsibility for resources whose desired state is known only to the component controller.

### Namespace-wide allow policies

Use broad namespace-level policies and rely on service authentication for finer control.

This reduces component effort but violates least privilege, permits unintended cross-component traffic, and is insufficient as a network isolation contract.

## Security and Privacy Considerations

- NetworkPolicy is defense in depth; it does not replace application authentication, authorization, or encryption.
- Explicit selectors, sources, and ports reduce unintended exposure and cross-namespace access.
- Policy changes can deny required control-plane, monitoring, or webhook traffic; component tests MUST cover approved traffic paths.
- Every module operator and operand workload has explicit egress behavior through an egress policy, which MAY be separate from ingress policies. Allow-all egress permits unrestricted outbound traffic; restricted egress rules allow only documented destinations and ports.
- NetworkPolicies are additive. A broad policy selecting the same pods can expand allowed traffic, so validation MUST evaluate the complete installed policy set.
- Compliance demonstrates component-level NetworkPolicy ownership and tested L3/L4 restrictions where NetworkPolicy enforcement is available. It does not demonstrate complete tenant isolation, application authorization, data partitioning, or encryption.
- This contract does not introduce collection or persistence of application data.

## Risks

- Incorrect selectors or platform namespace assumptions can break module availability.
- A cluster can use a CNI that does not support NetworkPolicy. Kubernetes may accept policy objects without enforcing isolation. Because the platform supports both OCP and generic Kubernetes, CNI capabilities cannot be assumed uniformly.
- Hostname-only or dynamically addressed egress destinations cannot be represented precisely by standard NetworkPolicy.
- An allow-all egress policy permits unrestricted outbound connections. Because NetworkPolicies are additive, another NetworkPolicy cannot narrow this access; only a separate network control can restrict it.
- An unrelated broad NetworkPolicy can weaken isolation because allowed traffic is the union of all policies selecting a pod.
- NetworkPolicy cannot reliably restrict traffic from a Pod's node or `hostNetwork` workloads; webhook and API-server source paths need verification for each supported platform.
- A module that omits operand reconciliation can appear compliant at bundle-render time while leaving runtime endpoints exposed.

## Stakeholder Impacts

| Group | Key Contacts | Date | Impacted? |
| --- | --- | --- | --- |
| ODH Platform / Operator | | 2026-09-09 | Yes |
| All module and component teams | | 2026-09-09 | Yes |
| Security and release engineering | | 2026-09-09 | Yes |

Component teams must add bundle policies, operand reconciliation, RBAC, and runtime tests. The platform team must run bundle compliance tests, and preserve the lifecycle boundary.

## References

- [RHOAIENG-90747](https://issues.redhat.com/browse/RHOAIENG-90747)
- [Kubernetes NetworkPolicies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [Kubernetes NetworkPolicy API](https://kubernetes.io/docs/reference/kubernetes-api/networking/network-policy-v1/)
- [ODH Platform Utilities](https://github.com/opendatahub-io/odh-platform-utilities)
- [ODH-ADR-Operator-0012: Module Onboarding](ODH-ADR-Operator-0012-module-onboarding.md)

## Reviews

| Reviewed by | Date | Notes |
| --- | --- | --- |
| | | |
