# Honest Limits

Rattle is interesting. It is also not ready for production use. This page tells you where the boundaries are.

## Research preview

Released 17 December 2026. Research preview means it works for demonstration and exploration, not for shipping systems that people depend on.

## Not maintained, not accepting contributions

The Rattle compiler is not under active maintenance. Issues are not being triaged. Pull requests are not being reviewed or merged. If you find a bug, you cannot fix it upstream. If you need a feature, you cannot add it.

This matters. Every open-source project you use for production depends on some combination of maintenance velocity and community responsiveness. Rattle has neither right now.

## Not security audited, known holes

Rattle has not undergone a third-party security audit. The compiler itself has known holes — places where the proof system can be circumvented or where the type system does not enforce what it claims to enforce. Using Rattle to verify security-critical properties means trusting un-audited proof machinery.

## Platform constraint

x86-64 Linux only. No macOS, no Windows, no ARM. If your team runs a different platform, Rattle does not run.

## Build cost

A full Rattle compiler build takes four to six hours and requires thirty-two gigabytes of RAM. Incremental builds are not documented as a reliable workflow. If your CI budget is tight, this is a hard constraint.

## What proof does NOT cover

A common misunderstanding: proving a contract correct does not prove the system is correct. Here is what Rattle's proofs do not cover:

- **Wrong specification** — if your `requires` and `ensures` clauses describe the wrong behavior, the compiler faithfully proves the wrong thing. A verified bug is still a bug.
- **Hardware behavior** — proofs operate at the software level. They do not cover CPU errata, memory corruption from faulty hardware, or side-channel leaks through cache timing.
- **Environment assumptions** — proofs assume the runtime behaves as specified. If the operating system, runtime, or hardware violates those assumptions, the proof does not hold.
- **Contract completeness** — you can only prove what you write contracts for. Unspecified behavior is unproven behavior.

## Decision rule

Use Rattle if: you are a researcher, a language explorer, or a technical leader mapping the future of verified software. The investment makes sense when your goal is learning, not shipping.

Do not use Rattle if: you are building something people depend on right now. The maintenance gap, audit gap, and platform constraint make it unsuitable. Use a maintained, audited language. Watch Rattle for signals about where the field is going.

The templates in this repo are illustrative. They are not verified. They show what contracts *could* look like — not what Rattle has proven. Treat them as design documentation, not as tested code.

---
