---
title: Webhook Delivery
domain: integrations
status: illustrative
keywords: [rattle, contracts, webhooks, delivery, retries, idempotency]
---
# Webhook Delivery
> Status: **Illustrative.** A sketch for learning and spec work. Not proved. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief)

A payment succeeds on your side. The webhook to the customer's server times out, your retry sends it again, and their system fulfills the order twice. Or the opposite: the first attempt fails, the retry queue drops it, and the customer never learns the payment went through. Their support ticket says "your system charged us and told us nothing."

The promise is simple. Every event is delivered at least once, carries a stable ID so the receiver can deduplicate, and is never silently dropped.

## Acceptance criteria

1. Every event gets one stable event ID that never changes across retries.
2. A failed delivery is retried with backoff until it succeeds or reaches the stated retry limit.
3. After the final failed retry, the event is parked in a dead-letter state a human can inspect and replay. It is never deleted quietly.
4. Events for the same resource are delivered in the order they happened, or the payload carries a sequence number so the receiver can reorder.
5. Every payload is signed, and the signature covers the exact bytes sent, so a tampered or replayed payload is detectable.

## Contract sketch

> **Sketch only.** There is no function body here, so nothing is proved. The notation follows the [official guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md). `×` means "and", `⊎` means "or", `→` means "implies", `≡` means "equals", `≢` means "is not equal to" and `⊥` means "impossible".

```rattle
#[derive(Drop)]
pub enum Delivery {
    Waiting,
    Delivered,
    Parked,
}

#[derive(Drop)]
pub struct Event {
    id: u64,
    attempts: u32,
    state: Delivery,
}

pub fn record_attempt(event: &mut Event, worked: bool, limit: u32)
    requires { event.old.attempts < limit }
    ensures same_id { event.new.id ≡ event.old.id }
    ensures counted { event.new.attempts ≡ event.old.attempts + 1 }
    ensures delivered { worked ≡ true → event.new.state ≡ types.Delivered }
    ensures waiting { worked ≡ false → event.new.attempts < limit → event.new.state ≡ types.Waiting }
    ensures parked { worked ≡ false → event.new.attempts ≡ limit → event.new.state ≡ types.Parked }
{
    // body not written
}
```

## What the real rule needs

- **Stored state:** one row per event with its ID, the number of attempts and its state.
- **Atomic step:** save the event in the same transaction as the thing it reports. Otherwise a crash between the two loses the event before the first attempt.

## What this sketch aims at, and what it does not

**If someone wrote the body and proved it, this code would promise:** each attempt keeps the same ID and adds one to the count, a success marks the event delivered, a failure before the last attempt leaves it waiting, and a failure on the last attempt parks it for a human.

**It would still not promise:** that the retry job runs, that the receiver handles the event once, or that the event was saved at all. Signing needs its own contract.

## Failure story (made up, not a real company)

A billing platform retries a "subscription renewed" webhook after a timeout. The receiver had actually processed the first attempt, so the retry extends the subscription a second time. Nobody notices until a customer asks why they got two free months. A stable event ID plus receiver-side deduplication would have made the retry harmless.

## Honest limits

This sketch does not model the receiver's side. Exactly-once processing is the receiver's job, built on the stable ID. It also says nothing about endpoint security, payload versioning, or how long dead-letter events are kept. Those belong in the spec before anyone writes the real contract.

## Related templates

- [Notifications](notifications.md)
- [Payments and refunds](payments-and-refunds.md)
- [API request and response](api-request-response.md)
