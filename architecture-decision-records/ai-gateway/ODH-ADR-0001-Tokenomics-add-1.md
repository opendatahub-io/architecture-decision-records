# ODH-ADR-0001-Tokenomics Addendum 1: Per-User Allocation and Subscription Subjects

|                |            |
| -------------- | ---------- |
| Date           | 2026-12-16 |
| Scope          | AI Gateway Tokenomics |
| Status         | Approved |
| Authors        | Marius Danciu |
| Parent ADR     | [ODH-ADR-0001-Tokenomics](ODH-ADR-0001-Tokenomics.md) |
| Supersedes     | N/A |
| Superseded by: | N/A |
| Tickets        | |
| Other docs:    | none |

## What

This addendum introduces a per-user allocation mode for BudgetPolicy, allowing each user to get their own individual balance counter instead of sharing a single pool with all other subjects in the policy. It also adds `subscription` as a BudgetPolicy subject kind, so a budget can target the subscription identity MaaS already resolves for a request.

## Why

The shared budget model in ODH-ADR-0001 covers the common case where a team or organization draws from a single pool. However, customers also need per-member enforcement — giving each user their own individual cap under a group or organization policy. This restores the per-member enforcement capability from the v1 quota model (MaaSSubscription) while preserving shared budgets as the default.

MaaS is subscription-based: an API key is bound to exactly one subscription at mint time, and every request resolves to exactly one subscription. Group subjects have no such cardinality guarantee. A user may belong to several groups, and every matching group policy charges under the parent ADR's charge-all rule. If Alice belongs to both `data-science` and `ml-platform`, and both groups have shared budgets, every inference she makes drains both budgets and is attributed to both groups. That is surprising for cost attribution and can look like double charging across groups for a single call. A subscription subject gives one stable budget owner per request.

## Changes to the Parent ADR

### BudgetPolicy: `options` Field

A new optional `options` field is added to BudgetPolicy, stored as a JSONB column on `budget_policies`. It holds a `PolicyOptions` object that currently supports only `allocation`, but the JSONB structure allows future knobs to be added without schema migrations.

| Field | Type | Description |
|---|---|---|
| `options` | optional | Extensible policy settings stored as JSONB. Currently supports `allocation` (see below) |

When `options` is `NULL` or `allocation` is absent, the policy defaults to `"shared"`.

### Per-User Allocation

By default, all subjects sharing a BudgetPolicy draw from a single shared balance counter (`ai-metering:{tenant}:balance:{budget_id}`). This is the `"shared"` allocation mode. When a policy sets `options.allocation` to `"user"`, each user gets their own individual balance counter keyed as `ai-metering:{tenant}:balance:{budget_id}:user:{user}`. The budget's `limit` applies individually per user.

| Allocation | Balance key | Behavior |
|---|---|---|
| `shared` (default) | `ai-metering:{tenant}:balance:{budget_id}` | One pool for all subjects — the existing behavior |
| `user` | `ai-metering:{tenant}:balance:{budget_id}:user:{user}` | Each user gets their own counter; the budget's `limit` applies individually per user |

The `user:` qualifier in the key makes the namespace extensible for future scoping dimensions (e.g., `group:`, `team:`) without ambiguity.

### End-to-End Flow

- **Ingest:** When a usage event arrives and the matched policy has `"user"` allocation, the Metering Service decrements the per-user balance key instead of the shared key.
- **Flag recompute:** When a policy has `"user"` allocation, the Metering Service derives the admission state from the per-user balance and writes it to the **user flag** (`admit:user:{user}:{resource_hash}`), not to the group, organization, or tenant flag the policy's subject kind would normally target. This is what allows Alice to be denied while Bob retains capacity under the same group policy — each user's per-user balance produces an independent user-level flag. Shared-allocation policies continue to write flags at their natural identity level (group, org, tenant) as described in the parent ADR. The most-restrictive-wins fold still applies across all flag levels — if any applicable flag (whether from a shared or per-user policy) is `deny`, the user is denied.
- **Renewal and reconcile:** The Metering Service rebuilds per-user balance keys by iterating the distinct users found in the charge ledger (`ListChargeTargets`) and summing each user's individual spend.
- **Admission crate:** No contract change. The crate reads admission flags (`admit:{kind}:{name}:{hash}`), not balance keys. Per-user allocation changes which balance key the Metering Service reads when deriving the flag, and subscription subjects add a kind to the same flag schema; the crate's read shape is unchanged.

### Allocation Behavior per Subject Kind

| Subject kind | `allocation: "user"` effect |
|---|---|
| `tenant` | Every user in the tenant gets their own individual counter |
| `organization` | Every user in that organization gets their own counter |
| `group` | Every user in that group gets their own counter |
| `subscription` | Every user requesting through that subscription gets their own counter; the subscription is the eligibility predicate, not the counter owner |
| `user` | Each named user gets their own counter. When the policy lists a single user subject this is effectively a no-op (the balance is already per-user). When the policy lists multiple user subjects that would otherwise share one balance, per-user allocation gives each their own individual cap |

Per-user allocation is most naturally used at the group or organization level, where a budget gives each member their own individual cap. Using it at the tenant level is possible but means every user in the tenant gets an independent balance — which may be the desired behavior for flat per-user quotas. When a tenant-level per-user policy and a group-level per-user policy both apply to the same user (with different budgets), the most-restrictive-wins rule applies across all applicable balances. A subscription subject behaves the same way: under `allocation: "user"` it selects eligible requests, and each user's counter is independent.

**Prerequisite: user identity collection.** Per-user allocation requires user identity collection to be enabled. The per-user balance keys, flag writes, and ledger rebuild all depend on the user field being present in usage events. The Metering Service must reject a BudgetPolicy with `options.allocation = "user"` when user identity collection is disabled for the tenant.

### Subscription as a Subject Kind

`BudgetPolicy.subjects[].kind` gains one value: `subscription`. Its `name` is the subscription identifier maas-api reports for the request. The `subjects` column is JSONB, so the new kind needs no schema migration.

**Identity.** The identity object gains an optional subscription identifier from the subscription metadata the MaaS auth filter resolves for the request — the existing `x-maas-subscription` value reported by maas-api. Praxis consumes this exactly as it consumes the tenant identity and performs no Kubernetes lookup. For an API key the value comes from the key's bound subscription; a client-supplied copy does not override it, the same rule that applies to the other identity headers.

**Note — subscription identifier.** The exact identifier shape is not settled here. It should be based on information maas-api reports for the selected subscription (subscription name plus tenant), not on the Kubernetes object name directly. We may want subscriptions to expose a stable UID for this reference. The name above is therefore provisional: the subject and flag key should use whatever canonical subscription identifier maas-api reports.

**Matching and flags.** A shared policy with a subscription subject writes a subscription admission flag:

```
ai-metering:{tenant}:admit:subscription:{name}:{resource_hash}
```

The crate reads that flag when the identity carries a subscription and folds it most restrictively with the user, group, organization, and tenant flags. An absent flag contributes nothing. Under `allocation: "user"`, the subscription is an eligibility predicate and only the per-user flag is written, exactly as for the other subject kinds.

**Example.** Two shared group budgets charge twice for Alice's single call; one shared subscription budget charges once:

```
ai-metering:acme-corp:balance:budget-data-science
ai-metering:acme-corp:balance:budget-ml-platform
ai-metering:acme-corp:balance:budget-gold
```

Alice's API key is bound to `gold`, so every request through that key resolves to `gold` and charges only the `gold` budget.

**Non-goals.** This does not tie budgets to the `MaaSSubscription` CR. The Metering Service does not read `MaaSSubscription.spec` and does not look up the object; it only matches the subscription identity passed on the request, retrievable from a trusted header, in the same way the tenant flow works. Subscription authorization, selection, and token rate limiting remain MaaS concerns.

### Redis Operations (amended)

The Account and Renew operations from the parent ADR are extended:

- **Account (Metering Service, per event):** `DECRBY {tenant}:balance:{budget_id} <actual_bu_cost>` (shared allocation) or `DECRBY {tenant}:balance:{budget_id}:user:{user} <actual_bu_cost>` (per-user allocation) followed by `SET` on the flags that changed. The balance may go negative (overage). For per-user allocation, the Metering Service initializes a new user's balance key to the budget limit before the first decrement (e.g., `SET NX {tenant}:balance:{budget_id}:user:{user} <limit>` followed by `DECRBY`, or an equivalent atomic operation). This ensures the first charge decrements from the limit, not from zero.
- **Renew (Metering Service, per period):** `SET {tenant}:balance:{budget_id} <new_balance>` — set balance to `limit`, or to `limit - previous_overage` when `deduct_overage` is enabled on the policy. For per-user allocation, each user's key is renewed individually by rebuilding from the ledger.

### Redis Key Pattern (new)

| Key pattern | Type | Description |
|---|---|---|
| `ai-metering:{tenant}:balance:{budget_id}:user:{user}` | integer | Current BU balance for a per-user-allocation budget, scoped to one user. Same lifecycle as the shared balance key but tracked individually |

### Example: Per-User Balance Keys

```
# Per-user balance keys (when a policy has options.allocation = "user"):
ai-metering:acme-corp:balance:budget-team:user:alice    → 8200     # alice's individual balance
ai-metering:acme-corp:balance:budget-team:user:bob      → 3100     # bob's individual balance
```

### Postgres Schema (amended)

The `budget_policies` table gains one column:

| Column | Type | Description |
|---|---|---|
| `options` | jsonb | Extensible policy settings. Currently holds `allocation` (`"shared"` or `"user"`). Nullable — `NULL` means all defaults (shared allocation) |
