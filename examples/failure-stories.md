# Failure Stories

Five made up stories. Each one shows a hidden rule breaking, the condition worth writing down, and what a contract alone would not have fixed. No real companies.

---

## 1. Double charge

**What happened:** Two payment processors retried on a timeout. Both succeeded. Customer charged twice.

**Hidden rule:** A charge must be idempotent — the same request must not create a second charge if one already exists.

**The condition worth writing down:** a retry with the same key returns the first result and does not charge again.

**What a contract alone would not fix:** The key has to be saved before the card is touched. One contract on one call cannot do this alone.

**Lesson:** A timeout is not a failure. It means you do not know. Decide in advance what happens then.

See template: [payments-and-refunds](../contracts/payments-and-refunds.md)

---

## 2. Double-booked clinic slot

**What happened:** Two patients booked the same 2 PM slot in the same minute. Both got confirmed. Clinic had to call one and reschedule.

**Hidden rule:** Booking confirmation must check the slot's current state, not just the slot's state at page load time.

**The condition worth writing down:** a yes means the slot was free in the list we just checked, and it is taken now.

**What a contract alone would not fix:** The check and the write have to be one step in the database.

**Lesson:** If you check an old copy, you checked the wrong thing.

See template: [booking-no-double-book](../contracts/booking-no-double-book.md)

---

## 3. Agent overspend

**What happened:** An autonomous agent purchased ad inventory. It exceeded the daily budget because it checked budget per-campaign, not per-day.

**Hidden rule:** The spending check must aggregate across all campaigns in the same day, not within a single campaign.

**The condition worth writing down:** total spend today, across every campaign, is at most the daily budget.

**What a contract alone would not fix:** All campaigns have to share one counter.

**Lesson:** Budgets have scopes. Write the scope down.

See template: [ai-agent-guardrails](../contracts/ai-agent-guardrails.md)

---

## 4. Negative stock flash sale

**What happened:** A flash sale ran for 90 seconds. Stock hit zero in 12 seconds. Three hundred more orders came through before the inventory flag propagated. Stock went to -340.

**Hidden rule:** Stock cannot go below zero, regardless of how fast orders arrive.

**The condition worth writing down:** reserved units never pass units on hand.

**What a contract alone would not fix:** Checking and reserving have to be one step. A rule that everyone knew did not help here.

**Lesson:** Knowing the rule is not the same as having one step that enforces it.

See template: [inventory-and-stock](../contracts/inventory-and-stock.md)

---

## 5. Expired session still works

**What happened:** A user's session expired at 11:59:59. They clicked "approve" at 12:00:01. The action went through. The session check read a stale token from local cache.

**Hidden rule:** Authorization must verify the session's current expiry, not the cached copy.

**The condition worth writing down:** an accepted session has an expiry later than the clock value we were given, and is not revoked.

**What a contract alone would not fix:** The session has to be read from the main store, not from an old copy.

**Lesson:** Expiry is a time-bound property. Any cached copy is already a potential violation.

See template: [auth-and-sessions](../contracts/auth-and-sessions.md)
