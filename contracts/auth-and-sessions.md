---
title: Auth and Sessions
domain: Authentication
status: illustrative
keywords: [rattle, contracts, auth, sessions, tokens]
---
# Auth and Sessions
> Status: **Illustrative** — contract sketch for learning/spec work, not compiled or verified in Rattle. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief) — scenario, hidden failure

A user logs out. Ten minutes later, their session token still opens the dashboard. A revoked refresh token is used to get a new access token. The password reset link works twice.

Hidden failure: auth checks that live in application logic instead of enforced contracts. Each endpoint team writes their own expiry check. One team forgets. Revocation isn't propagated. Tokens outlive their intended scope.

## Acceptance criteria — numbered testable rules

1. A session token past its expiry time is rejected everywhere, unconditionally.
2. Calling logout invalidates the session immediately — subsequent requests with that token fail.
3. A password reset token is single-use: after one successful reset, it cannot be reused.
4. Account lockout after N failed attempts blocks authentication even with a correct password.
5. Token revocation propagates to all active sessions before the next request is accepted.

## Contract sketch — illustrative pseudocode in Rattle style

```rust
// File: auth/session.rt
requires
    token.is_well_formed(),
    token.expires > token.issued  // logical minimum
ensures
    result == SessionStatus.Active implies token.expires > now,
    result == SessionStatus.Revoked implies !token.is_valid(),
```

```rust
// File: auth/reset-token.rt
requires
    reset_token.is_unused()
ensures
    result.success implies !reset_token.is_valid(),  // consumed
    !reset_token.is_valid() implies result.was_used,
```

**Notes:** The session contract ties the active/revoked result directly to the token's expiry and validity state. The reset-token contract enforces single-use by checking the token is invalid after any successful use — not just the success path.

## What this proves

Session expiry is **every-case**. The prover shows that no token with `expires <= now` can return `Active`, regardless of endpoint, race condition, or clock skew assumption. Single-use for reset tokens is **every-case**: any second call with the same token must fail. Most systems test the happy path and one expiry case. This contract checks all.

## Failure story

**Illustrative scenario.** A banking app allowed password reset tokens to be reused because the "used" flag was set in a separate database transaction that didn't always commit before the next request hit a different server. Three customer accounts were compromised. The contract above would have required the prover to show that `is_unused()` implies `!is_valid()` after any successful use — across all server instances.

## Honest limits

- This contract does not cover timing attacks on password comparison.
- It does not enforce password complexity rules (use a separate policy contract).
- Clock skew between services is assumed minimal — a separate contract is needed for distributed timestamp consistency.
- Session binding to IP or device fingerprint is not included here.

## Related templates

- [rate-limiting](rate-limiting.md) — brute-force attempts on the login endpoint
- [permissions-and-roles] — what an authenticated session is allowed to do
- [notifications](notifications.md) — alerting on suspicious auth patterns
