---
title: Data Pipeline Invariants
domain: Data
status: illustrative
keywords: [rattle, contracts, data pipeline, idempotency, reconciliation]
---
# Data Pipeline Invariants
> Status: **Illustrative** — contract sketch for learning/spec work, not compiled or verified in Rattle. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief) — scenario, hidden failure

A nightly pipeline extracts from Postgres, transforms, loads into a warehouse. The run log says "success." The warehouse has 12,000 rows. The source has 15,000. Three days pass before someone notices. The missing rows are the ones with `status = 'archived'` — the filter was off by one condition.

Hidden failure: a pipeline that reports success while silently dropping rows. Re-running doesn't fix it — it duplicates what it already loaded. No alert fires because the exit code is zero.

## Acceptance criteria — numbered testable rules

1. After any pipeline run, source row count equals target row count for the declared filter scope.
2. Re-running the same pipeline with the same run ID produces no additional rows.
3. Any row in the source that matches the filter scope must appear in the target.
4. Schema drift (new column, type change) halts the pipeline and logs a structured error.
5. No row in the target exists that does not match a source row for the current window.

## Contract sketch — illustrative pseudocode in Rattle style

```rust
// File: pipeline/reconcile.rt
requires
    source.schema == target.schema,
    run_id.is_unique(),
    filter_scope.is_declared()
ensures
    source.count(filter_scope) == target.count(filter_scope),
    is_idempotent(run_id),
    target.rows.all(|r| source.contains(r, filter_scope)),
```

**Notes:** Three postconditions cover completeness, idempotency, and source-to-target containment. The `requires` block prevents the contract from operating on mismatched schemas or ambiguous scopes.

## What this proves

Row-count reconciliation is **every-case**. The prover checks that for every valid input set matching the filter scope, the output set has equal cardinality. Idempotency is also every-case — any second run with the same ID produces identical output. Without a verifier, you test this with one dataset and hope.

## Failure story

**Illustrative scenario.** An e-commerce pipeline dropped orders where `quantity = 0` because a `WHERE quantity > 0` filter was added during a "cleanup" that wasn't in the spec. Revenue reconciliation showed a gap. The contract would have required `filter_scope` to match the declared spec, and the prover would have flagged that the filter excluded a valid subset.

## Honest limits

- This contract does not verify that individual field values are correct post-transform.
- It does not detect duplicates within the source itself.
- It does not handle late-arriving data or out-of-order events.
- Row counts alone don't catch semantically wrong data (e.g., swapped column values).

## Related templates

- [api-request-response](api-request-response.md) — validating data received from external APIs
- [notifications](notifications.md) — pipeline success/failure alerts
- [inventory-and-stock](inventory-and-stock.md) — warehouse counts as pipeline output
