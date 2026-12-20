# Failure Stories

Five illustrative scenarios. Each one shows a hidden rule breaking, the contract class that would have caught it, and the lesson. No real companies — these are pattern stories.

---

## 1. Double charge

**What happened:** Two payment processors retried on a timeout. Both succeeded. Customer charged twice.

**Hidden rule:** A charge must be idempotent — the same request must not create a second charge if one already exists.

**Contract class that would have caught it:**
```
requires charge.idempotency_key == previous_charge.idempotency_key
  => charge.amount == 0
```

**Lesson:** Timeouts are not failures — they are ambiguous states. The contract must decide for you.

See template: [payments-and-refunds](../contracts/payments-and-refunds.md)

---

## 2. Double-booked clinic slot

**What happened:** Two patients booked the same 2 PM slot in the same minute. Both got confirmed. Clinic had to call one and reschedule.

**Hidden rule:** Booking confirmation must check the slot's current state, not just the slot's state at page load time.

**Contract class that would have caught it:**
```
requires slot.is_open == true  (evaluated at confirmation time, not page-load time)
ensures booking.confirmed == true => slot.is_open == false
```

**Lesson:** If your contract reads state from a cached snapshot, you have not proven anything.

See template: [booking-no-double-book](../contracts/booking-no-double-book.md)

---

## 3. Agent overspend

**What happened:** An autonomous agent purchased ad inventory. It exceeded the daily budget because it checked budget per-campaign, not per-day.

**Hidden rule:** The spending check must aggregate across all campaigns in the same day, not within a single campaign.

**Contract class that would have caught it:**
```
requires task.daily_budget != null
ensures agent.spend_today <= task.daily_budget
```

**Lesson:** Budgets have scopes. The contract makes the scope explicit.

See template: [ai-agent-guardrails](../contracts/ai-agent-guardrails.md)

---

## 4. Negative stock flash sale

**What happened:** A flash sale ran for 90 seconds. Stock hit zero in 12 seconds. Three hundred more orders came through before the inventory flag propagated. Stock went to -340.

**Hidden rule:** Stock cannot go below zero, regardless of how fast orders arrive.

**Contract class that would have caught it:**
```
requires stock.quantity >= 0
ensures stock.quantity >= 0  (after any order)
```

**Lesson:** Invariants are not optimizations. They are the minimum you owe the system.

See template: [inventory-and-stock](../contracts/inventory-and-stock.md)

---

## 5. Expired session still works

**What happened:** A user's session expired at 11:59:59. They clicked "approve" at 12:00:01. The action went through. The session check read a stale token from local cache.

**Hidden rule:** Authorization must verify the session's current expiry, not the cached copy.

**Contract class that would have caught it:**
```
requires session.expires_at > now
ensures action.authorized == (session.expires_at > now)
```

**Lesson:** Expiry is a time-bound property. Any cached copy is already a potential violation.

See template: [auth-and-sessions](../contracts/auth-and-sessions.md)
