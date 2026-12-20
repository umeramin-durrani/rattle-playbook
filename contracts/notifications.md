---
title: Notifications
domain: Messaging
status: illustrative
keywords: [rattle, contracts, notifications, delivery, deduplication]
---
# Notifications
> Status: **Illustrative** — contract sketch for learning/spec work, not compiled or verified in Rattle. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief) — scenario, hidden failure

A user gets the same password-reset email five times. A critical security alert arrives as "marketing" because the channel classification was wrong. An opt-out user receives a promotional push because the opt-out check happens after the send.

Hidden failure: notification dispatch is fire-and-forget. No deduplication. No channel classification check. The retry logic doesn't know the notification was already sent. The preference check is a soft recommendation, not a gate.

## Acceptance criteria — numbered testable rules

1. The same notification event is delivered to a user at most once per event ID.
2. The correct channel is selected based on notification type: critical uses push, transactional uses email, marketing uses in-app.
3. A user who has opted out of a category never receives that category, regardless of retry.
4. Retrying a failed delivery does not create a duplicate — the dedup key survives the retry.
5. Notification content reflects the user's locale and preferences at send time.

## Contract sketch — illustrative pseudocode in Rattle style

```rust
// File: notify/dispatch.rt
requires
    event.is_unique(),
    user.is_known(),
    user.prefers(event.category)  // gate, not check
ensures
    result.delivered implies result.count <= 1,
    result.channel == channel_for(event.type),
    !user.prefers(event.category) implies !result.delivered,
```

**Notes:** The `requires` block uses `prefers` as a gate — if the user opted out, the function should not proceed. The postconditions enforce dedup (count ≤ 1), correct channel selection, and opt-out enforcement. This makes opt-out a precondition, not a soft preference.

## What this proves

Deduplication is **every-case**. The prover shows that no two deliveries for the same event ID can reach the same user. Opt-out enforcement is **every-case**: if `prefers` returns false, delivery is impossible. Most notification systems test with one user, one event, and a happy-path opt-in. This contract forces the prover to consider every event ID and every preference combination.

## Failure story

**Illustrative scenario.** A fintech app sent duplicate fraud-alert notifications because the event ID was generated client-side, and retries from different devices created different event IDs for the same fraud event. Three hundred users received six to twelve notifications each for a single suspicious charge. The contract above requires `event.is_unique()` as a precondition — the prover would have flagged that server-generated IDs are needed for the contract to hold.

## Honest limits

- This contract does not guarantee delivery — only that at most one is sent.
- It does not cover delivery confirmation (did the user see it).
- Channel selection logic is simplified — real systems have fallback chains.
- It does not cover notification batching or digest scheduling.

## Related templates

- [auth-and-sessions](auth-and-sessions.md) — password reset and login alerts
- [payments-and-refunds] — transaction confirmation notifications
- [booking-no-double-book] — booking confirmation and reminder notifications
