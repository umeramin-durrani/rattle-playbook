# Contributing

This is an illustrative playbook, not an official Anthropic project. The contribution bar is set accordingly.

## Honesty standards

Every template in `contracts/` is labeled **Illustrative**. Do not remove that label. The label changes only when the repo holds the code, the proof, the exact compiler, the command and its output. Say whether the compiler was built from the official source.

## Factual corrections welcome

If a contract misstates Rattle syntax, misquotes AnTT, or contradicts the official guide, open a PR or issue. Cite the official docs. Corrections to accuracy are the most useful contributions.

## Template format

Each contract file follows this shape:

1. The promise, as a short story
2. Acceptance criteria
3. Contract sketch, with inputs in the function's first line and only conditions inside `requires` and `ensures`
4. What the real rule needs: the stored state and the atomic step
5. What the sketch aims at, and what it does not
6. Failure story
7. Honest limits

The [contracts index](contracts/README.md) explains the format.

Keep the voice short and plain-spoken. No walls of text.

## No affiliation claims

Do not add Anthropic branding, logos, or language that implies endorsement. This repo is independent. References to the official Rattle project should use its exact name and link to `github.com/anthropics/rattle`.

## PR process

1. Fork the repo.
2. Make your change in a branch.
3. Open a PR with a short description and the template it touches.
4. Wait for review. Maintainers may ask you to soften language or restore illustrative labels.

We do not accept contributions that claim verified status for unverified templates.
