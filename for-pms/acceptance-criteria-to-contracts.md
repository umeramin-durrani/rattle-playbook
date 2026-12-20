# Acceptance Criteria to Contracts

Turning Given/When/Then into requires/ensures, and learning to spot the vague words that hide bugs.

## The translation rule

Every **Given** becomes a `requires`. Every **Then** becomes an `ensures`. **When** is the function body — you do not write a contract for the body, you verify it matches the Given and Then.

## Examples

| Given | When | Then | Becomes |
|---|---|---|---|
| Account balance is $100 | refund $30 | Balance is $70 | `requires balance >= 30` / `ensures balance == balance_old - 30` |
| Transaction is captured | process refund | Refund status is completed | `requires transaction.status == Captured` / `ensures refund.status == Completed` |
| Customer is verified | send payout | Payout arrives within 2 days | `requires customer.verified == true` / `ensures payout.eta_hours <= 48` |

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

The "before" version cannot be proven — no one knows what "properly" and "securely" mean. The "after" version can. Each clause maps to a `requires` or `ensures`.

## The habit to build

When you review an acceptance criterion, ask: *"Could I write this as a contract without adding new information?"* If the answer is no, the criterion is vague. Fix the wording before you write the contract. Vague criteria produce vague contracts, and vague contracts produce bugs that tests miss — because the tests were testing the wrong thing too.

---
