---
title: Permissions and Roles
domain: authz
status: illustrative
keywords: [rattle, contracts, permissions, roles, privilege-escalation]
---
# Permissions and Roles
> Status: **Illustrative.** A sketch for learning and spec work. Not proved. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief)

A support agent figures out that adding `?role=admin` to a URL gives them admin panel access. A deleted user's session token still works because the token validation checks the cache and the cache still has the user. A role change from member to admin is applied in one database but the authorization middleware reads from a replica that lags by two seconds. During that window, the user has both roles active. The common thread: permissions are checked at the edge and not where the data lives.

## Acceptance criteria

1. Only users with the `owner` or `admin` role can perform destructive actions on a resource.
2. Role changes are logged with actor identity and timestamp before the change takes effect.
3. A deleted user cannot satisfy any permission check — their identity returns `None` or equivalent.
4. No code path allows a user to gain a role they do not currently hold without passing through an audited transition.
5. Role hierarchy is enforced transitively — admin implies member, member implies viewer, but not the reverse.

## Contract sketch

> **Sketch only.** There is no function body here, so nothing is proved. The notation follows the [official guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md). `×` means "and", `⊎` means "or", `→` means "implies", `≡` means "equals", `≢` means "is not equal to" and `⊥` means "impossible".

```rattle
#[derive(Drop)]
pub enum Role {
    Viewer,
    Member,
    Admin,
}

#[derive(Drop)]
pub struct User {
    role: Role,
    is_deleted: bool,
}

pub fn change_role(actor: &User, target: &mut User, new_role: Role) -> bool
    ensures changed { result ≡ true → (actor.now.role ≡ types.Admin × actor.now.is_deleted ≡ false × target.new.role ≡ new_role) }
    ensures refused { result ≡ false → ((actor.now.role ≢ types.Admin ⊎ actor.now.is_deleted ≡ true) × target.new ≡ target.old) }
    ensures same_account { target.new.is_deleted ≡ target.old.is_deleted }
{
    // body not written
}
```

## What the real rule needs

- **Stored state:** each user's current role and whether the account is deleted, read from the main copy and not from a cache that may be behind. An audit list if role changes must be logged.
- **Atomic step:** check the actor, change the role and write the log entry together.

## What this sketch aims at, and what it does not

**If someone wrote the body and proved it, this code would promise:** a role change that says yes was asked for by an admin whose account is not deleted, and one that says no had a reason, the actor was not an admin or was deleted, and left the target alone. A role change never brings back a deleted account.

**It would still not promise:** that every other function checks roles too, that the actor passed in is really the person at the keyboard, or that a cached copy elsewhere is up to date.

## Failure story (made up, not a real company)

A health-tech startup had a role called `beta_tester` that was not part of the formal hierarchy but checked in middleware with a string comparison. A QA engineer noticed `beta_tester` matched the substring check for `admin_tester` — a role that had full admin permissions. They accessed patient records for six days before an audit caught it. The substring logic was in three places. Comparing roles as named values, not as pieces of text, would have removed that mix up. Many languages can do that today.

## Honest limits

This template does not cover attribute-based access control (ABAC), time-bounded roles (elevated access that auto-expires), delegation chains where A acts on behalf of B, or multi-tenant isolation where the same role in two tenants has different effective permissions. Session replay and token replay attacks are not modeled — the contract checks current role state, not session freshness. Cross-service authorization where each service maintains its own role cache is only as strong as the weakest sync guarantee.

## Related templates

- [Auth and Sessions](./auth-and-sessions.md) — session lifecycle and token validation
- [AI Agent Guardrails](./ai-agent-guardrails.md) — what roles an automated agent may assume
- [File Upload](./file-upload.md) — upload access controlled by role membership
