---
title: Password Reset
domain: identity
status: illustrative
keywords: [rattle, contracts, password reset, tokens, expiry, single use]
---
# Password Reset
> Status: **Illustrative** — contract sketch for learning/spec work, not compiled or verified in Rattle. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief)

A user clicks "forgot password", gets a reset link, and sets a new password. A week later someone finds that same link in an old forwarded email and uses it again. Or the link never expires, so a leaked inbox from last year is still a working key today.

The promise is simple. A reset link works once, for a short window, for the account it was issued to — and after a successful reset, every older link and session for that account stops working.

## Acceptance criteria

1. Each reset token is single use. The moment a reset succeeds, that token can never be used again.
2. Each token expires at a stated time. An expired token changes nothing, no matter who presents it.
3. Requesting a new reset link invalidates every earlier unused link for the same account.
4. A token only ever resets the account it was issued for. It cannot be pointed at a different account.
5. After a successful reset, existing sessions for that account are revoked, so a stolen session does not survive the password change.
6. The "if this email exists, we sent a link" response is identical whether or not the account exists, so the form cannot be used to check who has an account.

## Contract sketch — illustrative pseudocode in Rattle style

```rust
requires {
    token.was_issued_for(account),
    token.unused,
    now < token.expires_at,
}
ensures {
    result.password_changed_for == account,
    token.used,
    account.other_reset_tokens.all_invalid,
    account.sessions.all_revoked,
}
```

And the rejection side matters just as much: if the token is used, expired, or issued for someone else, the ensured result is that no password changes at all.

## What this proves, in plain English

There is no path where an old link quietly works a second time, and no path where resetting your password leaves an attacker's existing session alive. The two failures people actually get hurt by — link reuse and surviving sessions — are closed by the contract, not by someone remembering to add a check.

## Failure story

A support agent forwards a customer's reset email to a shared inbox to "help them faster". The customer resets their password and moves on. Months later, anyone with access to that shared inbox clicks the link and takes the account. Single use would have made the forwarded copy worthless the moment the customer finished.

## Honest limits

This sketch says nothing about how the token is generated, how it is stored, or how the email is delivered. A guessable token or a token stored in plain text breaks everything above it. It also does not cover rate limiting on the request form — see the rate-limiting template for that half.

## Related templates

- [Auth and sessions](auth-and-sessions.md)
- [Rate limiting](rate-limiting.md)
- [Permissions and roles](permissions-and-roles.md)
