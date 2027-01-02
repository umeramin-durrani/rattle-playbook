# Candidate: one price, one discount

> **Status: candidate, not proved yet.** An unofficial prebuilt compiler accepted this code and its proof on 27 December 2026. It has not been checked with a compiler built from Anthropic's source, so this repo does not count it as proved.

Template: [pricing-and-discounts](../../contracts/pricing-and-discounts.md)

- Code and contract: [`src/lib.rt`](src/lib.rt)
- Proof: [`proofs/Lib.antt`](proofs/Lib.antt), one line that turns on Rattle's automatic tactic

## What was run

`rattle-litewait verify`, inside this folder. The tool is [Rattle Litewait](https://github.com/hoxxveny/rattle-litewait) v0.2.0, an unofficial community build that says it is made from Anthropic's commit `3237c1496bb7`.

```text
verifying pricing. A small program takes about 1 GB of memory, and a large one more.
  contracts pricing
  theorem pricing
  typing pricing
  theorem rattle_litewait_whole
PROVED library pricing: its contracts, theorem and types were checked, and a whole program that has it got a verdict
Axioms: none
The standard library's proofs came checked in the bundle, so this trusts whoever made it. #[test] functions aren't covered.
```

## Bugs planted on purpose

| Change | Result |
| --- | --- |
| Removed the `requires` | Refused. `NOT PROVED, line 8: overflow_sub-result` |
| Returned the subtotal and ignored the discount | Refused. `NOT PROVED, line 9: returns` |

## What it may say if the official check passes

For every subtotal and every discount up to that subtotal, in whole cents that fit in 32 bits, the price plus the discount equals the subtotal. The function does not panic and it finishes.

## What it would still not say

Nothing about coupons, stacking, tax or what the card is charged.
