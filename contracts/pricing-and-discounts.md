---
title: Pricing and Discounts
domain: pricing
status: illustrative
keywords: [rattle, contracts, pricing, discounts, coupons]
---
# Pricing and Discounts
> Status: **Illustrative** — contract sketch for learning/spec work, not compiled or verified in Rattle. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief) — scenario, hidden failure

A customer applies a 100-off coupon to a 45 product. They pay nothing and get the item. Three more coupons stack on top because the stacking logic checks `discount_count < 3` but does not check the discount amount. The price snapshot at checkout says 45, but the payment processor charges 32 because a different discount tier was active when the charge finally processed two days later. The customer is charged 32 but the order management system says 45. Nobody reconciles for a month. Every one of these is a pricing invariant that can be expressed as a type-level proof.

## Acceptance criteria — numbered testable rules

1. Total applied discount on any order cannot exceed the order subtotal — final price is never negative.
2. A coupon marked single-use cannot be applied to more than one order.
3. Stacking rules are enforced: only the permitted combination of coupon types applies simultaneously.
4. The price locked at checkout matches the price charged — no drift between snapshot and payment.
5. Final price is greater than or equal to zero after all discounts and taxes.

## Contract sketch — illustrative pseudocode in Rattle style

Inputs belong in the function signature, not inside `requires`. In Rattle,
`requires` and `ensures` hold conditions, so this sketch lists the inputs
separately and keeps only conditions in each clause. It is still a sketch:
it has not been compiled or proved, and the names are plain placeholders,
not Rattle APIs.

Price one order, one call:

```text
inputs: order, coupons

requires every coupon in coupons is unused
requires coupons are an allowed combination under the stacking policy
requires total_discount(coupons) <= order.subtotal

ensures result.final_price == order.subtotal - total_discount(coupons)
ensures result.final_price >= 0
ensures result.charged_price == result.final_price
```

## What this sketch is aiming at — and what it does not show

Read the acceptance criteria above as goals for a real implementation, not
as things this page has proved. The arithmetic here is the easy part: if the
total discount never passes the subtotal, the final price cannot go
negative in that one calculation. The harder rules sit between calls. A
single-use coupon stays single-use only if marking it used is stored and
checked on the next order, and the checkout price matches the charged price
only if the payment step uses the locked snapshot instead of recalculating.
Neither of those follows from this one sketch.

If these conditions were written in valid Rattle and proved against a real
implementation, they would pin down the per-order arithmetic. That work has
not been done here.

## Failure story — illustrative scenario, not a real company claim

A meal kit service introduced a "friend referral" coupon worth 50 off. A user shared their referral code publicly. Over two days, 340 people used it. The coupon was supposed to be single-use per referrer, but the check was on the referrer account, not the coupon code itself. The referrer had no cap on how many friends could use their code. The company lost 17,000 in a weekend. The single-use rule was in the product brief, but nobody wrote down which record had to be marked used, and checked, to make it true.

## Honest limits — what contract does not cover

This template does not cover tax calculation accuracy across jurisdictions, currency conversion at the time of charge versus time of order, promotional pricing with time windows, gift card balance tracking, or proration for mid-cycle subscription changes. The stacking rules enforce structural compliance with a declared policy but do not validate that the policy itself is commercially sound. Price drift between checkout and charge is caught if both use the same contract — it is not caught if the payment service independently recalculates price.

## Related templates

- [Payments and Refunds](./payments-and-refunds.md) — final price alignment with charged amount
- [Inventory and Stock](./inventory-and-stock.md) — discount eligibility tied to stock state
- [API Request and Response](./api-request-response.md) — checkout request shape and price snapshot format
