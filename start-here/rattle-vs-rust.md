# Rattle vs Rust

An honest comparison for people who know Rust and want to understand where Rattle fits.

## The short version

Rust eliminates memory bugs and data races at compile time. Rattle aims to prove that code meets the contract you wrote. They solve overlapping but distinct problems. Rust is production-ready. Rattle is a research signal.

## Comparison

| Dimension | Rust | Rattle |
|---|---|---|
| **Syntax feel** | Familiar: `fn`, `let`, `match`, traits, lifetimes | Familiar: same `fn`, `let`, `struct`, traits and borrow checker, plus `requires` and `ensures` |
| **Safety model** | Ownership + borrow checker + type system guarantees memory safety and thread safety | Ownership and a borrow checker too, plus proofs in AnTT where the types are not enough |
| **What it proves** | No use-after-free, no double-free, no data races | No undefined behaviour in verified programs, given what Anthropic says it trusts. Beyond that, exactly what the contract says |
| **Maturity** | 1.0 in 2015, 2024 edition, massive ecosystem, production at Meta/Google/Cloudflare | Research preview, December 2026, not maintained, not audited, x86-64 Linux only |
| **Ecosystem** | Crates.io, cargo, mature tooling, 300K+ crates | No official package registry. Community tools and prebuilt compilers are appearing, all unofficial |
| **Build experience** | Incremental compilation, seconds to minutes | 4 to 6 hours and 32 GiB of memory to build the compiler once. After that, a mode that rechecks only what changed |
| **Production use** | Widely deployed | Anthropic says not to use it for deployment |
| **Proof effort** | None | Real effort: you write contracts and sometimes proofs by hand |

## When Rust wins, today

You are writing systems software — OS kernels, databases, web servers. Rust is stable, maintained and has a decade of production evidence. Rust's borrow checker catches entire classes of memory bugs that have haunted C and C++ for decades. That is a solved problem, and Rust solved it.

You need a package ecosystem. You need incremental builds. You need CI that runs in minutes, not hours. You need a language other people on your team have used.

Rust wins every one of those today.

## When the Rattle idea matters

The Rattle idea — machine-checked contracts proving functional correctness — matters when the cost of a logical bug is catastrophic and the logic is subtle enough that testing cannot cover the space.

Examples where this direction eventually matters:

- **Financial settlement** — a one-cent rounding error in a ledger propagates. A proof that balances add up covers inputs that tests never tried.
- **Cryptographic protocol implementations** — proving key agreement properties rather than relying on test vectors.
- **Medical device software** — where regulatory bodies are beginning to accept proof over testing.

Right now, Rattle is not the tool for any of these. But the idea — contracts verified by machine rather than reviewed by humans — is real. Rust made memory safety normal. Rattle is Anthropic's research step toward proving what code does.

## The honest summary

Use Rust for real work. Watch Rattle to understand where verified software is going. Do not confuse a research preview with a production alternative.

---
