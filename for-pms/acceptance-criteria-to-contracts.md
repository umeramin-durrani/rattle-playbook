# Acceptance Criteria to Contracts

Turning Given/When/Then into requires/ensures, and learning to spot the vague words that hide bugs.

## The translation rule

A **Given** often becomes a `requires`, or a check that lets the function say no. A **Then** often becomes an `ensures`. **When** is the function body — the part that would have to be proved.

## Examples

| Given | When | Then | Becomes |
|---|---|---|---|
| Account balance is $100 | refund $30 | Balance is $70 | `requires { 30 ≤ balance.old }` / `ensures { balance.new + 30 ≡ balance.old }` |
| Transaction is captured | process refund | Refund status is completed | `requires { payment.now.status ≡ types.Captured }` / `ensures { result.status ≡ types.Completed }` |
| Customer is verified | send payout | Payout arrives within 2 days | `requires { customer.now.is_verified ≡ true }` / no honest `ensures` |

The third row shows a common trap: "arrives within 2 days" depends on external banking networks, not just your code. You cannot contract this truthfully. Split it: contract what your system controls (payout is initiated), flag the timing as an open question.

## Vague words that hide bugs

Acceptance criteria written informally contain words that sound safe but hide gaps. When you see these, stop and ask what they actually mean.

| Vague word | What it might mean | What to write instead |
|---|---|---|
| "properly" | undefined — could mean anything from "does not crash" to "follows business rules" | Replace with the specific rule: "balance is non-negative" |
| "securely" | undefined — encryption? authentication? authorization? rate-limiting? | Name the security property: "data is encrypted at rest" or "only the account owner can call" |
| "should" | implies optionality — does this actually have to hold? | Use "must" for requirements, "may" for optional behavior |
| "quickly" | undefined time bound | "within N milliseconds" or "within N hours" |
| "correctly" | tautology — of course it should be correct | Name the specific correctness property |

## A concrete rewrite

**Before (vague):**
> Given a user initiates a refund, the system should properly process it securely.

**After (contractable):**
> Given the transaction is captured and the caller is the account owner, when a refund is initiated for an amount ≤ the original charge, the system ensures the refund amount is transferred to the customer's balance, the refund record is marked completed, and the caller's identity was verified via session token.

Nobody can check the first version, because nobody knows what "properly" and "securely" mean. The second one can be split into conditions, and into parts that belong to a database or an outside service.

## The habit to build

When you review an acceptance criterion, ask: *"Could I write this as a contract without adding new information?"* If the answer is no, the criterion is vague. Fix the wording before you write the contract. Vague criteria produce vague contracts, and a vague contract can be proved and still miss the bug.

---
