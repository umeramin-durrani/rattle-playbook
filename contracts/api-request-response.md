---
title: API Request-Response
domain: API
status: illustrative
keywords: [rattle, contracts, API, schema, versioning]
---
# API Request-Response
> Status: **Illustrative** — contract sketch for learning/spec work, not compiled or verified in Rattle. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief) — scenario, hidden failure

A client sends a GET to `/v2/users/{id}`. The server returns HTTP 200. The body is empty. The client crashes on `.name` access. Your monitoring shows 200s everywhere. The failure is silent until someone reports missing data.

Hidden failure: a 200 response with a body that doesn't match the declared schema. Partial success dressed as full success. Version mismatch where the server returns v1 shape for a v2 request.

## Acceptance criteria — numbered testable rules

1. Every 200 response body conforms to the schema for the requested API version.
2. Every error response (4xx, 5xx) returns a consistent error shape regardless of endpoint.
3. No response contains a mixture of v1 and v2 fields.
4. A request without a version header receives a deterministic fallback or a 400 — never a guess.
5. Partial success (some items processed, some failed) is never returned as 200 OK.

## Contract sketch — illustrative pseudocode in Rattle style

```rust
// File: api/response.rt
requires
    req.version in known_versions,
    req.endpoint.has_schema(req.version)
ensures
    match result.status {
        Status.Ok => result.body.shape == schema.shape_for(req.version),
        Status.Err(e) => e.shape == ErrorShape.standard,
        _ => result.body.version == req.version,
    }
```

**Notes:** `requires` gates on version presence and schema existence. `ensures` covers every status branch — 200s match the versioned schema, errors always return the standard error shape. No happy-path-only logic.

## What this proves

This is an **every-case** contract. The prover must show that no input can produce a mismatched response. If your tests only cover three endpoints with two versions, you have examples, not proof. A dependency-typed prover checks all possible inputs against all possible schemas.

## Failure story

**Illustrative scenario.** A payment API returned 200 with an empty `transactions` array for a period of 47 minutes after a partial deploy. The frontend displayed "no transactions" instead of an error. Customers thought their money vanished. A response-shape contract catches this at compile time — the schema declares `transactions` as non-empty-optional, not nullable-empty.

## Honest limits

- This contract does not verify that the *values* in the response are correct, only that the *shape* matches.
- It does not test latency, timeout behavior, or retry idempotency.
- It does not cover WebSocket or streaming response patterns.
- Schema evolution (deprecated fields) requires separate version-diff contracts.

## Related templates

- [rate-limiting](rate-limiting.md) — clients hitting 200s faster than expected
- [auth-and-sessions](auth-and-sessions.md) — versioned auth headers in requests
- [data-pipeline-invariants](data-pipeline-invariants.md) — validating data received from APIs
