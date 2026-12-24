---
title: Webhook Delivery
domain: integrations
status: illustrative
keywords: [rattle, contracts, webhooks, delivery, retries, idempotency]
---
# Webhook Delivery
> Status: **Illustrative** — contract sketch for learning/spec work, not compiled or verified in Rattle. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief)

A payment succeeds on your side. The webhook to the customer's server times out, your retry sends it again, and their system fulfills the order twice. Or the opposite: the first attempt fails, the retry queue drops it, and the customer never learns the payment went through. Their support ticket says "your system charged us and told us nothing."

The promise is simple. Every event is delivered at least once, carries a stable ID so the receiver can deduplicate, and is never silently dropped.

## Acceptance criteria

1. Every event gets one stable event ID that never changes across retries.
2. A failed delivery is retried with backoff until it succeeds or reaches the stated retry limit.
3. After the final failed retry, the event is parked in a dead-letter state a human can inspect and replay. It is never deleted quietly.
4. Events for the same resource are delivered in the order they happened, or the payload carries a sequence number so the receiver can reorder.
5. Every payload is signed, and the signature covers the exact bytes sent, so a tampered or replayed payload is detectable.

## Contract sketch — illustrative pseudocode in Rattle style

```rust
requires {
    event.id.is_stable(),
    endpoint.is_registered(),
}
ensures {
    result.attempts <= retry_limit,
    result.delivered || result.state == DeadLetter,
    result.event_id == event.id,
    payload_is_signed(result.bytes),
}
```

## What this proves, in plain English

No path through the delivery code can drop an event on the floor. It either lands, or it ends in a visible dead-letter state. And because the ID is stable, a receiver that deduplicates on ID can safely get the same event twice without acting twice.

## Failure story

A billing platform retries a "subscription renewed" webhook after a timeout. The receiver had actually processed the first attempt, so the retry extends the subscription a second time. Nobody notices until a customer asks why they got two free months. A stable event ID plus receiver-side deduplication would have made the retry harmless.

## Honest limits

This sketch does not model the receiver's side. Exactly-once processing is the receiver's job, built on the stable ID. It also says nothing about endpoint security, payload versioning, or how long dead-letter events are kept. Those belong in the spec before anyone writes the real contract.

## Related templates

- [Notifications](notifications.md)
- [Payments and refunds](payments-and-refunds.md)
- [API request and response](api-request-response.md)
