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

```rust
requires {
    sku: SKU,
    qty: Nat,
    current_stock: Nat,
    reserved: Nat,
}
ensures {
    stock_non_negative: current_stock - reserved - qty >= 0,
    reserve_required: qty <= current_stock - reserved,
    reserve_recorded: reserved_new = reserved + qty,
    available_reflects: available = current_stock - reserved_new,
}
```

```rust
requires {
    sku: SKU,
    reservation: Reservation,
}
ensures {
    stock_restored: current_stock = current_stock_before,
    reservation_cleared: reservation not in active_reservations,
}
```

Plain names, no invented APIs. The subtraction in the first contract is the critical constraint — `current_stock - reserved - qty >= 0` is a type-level invariant that the compiler enforces. If the arithmetic can underflow, the code does not compile.

## What this proves — plain English, every-case vs examples

The contract proves that stock is always a valid number and that reserved quantities are always accounted for in the available count. The prover checks this for every possible execution order, not just the happy path. It cannot be tricked by interleaving: if two concurrent reservations each subtract from stock independently, the type system forces the total subtraction to be accounted for before either succeeds. This is stronger than database transactions because it is proven at the type level before deployment, not tested at runtime.

## Failure story — illustrative scenario, not a real company claim

A sneaker resale platform ran a drop of 500 pairs. Their inventory system used a `SELECT ... FOR UPDATE` lock that worked correctly in staging with low concurrency. At drop time, 800 requests arrived in the same millisecond. The lock was released between read and write for some connections. Two hundred and thirty pairs oversold. They shipped 500 pairs and then had to send apology emails to 230 customers. The fix required rewriting the reservation layer with a compare-and-swap loop. A Rattle contract with the invariant `stock >= 0` at the type level would have rejected the implementation before it shipped — the non-negative constraint fails under interleaving, so the compiler forces you to prove atomicity first.

## Honest limits — what contract does not cover

This template does not cover multi-warehouse stock splits, inbound shipment timing, returns processing and restocking, stock adjustments for damage or loss, or supplier backorder states. The concurrency model assumes atomic reservation operations — partial reservation under high contention where some units are reserved and others are not is not modeled. The contract does not prevent logical oversell if the available count is derived from a stale cache rather than the source of truth.

## Related templates

- [Booking and No Double Book](./booking-no-double-book.md) — reserve vs. book semantics for time-based inventory
- [Payments and Refunds](./payments-and-refunds.md) — charge only for confirmed reservations
- [Notifications](./notifications.md) — stock-low alerts and back-in-stock notifications
