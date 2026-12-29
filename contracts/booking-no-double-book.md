---
title: No Double Booking
domain: booking
status: illustrative
keywords: [rattle, contracts, booking, inventory, overlap]
---
# No Double Booking
> Status: **Illustrative.** A sketch for learning and spec work. Not proved. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief)

Two users book the same parking spot for overlapping times. Both get a confirmation email. One of them arrives to find someone else parked there. The hold expires but nobody notified the second user. Cancellation frees the slot immediately but the first booking was already confirmed in a separate system. The problem is not one function — it is that the overlap check, the hold timer, and the cancellation are in three separate code paths with no shared rule.

## Acceptance criteria

1. No two confirmed bookings for the same resource occupy overlapping time windows.
2. A hold on a resource expires after its TTL and cannot block a new booking past that expiry.
3. Cancelling a booking immediately frees its resource for a new booking.
4. A booking cannot be confirmed while an overlapping hold exists.
5. A resource takes one confirmed booking at a time. An empty slot is fine. Two overlapping bookings are not.

## Contract sketch

> **Sketch only.** There is no function body here, so nothing is proved. The notation follows the [official guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md). `×` means "and", `⊎` means "or", `→` means "implies", `≡` means "equals", `≢` means "is not equal to" and `⊥` means "impossible".

```rattle
#[derive(Drop)]
pub struct Booking {
    start: u32,
    end: u32,
}

pub fn book(calendar: &mut Vec<Booking>, wanted: Booking) -> bool
    requires { wanted.start < wanted.end }
    ensures accepted { result ≡ true → (specs.IsFree calendar.old wanted × calendar.new ≡ calendar.old ++ [ wanted ]) }
    ensures refused { result ≡ false → ((specs.IsFree calendar.old wanted → ⊥) × calendar.new ≡ calendar.old) }
{
    // body not written
}
```

The clause uses a word that Rattle does not know. A real crate would define it in `specs/Lib.antt`, where `CRATE` is the crate's name:

```antt
from Rattle.CRATE.types use Booking
from RattleGenerated.Prelude use List, [], ℕ, ⊤, ◌∷◌, ◌≤◌, ◌⊎◌

abbrev pub IsFree : List Booking → Booking → Type 0
IsFree [] _ = ⊤
IsFree (taken ∷ rest) wanted =
    (taken.end ≤ wanted.start ⊎ wanted.end ≤ taken.start) × IsFree rest wanted
```

## What the real rule needs

- **Stored state:** the list of confirmed bookings for one resource. Holds need their own list with an expiry time.
- **Atomic step:** check the calendar and add the booking in one step. In a database that means a constraint on overlapping ranges, or a transaction that blocks the second booking.

## What this sketch aims at, and what it does not

**If someone wrote the body and proved it, this code would promise:** a booking that says yes did not overlap anything already in that calendar and was added to it, and a booking that says no did overlap something and left the calendar alone. Code that refuses every guest would break it.

**It would still not promise:** that a second code path, such as an admin override, follows the same rule. It covers holds, cancellations and two servers only when they go through this one function on this one calendar.

## Failure story (made up, not a real company)

A coworking platform launched in three cities. Overlap logic was written in two places: the booking flow and the admin override. An admin override during a transfer process created a double-booked room for six days. Nobody noticed until the second team arrived. The fix touched three services. One booking rule that both paths had to use is what was missing.

## Honest limits

This template does not cover capacity greater than one (conference rooms with ten seats), recurring bookings, timezone handling across regions, grace periods between bookings for cleaning, or priority-based preemption. The timestamp model assumes monotonic clocks — clock skew across distributed systems is not modeled. Two attempts that both read the slot as free before either one writes are not covered. That needs the database to refuse the second one.

## Related templates

- [Inventory and Stock](./inventory-and-stock.md) — reserve vs. sell semantics for consumable inventory
- [Notifications](./notifications.md) — confirmation and waitlist alerts on booking events
- [Permissions and Roles](./permissions-and-roles.md) — who can cancel or override a booking
