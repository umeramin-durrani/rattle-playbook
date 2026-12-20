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

```rust
requires {
    order: Order,
    coupon: Coupon,
}
ensures {
    discount_within_subtotal: coupon.amount <= order.subtotal,
    single_use: coupon.used_count == 0 implies coupon.used_count_new == 1,
    stacking_valid: order.coupons_applied subset_of order.coupon_stack_rules,
    final_non_negative: order.subtotal - total_discounts >= 0,
    snapshot_matches: order.checkout_price == order.charged_price,
}
```

```rust
requires {
    order: Order,
    coupons: List<Coupon>,
}
ensures {
    total_discount_le_subtotal: sum(c.amount for c in coupons) <= order.subtotal,
    no_double_use: all c.used_count == 0 for c in coupons,
    stack_compliant: coupons conforms_to order.stack_policy,
    final_non_negative: order.subtotal - sum(c.amount) >= 0,
}
```

Plain names, no invented APIs. The `subset_of` constraint on line 3 is what enforces stacking rules structurally — the list of applied coupons must be a subset of the allowed stack policy, not just within a count limit. The compiler proves this for every possible combination.

## What this proves — plain English, every-case vs examples

The contract proves that every pricing path through the checkout flow produces a non-negative final price and that the checkout price is the charged price — no matter what discounts are stacked. The prover does not run a handful of coupon combinations through a test. It proves the arithmetic invariant `subtotal - discounts >= 0` holds for every possible input. If a new coupon type is added that breaks the stacking policy, the compiler rejects the new type unless the stack policy is updated to include it. This is structural enforcement, not policy-as-documentation.

## Failure story — illustrative scenario, not a real company claim

A meal kit service introduced a "friend referral" coupon worth 50 off. A user shared their referral code publicly. Over two days, 340 people used it. The coupon was supposed to be single-use per referrer, but the check was on the referrer account, not the coupon code itself. The referrer had no cap on how many friends could use their code. The company lost 17,000 in a weekend. The single-use constraint was in the product brief, not in code. A Rattle contract with the `used_count` invariant would have flagged the missing guard at compile time — the type system requires the invariant to be proved before the code ships.

## Honest limits — what contract does not cover

This template does not cover tax calculation accuracy across jurisdictions, currency conversion at the time of charge versus time of order, promotional pricing with time windows, gift card balance tracking, or proration for mid-cycle subscription changes. The stacking rules enforce structural compliance with a declared policy but do not validate that the policy itself is commercially sound. Price drift between checkout and charge is caught if both use the same contract — it is not caught if the payment service independently recalculates price.

## Related templates

- [Payments and Refunds](./payments-and-refunds.md) — final price alignment with charged amount
- [Inventory and Stock](./inventory-and-stock.md) — discount eligibility tied to stock state
- [API Request and Response](./api-request-response.md) — checkout request shape and price snapshot format
