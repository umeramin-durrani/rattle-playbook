---
title: Inventory and Stock
domain: inventory
status: illustrative
keywords: [rattle, contracts, inventory, stock, oversell]
---
# Inventory and Stock
> Status: **Illustrative** — contract sketch for learning/spec work, not compiled or verified in Rattle. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief) — scenario, hidden failure

A flash sale starts at midnight. Two hundred requests hit within the first second. The inventory reads 50 units. All two hundred requests see 50, all succeed, and 150 units ship that do not exist. The reserve step and the sell step are separate API calls. A user holds a unit for 10 minutes, the hold expires, the unit returns to stock, but the inventory counter was incremented on reserve and never decremented on release. Now stock shows 51 but physical stock is 50. The oversell race and the stale counter are the same class of problem: inventory state is computed, not proven.

## Acceptance criteria — numbered testable rules

1. Stock level never becomes negative at any point in the system's execution.
2. A reserved unit is subtracted from available stock and returned on release or expiry.
3. A sell operation requires a prior successful reserve — you cannot sell unreserved stock.
4. Cancelled or expired reservations immediately restore stock to the available count.
5. Concurrent reserve operations on the same SKU succeed only up to the total available count — the rest fail atomically.

## Contract sketch — illustrative pseudocode in Rattle style

Inputs belong in the function signature, not inside `requires`. In Rattle,
`requires` and `ensures` hold conditions, so this sketch lists the inputs
separately and keeps only conditions in each clause. It is still a sketch:
it has not been compiled or proved, and the names are plain placeholders,
not Rattle APIs.

Reserve stock, one call:

```text
inputs: sku, qty, current_stock, reserved

requires qty > 0
requires qty <= current_stock - reserved

ensures result.reserved == reserved + qty
ensures result.available == current_stock - result.reserved
ensures result.available >= 0
```

Release a reservation, one call:

```text
inputs: sku, reservation, current_stock, reserved

requires reservation is active
requires reservation.qty <= reserved

ensures result.reserved == reserved - reservation.qty
ensures result.available == current_stock - result.reserved
```

## What this sketch is aiming at — and what it does not show

Read the acceptance criteria above as goals for a real implementation, not
as things this page has proved. One reserve call keeping `available >= 0`
does not by itself stop two hundred simultaneous calls from each reading
the same available count and all succeeding. That needs the check and the
update to happen as one atomic step in the storage layer, so the second
call sees the first call's reservation. A contract can state the rule each
call must respect; it cannot, on its own, supply that atomicity.

If these conditions were written in valid Rattle and proved against a real
implementation, they would pin down the per-call arithmetic. That work has
not been done here.

## Failure story — illustrative scenario, not a real company claim

A sneaker resale platform ran a drop of 500 pairs. Their inventory system used a `SELECT ... FOR UPDATE` lock that worked correctly in staging with low concurrency. At drop time, 800 requests arrived in the same millisecond. The lock was released between read and write for some connections. Two hundred and thirty pairs oversold. They shipped 500 pairs and then had to send apology emails to 230 customers. The missing piece was not the rule "never sell below zero" — everyone knew that rule. It was that no single step both checked the count and recorded the reservation.

## Honest limits — what contract does not cover

This template does not cover multi-warehouse stock splits, inbound shipment timing, returns processing and restocking, stock adjustments for damage or loss, or supplier backorder states. The sketch assumes each reservation is recorded atomically — partial reservation under high contention where some units are reserved and others are not is not modeled. The contract does not prevent logical oversell if the available count is derived from a stale cache rather than the source of truth.

## Related templates

- [Booking and No Double Book](./booking-no-double-book.md) — reserve vs. book semantics for time-based inventory
- [Payments and Refunds](./payments-and-refunds.md) — charge only for confirmed reservations
- [Notifications](./notifications.md) — stock-low alerts and back-in-stock notifications
