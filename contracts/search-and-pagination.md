---
title: Search and Pagination
domain: data
status: illustrative
keywords: [rattle, contracts, search, pagination, cursors, filtering]
---
# Search and Pagination
> Status: **Illustrative** — contract sketch for learning/spec work, not compiled or verified in Rattle. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief)

A user pages through results while new items are being added. Page two repeats three items from page one and skips two others completely. Support cannot reproduce it, because by the time they look, the data has moved again. Or a filter says "only my team's records" and one query path forgets the filter, so search quietly shows everyone else's records too.

The promise is simple. Paging through a result set shows every matching record exactly once, and a filter applies on every path, not just the main one.

## Acceptance criteria

1. Following the cursor from the first page to the last returns every matching record exactly once, even while new records are inserted.
2. The sort order is total and stable, so ties never shuffle between pages.
3. Every filter, including permission and tenant filters, applies to results, counts, and suggestions alike.
4. Page size is capped at a stated maximum no matter what the client asks for.
5. An empty result is a valid answer, not an error, and it says which filters produced it.

## Contract sketch — illustrative pseudocode in Rattle style

```rust
requires {
    query.filters_are_valid(),
    page_size <= max_page_size,
}
ensures {
    result.items.all_match(query.filters),
    result.items.all_visible_to(caller),
    result.next_cursor > query.cursor,
    no_duplicates_across_pages(query),
}
```

## What this proves, in plain English

Offset paging over changing data cannot promise "exactly once." A cursor over a stable, total ordering can. And when visibility is part of the contract instead of a filter someone remembers to add, the forgotten-filter leak stops being possible on new query paths.

## Failure story

An admin exports "all open tickets" by paging through search results. New tickets arrive during the export, offsets shift, and a handful of tickets never appear in any page. One of them is a billing complaint that sits unanswered for a week. The export looked complete. It just was not.

## Honest limits

This sketch does not cover relevance ranking, typo tolerance, or how fresh the search index is. A record can still be missing because the index lags behind the database. Freshness needs its own promise in the spec, with a number attached.

## Related templates

- [API request and response](api-request-response.md)
- [Permissions and roles](permissions-and-roles.md)
- [Data pipeline invariants](data-pipeline-invariants.md)
