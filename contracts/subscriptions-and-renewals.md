---
title: Subscriptions and Renewals
domain: billing
status: illustrative
keywords: [rattle, contracts, subscriptions, renewals, billing]
---
# Subscriptions and Renewals
> Status: **Illustrative.** A sketch for learning and spec work. Not proved. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief)

A user cancels on Monday. The renewal job runs on Tuesday and charges them anyway because the cancellation was saved in one table and the billing job reads another. Or a trial ends, the card fails, and the account stays premium forever because nobody wrote down what failure means.

The promise is simple. A cancelled subscription never renews. A failed payment never quietly becomes free premium access.

## Acceptance criteria

1. A subscription in cancelled state is never charged again.
2. Renewal only happens on or after the renewal date, never before it.
3. A trial converts to paid only with a valid payment method on file.
4. After the final failed retry, access ends or drops to the free plan. It never stays premium by accident.
5. Every charge matches the plan price the user agreed to, including after a price change notice period.

## Contract sketch

> **Sketch only.** There is no function body here, so nothing is proved. The notation follows the [official guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md). `×` means "and", `⊎` means "or", `→` means "implies", `≡` means "equals", `≢` means "is not equal to" and `⊥` means "impossible".

```rattle
#[derive(Drop)]
pub enum State {
    Active,
    Cancelled,
}

#[derive(Drop)]
pub struct Plan {
    state: State,
    price: u32,
    renews_on: u32,
}

pub fn amount_to_charge(plan: &Plan, today: u32) -> Option<u32>
    ensures charge { (amount : ℕ) → result ≡ Some amount → (plan.now.state ≡ types.Active × plan.now.renews_on ≤ today × amount ≡ plan.now.price) }
    ensures no_charge { result ≡ None → (plan.now.state ≡ types.Cancelled ⊎ today < plan.now.renews_on) }
{
    // body not written
}
```

## What the real rule needs

- **Stored state:** the plan's state, price and renewal date in one place that both the cancel button and the renewal job read. A saved mark for each renewal period that was already charged.
- **Atomic step:** check the state, record the period as charged and create the charge together, so a cancellation cannot land in the middle.

## What this sketch aims at, and what it does not

**If someone wrote the body and proved it, this code would promise:** if this function gives an amount, the plan was active, the renewal date had arrived and the amount is the plan's price. If it gives nothing, the plan was cancelled or the date had not arrived.

**It would still not promise:** that the job runs once a day and not twice, that the card was charged, or that a cancellation saved in another table was seen. It also does not say what happens after the last failed retry.

## Failure story (made up, not a real company)

A billing job retries a failed renewal three times, then gives up silently. The user keeps premium features for months. Finance finds it during a quarterly review, and now the team has to decide whether to back bill people for a bug that was never their fault.

## Honest limits

This sketch does not model payment provider webhooks, grace periods by region, taxes, or proration rules. Those belong in the spec before anyone writes the real contract.

## Related templates

- [Payments and refunds](payments-and-refunds.md)
- [Pricing and discounts](pricing-and-discounts.md)
- [Notifications](notifications.md)
