# Candidate: reserved never passes on hand

> **Status: candidate, not proved yet.** An unofficial prebuilt compiler accepted this code and its proof on 27 December 2026. It has not been checked with a compiler built from Anthropic's source, so this repo does not count it as proved.

Template: [inventory-and-stock](../../contracts/inventory-and-stock.md)

- Code and contract: [`src/lib.rt`](src/lib.rt)
- Proof: [`proofs/Lib.antt`](proofs/Lib.antt), one line that turns on Rattle's automatic tactic

## What was run

`rattle-litewait verify`, inside this folder. The tool is [Rattle Litewait](https://github.com/hoxxveny/rattle-litewait) v0.2.0, an unofficial community build that says it is made from Anthropic's commit `3237c1496bb7`.

```text
verifying stock. A small program takes about 1 GB of memory, and a large one more.
  contracts stock
  theorem stock
  typing stock
  theorem rattle_litewait_whole
PROVED library stock: its contracts, theorem and types were checked, and a whole program that has it got a verdict
Axioms: none
The standard library's proofs came checked in the bundle, so this trusts whoever made it. #[test] functions aren't covered.
```

## Bugs planted on purpose

| Change | Result |
| --- | --- |
| Compared with all stock, not free stock | Refused. `NOT PROVED, line 27: overflow_add-reserved` |
| Let anyone release more than was reserved | Refused. `NOT PROVED, line 40: overflow_sub-reserved` |

## What it may say if the official check passes

Any verified code that uses this type, in any order of reserve and release, cannot reserve more units than are on hand for that value.

## What it would still not say

Nothing about two servers, a database row, expired holds or units that are lost or damaged.
