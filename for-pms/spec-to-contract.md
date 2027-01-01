# Spec to Contract

A workflow for turning a product spec into a contract sketch that engineers can argue with.

## The problem

Your spec says "refunds must not exceed the original charge." Your engineers implement a refund function. Six months later, a bug lets a refund exceed the charge because a junior engineer added a partial-refund path that bypasses the original check. Tests caught some cases, not all. No one noticed until production.

In a proved Rattle program, the rule can live in the type: refunded money never passes captured money. Then any verified code that changes that value has to keep the rule, and a careless new path does not build. Code that goes around that type, or writes to the database directly, is still free to break it.

## The workflow

**Step 1 — Promise.** Read the spec. What does this feature guarantee to the user or caller? Write it as one sentence: "This function does X." That is your functional promise.

**Step 2 — Invariant.** What state must remain true across calls? For a payment system, "total circulating balance is conserved" is an invariant. It is not a function-level promise — it is a system-level property that every function must respect.

**Step 3 — Acceptance criteria.** Your Given/When/Then scenarios become the raw material for contracts. Each "Then" clause is a candidate `ensures`. Each "Given" clause is a candidate `requires`. See [acceptance-criteria-to-contracts.md](./acceptance-criteria-to-contracts.md) for the translation.

**Step 4 — Write requires/ensures.** Write the function's first line, with inputs and types. Then add conditions. Start with the happy path. Add edge cases. Ask: what must the caller guarantee? What do we guarantee back?

**Step 5 — Open questions.** Not everything in a spec is contractable. External API behavior, hardware timing, and human-process steps cannot be proven. Flag these. They need runtime checks or operational controls, not contracts.

## Worked example: payment refund

Promise: "A refund cannot exceed the original transaction amount."

Invariant: "The running total of refunds is never more than the captured amount."

Inputs: a captured charge that the function may change, and an amount in whole cents.

Ensures:
- If the answer is yes, the running total grew by exactly that amount
- If the answer is no, the running total did not change, and the amount was more than what was left

Stored state: the running total for this charge.

Atomic step: compare and save the new total together.

Open questions:
- What if the customer's account was closed? (external system — needs runtime check)
- What if the refund API times out? (network behavior — not contractable)

## Checklist before you write contracts

- Which criteria map to a `requires` or `ensures`, and which need a test, a database rule or monitoring?
- Can the caller really make sure of each `requires`? If not, let the function check it and answer no.
- Have you flagged anything that depends on external systems or hardware?
- Is every special word in a clause defined somewhere?
- What has to be stored, and which two things have to happen together?

## Where to go next

- [../contracts/payments-and-refunds.md](../contracts/payments-and-refunds.md) — illustrative contract template for this scenario
- [https://github.com/anthropics/rattle/tree/main/skills/rattle](https://github.com/anthropics/rattle/tree/main/skills/rattle) — official Anthropic agent skill for Rattle workflows
- [https://github.com/anthropics/rattle/tree/main/skills/antt](https://github.com/anthropics/rattle/tree/main/skills/antt) — official Anthropic agent skill for AnTT syntax reference

---
