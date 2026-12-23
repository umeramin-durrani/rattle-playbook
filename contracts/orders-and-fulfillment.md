---
title: Orders and Fulfillment
domain: commerce
status: illustrative
keywords: [rattle, contracts, orders, fulfillment, shipping]
---
# Orders and Fulfillment
> Status: **Illustrative** — contract sketch for learning/spec work, not compiled or verified in Rattle. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief)

A customer orders two items. One ships, one is out of stock, and the system marks the whole order delivered. Support gets the angry email, not the code. Or a cancelled order still goes to the warehouse because the picking list was printed before the cancellation landed.

The promise is simple. An order only moves forward through states that make sense, and it is never marked delivered before everything in it has actually shipped.

## Acceptance criteria

1. An order moves only through allowed states: placed, paid, packed, shipped, delivered. No skipping, no going backwards without a recorded reason.
2. A cancelled order is never packed or shipped.
3. Delivered requires every line item shipped, or a partial delivery recorded per item.
4. Shipped quantity per item never exceeds ordered quantity.
5. A refund is issued for any paid item that will never ship.

## Contract sketch — illustrative pseudocode in Rattle style

```rust
requires {
    order.state == Paid,
    order.items.all(|item| item.reserved_quantity >= item.ordered_quantity),
}
ensures {
    result.state == Shipped || result.state == PartiallyShipped,
    result.shipped_quantity <= order.ordered_quantity,
    cancelled_orders_never_ship(),
}
```

## What this proves, in plain English

The warehouse cannot ship what was cancelled, cannot ship more than was ordered, and cannot call an order delivered while items are still sitting on a shelf. State changes stop being free text updates and become rules.

## Failure story

A flash sale oversells a product. Orders keep flowing to fulfillment with no stock behind them. Half the customers get a delivery email for a parcel that does not exist, and support spends a week apologising for a state machine nobody specified.

## Honest limits

This sketch does not model carrier tracking, split shipments across warehouses, returns inspection, or customs. Add those to the spec first, then extend the contract.

## Related templates

- [Inventory and stock](inventory-and-stock.md)
- [Payments and refunds](payments-and-refunds.md)
- [Notifications](notifications.md)
