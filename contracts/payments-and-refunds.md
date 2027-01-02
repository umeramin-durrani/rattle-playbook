---
title: Payments and Refunds
domain: payments
status: illustrative
keywords: [rattle, contracts, payments, refunds, idempotency]
---
# Payments and Refunds
> Status: **Illustrative.** A sketch for learning and spec work. Not proved. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief)

A customer clicks "pay" twice on a slow connection. The system charges their card twice. Nobody catches it for a week. You refund 12.50 to a 25.00 charge and somehow the customer ends up owing money. Currency mismatch means a GBP refund hits a USD account and the customer gets a foreign exchange fee. Idempotency keys exist for exactly this, but a key only helps if something checks it before charging again.

## Acceptance criteria

1. A given payment intent id is processed at most once — duplicate calls return the same result without recharging.
2. Refund amount is less than or equal to the net amount originally charged for that intent.
3. Refund currency matches the original payment currency exactly.
4. Any charge or refund amount is strictly greater than zero.
5. Total refunds for an intent cannot exceed the captured amount.

## Contract sketch

> **Sketch only.** There is no function body here, so nothing is proved. The notation follows the [official guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md). `×` means "and", `⊎` means "or", `→` means "implies", `≡` means "equals", `≢` means "is not equal to" and `⊥` means "impossible".

```rattle
#[derive(Drop)]
#[total]
pub struct Charge {
    captured: u32,
    refunded: u32,
    ghost within: { refunded ≤ captured },
}

impl Charge {
    #[total]
    pub fn refund(&mut self, amount: u32) -> bool
        ensures accepted { result ≡ true → self.new.refunded ≡ self.old.refunded + amount }
        ensures refused { result ≡ false → self.old.captured < self.old.refunded + amount × self.new.refunded ≡ self.old.refunded }
        ensures same_charge { self.new.captured ≡ self.old.captured }
    {
        // body not written
    }
}
```

## What the real rule needs

- **Stored state:** one row per captured charge with the amount captured and the running total refunded. For double charges you also need a saved idempotency key and the result of the first call.
- **Atomic step:** read the running total, compare and save the new total in one step. For double charges, save the key before the card is touched, with a uniqueness rule in the database.

## What this sketch aims at, and what it does not

**If someone wrote the body and proved it, this code would promise:** a refund that says yes adds exactly that amount to the running total, a refund that says no changes nothing, and the running total never passes what was captured. The last part comes from the rule on the type, so it covers every refund made through this code on that value.

**It would still not promise:** that a card is charged once. Nothing here talks to a card, and the payment provider is outside the program. It also says nothing about currency, two servers holding two copies of the same charge, or what the database does after a crash.

There is a [candidate with a real body](../candidates/refunds/README.md). It is not counted as proved until a compiler built from the official source accepts it.

## Failure story (made up, not a real company)

A SaaS company ran a Black Friday sale. Their payment processor had a 12-second timeout. Users retried. Thirty-seven duplicate charges hit on day one. Engineering spent three days reconciling. The root cause: idempotency keys existed in the application layer, but nothing checked that a retry with the same key returned the first result instead of charging again. That check needs a saved key, and the sketch above does not include one.

## Honest limits

This template does not cover network timeouts, payment processor API failures, exchange rate fluctuations between charge and refund timestamps, partial capture flows, or dispute and chargeback workflows. Currency is not in the sketch, so criterion 3 is still open. A refund of zero is accepted, so criterion 4 is open too. Audit trail for human review of refunds is outside this contract. So is the storage that makes idempotency real: if the recorded key can be lost or raced by two calls at once, the conditions above describe the intent, not the outcome.

## Related templates

- [Pricing and Discounts](./pricing-and-discounts.md) — amount validation before payment
- [Notifications](./notifications.md) — informing the customer after charge or refund
- [API Request and Response](./api-request-response.md) — request shape and idempotency headers
