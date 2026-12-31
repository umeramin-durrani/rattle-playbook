---
title: Password Reset
domain: identity
status: illustrative
keywords: [rattle, contracts, password reset, tokens, expiry, single use]
---
# Password Reset
> Status: **Illustrative.** A sketch for learning and spec work. Not proved. See [honest limits](../start-here/honest-limits.md).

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

## Contract sketch

> **Sketch only.** There is no function body here, so nothing is proved. The notation follows the [official guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md). `×` means "and", `⊎` means "or", `→` means "implies", `≡` means "equals", `≢` means "is not equal to" and `⊥` means "impossible".

```rattle
#[derive(Drop)]
pub struct ResetToken {
    account: u32,
    expires_at: u64,
    is_used: bool,
}

pub fn redeem(token: &mut ResetToken, account: u32, clock: u64) -> bool
    ensures fresh { result ≡ true → (token.old.is_used ≡ false × clock < token.old.expires_at) }
    ensures right_account { result ≡ true → account ≡ token.old.account }
    ensures spent { result ≡ true → token.new.is_used ≡ true }
    ensures refused { result ≡ false → token.new.is_used ≡ token.old.is_used }
    ensures reason { result ≡ false → (token.old.is_used ≡ true ⊎ token.old.expires_at ≤ clock ⊎ account ≢ token.old.account) }
    ensures same_token { token.new.account ≡ token.old.account × token.new.expires_at ≡ token.old.expires_at }
{
    // body not written
}
```

## What the real rule needs

- **Stored state:** the token with its account, expiry time and used mark. A list of the account's other tokens and sessions, if those must stop working too.
- **Atomic step:** mark the token used and change the password in one transaction. Two requests with the same token must not both read it as unused.

## What this sketch aims at, and what it does not

**If someone wrote the body and proved it, this code would promise:** a yes means the token was unused, not expired and issued for this account, and that it is used now. A no means one of those was false, and it does not use the token up.

**It would still not promise:** that older links and open sessions are closed. That is a second step with its own contract. It also says nothing about how hard the token is to guess.

## Failure story (made up, not a real company)

A support agent forwards a customer's reset email to a shared inbox to "help them faster". The customer resets their password and moves on. Months later, anyone with access to that shared inbox clicks the link and takes the account. Single use would have made the forwarded copy worthless the moment the customer finished.

## Honest limits

This sketch says nothing about how the token is generated, how it is stored, or how the email is delivered. A guessable token or a token stored in plain text breaks everything above it. It also does not cover rate limiting on the request form — see the rate-limiting template for that half.

## Related templates

- [Auth and sessions](auth-and-sessions.md)
- [Rate limiting](rate-limiting.md)
- [Permissions and roles](permissions-and-roles.md)
