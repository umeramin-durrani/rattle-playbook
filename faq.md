# FAQ

**Is this an official Anthropic project?**

No. This playbook is written and maintained by Umer Amin Durrani independently. It references the official Rattle repository but is not affiliated with or endorsed by Anthropic.

**Are the templates verified?**

No. Every template is labeled Illustrative. They have not been compiled against the Rattle compiler. They have no function body, so there is nothing to prove yet. The older sketches used a made up shape, with inputs listed inside `requires`. I am moving every template to the notation of the official guide. Rattle is a research preview, so that notation can change too.

**Can I use these in production?**

No. Not yet. Read [start-here/honest-limits.md](start-here/honest-limits.md) for the full list of caveats. The honest answer is: wait until Rattle exits research preview and someone audits the compiler.

**Do I need to compile Rattle to use this playbook?**

No. The playbook is markdown. You read it, adapt the patterns, and write your own contracts. Building the compiler from source needs x86-64 Linux and, by the official docs, four to six hours on 12 cores with 32 GiB of memory. Using a finished compiler needs 16 GiB.

**I am a PM. Why should I care about Rattle?**

Because the contracts in this playbook give you a shared language with your engineering team. Writing a rule as `requires` and `ensures` shows you what the rule forgot to say. That helps even if nobody on your team ever builds Rattle. The for-pms guide walks through the translation.

**How is this different from writing tests?**

A test checks the inputs you thought of. A proved contract covers every input its `requires` allows. An unproved contract, like the ones here, covers nothing yet. You still need tests, because a contract can be true and still say too little.

**How does this compare to Rust?**

Rust gives you memory safety through the borrow checker at compile time. Rattle can also prove that a function does what its contract says. That is not the same as having the right logic. If the contract is wrong or leaves something out, the proof is still happy. A proved program can also still run out of memory or stack.

**What is the agent skill in this repo?**

The agent skill (`agent-skills/spec-to-contract/SKILL.md`) is a structured prompt that teaches Claude how to read a plain-language spec and write a first contract draft with a list of open questions. It does not replace the official `skills/rattle` and `skills/antt`.

**What license covers this repo?**

The playbook text and templates are MIT. The upstream Rattle project is Apache-2.0. See [ATTRIBUTION.md](ATTRIBUTION.md) for the full notice.

**Can I contribute?**

Yes. See [CONTRIBUTING.md](CONTRIBUTING.md). Factual corrections and new illustrative templates are welcome. A template with a real body and a proof is even more welcome, if you include the exact compiler, the command and the output.
