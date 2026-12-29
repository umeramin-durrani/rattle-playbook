# Rattle in 10 Minutes

A timed walk through the basics. If you have five extra minutes after, you will actually understand one contract.

## Minute 0–1: Orientation

Open this repo. Skim the `start-here/` folder — you are in it. The official documentation is the [guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md) in Anthropic's `rattle` repository. This playbook is an introduction for technical PMs, not a replacement.

## Minute 1–3: What a contract looks like

A `requires` clause is a precondition, something the caller must make sure of. An `ensures` clause is a postcondition, something the function promises if it returns. If the first holds and the function has been proved, the second holds.

Try reading this one out loud: *"requires that the discount is not bigger than the subtotal, ensures that the price plus the discount equals the subtotal."*

## Minute 3–6: One contract, end to end

Open [../contracts/payments-and-refunds.md](../contracts/payments-and-refunds.md) and read the refund sketch.

1. The type says that refunded money never passes captured money. That is the invariant.
2. The function says yes or no. Each answer has its own `ensures`, so a "no" that quietly changes the total would break the contract.
3. Then read what it would not promise. It says nothing about charging the card twice, because that needs a saved key and an outside provider.

The third step is the one most people skip. It is where the real product questions are.

## Minute 6–8: What the build does

Rattle builds with Bazel. The compiler turns your code into a simpler form, works out what has to be proved, and AnTT checks the proofs. If one goal stays open, the build with proofs fails and prints the goal and the facts you may use.

The famous four to six hours is for building the compiler itself from source. Checking your own small program is much quicker, and the official guide describes a mode that only rechecks what changed.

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
