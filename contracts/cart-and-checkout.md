---
title: Cart and Checkout
domain: commerce
status: illustrative
keywords: [rattle, contracts, cart, checkout, totals, price changes]
---
# Cart and Checkout
> Status: **Illustrative.** A sketch for learning and spec work. Not proved. See [honest limits](../start-here/honest-limits.md).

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

## Contract sketch

> **Sketch only.** There is no function body here, so nothing is proved. The notation follows the [official guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md). `×` means "and", `⊎` means "or", `→` means "implies", `≡` means "equals", `≢` means "is not equal to" and `⊥` means "impossible".

```rattle
#[derive(Drop)]
pub struct Line {
    price: u32,
    quantity: u32,
}

#[derive(Drop)]
pub struct Order {
    charged: u64,
    receipt: u64,
}

pub fn checkout(lines: &[Line], total_shown: u64) -> Option<Order>
    ensures sold { (order : types.Order) → result ≡ Some order → (order.charged ≡ specs.total lines.now × order.charged ≡ total_shown × order.receipt ≡ order.charged) }
    ensures refused { result ≡ None → specs.total lines.now ≢ total_shown }
{
    // body not written
}
```

The clause uses a word that Rattle does not know. A real crate would define it in `specs/Lib.antt`, where `CRATE` is the crate's name:

```antt
from Rattle.CRATE.types use Line
from RattleGenerated.Prelude use List, [], ℕ, ◌*◌, ◌+◌, ◌∷◌

abbrev pub total : List Line → ℕ
total [] = 0
total (line ∷ rest) = line.price * line.quantity + total rest
```

## What the real rule needs

- **Stored state:** one saved order for each checkout attempt, with an ID the browser sends again on a retry.
- **Atomic step:** save the order and its ID before the card is charged, with a uniqueness rule on the ID.

## What this sketch aims at, and what it does not

**If someone wrote the body and proved it, this code would promise:** if there is an order, the amount charged and the receipt equal the total worked out from these lines, and that is the total the customer was shown. If there is no order, the two totals were different.

**It would still not promise:** that a double click makes one order. One call cannot know about another call. It also does not check stock, tax or whether the line prices are today's prices.

## Failure story (made up, not a real company)

A store runs a weekend sale. The cart page caches the sale price, the sale ends Sunday night, and Monday checkouts charge the sale price while the receipt prints the regular price. Finance finds the gap at month end, across thousands of orders. One computed number used for both would have closed the gap.

## Honest limits

This sketch does not decide your price-change policy. Holding the cart price for 24 hours is a legitimate choice — but then "current price" in the criteria above means the held price, and the contract should say so explicitly. It also does not cover payment failures mid-checkout; pair it with the payments and refunds template.

## Related templates

- [Pricing and discounts](pricing-and-discounts.md)
- [Payments and refunds](payments-and-refunds.md)
- [Inventory and stock](inventory-and-stock.md)
- [Orders and fulfillment](orders-and-fulfillment.md)
