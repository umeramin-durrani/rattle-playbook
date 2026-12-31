# What Is Rattle

Rattle is a programming language from Anthropic for writing code whose promises are checked by a machine. It looks like Rust, with the same curly braces, ownership and borrowing. The difference is that where the types cannot show that code is safe, Rattle asks for a proof.

Released 17 December 2026, Apache-2.0, research preview only.

## The core idea, in plain English

A Rattle function can carry a contract. `requires` says what must be true before the call. `ensures` says what will be true if the function returns. A build with proofs on fails unless every proof checks. Nothing in the contract runs while your program runs.

A function without a contract is allowed too. Then Rattle still checks that it is memory safe, but it may stop with an error, run forever or give the wrong answer.

This is the `max` example from the [official guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md):

```rattle
#[total]
pub fn max(x: u8, y: u8) -> u8
    ensures { result ≡ specs.larger x y }
{
    if x < y { y } else { x }
}
```

Read it as "the result equals the larger of x and y". The word `larger` is not built in. The author defines it in the `specs/` folder, because a contract cannot call normal Rattle functions. `#[total]` adds that the function does not panic and does finish.

## What you write in Rattle

- **`src/`** holds the code and its contracts, in `.rt` files
- **`specs/`** holds the definitions that contracts use, written in AnTT
- **`proofs/`** holds the proofs, also in AnTT. For small functions one line that turns on an automatic tactic can be enough
- **`BUILD.bazel`** tells the Bazel build tool what to build

## What "research preview" actually means

People have written proved programs in it. Anthropic also says it is not maintained, not accepting contributions and not security audited, and it lists known holes. It targets x86-64 Linux only. Building the compiler takes four to six hours on 12 cores with 32 GiB of memory. After that, checking a small program is much faster.

That matters when you are deciding whether to invest time in learning it. Read [honest-limits.md](./honest-limits.md) before treating Rattle as anything more than an early signal of where verified software is heading.

## Who should care, today

Researchers building verified systems. Engineers exploring proof-oriented development. Technical PMs evaluating whether the verified-software approach could eventually apply to their problem space. If you are shipping production systems and need tooling that is battle-tested, this is not it yet.

If you are making a bet on where software correctness is going — Rattle is one of the clearest signals available.

## Where to go next

- [honest-limits.md](./honest-limits.md) — what Rattle cannot prove, and what that costs you
- [../contracts/README.md](../contracts/README.md) — how to read a template, and the full list
- [../contracts/](../contracts/) — illustrative contract templates (not verified — use as starting points only)
- [rattle-in-10-minutes.md](./rattle-in-10-minutes.md) — a guided walkthrough

---
