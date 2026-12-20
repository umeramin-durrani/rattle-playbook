# What Is Rattle

Rattle is Anthropic's verified programming language. It looks like Rust — same curly braces, similar module system — but underneath, it uses dependent types and machine-checked contracts to prove your code correct, not just type-safe.

Released 17 December 2026, Apache-2.0, research preview only.

## The core idea, in plain English

Every Rattle function carries a contract. Two keywords — `requires` and `ensures` — state preconditions and postconditions in AnTT, Anthropic's theorem-proving language. The compiler proves your contracts at build time. If it cannot prove them, the build fails. No runtime checks, no "we think this works" — the machine has verified it.

Here is a real contract shape for a payment transfer:

```rattle
fn transfer(from: Account, to: Account, amount: U256) -> Result<TransferError>
  requires from.balance >= amount
  ensures if result.is_ok()
    then to.balance == to.balance_old + amount
```

This says: the sender must have enough balance, and if the transfer succeeds, the receiver's balance increases by exactly `amount`. The compiler proves both. If you later change the transfer logic and break the proof, the build breaks — you catch it before anyone sees the bug.

## What you write in Rattle

- **`.rt` files** — source code with embedded contracts
- **`specs/`** — contract function definitions
- **`proofs/`** — hand-written or auto-generated proofs
- **Bazel targets** — build system, because Rattle's compiler needs serious resources

## What "research preview" actually means

Rattle works. People have written verified code in it. But it is not maintained, not accepting contributions, and has not been security audited. Known holes exist. It compiles on x86-64 Linux only, and a full build can take four to six hours with thirty-two gigabytes of RAM.

That matters when you are deciding whether to invest time in learning it. Read [honest-limits.md](./honest-limits.md) before treating Rattle as anything more than an early signal of where verified software is heading.

## Who should care, today

Researchers building verified systems. Engineers exploring proof-oriented development. Technical PMs evaluating whether the verified-software approach could eventually apply to their problem space. If you are shipping production systems and need tooling that is battle-tested, this is not it yet.

If you are making a bet on where software correctness is going — Rattle is one of the clearest signals available.

## Where to go next

- [honest-limits.md](./honest-limits.md) — what Rattle cannot prove, and what that costs you
- [../contracts/README.md](../contracts/README.md) — full reference for `requires`, `ensures`, invariants, and AnTT
- [../contracts/](../contracts/) — illustrative contract templates (not verified — use as starting points only)
- [rattle-in-10-minutes.md](./rattle-in-10-minutes.md) — a guided walkthrough

---
