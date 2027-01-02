# Candidates

Three small templates with a real body and a proof. They wait here until a compiler built from Anthropic's source accepts them.

| Candidate | Unofficial prebuilt | Compiler from official source | Counted as proved here |
| --- | --- | --- | --- |
| [Pricing](pricing/README.md) | Accepted, 27 December 2026 | Not run | No |
| [Refunds](refunds/README.md) | Accepted, 27 December 2026 | Not run | No |
| [Stock](stock/README.md) | Accepted, 27 December 2026 | Not run | No |

Six bugs were planted, two in each. All six were refused.

## The machine

Rattle Litewait v0.2.0, the file with proofs, on a cloud Linux machine with 4 processors and 15 GB of memory. The download matched the checksum its author publishes, `86aff5ea29d33a6e9a3a8a61ef8fab80e4540117b92a5cd9207deff77500c3d1`. A matching checksum shows the file is the one that was published. It does not show that the build is honest, and the author says it is not byte for byte the same as an official one.

## When does a candidate count as proved

When this folder holds the output of a normal build with proofs, from a compiler built from a named commit of [anthropics/rattle](https://github.com/anthropics/rattle), with no axioms, in a small program that uses the code. Then its label changes to Checked, with the date and the commit. The other templates stay Illustrative.
