---
title: Inventory and Stock
domain: inventory
status: illustrative
keywords: [rattle, contracts, inventory, stock, oversell]
---
# Inventory and Stock
> Status: **Illustrative.** A sketch for learning and spec work. Not proved. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief)

A flash sale starts at midnight. Two hundred requests hit within the first second. The inventory reads 50 units. All two hundred requests see 50, all succeed, and 150 units ship that do not exist. The reserve step and the sell step are separate API calls. A user holds a unit for 10 minutes, the hold expires, the unit returns to stock, but the inventory counter was incremented on reserve and never decremented on release. Now stock shows 51 but physical stock is 50. The oversell race and the stale counter come from the same place: the count is trusted without being checked at the moment it changes.

## Acceptance criteria

1. Stock level never becomes negative at any point in the system's execution.
2. A reserved unit is subtracted from available stock and returned on release or expiry.
3. A sell operation requires a prior successful reserve — you cannot sell unreserved stock.
4. Cancelled or expired reservations immediately restore stock to the available count.
5. Concurrent reserve operations on the same SKU succeed only up to the total available count — the rest fail atomically.

## Contract sketch

> **Sketch only.** There is no function body here, so nothing is proved. The notation follows the [official guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md). `×` means "and", `⊎` means "or", `→` means "implies", `≡` means "equals", `≢` means "is not equal to" and `⊥` means "impossible".

```rattle
#[derive(Drop)]
#[total]
pub struct Stock {
    on_hand: u32,
    reserved: u32,
    ghost within: { reserved ≤ on_hand },
}

impl Stock {
    #[total]
    pub fn reserve(&mut self, quantity: u32) -> bool
        ensures accepted { result ≡ true → self.new.reserved ≡ self.old.reserved + quantity }
        ensures refused { result ≡ false → self.old.on_hand < self.old.reserved + quantity × self.new.reserved ≡ self.old.reserved }
        ensures same_stock { self.new.on_hand ≡ self.old.on_hand }
    {
        // body not written
    }

    #[total]
    pub fn release(&mut self, quantity: u32)
        requires { quantity ≤ self.old.reserved }
        ensures given_back { self.new.reserved + quantity ≡ self.old.reserved }
        ensures same_stock { self.new.on_hand ≡ self.old.on_hand }
    {
        // body not written
    }
}
```

## What the real rule needs

- **Stored state:** one record per product with units on hand and units reserved. Each hold also needs its own record with a quantity and an expiry time.
- **Atomic step:** check what is free and add to the reserved count in one step. In a database that means one conditional update or a transaction that really blocks the second reader.

## What this sketch aims at, and what it does not

**If someone wrote the body and proved it, this code would promise:** a reservation that says yes adds exactly that quantity, one that says no changes nothing, and reserved units never pass units on hand for any run of calls through this code on one value.

**It would still not promise:** that two servers reading the same database row cannot oversell. Each would hold its own copy. It also says nothing about expired holds, returns or damaged stock.

There is a [candidate with a real body](../candidates/stock/README.md). It is not counted as proved until a compiler built from the official source accepts it.

## Failure story (made up, not a real company)

A sneaker resale platform ran a drop of 500 pairs. Their inventory system used a `SELECT ... FOR UPDATE` lock that worked correctly in staging with low concurrency. At drop time, 800 requests arrived in the same millisecond. The lock was released between read and write for some connections. Two hundred and thirty pairs oversold. They shipped 500 pairs and then had to send apology emails to 230 customers. The missing piece was not the rule "never sell below zero" — everyone knew that rule. It was that no single step both checked the count and recorded the reservation.

## Honest limits

This template does not cover multi-warehouse stock splits, inbound shipment timing, returns processing and restocking, stock adjustments for damage or loss, or supplier backorder states. The sketch assumes each reservation is recorded atomically — partial reservation under high contention where some units are reserved and others are not is not modeled. The contract does not prevent logical oversell if the available count is derived from a stale cache rather than the source of truth.

## Related templates

- [Booking and No Double Book](./booking-no-double-book.md) — reserve vs. book semantics for time-based inventory
- [Payments and Refunds](./payments-and-refunds.md) — charge only for confirmed reservations
- [Notifications](./notifications.md) — stock-low alerts and back-in-stock notifications
