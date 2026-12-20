# Rattle in 10 Minutes

A timed walk through the basics. If you have five extra minutes after, you will actually understand one contract.

## Minute 0–1: Orientation

Open this repo. Skim the `start-here/` folder — you are in it. The official Rattle documentation lives in Anthropic's `rattle` repository, same org, under `skills/rattle` and `skills/antt`. Those are the canonical references. This playbook translates them for technical PMs.

## Minute 1–3: What a contract looks like

Open [../contracts/README.md](../contracts/README.md). Read the `requires` and `ensures` entries. That is ninety percent of what you need to read contracts fluently.

A `requires` clause is a precondition — something the caller must guarantee. An `ensures` clause is a postcondition — something the function promises to deliver. If the precondition holds when you call the function, the postcondition holds when it returns. The compiler proves that link.

Try reading this contract out loud: *"requires the balance is sufficient, ensures the receiver's balance increases by exactly this amount."* That is all a contract is — a promise the compiler checks.

## Minute 3–6: One contract, end to end

Pick a real scenario. A payment gateway needs to process a refund. Open [../contracts/payments-and-refunds.md](../contracts/payments-and-refunds.md) and read it through.

Trace the logic:

1. The caller promises the original transaction exists and the refund amount is within the original charge. That is `requires`.
2. The function promises the refunded amount lands in the customer's balance and the refund record is marked complete. That is `ensures`.
3. Between those two, the function updates two accounts and writes one record. The compiler proves the math is consistent.

That is the entire workflow: promise in, promise out, compiler checks the math in between. You do not need to know AnTT syntax deeply to follow this. You just need to read the English-shaped contracts.

## Minute 6–8: What the build system does

Rattle uses Bazel. Build targets are defined per-module. When you run a build, the Rattle compiler type-checks your code, then translates your contracts into SMT queries, then asks a theorem prover (Z3) whether the postconditions follow from the preconditions. If Z3 says no, the build fails. This is why builds take four to six hours and need thirty-two gigabytes of RAM — the prover is doing real work.

## Minute 8–10: What you have and have not learned

**You now know:**

- How to read a `requires`/`ensures` contract in plain English
- That Rattle compiles contracts into machine-checked proofs
- Where contracts, proofs, and source files live in a project
- That the official skills are `skills/rattle` and `skills/antt` in Anthropic's repo

**You do not yet know:**

- How to write AnTT expressions yourself
- How to debug a proof that the compiler cannot discharge
- How large a verified codebase in Rattle actually looks in practice
- Whether Rattle will survive as a language — see [honest-limits.md](./honest-limits.md)

## If you have ten more minutes

Open [honest-limits.md](./honest-limits.md). Read the "what proof does not cover" section. Understanding the boundaries of a technology is as important as understanding what it does.

---
