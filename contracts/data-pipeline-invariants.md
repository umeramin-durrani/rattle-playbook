---
title: Data Pipeline Invariants
domain: Data
status: illustrative
keywords: [rattle, contracts, data pipeline, idempotency, reconciliation]
---
# Data Pipeline Invariants
> Status: **Illustrative.** A sketch for learning and spec work. Not proved. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief)

A nightly pipeline extracts from Postgres, transforms, loads into a warehouse. The run log says "success." The warehouse has 12,000 rows. The source has 15,000. Three days pass before someone notices. The missing rows are the ones with `status = 'archived'` — the filter was off by one condition.

Hidden failure: a pipeline that reports success while silently dropping rows. Re-running doesn't fix it — it duplicates what it already loaded. No alert fires because the exit code is zero.

## Acceptance criteria

1. After any pipeline run, source row count equals target row count for the declared filter scope.
2. Re-running the same pipeline with the same run ID produces no additional rows.
3. Any row in the source that matches the filter scope must appear in the target.
4. Schema drift (new column, type change) halts the pipeline and logs a structured error.
5. No row in the target exists that does not match a source row for the current window.

## Contract sketch

> **Sketch only.** There is no function body here, so nothing is proved. The notation follows the [official guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md). `×` means "and", `⊎` means "or", `→` means "implies", `≡` means "equals", `≢` means "is not equal to" and `⊥` means "impossible".

```rattle
#[derive(Drop)]
pub struct Row {
    id: u32,
    in_scope: bool,
}

pub fn load(source: &[Row]) -> Vec<u32>
    ensures nothing_lost { result ≡ specs.expected_ids source.now }
{
    // body not written
}
```

The clause uses a word that Rattle does not know. A real crate would define it in `specs/Lib.antt`, where `CRATE` is the crate's name:

```antt
from Rattle.CRATE.types use Row
from RattleGenerated.Prelude use List, [], cond, ℕ, ◌++◌, ◌∷◌

abbrev pub expected_ids : List Row → List ℕ
expected_ids [] = []
expected_ids (row ∷ rest) = cond row.in_scope [ row.id ] [] ++ expected_ids rest
```

## What the real rule needs

- **Stored state:** a record of each run ID that has finished, if running it again must not add rows twice.
- **Atomic step:** load the rows and mark the run finished in one transaction. Otherwise a crash between the two loads them again.

## What this sketch aims at, and what it does not

**If someone wrote the body and proved it, this code would promise:** the loaded list is exactly the in scope rows of the source, in order, with none missing and none added.

**It would still not promise:** that a second run adds nothing, that the warehouse saved what it was given, or that the scope was the right one. If the spec leaves out archived rows, the code will leave them out perfectly.

## Failure story (made up, not a real company)

An e-commerce pipeline dropped orders where `quantity = 0` because a `WHERE quantity > 0` filter was added during a "cleanup" that wasn't in the spec. Revenue reconciliation showed a gap. Nobody had written down which rows were in scope, so nobody could see that the filter broke the rule.

## Honest limits

- This contract does not verify that individual field values are correct post-transform.
- It does not detect duplicates within the source itself.
- It does not handle late-arriving data or out-of-order events.
- Row counts alone don't catch semantically wrong data (e.g., swapped column values).

## Related templates

- [api-request-response](api-request-response.md) — validating data received from external APIs
- [notifications](notifications.md) — pipeline success/failure alerts
- [inventory-and-stock](inventory-and-stock.md) — warehouse counts as pipeline output
