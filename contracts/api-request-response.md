---
title: API Request-Response
domain: API
status: illustrative
keywords: [rattle, contracts, API, schema, versioning]
---
# API Request-Response
> Status: **Illustrative.** A sketch for learning and spec work. Not proved. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief)

A client sends a GET to `/v2/users/{id}`. The server returns HTTP 200. The body is empty. The client crashes on `.name` access. Your monitoring shows 200s everywhere. The failure is silent until someone reports missing data.

Hidden failure: a 200 response with a body that doesn't match the declared schema. Partial success dressed as full success. Version mismatch where the server returns v1 shape for a v2 request.

## Acceptance criteria

1. Every 200 response body conforms to the schema for the requested API version.
2. Every error response (4xx, 5xx) returns a consistent error shape regardless of endpoint.
3. No response contains a mixture of v1 and v2 fields.
4. A request without a version header receives a deterministic fallback or a 400 — never a guess.
5. Partial success (some items processed, some failed) is never returned as 200 OK.

## Contract sketch

> **Sketch only.** There is no function body here, so nothing is proved. The notation follows the [official guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md). `×` means "and", `⊎` means "or", `→` means "implies", `≡` means "equals", `≢` means "is not equal to" and `⊥` means "impossible".

```rattle
#[derive(Drop)]
pub struct Response {
    status: u16,
    version: u8,
    has_body: bool,
}

pub fn respond(version: u8, user_found: bool) -> Response
    requires { version ≡ 1 ⊎ version ≡ 2 }
    ensures same_version { result.version ≡ version }
    ensures no_empty_success { result.status ≡ 200 → result.has_body ≡ true }
    ensures found_is_ok { user_found ≡ true → result.status ≡ 200 }
    ensures missing_is_not_ok { user_found ≡ false → result.status ≡ 404 }
{
    // body not written
}
```

## What the real rule needs

- **Stored state:** none for one reply. The list of versions you support has to live in one place.
- **Atomic step:** none for one reply.

## What this sketch aims at, and what it does not

**If someone wrote the body and proved it, this code would promise:** the reply carries the version that was asked for, a user who exists gets a 200, a 200 always comes with a body, and a missing user is a 404 and not an empty success.

**It would still not promise:** that the values in the body are right, that a proxy in front of the server keeps the reply intact, or that every other endpoint goes through this function.

## Failure story (made up, not a real company)

A payment API returned 200 with an empty `transactions` array for a period of 47 minutes after a partial deploy. The frontend displayed "no transactions" instead of an error. Customers thought their money vanished. The missing rule was simple: an empty list and an unknown answer are two different answers.

## Honest limits

- This contract does not verify that the *values* in the response are correct, only that the *shape* matches.
- It does not test latency, timeout behavior, or retry idempotency.
- It does not cover WebSocket or streaming response patterns.
- Schema evolution (deprecated fields) requires separate version-diff contracts.

## Related templates

- [rate-limiting](rate-limiting.md) — clients hitting 200s faster than expected
- [auth-and-sessions](auth-and-sessions.md) — versioned auth headers in requests
- [data-pipeline-invariants](data-pipeline-invariants.md) — validating data received from APIs
