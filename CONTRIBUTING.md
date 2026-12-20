# Contributing

This is an illustrative playbook, not an official Anthropic project. The contribution bar is set accordingly.

## Honesty standards

Every template in `contracts/` is labeled **Illustrative**. Do not remove that label. If you believe a contract compiles or comes close, say so in the PR description with evidence — but keep the label until it is verified.

## Factual corrections welcome

If a contract misstates Rattle syntax, misquotes AnTT, or contradicts the official guide, open a PR or issue. Cite the official docs. Corrections to accuracy are the most useful contributions.

## Template format

Each contract file follows this shape:

1. Scenario — one sentence, plain English
2. Hidden failure — what goes wrong without a contract
3. Simple rule — the invariant in one line
4. Rattle sketch — AnTT-style `requires` / `ensures` pseudocode
5. Reader question — a prompt to think about edge cases

Keep the voice short and plain-spoken. No walls of text.

## No affiliation claims

Do not add Anthropic branding, logos, or language that implies endorsement. This repo is independent. References to the official Rattle project should use its exact name and link to `github.com/anthropics/rattle`.

## PR process

1. Fork the repo.
2. Make your change in a branch.
3. Open a PR with a short description and the template it touches.
4. Wait for review. Maintainers may ask you to soften language or restore illustrative labels.

We do not accept contributions that claim verified status for unverified templates.
