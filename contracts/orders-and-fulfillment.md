---
title: Orders and Fulfillment
domain: commerce
status: illustrative
keywords: [rattle, contracts, orders, fulfillment, shipping]
---
# Orders and Fulfillment
> Status: **Illustrative.** A sketch for learning and spec work. Not proved. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief)

A customer orders two items. One ships, one is out of stock, and the system marks the whole order delivered. Support gets the angry email, not the code. Or a cancelled order still goes to the warehouse because the picking list was printed before the cancellation landed.

The promise is simple. An order only moves forward through states that make sense, and it is never marked delivered before everything in it has actually shipped.

## Acceptance criteria

1. An order moves only through allowed states: placed, paid, packed, shipped, delivered. No skipping, no going backwards without a recorded reason.
2. A cancelled order is never packed or shipped.
3. Delivered requires every line item shipped, or a partial delivery recorded per item.
4. Shipped quantity per item never exceeds ordered quantity.
5. A refund is issued for any paid item that will never ship.

## Contract sketch

> **Sketch only.** There is no function body here, so nothing is proved. The notation follows the [official guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md). `×` means "and", `⊎` means "or", `→` means "implies", `≡` means "equals", `≢` means "is not equal to" and `⊥` means "impossible".

```rattle
#[derive(Drop)]
pub struct Line {
    ordered: u32,
    shipped: u32,
    ghost within: { shipped ≤ ordered },
}

pub fn ship(line: &mut Line, quantity: u32, is_cancelled: bool) -> bool
    ensures shipped { result ≡ true → (is_cancelled ≡ false × line.new.shipped ≡ line.old.shipped + quantity) }
    ensures refused { result ≡ false → ((is_cancelled ≡ true ⊎ line.old.ordered < line.old.shipped + quantity) × line.new.shipped ≡ line.old.shipped) }
    ensures same_order { line.new.ordered ≡ line.old.ordered }
{
    // body not written
}
```

## What the real rule needs

- **Stored state:** the ordered and shipped quantity for each line, and the order's state.
- **Atomic step:** check for a cancellation and record the shipment together. A picking list printed before the cancellation is outside the program.

## What this sketch aims at, and what it does not

**If someone wrote the body and proved it, this code would promise:** a shipment that says yes was not for a cancelled order and adds exactly that quantity, one that says no was cancelled or asked for more than was left, and shipped units never pass ordered units through this code.

**It would still not promise:** that a parcel left the building, that an order is marked delivered only when every line has shipped, or that a refund follows. Each of those is a rule of its own.

## Failure story (made up, not a real company)

A flash sale oversells a product. Orders keep flowing to fulfillment with no stock behind them. Half the customers get a delivery email for a parcel that does not exist, and support spends a week apologising for a state machine nobody specified.

## Honest limits

This sketch does not model carrier tracking, split shipments across warehouses, returns inspection, or customs. Add those to the spec first, then extend the contract.

## Related templates

- [Inventory and stock](inventory-and-stock.md)
- [Payments and refunds](payments-and-refunds.md)
- [Notifications](notifications.md)
