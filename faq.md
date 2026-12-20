# FAQ

**Is this an official Anthropic project?**

No. This playbook is written and maintained by Umer Amin Durrani independently. It references the official Rattle repository but is not affiliated with or endorsed by Anthropic.

**Are the templates verified?**

No. Every template is labeled Illustrative. They have not been compiled against the Rattle compiler. They follow the documented shape of AnTT contracts, but Rattle is a research preview with known gaps, so syntax and semantics may shift.

**Can I use these in production?**

No. Not yet. Read [start-here/honest-limits.md](start-here/honest-limits.md) for the full list of caveats. The honest answer is: wait until Rattle exits research preview and someone audits the compiler.

**Do I need to compile Rattle to use this playbook?**

No. The playbook is markdown. You read it, adapt the patterns, and write your own contracts. Compiling Rattle is a separate step that requires x86-64 Linux, Bazel, 4-6 hours, and 32 GiB RAM per the official docs.

**I am a PM. Why should I care about Rattle?**

Because the contracts in this playbook give you a shared language with your engineering team. Instead of writing acceptance criteria that get debated in a meeting, you write a `requires` / `ensures` pair that the compiler can check. The for-pms guide walks through the translation.

**How is this different from writing tests?**

Tests check one input. Contracts check all inputs. A unit test says "this case passes." A contract says "no case can fail this way." Tests are necessary. Contracts are complementary. The playbook covers how both fit together in the Rattle model.

**How does this compare to Rust?**

Rust gives you memory safety through the borrow checker at compile time. Rattle goes further: it checks functional properties — that a function actually does what its spec promises — through dependent types. Rust guarantees you will not segfault. Rattle guarantees you will not have the wrong logic. They can be used together.

**What is the agent skill in this repo?**

The agent skill (`skills/rattle/spec-to-contract/SKILL.md`) is a structured prompt that teaches Claude how to read a plain-language spec and produce a Rattle contract. It is modeled on the official `skills/rattle` and `skills/antt` from the anthropics/rattle repository but adapted for this playbook's illustrative context.

**What license covers this repo?**

The playbook text and templates are MIT. The upstream Rattle project is Apache-2.0. See [ATTRIBUTION.md](ATTRIBUTION.md) for the full notice.

**Can I contribute?**

Yes. See [CONTRIBUTING.md](CONTRIBUTING.md). Factual corrections and new illustrative templates are welcome. Verified templates are not possible until Rattle itself stabilizes.
