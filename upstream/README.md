# Upstream reference

This file documents what this playbook references from the official Rattle project and what it does not include.

## What we reference

- **Language design**: Rust-like syntax, dependently-typed functions, `requires` / `ensures` contracts, AnTT proof language, `.rt` file extension
- **Project structure**: `specs/` and `proofs/` directories, Bazel build targets
- **Build requirements**: x86-64 Linux only, 4-6 hours build time, 32 GiB RAM minimum
- **Release status**: Research preview, released 17 December 2026, not maintained upstream, not accepting contributions, not security audited, known holes
- **License**: Apache-2.0
- **Agent skills**: `skills/rattle` and `skills/antt` — the official Claude agent skills for Rattle development and AnTT proof construction
- **Repository**: `github.com/anthropics/rattle`

These facts are drawn from the public README and documentation in the upstream repository as of December 2026.

## Pinned reference note

> **This playbook reflects Rattle as a research preview snapshot from December 2026.** The upstream project may have changed. Always check [github.com/anthropics/rattle](https://github.com/anthropics/rattle) for the current state of the language, syntax, and build process before acting on any template in this repo.

## What we do NOT take

This repo does not include:

- Mirror copies of upstream files or directories
- Compiled binaries or build artifacts
- Anthropic's logo or visual identity
- Third-party submodules or vendor folders from the upstream repository

## How spec-to-contract builds on official skills

The `skills/rattle/spec-to-contract/SKILL.md` in this repo adapts the structure of the official `skills/rattle` and `skills/antt` skills from `anthropics/rattle`. It translates the official skill pattern — scenario, contract shape, proof obligation — into a PM-friendly flow: natural-language spec → AnTT contract. The adaptation adds illustrative templates and plain-language framing. It does not redistribute or modify the official skill files themselves.

To use the official skills directly, clone `github.com/anthropics/rattle` and reference the skills in its `skills/` directory.
