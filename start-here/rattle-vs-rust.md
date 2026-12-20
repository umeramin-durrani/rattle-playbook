# Rattle vs Rust

An honest comparison for people who know Rust and want to understand where Rattle fits.

## The short version

Rust eliminates memory bugs and data races at compile time. Rattle eliminates logical bugs by proving functional contracts. They solve overlapping but distinct problems. Rust is production-ready. Rattle is a research signal.

## Comparison

| Dimension | Rust | Rattle |
|---|---|---|
| **Syntax feel** | Familiar: `fn`, `let`, `match`, traits, lifetimes | Familiar: same `fn`, `let`, `struct` shape — borrow checker influence visible |
| **Safety model** | Ownership + borrow checker + type system guarantees memory safety and thread safety | Dependent types + `requires`/`ensures` contracts + SMT-backed proof of functional correctness |
| **What it proves** | No use-after-free, no double-free, no data races | If preconditions hold, postconditions hold — functional contract is satisfied |
| **Maturity** | 1.0 in 2015, 2024 edition, massive ecosystem, production at Meta/Google/Cloudflare | Research preview, December 2026, not maintained, not audited, x86-64 Linux only |
| **Ecosystem** | Crates.io, cargo, mature tooling, 300K+ crates | No package registry, no community tooling, one build system (Bazel) |
| **Build experience** | Incremental compilation, seconds to minutes | 4–6 hours, 32 GiB RAM, full rebuild |
| **Production use** | Widely deployed | None — this is not a production language |
| **Proof effort** | Zero — the compiler handles everything | Real effort: you write contracts and sometimes proofs by hand |

## When Rust wins, today

You are writing systems software — OS kernels, databases, web servers. Rust is stable, audited, and has a decade of production evidence. Rust's borrow checker catches entire classes of memory bugs that have haunted C and C++ for decades. That is a solved problem, and Rust solved it.

You need a package ecosystem. You need incremental builds. You need CI that runs in minutes, not hours. You need a language other people on your team have used.

Rust wins every one of those today.

## When the Rattle idea matters

The Rattle idea — machine-checked contracts proving functional correctness — matters when the cost of a logical bug is catastrophic and the logic is subtle enough that testing cannot cover the space.

Examples where this direction eventually matters:

- **Financial settlement** — a one-cent rounding error in a ledger propagates. Proving balance invariants holds under every code path is more reliable than test coverage.
- **Cryptographic protocol implementations** — proving key agreement properties rather than relying on test vectors.
- **Medical device software** — where regulatory bodies are beginning to accept proof over testing.

Right now, Rattle is not the tool for any of these. But the idea — contracts verified by machine rather than reviewed by humans — is real. Rust gave us memory safety. The next leap is functional correctness, and Rattle is Anthropic's research step in that direction.

## The honest summary

Use Rust for real work. Watch Rattle to understand where verified software is going. Do not confuse a research preview with a production alternative.

---
