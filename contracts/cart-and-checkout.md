---
title: Cart and Checkout
domain: commerce
status: illustrative
keywords: [rattle, contracts, cart, checkout, totals, price changes]
---
# Cart and Checkout
> Status: **Illustrative** — contract sketch for learning/spec work, not compiled or verified in Rattle. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief)

A customer puts three items in the cart, leaves for a day, and comes back to check out. One price changed overnight. A discount code expired. One item sold out. The total on the screen, the total charged to the card, and the total on the receipt are three different numbers, and support gets the screenshot.

The promise is simple. The amount charged is always recomputed on the server from current prices at checkout, the customer sees that exact amount before paying, and nothing is charged for items that cannot be fulfilled.

## Acceptance criteria

1. Cart totals shown before checkout are estimates. The chargeable total is recomputed server-side at checkout from current prices, never trusted from the client.
2. If any price, discount, or availability changed since the cart was built, the customer sees the new total and confirms it before any charge.
3. An item that is out of stock at checkout is removed or clearly flagged. It is never charged for and silently dropped from the order.
4. The amount charged, the order total, and the receipt total are the same number, derived from the same computation.
5. Submitting checkout twice — double click, retry, refreshed page — creates one order and one charge, not two.
6. Taxes and shipping are part of the confirmed total, not added after the customer agrees to pay.

## Contract sketch — illustrative pseudocode in Rattle style

```rust
requires {
    cart.items.all_available_or_flagged,
    customer.confirmed_total == server_total(cart),
}
ensures {
    result.charged == server_total(cart),
    result.order.total == result.charged,
    result.receipt.total == result.charged,
    result.orders_created == 1,
}
```

## What this proves, in plain English

No path charges a stale price, a client-supplied price, or a price the customer never saw. And the three numbers a customer can compare — screen, card, receipt — cannot drift apart, because the contract forces them to be one number.

## Failure story

A store runs a weekend sale. The cart page caches the sale price, the sale ends Sunday night, and Monday checkouts charge the sale price while the receipt prints the regular price. Finance finds the gap at month end, across thousands of orders. Recomputing at checkout and confirming the confirmed total would have made the two numbers incapable of disagreeing.

## Honest limits

This sketch does not decide your price-change policy. Holding the cart price for 24 hours is a legitimate choice — but then "current price" in the criteria above means the held price, and the contract should say so explicitly. It also does not cover payment failures mid-checkout; pair it with the payments and refunds template.

## Related templates

- [Pricing and discounts](pricing-and-discounts.md)
- [Payments and refunds](payments-and-refunds.md)
- [Inventory and stock](inventory-and-stock.md)
- [Orders and fulfillment](orders-and-fulfillment.md)
