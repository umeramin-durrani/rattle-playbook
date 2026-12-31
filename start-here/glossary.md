# Glossary

Short definitions, PM-friendly. No jargon without explanation.

**AnTT** — The proof assistant that comes with Rattle, similar to Agda or Lean. Contracts, the definitions they use and the proofs are all written in it. Its own checker checks the proofs.

**Bazel target** — A build-unit definition in the Bazel build system. One rule covers a whole crate: its code, specs and proofs. Building a target also checks its proofs, unless its rule turns them off.

**Contract** — A function-level promise expressed through `requires` (preconditions) and `ensures` (postconditions). A build with proofs on fails unless the function's body is proved to meet its contract.

**.rt file** — A Rattle source file. It holds code and contracts. Specs and proofs are `.antt` files in the `specs/` and `proofs/` folders.

**Dependent type** — A type that depends on a value. In practice, this means the type system can express relationships like "an array of length N" or "a positive integer greater than zero." Dependent types let your contracts talk about actual program values, not just abstract types.

**Ensures** — A postcondition. A promise the function makes about its output or final state. Written as `ensures { … }` after the signature. It holds if the function returns. On its own it does not say that the function returns.

**Illustrative (vs verified)** — Templates and examples in this repo are illustrative. They show what contracts *could* look like. The templates have no body and no proof. Verified would mean that a Rattle build checked the proof of a real function.

**Invariant** — A fact that stays true. In Rattle, a type can carry one: verified code that makes or changes such a value has to prove it, and code that receives one can rely on it. Loops have invariants too.

**Proof** — A machine-checked demonstration that a contract holds. The compiler handles most of the memory safety part and leaves a list of goals. A tactic, which is an automatic search, can close many of them. The rest are written by hand in `proofs/`.

**Requires** — A precondition. A promise the caller must satisfy before invoking a function. Written as `requires { … }` after the signature. It holds conditions only, never a list of inputs. Every verified caller has to prove it, and nothing checks it while the program runs.

**Research preview** — Rattle's current status. It is functional but not production-ready: not maintained, not audited, not accepting contributions, with known issues, platform-restricted, and expensive to build. See [honest-limits.md](./honest-limits.md).

**Spec** — A definition that contracts use, written in AnTT in the `specs/` folder. Contracts themselves sit in the code, next to their function.

---
