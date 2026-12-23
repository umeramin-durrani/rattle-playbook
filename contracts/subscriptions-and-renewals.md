---
title: Subscriptions and Renewals
domain: billing
status: illustrative
keywords: [rattle, contracts, subscriptions, renewals, billing]
---
# Subscriptions and Renewals
> Status: **Illustrative** — contract sketch for learning/spec work, not compiled or verified in Rattle. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief)

A user cancels on Monday. The renewal job runs on Tuesday and charges them anyway because the cancellation was saved in one table and the billing job reads another. Or a trial ends, the card fails, and the account stays premium forever because nobody wrote down what failure means.

The promise is simple. A cancelled subscription never renews. A failed payment never quietly becomes free premium access.

## Acceptance criteria

1. A subscription in cancelled state is never charged again.
2. Renewal only happens on or after the renewal date, never before it.
3. A trial converts to paid only with a valid payment method on file.
4. After the final failed retry, access ends or drops to the free plan. It never stays premium by accident.
5. Every charge matches the plan price the user agreed to, including after a price change notice period.

## Contract sketch — illustrative pseudocode in Rattle style

```rust
requires {
    subscription.state == Active,
    today >= subscription.renewal_date,
    subscription.payment_method.is_valid(),
}
ensures {
    charged_amount == subscription.plan.price,
    result.next_renewal_date > today,
    cancelled_subscriptions_are_never_charged(),
}
```

## What this proves, in plain English

No path through the renewal code can charge a cancelled user, charge early, or charge a different price than the plan says. The state check is not a hope in a job script. It is part of the contract the code must satisfy.

## Failure story

A billing job retries a failed renewal three times, then gives up silently. The user keeps premium features for months. Finance finds it during a quarterly review, and now the team has to decide whether to back bill people for a bug that was never their fault.

## Honest limits

This sketch does not model payment provider webhooks, grace periods by region, taxes, or proration rules. Those belong in the spec before anyone writes the real contract.

## Related templates

- [Payments and refunds](payments-and-refunds.md)
- [Pricing and discounts](pricing-and-discounts.md)
- [Notifications](notifications.md)
