---
title: Rate Limiting
domain: Infrastructure
status: illustrative
keywords: [rattle, contracts, rate limit, throttling, burst]
---
# Rate Limiting
> Status: **Illustrative** — contract sketch for learning/spec work, not compiled or verified in Rattle. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief) — scenario, hidden failure

A client sends 1,000 requests in a second. The server returns 200 OK on all of them. The `X-RateLimit-Remaining` header shows negative numbers. The `Retry-After` header says "1" but the server processes the request anyway during the cooldown.

Hidden failure: rate limit state lives in a cache that expired. The limit check reads stale data. Different endpoints have different limit logic and don't share state. Burst rules allow a client to drain the quota in one millisecond.

## Acceptance criteria — numbered testable rules

1. After N requests in the window, request N+1 returns 429 regardless of endpoint.
2. `Retry-After` header reflects the actual cooldown duration — not a lie.
3. Per-user limits and per-IP limits are enforced independently when both apply.
4. A burst of requests at the boundary of the window does not carry over unused quota.
5. Exceeding the limit does not partially process the request or produce side effects.

## Contract sketch — illustrative pseudocode in Rattle style

```rust
// File: ratelimit/check.rt
requires
    limiter.is_initialized(),
    req.user.is_known() || req.ip.is_known()
ensures
    result == LimitResult.Allowed implies
        limiter.remaining(req) > 0,
    result == LimitResult.Denied implies
        response.retry_after == limiter.cooldown(req),
        !request.processed,  // no side effects
```

**Notes:** The postcondition ties the allowed/denied result to the actual remaining count and the retry-after header value. Side-effect freedom on denial is explicit. Burst behavior is a property of the limiter implementation, declared in `limiter.cooldown`.

## What this proves

This is an **every-case** contract. The prover checks that for any request sequence, the limiter's remaining count never goes negative and denial never produces side effects. Most rate limit testing validates the happy path with one client. This contract requires the prover to consider all interleavings of user and IP counters.

## Failure story

**Illustrative scenario.** A public API had a per-user limit of 100 req/min and a per-IP limit of 1,000 req/min. A single user behind a NAT IP could use 100 * 50 accounts = 5,000 req/min from one IP. The IP limit was never hit because the per-user limit returned 429 first, and the client rotated accounts. The contract above enforces both limits independently — the prover must show that violating either one returns 429.

## Honest limits

- This contract does not cover distributed limiter consistency across multiple server instances.
- It does not define what "window" means (sliding, fixed, token bucket) — that's a limiter design choice.
- It does not cover cost-based or complexity-based limits (some requests cost more than others).
- It does not handle exempt users or tiered plans without extending the limiter spec.

## Related templates

- [api-request-response](api-request-response.md) — 429 response shape must be consistent
- [auth-and-sessions](auth-and-sessions.md) — authenticated users get per-user limits
- [ai-agent-guardrails] — agents need strict rate enforcement
