---
title: Notifications
domain: Messaging
status: illustrative
keywords: [rattle, contracts, notifications, delivery, deduplication]
---
# Notifications
> Status: **Illustrative.** A sketch for learning and spec work. Not proved. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief)

A user gets the same password-reset email five times. A critical security alert arrives as "marketing" because the channel classification was wrong. An opt-out user receives a promotional push because the opt-out check happens after the send.

Hidden failure: notification dispatch is fire-and-forget. No deduplication. No channel classification check. The retry logic doesn't know the notification was already sent. The preference check is a soft recommendation, not a gate.

## Acceptance criteria

1. The same notification event is delivered to a user at most once per event ID.
2. The correct channel is selected based on notification type: critical uses push, transactional uses email, marketing uses in-app.
3. A user who has opted out of a category never receives that category, regardless of retry.
4. Retrying a failed delivery does not create a duplicate — the dedup key survives the retry.
5. Notification content reflects the user's locale and preferences at send time.

## Contract sketch

> **Sketch only.** There is no function body here, so nothing is proved. The notation follows the [official guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md). `×` means "and", `⊎` means "or", `→` means "implies", `≡` means "equals", `≢` means "is not equal to" and `⊥` means "impossible".

```rattle
pub fn mark_to_send(sent: &mut Vec<u64>, event: u64, has_opted_in: bool) -> bool
    ensures send { result ≡ true → (has_opted_in ≡ true × specs.IsNew event sent.old × sent.new ≡ sent.old ++ [ event ]) }
    ensures skip { result ≡ false → ((has_opted_in ≡ false ⊎ (specs.IsNew event sent.old → ⊥)) × sent.new ≡ sent.old) }
{
    // body not written
}
```

The clause uses a word that Rattle does not know. A real crate would define it in `specs/Lib.antt`, where `CRATE` is the crate's name:

```antt
from RattleGenerated.Prelude use List, [], ℕ, ⊤, ◌∷◌, ◌≢◌

abbrev pub IsNew : ℕ → List ℕ → Type 0
IsNew _ [] = ⊤
IsNew event (first ∷ rest) = (event ≢ first) × IsNew event rest
```

## What the real rule needs

- **Stored state:** the list of event IDs already recorded for this user, and the user's current choice for each category.
- **Atomic step:** record the event ID before sending. If you send first and crash, the retry sends it again. If you record first and crash, it may never go out. Pick one on purpose.

## What this sketch aims at, and what it does not

**If someone wrote the body and proved it, this code would promise:** a yes means the user had opted in, the event was not on the list before, and it is on the list now. A no means the user had not opted in or the event was already recorded, and it leaves the list alone.

**It would still not promise:** that the message arrived, or that the provider did not send it twice. It also cannot know that two different IDs describe the same event.

## Failure story (made up, not a real company)

A fintech app sent duplicate fraud-alert notifications because the event ID was generated client-side, and retries from different devices created different event IDs for the same fraud event. Three hundred users received six to twelve notifications each for a single suspicious charge. The ID has to name the event itself, not the device that reported it.

## Honest limits

- It does not promise delivery. It aims at recording each event once.
- It does not cover delivery confirmation (did the user see it).
- Choosing the channel is not in the sketch, so criterion 2 is open. Real systems have fallback chains too.
- It does not cover notification batching or digest scheduling.

## Related templates

- [auth-and-sessions](auth-and-sessions.md) — password reset and login alerts
- [payments-and-refunds](payments-and-refunds.md) — transaction confirmation notifications
- [booking-no-double-book](booking-no-double-book.md) — booking confirmation and reminder notifications
