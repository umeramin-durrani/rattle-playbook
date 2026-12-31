---
title: Search and Pagination
domain: data
status: illustrative
keywords: [rattle, contracts, search, pagination, cursors, filtering]
---
# Search and Pagination
> Status: **Illustrative.** A sketch for learning and spec work. Not proved. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief)

A user pages through results while new items are being added. Page two repeats three items from page one and skips two others completely. Support cannot reproduce it, because by the time they look, the data has moved again. Or a filter says "only my team's records" and one query path forgets the filter, so search quietly shows everyone else's records too.

The promise is simple. Paging through a result set shows every matching record exactly once, and a filter applies on every path, not just the main one.

## Acceptance criteria

1. Following the cursor from the first page to the last returns every matching record exactly once, even while new records are inserted.
2. The sort order is total and stable, so ties never shuffle between pages.
3. Every filter, including permission and tenant filters, applies to results, counts, and suggestions alike.
4. Page size is capped at a stated maximum no matter what the client asks for.
5. An empty result is a valid answer, not an error, and it says which filters produced it.

## Contract sketch

> **Sketch only.** There is no function body here, so nothing is proved. The notation follows the [official guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md). `×` means "and", `⊎` means "or", `→` means "implies", `≡` means "equals", `≢` means "is not equal to" and `⊥` means "impossible".

```rattle
const MAX_PAGE: usize = 100;

pub fn page(rows: &[u32], start: usize, size: usize) -> Vec<u32>
    requires { size ≤ types.MAX_PAGE }
    ensures { result ≡ take size (drop start rows.now) }
{
    // body not written
}
```

## What the real rule needs

- **Stored state:** none if the list is fixed. If rows are added while someone is paging, you need a stable order and a cursor that points to the last row seen.
- **Atomic step:** none for one page. For a whole export, read from one snapshot.

## What this sketch aims at, and what it does not

**If someone wrote the body and proved it, this code would promise:** a page is exactly the rows from the start position, in the same order, and never more than the maximum page size.

**It would still not promise:** that a full walk over a changing table shows every row once. This sketch pages over one fixed list, which is the easy half. Permission filters have to be applied before the list gets here.

## Failure story (made up, not a real company)

An admin exports "all open tickets" by paging through search results. New tickets arrive during the export, offsets shift, and a handful of tickets never appear in any page. One of them is a billing complaint that sits unanswered for a week. The export looked complete. It just was not.

## Honest limits

This sketch does not cover relevance ranking, typo tolerance, or how fresh the search index is. A record can still be missing because the index lags behind the database. Freshness needs its own promise in the spec, with a number attached.

## Related templates

- [API request and response](api-request-response.md)
- [Permissions and roles](permissions-and-roles.md)
- [Data pipeline invariants](data-pipeline-invariants.md)
