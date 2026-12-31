---
name: spec-to-contract
description: Turn a product spec, user story, or acceptance criteria into a Rattle-style contract draft (requires/ensures), plain-English proof summary, and open questions. Use when a PM or builder wants specs made precise before implementation. Illustrative drafts only; not verified Rattle code.
license: MIT
---

# Spec to Contract

When to use: someone on your team wrote a spec, story, or acceptance criteria and you want it tight enough to build against — or to spot gaps before code touches it.

**First step:** load the official Anthropic agent skills `skills/rattle` and `skills/antt` from the `anthropics/rattle` repository. They carry the real syntax, proof workflow, and current AnTT reference. This skill adds a PM layer on top. It does not replace or clone those skills.

## Inputs you need

- The spec / user story / acceptance criteria (any format)
- Domain basics (what money moves, who has permissions, what is irreversible)
- Any failure modes the team already worries about

## Workflow

1. **Find the promise.** Every spec makes one. Write it in one sentence: "The system will [verb] [thing] for [actor] when [condition]."
2. **Find the invariant.** The thing that must stay true across all states — balances never negative, slots never double-occupied, sessions expire cleanly.
3. **Hunt vague words.** "Handle errors gracefully," "performant," "secure." Each hides a decision. List them as open questions.
4. **Translate acceptance criteria to requires/ensures.** Every criterion becomes a `requires` (what must hold before) or `ensures` (what must hold after). Inputs belong in the function signature, never inside `requires`: both clauses hold conditions only. Label each draft as **illustrative** — syntax pending real review against AnTT spec.
5. **Write what the sketch is aiming at.** Plain English, and only as strong as the sketch. Example: "Aims to keep one refund at or under the original charge." Not "proves correctness," and not "rules out double charges" when the sketch only describes a single call. If a rule needs state between calls — a stored idempotency key, a coupon marked used, an atomic stock update — say so in the draft instead of letting one contract claim it.
6. **Write the failure story.** Describe the hidden rule breaking in one scenario. This surfaces gaps before anyone builds.
7. **Flag open questions.** Missing: per-actor limits, permission model, what counts as "same user," timeout values. Do not guess.
8. **Honest limits at the bottom.** Restate: illustrative only, not verified Rattle code, official skills for real syntax.

## Output template

````markdown
# Contract draft: [feature name]

## Promise
[One sentence]

## Invariant
[One sentence]

## Contract sketch
```rattle
pub fn name(input: Type) -> Type
    requires { one condition }
    ensures { one condition }
```

## Words the clauses use
[Each `specs.` name, in plain English]

## Stored state and atomic step
- Stored state: [what must be saved between calls]
- Atomic step: [what must happen together]

## What it aims at
[Plain English, no stronger than the sketch]

## What it does not promise
[Other calls, other servers, outside providers, wrong input]

## Failure story
[What goes wrong without this contract]

## Open questions
- [Decision needed]
- [Decision needed]

## Limits
Illustrative draft. Not verified Rattle code. See official skills/rattle and skills/antt for syntax.
````

## Rules

- Never claim verified syntax.
- If the function can say no, state when a no is allowed. Code that always says no must break the contract.
- State what must not change, on a yes as well as on a no.
- Clauses cannot call Rattle functions. Any word the language does not know has to be defined in `specs/`.
- Never invent CLI commands or API shapes.
- Inputs go in the signature. `requires` and `ensures` hold conditions only, never a list of typed inputs.
- Match every claim to the scope of the sketch. A single-call contract cannot rule out what a second call does. Words like "proves", "rules out", "eliminates" and "guarantees" are only for code that has actually been compiled and proved, which a draft from this skill has not.
- Name the state a rule depends on. If the invariant only holds when something is stored and checked between calls, write that down as an open question or a limit.
- Flag missing decisions instead of guessing.
- If the spec involves money, permissions, or irreversible actions, stop and ask before drafting.

## Example mini run — booking a session

**Input:** "Users can book a 30 minute slot."

**Promise:** "A slot that is already taken cannot be confirmed again."

**Contract sketch:**

```rattle
pub fn confirm(taken: &mut Vec<u32>, slot: u32) -> bool
    ensures confirmed { result ≡ true → (specs.IsNew slot taken.old × taken.new ≡ taken.old ++ [ slot ]) }
    ensures refused { result ≡ false → ((specs.IsNew slot taken.old → ⊥) × taken.new ≡ taken.old) }
```

**Words the clauses use:** `specs.IsNew slot list` means the slot is nowhere in the list. [Notifications](../../contracts/notifications.md) shows how to define it.

**Stored state:** the list of taken slots. **Atomic step:** check the list and add the slot together.

**What it aims at:** a yes means the slot was free in this list and is taken now. A no means it was already taken. `⊥` means "impossible", so the clause for no says the slot cannot be new.

**What it does not promise:** that two servers with two copies of the list agree. The database has to refuse the second booking.

**Failure story:** Two people click "book" for the same slot in the same second. Both servers read the slot as free, and both say yes.

**Open questions:** Can slots overlap, or are they fixed half hours? Who can cancel, and when is the slot free again?
