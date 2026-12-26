---
title: Payments and Refunds
domain: payments
status: illustrative
keywords: [rattle, contracts, payments, refunds, idempotency]
---
# Payments and Refunds
> Status: **Illustrative** — contract sketch for learning/spec work, not compiled or verified in Rattle. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief) — scenario, hidden failure

A customer clicks "pay" twice on a slow connection. The system charges their card twice. Nobody catches it for a week. You refund 12.50 to a 25.00 charge and somehow the customer ends up owing money. Currency mismatch means a GBP refund hits a USD account and the customer gets a foreign exchange fee. Idempotency keys exist for exactly this, but a key only helps if something checks it before charging again.

## Acceptance criteria — numbered testable rules

1. A given payment intent id is processed at most once — duplicate calls return the same result without recharging.
2. Refund amount is less than or equal to the net amount originally charged for that intent.
3. Refund currency matches the original payment currency exactly.
4. Any charge or refund amount is strictly greater than zero.
5. Total refunds for an intent cannot exceed the captured amount.

## Contract sketch — illustrative pseudocode in Rattle style

Inputs belong in the function signature, not inside `requires`. In Rattle,
`requires` and `ensures` hold conditions, so this sketch lists the inputs
separately and keeps only conditions in each clause. It is still a sketch:
it has not been compiled or proved, and the names are plain placeholders,
not Rattle APIs.

Charge, one call:

```text
inputs: intent_id, amount_cents, currency, idempotency_key

requires amount_cents > 0
requires no charge is recorded yet for idempotency_key

ensures result.currency == currency
ensures result.amount_cents == amount_cents
ensures result.idempotency_key == idempotency_key
```

Refund, one call:

```text
inputs: intent_id, refund_cents, original_charge

requires refund_cents > 0
requires refund_cents <= original_charge.amount_cents
requires total_refunded_so_far + refund_cents <= original_charge.amount_cents

ensures result.currency == original_charge.currency
ensures result.amount_cents == refund_cents
```

## What this sketch is aiming at — and what it does not show

Read the acceptance criteria above as goals for a real implementation, not
as things this page has proved. A contract on a single charge call can only
talk about that call. By itself it cannot rule out a second call charging
the same card again. Stopping that needs state that survives between calls:
the recorded idempotency key has to be checked and stored so a duplicate
call returns the first result instead of charging again. The same goes for
refunds. One refund staying under the original charge is not enough on its
own, because several small refunds could still add up past it, which is why
the running total appears in the conditions above.

If these conditions were written in valid Rattle and proved against a real
implementation, they would pin down the per-call amounts and currency. That
work has not been done here.

## Failure story — illustrative scenario, not a real company claim

A SaaS company ran a Black Friday sale. Their payment processor had a 12-second timeout. Users retried. Thirty-seven duplicate charges hit on day one. Engineering spent three days reconciling. The root cause: idempotency keys existed in the application layer, but nothing checked that a retry with the same key returned the first result instead of charging again. Writing that rule down as a contract, including the stored-key check between calls, is the point of this template.

## Honest limits — what contract does not cover

This template does not cover network timeouts, payment processor API failures, exchange rate fluctuations between charge and refund timestamps, partial capture flows, or dispute and chargeback workflows. The currency check is plain equality — it does not validate that the exchange rate is fair or that the customer is not being harmed by conversion. Audit trail for human review of refunds is outside this contract. So is the storage that makes idempotency real: if the recorded key can be lost or raced by two calls at once, the conditions above describe the intent, not the outcome.

## Related templates

- [Pricing and Discounts](./pricing-and-discounts.md) — amount validation before payment
- [Notifications](./notifications.md) — informing the customer after charge or refund
- [API Request and Response](./api-request-response.md) — request shape and idempotency headers
