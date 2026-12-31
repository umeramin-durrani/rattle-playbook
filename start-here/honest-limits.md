# Honest Limits

Rattle is interesting. It is also not ready for production use. This page tells you where the boundaries are.

## Research preview

Released 17 December 2026. Research preview means it works for demonstration and exploration, not for shipping systems that people depend on.

## Not maintained, not accepting contributions

Anthropic's README says it in one line: not maintained and not accepting contributions. So plan as if a bug you find will not be fixed upstream. Independent forks exist, and they are not Anthropic's.

This matters. Every open-source project you use for production depends on some combination of maintenance velocity and community responsiveness. The official repository offers neither right now.

## Not security audited, known holes

The official README says Rattle is not security audited, and that both Rattle and AnTT have known holes. The [threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) lists them, along with everything you have to trust. One example: the step that reads your source code is trusted, not proved.

## Platform constraint

The official version targets x86-64 Linux only. Community projects are working on other systems.

## Build cost

The official docs ask for four to six hours on 12 cores and 32 GiB of memory to build the compiler. That happens once. Using it asks for 16 GiB. People have reported builds with far less memory, and there are unofficial prebuilt compilers. If you use one, you also trust whoever made it.

## What proof does NOT cover

A common misunderstanding: proving a contract correct does not prove the system is correct. Here is what Rattle's proofs do not cover:

- **Wrong specification** — if your `requires` and `ensures` clauses describe the wrong behavior, the compiler faithfully proves the wrong thing. A verified bug is still a bug.
- **Hardware behavior** — proofs operate at the software level. They do not cover CPU errata, memory corruption from faulty hardware, or side-channel leaks through cache timing.
- **Environment assumptions** — proofs assume the runtime behaves as specified. If the operating system, runtime, or hardware violates those assumptions, the proof does not hold.
- **Contract completeness** — you can only prove what you write contracts for. Unspecified behavior is unproven behavior.
- **Running out of room** — a proved program can still stop because it ran out of stack or memory.
- **Other programs** — a contract covers this program. It does not cover the database, the payment provider or a second server.

## Decision rule

Use Rattle if: you are a researcher, a language explorer, or a technical leader mapping the future of verified software. The investment makes sense when your goal is learning, not shipping.

Do not use Rattle if: you are building something people depend on right now. The maintenance gap, audit gap, and platform constraint make it unsuitable. Use a maintained, audited language. Watch Rattle for signals about where the field is going.

The templates in this repo are illustrative. They are not verified. They show what contracts *could* look like — not what Rattle has proven. Treat them as design documentation, not as tested code.

---
