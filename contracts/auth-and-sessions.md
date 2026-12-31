---
title: Auth and Sessions
domain: Authentication
status: illustrative
keywords: [rattle, contracts, auth, sessions, tokens]
---
# Auth and Sessions
> Status: **Illustrative.** A sketch for learning and spec work. Not proved. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief)

A user logs out. Ten minutes later, their session token still opens the dashboard. A revoked refresh token is used to get a new access token. The password reset link works twice.

Hidden failure: auth checks that live in application logic instead of enforced contracts. Each endpoint team writes their own expiry check. One team forgets. Revocation isn't propagated. Tokens outlive their intended scope.

## Acceptance criteria

1. A session token past its expiry time is rejected everywhere, unconditionally.
2. Calling logout invalidates the session immediately — subsequent requests with that token fail.
3. A password reset token is single-use: after one successful reset, it cannot be reused.
4. Account lockout after N failed attempts blocks authentication even with a correct password.
5. Token revocation propagates to all active sessions before the next request is accepted.

## Contract sketch

> **Sketch only.** There is no function body here, so nothing is proved. The notation follows the [official guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md). `×` means "and", `⊎` means "or", `→` means "implies", `≡` means "equals", `≢` means "is not equal to" and `⊥` means "impossible".

```rattle
#[derive(Drop)]
pub struct Session {
    user: u32,
    expires_at: u64,
    is_revoked: bool,
}

pub fn accept(session: &Session, clock: u64) -> bool
    ensures accepted { result ≡ true → (clock < session.now.expires_at × session.now.is_revoked ≡ false) }
    ensures refused { result ≡ false → (session.now.expires_at ≤ clock ⊎ session.now.is_revoked ≡ true) }
{
    // body not written
}

pub fn log_out(session: &mut Session)
    ensures revoked { session.new.is_revoked ≡ true }
    ensures same_session { session.new.user ≡ session.old.user × session.new.expires_at ≡ session.old.expires_at }
{
    // body not written
}
```

## What the real rule needs

- **Stored state:** each session's expiry time and whether it was revoked, read from one place on every request.
- **Atomic step:** setting the revoked mark has to be visible to every server before log out answers. A cache with its own timer breaks that.

## What this sketch aims at, and what it does not

**If someone wrote the body and proved it, this code would promise:** a session that is accepted was not expired and not revoked at the clock value passed in, one that is turned away was expired or revoked, and logging out sets the revoked mark and nothing else.

**It would still not promise:** that the clock is right, that the session was read from the main store and not an old copy, or that every endpoint calls this function. Lockout needs its own counter, and reset links have [their own page](password-reset.md).

## Failure story (made up, not a real company)

A banking app allowed password reset tokens to be reused because the "used" flag was set in a separate database transaction that didn't always commit before the next request hit a different server. Three customer accounts were compromised. Marking the token used and changing the password had to be one step. They were two.

## Honest limits

- This contract does not cover timing attacks on password comparison.
- It does not enforce password complexity rules (use a separate policy contract).
- Clock skew between services is assumed minimal — a separate contract is needed for distributed timestamp consistency.
- Session binding to IP or device fingerprint is not included here.

## Related templates

- [rate-limiting](rate-limiting.md) — brute-force attempts on the login endpoint
- [permissions-and-roles](permissions-and-roles.md) — what an authenticated session is allowed to do
- [notifications](notifications.md) — alerting on suspicious auth patterns
