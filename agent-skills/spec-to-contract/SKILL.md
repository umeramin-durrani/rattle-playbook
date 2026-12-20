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
4. **Translate acceptance criteria to requires/ensures.** Every criterion becomes a `requires` (what must hold before) or `ensures` (what must hold after). Label each draft as **illustrative** — syntax pending real review against AnTT spec.
5. **Write what this proves.** Plain English. Example: "Proves no refund exceeds original charge amount." Not "proves correctness."
6. **Write the failure story.** Describe the hidden rule breaking in one scenario. This surfaces gaps before anyone builds.
7. **Flag open questions.** Missing: per-actor limits, permission model, what counts as "same user," timeout values. Do not guess.
8. **Honest limits at the bottom.** Restate: illustrative only, not verified Rattle code, official skills for real syntax.

## Output template

```markdown
# Contract draft: [feature name]

## Promise
[One sentence]

## Invariant
[One sentence]

## Requires
- `requires` line 1
- `requires` line 2

## Ensures
- `ensures` line 1
- `ensures` line 2

## What this proves
[Plain English]

## Failure story
[What goes wrong without this contract]

## Open questions
- [Decision needed]
- [Decision needed]

## Limits
Illustrative draft. Not verified Rattle code. See official skills/rattle and skills/antt for syntax.
```

## Rules

- Never claim verified syntax.
- Never invent CLI commands or API shapes.
- Flag missing decisions instead of guessing.
- If the spec involves money, permissions, or irreversible actions, stop and ask before drafting.

## Example mini run — booking a session

**Input:** "Users can book a 30-minute slot."

**Promise:** "A user can reserve one 30-minute slot at a time."

**Invariant:** "No two confirmed bookings share the same time slot."

**Requires:** `requires user.has_account == true && slot.is_open == true`

**Ensures:** `ensures booking.confirmed == true && conflicts(booking, existing_bookings) == false`

**What this proves:** You cannot confirm a booking that overlaps another confirmed booking.

**Failure story:** Two users click "book" for the same slot in the same second. Without the invariant, both succeed and someone gets double-booked.

**Open questions:** What counts as "same slot" — exact 30-min window or any overlap? Who cancels if both hit confirm simultaneously?
