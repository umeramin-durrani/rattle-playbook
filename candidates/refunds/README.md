# Candidate: refunds never pass the payment

> **Status: candidate, not proved yet.** An unofficial prebuilt compiler accepted this code and its proof on 27 December 2026. It has not been checked with a compiler built from Anthropic's source, so this repo does not count it as proved.

Template: [payments-and-refunds](../../contracts/payments-and-refunds.md)

- Code and contract: [`src/lib.rt`](src/lib.rt)
- Proof: [`proofs/Lib.antt`](proofs/Lib.antt), one line that turns on Rattle's automatic tactic

## What was run

`rattle-litewait verify`, inside this folder. The tool is [Rattle Litewait](https://github.com/hoxxveny/rattle-litewait) v0.2.0, an unofficial community build that says it is made from Anthropic's commit `3237c1496bb7`.

```text
verifying refunds. A small program takes about 1 GB of memory, and a large one more.
  contracts refunds
  theorem refunds
  typing refunds
  theorem rattle_litewait_whole
PROVED library refunds: its contracts, theorem and types were checked, and a whole program that has it got a verdict
Axioms: none
The standard library's proofs came checked in the bundle, so this trusts whoever made it. #[test] functions aren't covered.
```

## Bugs planted on purpose

| Change | Result |
| --- | --- |
| Compared with the whole charge, not what is left | Refused. `NOT PROVED, line 28: overflow_add-refunded` |
| Said yes without saving the new total | Refused. `NOT PROVED, line 32: returns-clause-accepted` |

## What it may say if the official check passes

Any verified code that uses this type, in any order of calls, cannot refund more than was captured on that value. A refused refund changes nothing.

## What it would still not say

Nothing about charging a card twice, the payment provider, currency, or two servers that each hold a copy.
