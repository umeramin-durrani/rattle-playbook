---
title: Permissions and Roles
domain: authz
status: illustrative
keywords: [rattle, contracts, permissions, roles, privilege-escalation]
---
# Permissions and Roles
> Status: **Illustrative** — contract sketch for learning/spec work, not compiled or verified in Rattle. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief) — scenario, hidden failure

A support agent figures out that adding `?role=admin` to a URL gives them admin panel access. A deleted user's session token still works because the token validation checks the cache and the cache still has the user. A role change from member to admin is applied in one database but the authorization middleware reads from a replica that lags by two seconds. During that window, the user has both roles active. The common thread: permissions are checked at the edge but not proven at the data layer.

## Acceptance criteria — numbered testable rules

1. Only users with the `owner` or `admin` role can perform destructive actions on a resource.
2. Role changes are logged with actor identity and timestamp before the change takes effect.
3. A deleted user cannot satisfy any permission check — their identity returns `None` or equivalent.
4. No code path allows a user to gain a role they do not currently hold without passing through an audited transition.
5. Role hierarchy is enforced transitively — admin implies member, member implies viewer, but not the reverse.

## Contract sketch — illustrative pseudocode in Rattle style

```rust
requires {
    actor: User,
    action: Action,
    resource: Resource,
}
ensures {
    authorized: action.permission in actor.roles.permissions,
    not_deleted: actor.status != Deleted,
    audited: action in (Owner | Admin) implies log_contains(actor, action),
    no_escalation: new_roles subset_of actor.current_roles union {granted_by},
}
```

```rust
requires {
    user: User,
    old_role: Role,
    new_role: Role,
    grantor: User,
}
ensures {
    grantor_authorized: Admin in grantor.roles,
    logged_before: timestamp(log_entry) < timestamp(role_change),
    not_self_promote: user != grantor implies Admin in new_role implies Admin in grantor.roles,
}
```

Plain names, no invented APIs. The `subset_of` constraint on line 5 is what prevents privilege escalation — it says the new role set must be derivable from current roles plus an explicit grant, never an arbitrary injection.

## What this proves — plain English, every-case vs examples

The contract proves that no function can authorize a user with a role they do not hold, and that every destructive action is logged before it executes. The prover reasons about all possible role values transitively, not just the ones in test fixtures. If a new developer adds an `Admin` constant and forgets to add it to the role hierarchy proof, the compiler flags the missing proof obligation. Examples catch copy-paste errors. The contract catches structural violations of the authorization model.

## Failure story — illustrative scenario, not a real company claim

A health-tech startup had a role called `beta_tester` that was not part of the formal hierarchy but checked in middleware with a string comparison. A QA engineer noticed `beta_tester` matched the substring check for `admin_tester` — a role that had full admin permissions. They accessed patient records for six days before an audit caught it. The substring logic was in three places. A Rattle contract with a formal role lattice would have made the substring comparison a type mismatch at compile time.

## Honest limits — what contract does not cover

This template does not cover attribute-based access control (ABAC), time-bounded roles (elevated access that auto-expires), delegation chains where A acts on behalf of B, or multi-tenant isolation where the same role in two tenants has different effective permissions. Session replay and token replay attacks are not modeled — the contract checks current role state, not session freshness. Cross-service authorization where each service maintains its own role cache is only as strong as the weakest sync guarantee.

## Related templates

- [Auth and Sessions](./auth-and-sessions.md) — session lifecycle and token validation
- [AI Agent Guardrails](./ai-agent-guardrails.md) — what roles an automated agent may assume
- [File Upload](./file-upload.md) — upload access controlled by role membership
