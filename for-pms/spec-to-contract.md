# Spec to Contract

A workflow for turning a product spec into machine-checked Rattle contracts.

## The problem

Your spec says "refunds must not exceed the original charge." Your engineers implement a refund function. Six months later, a bug lets a refund exceed the charge because a junior engineer added a partial-refund path that bypasses the original check. Tests caught some cases, not all. No one noticed until production.

Rattle contracts prevent this. If the spec says "refund ≤ original charge," the contract says `requires refund_amount <= original_charge.amount`. The compiler proves every code path respects it. If someone adds a bypass, the build fails.

## The workflow

**Step 1 — Promise.** Read the spec. What does this feature guarantee to the user or caller? Write it as one sentence: "This function does X." That is your functional promise.

**Step 2 — Invariant.** What state must remain true across calls? For a payment system, "total circulating balance is conserved" is an invariant. It is not a function-level promise — it is a system-level property that every function must respect.

**Step 3 — Acceptance criteria.** Your Given/When/Then scenarios become the raw material for contracts. Each "Then" clause is a candidate `ensures`. Each "Given" clause is a candidate `requires`. See [acceptance-criteria-to-contracts.md](./acceptance-criteria-to-contracts.md) for the translation.

**Step 4 — Write requires/ensures.** Turn the acceptance criteria into AnTT. Start with the happy path. Add edge cases. Ask: what must the caller guarantee? What do we guarantee back?

**Step 5 — Open questions.** Not everything in a spec is contractable. External API behavior, hardware timing, and human-process steps cannot be proven. Flag these. They need runtime checks or operational controls, not contracts.

## Worked example: payment refund

Promise: "A refund cannot exceed the original transaction amount."

Invariant: "The sum of all account balances is constant — refunds transfer, they do not create or destroy value."

Requires:
- The original transaction exists and has status `captured`
- The refund amount is positive and ≤ the original charge amount

Ensures:
- The refund amount is subtracted from the merchant's pending balance
- The refund amount is added to the customer's available balance
- A refund record is written with status `completed`

Open questions:
- What if the customer's account was closed? (external system — needs runtime check)
- What if the refund API times out? (network behavior — not contractable)

## Checklist before you write contracts

- Does every acceptance criterion map to a `requires` or `ensures`?
- Are preconditions things the caller can verify, or things only the function can verify? (The latter should be runtime checks, not contracts.)
- Have you flagged anything that depends on external systems or hardware?
- Are the contract names in `specs/` matching the Bazel target names?

## Where to go next

- [../contracts/payments-and-refunds.md](../contracts/payments-and-refunds.md) — illustrative contract template for this scenario
- [https://github.com/anthropics/rattle/tree/main/skills/rattle](https://github.com/anthropics/rattle/tree/main/skills/rattle) — official Anthropic agent skill for Rattle workflows
- [https://github.com/anthropics/rattle/tree/main/skills/antt](https://github.com/anthropics/rattle/tree/main/skills/antt) — official Anthropic agent skill for AnTT syntax reference

---
