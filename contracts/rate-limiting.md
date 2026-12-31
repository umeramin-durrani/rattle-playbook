---
title: Rate Limiting
domain: Infrastructure
status: illustrative
keywords: [rattle, contracts, rate limit, throttling, burst]
---
# Rate Limiting
> Status: **Illustrative.** A sketch for learning and spec work. Not proved. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief)

A client sends 1,000 requests in a second. The server returns 200 OK on all of them. The `X-RateLimit-Remaining` header shows negative numbers. The `Retry-After` header says "1" but the server processes the request anyway during the cooldown.

Hidden failure: rate limit state lives in a cache that expired. The limit check reads stale data. Different endpoints have different limit logic and don't share state. Burst rules allow a client to drain the quota in one millisecond.

## Acceptance criteria

1. After N requests in the window, request N+1 returns 429 regardless of endpoint.
2. `Retry-After` header reflects the actual cooldown duration — not a lie.
3. Per-user limits and per-IP limits are enforced independently when both apply.
4. A burst of requests at the boundary of the window does not carry over unused quota.
5. Exceeding the limit does not partially process the request or produce side effects.

## Contract sketch

> **Sketch only.** There is no function body here, so nothing is proved. The notation follows the [official guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md). `×` means "and", `⊎` means "or", `→` means "implies", `≡` means "equals", `≢` means "is not equal to" and `⊥` means "impossible".

```rattle
#[derive(Drop)]
pub struct Window {
    limit: u32,
    used: u32,
    ghost within: { used ≤ limit },
}

pub fn allow(window: &mut Window) -> bool
    ensures allowed { result ≡ true → window.new.used ≡ window.old.used + 1 }
    ensures denied { result ≡ false → (window.old.used ≡ window.old.limit × window.new.used ≡ window.old.used) }
    ensures same_limit { window.new.limit ≡ window.old.limit }
{
    // body not written
}
```

## What the real rule needs

- **Stored state:** a counter and a limit for each user and each window, and a second pair for each address if both limits apply.
- **Atomic step:** check and count in one step, on one shared counter. A separate counter on each server gives each server its own limit.

## What this sketch aims at, and what it does not

**If someone wrote the body and proved it, this code would promise:** a yes counts exactly one request, a no means the window was already full and changes nothing, and the count never passes the limit through this code.

**It would still not promise:** when a window resets, that the Retry-After value is honest, or that several servers share the counter.

## Failure story (made up, not a real company)

A public API had a per-user limit of 100 req/min and a per-IP limit of 1,000 req/min. The address counter was kept on each server and not in one shared place. One client with fifty accounts sent 5,000 requests a minute from one address, and no single server saw enough of them to say no. Two limits need two shared counters, and each request has to pass both.

## Honest limits

- This contract does not cover distributed limiter consistency across multiple server instances.
- It does not define what "window" means (sliding, fixed, token bucket) — that's a limiter design choice.
- It does not cover cost-based or complexity-based limits (some requests cost more than others).
- It does not handle exempt users or tiered plans without extending the limiter spec.

## Related templates

- [api-request-response](api-request-response.md) — 429 response shape must be consistent
- [auth-and-sessions](auth-and-sessions.md) — authenticated users get per-user limits
- [ai-agent-guardrails](ai-agent-guardrails.md) — agents need strict rate enforcement
