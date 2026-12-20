---
title: Payments and Refunds
domain: payments
status: illustrative
keywords: [rattle, contracts, payments, refunds, idempotency]
---
# Payments and Refunds
> Status: **Illustrative** — contract sketch for learning/spec work, not compiled or verified in Rattle. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief) — scenario, hidden failure

A customer clicks "pay" twice on a slow connection. The system charges their card twice. Nobody catches it for a week. You refund 12.50 to a 25.00 charge and somehow the customer ends up owing money. Currency mismatch means a GBP refund hits a USD account and the customer gets a foreign exchange fee. These are real incidents, not hypotheticals. Idempotency keys exist but nobody enforced them at the contract level.

## Acceptance criteria — numbered testable rules

1. A given payment intent id is processed at most once — duplicate calls return the same result without recharging.
2. Refund amount is less than or equal to the net amount originally charged for that intent.
3. Refund currency matches the original payment currency exactly.
4. Any charge or refund amount is strictly greater than zero.
5. Total refunds for an intent cannot exceed the captured amount.

## Contract sketch — illustrative pseudocode in Rattle style

```rust
requires {
    intent_id: String,
    amount_cents: Nat,
    currency: Currency,
    idempotency_key: String,
}
ensures {
    total_charged: Nat,
    currency_matches: currency == result.currency,
    not_double_charged: total_charged <= amount_cents,
    idempotent: result.key == idempotency_key,
}
```

```rust
requires {
    intent_id: String,
    refund_cents: Nat,
}
ensures {
    original_charged: Nat,
    refund_cents <= original_charged,
    refund_cents > 0,
    refund_currency == original_currency,
    total_refunded <= original_charged,
}
```

Plain names, no invented APIs. The compiler proves the inequalities hold for every execution path before the code runs.

## What this proves — plain English, every-case vs examples

The contract rules out the entire class of double-charge, over-refund, and currency-mismatch bugs at compile time. It is not checking a handful of test cases. The prover inspects every possible control flow through the function. If there exists any path where `refund_cents > original_charged`, the compiler rejects the code. Examples still matter for edge cases the spec missed — they do not matter for proving arithmetic invariants that the type system encodes directly.

## Failure story — illustrative scenario, not a real company claim

A SaaS company ran a Black Friday sale. Their payment processor had a 12-second timeout. Users retried. Thirty-seven duplicate charges hit on day one. Engineering spent three days reconciling. The root cause: idempotency keys were set in the application layer but never verified in the contract. A Rattle contract would have made the duplicate a compile error, not a production incident.

## Honest limits — what contract does not cover

This template does not cover network timeouts, payment processor API failures, exchange rate fluctuations between charge and refund timestamps, partial capture flows, or dispute and chargeback workflows. The currency check is strict equality at type level — it does not validate that the exchange rate is fair or that the customer is not being harmed by conversion. Audit trail for human review of refunds is outside this contract.

## Related templates

- [Pricing and Discounts](./pricing-and-discounts.md) — amount validation before payment
- [Notifications](./notifications.md) — informing the customer after charge or refund
- [API Request and Response](./api-request-response.md) — request shape and idempotency headers
