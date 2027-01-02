---
title: Pricing and Discounts
domain: pricing
status: illustrative
keywords: [rattle, contracts, pricing, discounts, coupons]
---
# Pricing and Discounts
> Status: **Illustrative.** A sketch for learning and spec work. Not proved. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief)

A customer applies a 100-off coupon to a 45 product. They pay nothing and get the item. Three more coupons stack on top because the stacking logic checks `discount_count < 3` but does not check the discount amount. The price snapshot at checkout says 45, but the payment processor charges 32 because a different discount tier was active when the charge finally processed two days later. The customer is charged 32 but the order management system says 45. Nobody reconciles for a month. Each one is a rule somebody knew and nobody wrote down.

## Acceptance criteria

1. Total applied discount on any order cannot exceed the order subtotal — final price is never negative.
2. A coupon marked single-use cannot be applied to more than one order.
3. Stacking rules are enforced: only the permitted combination of coupon types applies simultaneously.
4. The price locked at checkout matches the price charged — no drift between snapshot and payment.
5. Final price is greater than or equal to zero after all discounts and taxes.

## Contract sketch

> **Sketch only.** There is no function body here, so nothing is proved. The notation follows the [official guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md). `×` means "and", `⊎` means "or", `→` means "implies", `≡` means "equals", `≢` means "is not equal to" and `⊥` means "impossible".

```rattle
#[total]
pub fn final_price(subtotal: u32, discount: u32) -> u32
    requires { discount ≤ subtotal }
    ensures { result + discount ≡ subtotal }
{
    // body not written
}
```

## What the real rule needs

- **Stored state:** none for the price itself. Single use coupons need a saved mark for each coupon, and a locked price needs a saved snapshot.
- **Atomic step:** none for the price itself. Marking a coupon used and creating the order have to happen together.

## What this sketch aims at, and what it does not

**If someone wrote the body and proved it, this code would promise:** for every pair of whole cent amounts where the discount is not bigger than the subtotal, price plus discount equals the subtotal exactly, with no wrap around below zero.

**It would still not promise:** that a coupon is used once, that stacking follows your policy, that tax is right, or that the payment step charges this number. Those need stored state or other code.

There is a [candidate with a real body](../candidates/pricing/README.md). It is not counted as proved until a compiler built from the official source accepts it.

## Failure story (made up, not a real company)

A meal kit service introduced a "friend referral" coupon worth 50 off. A user shared their referral code publicly. Over two days, 340 people used it. The coupon was supposed to be single-use per referrer, but the check was on the referrer account, not the coupon code itself. The referrer had no cap on how many friends could use their code. The company lost 17,000 in a weekend. The single-use rule was in the product brief, but nobody wrote down which record had to be marked used, and checked, to make it true.

## Honest limits

This template does not cover tax calculation accuracy across jurisdictions, currency conversion at the time of charge versus time of order, promotional pricing with time windows, gift card balance tracking, or proration for mid-cycle subscription changes. Stacking rules and single use coupons are not in the sketch, so criteria 2 and 3 are still open. If the payment service recalculates the price on its own, nothing here will notice.

## Related templates

- [Payments and Refunds](./payments-and-refunds.md) — final price alignment with charged amount
- [Inventory and Stock](./inventory-and-stock.md) — discount eligibility tied to stock state
- [API Request and Response](./api-request-response.md) — checkout request shape and price snapshot format
