# User story to Rattle contract

## Anatomy of a contract-ready story

In Rattle, a contract sits next to its function in a `.rt` file, as `requires` and `ensures` clauses written in AnTT, Rattle's proof assistant. The `specs/` folder holds the special words those clauses use. A good user story gives you the inputs, the state before and the state after.

Break any story into three parts before touching Rattle:

- **Actors** — who or what calls this function.
- **State before** — what must already be true.
- **State after** — what must be true when the call returns.

If your story is missing any of these, stop. You will end up guessing. A function does not always need a `requires`. If it can check something itself and say no, that is often better.

## Example 1 — booking: no double-booking

**Story.** A guest books a room for April 5–7. If the room is already reserved on either date, the booking fails.

**Contract mapping.**

| Story element | Contract clause |
|---|---|
| Dates must be valid | `requires { wanted.start < wanted.end }` |
| Yes means no overlap | `ensures { result ≡ true → specs.IsFree calendar.old wanted }` |
| Yes means it is saved in the calendar | `ensures { result ≡ true → calendar.new ≡ calendar.old ++ [ wanted ] }` |
| No means nothing changed | `ensures { result ≡ false → calendar.new ≡ calendar.old }` |
| No is allowed only when there is an overlap | `ensures { result ≡ false → specs.IsFree calendar.old wanted → ⊥ }` |

Only the dates are a precondition. The overlap is something the function finds out, so it belongs in the answer. `IsFree` is a word the author defines in `specs/`, and `⊥` means "impossible". Leave out the last row and code that refuses every guest would pass.

See the full illustrative contract at `../contracts/booking-no-double-book.md`.

## Example 2 — AI agent guardrails

**Story.** An AI agent can spend up to $50 per request. It cannot purchase from blacklisted vendors.

**Contract mapping.**

| Story element | Contract clause |
|---|---|
| Spend never passes the cap | `ghost within: { spent ≤ cap }` on the budget type |
| Yes means the spend is recorded | `ensures { result ≡ true → budget.new.spent ≡ budget.old.spent + cost }` |
| Yes means the vendor is approved | `ensures { result ≡ true → specs.IsListed vendor approved.now }` |
| No means nothing was spent | `ensures { result ≡ false → budget.new.spent ≡ budget.old.spent }` |

These clauses cover one function. They help only if every purchase goes through it.

See the full illustrative contract at `../contracts/ai-agent-guardrails.md`.

## Questions to ask engineers

1. What state must exist before this function runs?
2. What external side effects does it produce — database writes, network calls, log entries?
3. What does success look like in a measurable way?
4. What partial-failure states are possible, and how does the contract cover them?
5. Who depends on this contract, and what breaks if it changes?

## Red flags

Watch for these words in stories — they need a clearer sentence first:

| Vague word | Problem | Fix |
|---|---|---|
| "should" | Not verifiable | Replace with a measurable outcome |
| "fast" | No bound | Add a latency ceiling |
| "secure" | Undefined | Specify which invariants hold |
| "robust" | Hand-wavy | Name the failure modes |
| "appropriate" | Subjective | Define the criteria |

Some good stories will never fit into `requires` and `ensures`, such as anything about how fast an email arrives. Give those a test or an alert.

For a repeatable workflow, see [spec-to-contract.md](spec-to-contract.md) in this folder and this playbook's own skill at [spec-to-contract](../agent-skills/spec-to-contract/SKILL.md).
