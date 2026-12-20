# User story to Rattle contract

## Anatomy of a contract-ready story

Rattle contracts live in `specs/`. Every function, endpoint, or agent action has a companion `.rt` file with `requires` and `ensures` clauses written in AnTT — Anthropic's Temporal Tactics notation. A good user story gives you the inputs and expected outputs. The contract locks them in.

Break any story into three parts before touching Rattle:

- **Actors** — who or what calls this function.
- **State before** — what must already be true.
- **State after** — what must be true when the call returns.

If your story is missing any of these, stop. You cannot write a valid contract without them. A contract without `requires` is wishful thinking. A contract without `ensures` is decorative.

## Example 1 — booking: no double-booking

**Story.** A guest books a room for April 5–7. If the room is already reserved on either date, the booking fails.

**Contract mapping.**

| Story element | Contract clause |
|---|---|
| Room must exist | `requires exists(room, input.room_id)` |
| Dates must be valid | `requires input.check_in < input.check_out` |
| No overlap with existing stays | `requires not has_overlap(room, input)` |
| Booking created on success | `ensures booking_exists(result)` |
| Failure returns null | `ensures result == None or booking_exists(result)` |

The first two are preconditions. The overlap check is the core invariant. The last two are postconditions — what Rattle verifies after execution.

See the full illustrative contract at `../contracts/booking-no-double-book.md`.

## Example 2 — AI agent guardrails

**Story.** An AI agent can spend up to $50 per request. It cannot purchase from blacklisted vendors.

**Contract mapping.**

| Story element | Contract clause |
|---|---|
| Request has a budget ceiling | `requires input.amount <= MAX_SPEND` |
| Vendor is approved | `requires is_allowed(input.vendor_id)` |
| Ledger is updated atomically | `ensures ledger_balance decreases_by(result.amount)` |
| Audit log written | `ensures log_entry(result.request_id)` |
| Hard stop on violation | `ensures result.approved or raise(BudgetError)` |

This gives you two safety layers. The `requires` clauses catch bad calls before they execute. The `ensures` clauses prove the system recovered correctly.

See the full illustrative contract at `../contracts/ai-agent-guardrails.md`.

## Questions to ask engineers

1. What state must exist before this function runs?
2. What external side effects does it produce — database writes, network calls, log entries?
3. What does success look like in a measurable way?
4. What partial-failure states are possible, and how does the contract cover them?
5. Who depends on this contract, and what breaks if it changes?

## Red flags

Watch for these words in stories — they signal contracts that cannot be written:

| Vague word | Problem | Fix |
|---|---|---|
| "should" | Not verifiable | Replace with a measurable outcome |
| "fast" | No bound | Add a latency ceiling |
| "secure" | Undefined | Specify which invariants hold |
| "robust" | Hand-wavy | Name the failure modes |
| "appropriate" | Subjective | Define the criteria |

If a story cannot be expressed in requires/ensures, it is not ready for Rattle. Write the contract first, then the implementation.

For a repeatable workflow, see `spec-to-contract.md` in this folder and the official agent skill at `../agent-skills/spec-to-contract/SKILL.md`.
