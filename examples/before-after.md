# Before and after

![Before and after](../visuals/before-after.png)

Rattle replaces prose expectations with machine-verified contracts. The three examples below show the full path: a one-line spec, acceptance criteria, an illustrative Rattle contract sketch, and what the proof actually guarantees.

**All contract sketches below are illustrative and not verified against any implementation.**

---

## 1. Payments and refunds

**Spec sentence.**
> Customers can request a refund within 14 days of purchase.

**Acceptance criteria.**
- Refund request accepted if `purchase_date + 14 days > today`.
- Refund amount equals the original charge minus a 2% processing fee.
- Ledger balance is updated within one transaction.
- Customer receives confirmation within 5 minutes.

**Illustrative contract sketch.**
```
requires days_since(input.purchase_date) <= 14
requires input.order_id exists in ledger
requires refund_fee_rate == 0.02
ensures ledger.balance decreased_by(input.amount * (1 - refund_fee_rate))
ensures confirmation_sent(result.customer_id) within 5 minutes
ensures result.approved or raise(RefundWindowClosed)
```

**Plain-English proof.**
The `requires` clauses guarantee the window is open and the order is real before any state changes. The `ensures` clauses force a single atomic balance update and a timed confirmation dispatch. If any clause fails, Rattle rejects the proof — the refund never partially applies.

Full contract at `../contracts/payments-and-refunds.md`.

---

## 2. Booking — no double-book

**Spec sentence.**
> Guests can reserve a room, but only if it is free for every night in their stay.

**Acceptance criteria.**
- Check-in must be before check-out.
- Room must exist in the system.
- No existing reservation may overlap with the requested dates.
- A confirmed booking writes to the availability index within the same transaction.

**Illustrative contract sketch.**
```
requires input.check_in < input.check_out
requires room_exists(input.room_id)
requires not overlap(input.room_id, input.check_in, input.check_out)
ensures availability_index[input.room_id] updated atomically
ensures result.booking_id issued or raise(RoomUnavailable)
```

**Plain-English proof.**
The overlap precondition is the safety valve. If it holds, Rattle proves the availability index update is atomic — there is no window where another booking could slip in. If it fails, `RoomUnavailable` fires and nothing is written.

Full contract at `../contracts/booking-no-double-book.md`.

---

## 3. AI agent spending

**Spec sentence.**
> An AI agent can autonomously purchase cloud resources up to $50 per request and must log every action.

**Acceptance criteria.**
- Spend per request capped at $50.
- Vendors must appear on the approved list.
- Each purchase writes an audit entry.
- Policy violations halt execution and alert a human reviewer.

**Illustrative contract sketch.**
```
requires input.amount <= 50.00
requires is_approved_vendor(input.vendor_id)
requires input.request_id unique
ensures ledger.debit(input.amount) succeeds or raise(BudgetExceeded)
ensures audit_log.append(result) within same transaction
ensures not is_approved_vendor(input.vendor_id) implies alert(human_reviewer)
```

**Plain-English proof.**
Two `requires` clauses enforce budget and vendor whitelist before any side effect. The first `ensures` ties the ledger debit to a `BudgetExceeded` failure — no silent shortfall. The second `ensures` guarantees the audit entry is not an afterthought; it is part of the same atomic block. The implication in the last `ensures` means Rattle verifies that a blacklisted vendor triggers the human-alert path, not just a generic error.

Full contract at `../contracts/ai-agent-guardrails.md`.

---

## The shift

Prose says "should." Contracts say "must and here is the proof." If your acceptance criteria do not translate into `requires` and `ensures` clauses, the criteria were never specific enough.

Start with the spec sentence. Refine it into acceptance criteria. Then write the contract. If you get stuck, run the `spec-to-contract` agent skill — see `../agent-skills/spec-to-contract/SKILL.md` — or walk through the PM guide at `../for-pms/spec-to-contract.md`.
