---
title: No Double Booking
domain: booking
status: illustrative
keywords: [rattle, contracts, booking, inventory, overlap]
---
# No Double Booking
> Status: **Illustrative** — contract sketch for learning/spec work, not compiled or verified in Rattle. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief) — scenario, hidden failure

Two users book the same parking spot for overlapping times. Both get a confirmation email. One of them arrives to find someone else parked there. The hold expires but nobody notified the second user. Cancellation frees the slot immediately but the first booking was already confirmed in a separate system. The problem is not one function — it is that the overlap check, the hold timer, and the cancellation are in three separate code paths with no shared proof.

## Acceptance criteria — numbered testable rules

1. No two confirmed bookings for the same resource occupy overlapping time windows.
2. A hold on a resource expires after its TTL and cannot block a new booking past that expiry.
3. Cancelling a booking immediately frees its resource for a new booking.
4. A booking cannot be confirmed while an overlapping hold exists.
5. Resource capacity of one is enforced at the type level — zero or two confirmed bookings for the same slot is a compile error.

## Contract sketch — illustrative pseudocode in Rattle style

```rust
requires {
    resource_id: String,
    window_start: Timestamp,
    window_end: Timestamp,
    requester: UserId,
    existing_holds: List<Hold>,
    existing_bookings: List<Booking>,
}
ensures {
    no_overlap: forall hold in existing_holds +
                forall booking in existing_bookings,
                hold.expires_at < window_start ||
                hold.starts_after > window_end &&
                booking.end <= window_start ||
                booking.start >= window_end,
    capacity_one: count(confirmed overlapping) <= 1,
}
```

```rust
requires {
    booking: Booking,
    reason: CancelReason,
}
ensures {
    slot_freed: booking.resource not in confirmed_slots_after(),
    hold_expired: booking.hold.expires_at < now,
}
```

Plain names, no invented APIs. The `forall` quantifier is the key construct — it forces the prover to check every existing hold and booking, not just a sample.

## What this proves — plain English, every-case vs examples

The contract eliminates the entire class of double-booking and ghost-booking bugs. The prover does not run test data. It symbolically reasons about all possible existing bookings and holds simultaneously. If there exists even one scenario where an overlapping confirmed booking could coexist, the compiler rejects the code. Examples help you find gaps in the spec. The contract proves what the spec covers.

## Failure story — illustrative scenario, not a real company claim

A coworking platform launched in three cities. Overlap logic was written in two places: the booking flow and the admin override. An admin override during a transfer process created a double-booked room for six days. Nobody noticed until the second team arrived. The fix touched three services. A Rattle contract shared across services would have made the override path a type error at compile time.

## Honest limits — what contract does not cover

This template does not cover capacity greater than one (conference rooms with ten seats), recurring bookings, timezone handling across regions, grace periods between bookings for cleaning, or priority-based preemption. The timestamp model assumes monotonic clocks — clock skew across distributed systems is not modeled. Concurrent booking attempts where both read the slot as free before either writes are partially covered only if the persistence layer enforces serializable isolation.

## Related templates

- [Inventory and Stock](./inventory-and-stock.md) — reserve vs. sell semantics for consumable inventory
- [Notifications](./notifications.md) — confirmation and waitlist alerts on booking events
- [Permissions and Roles](./permissions-and-roles.md) — who can cancel or override a booking
