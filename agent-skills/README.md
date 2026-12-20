# Agent Skills

This folder contains agent skills for the Rattle Playbook.

## What is an agent skill?

An agent skill is a scoped instruction set an AI agent reads before working on a specific task. It defines inputs, steps, output format, and guardrails for one kind of work — like drafting contracts, reviewing templates, or translating specs.

## Official vs. Playbook skills

| Skill | Source | Role |
|-------|---------|------|
| `skills/rattle` | `anthropics/rattle` repo | Rattle language syntax, build workflow, compiler invocation |
| `skills/antt` | `anthropics/rattle` repo | AnTT contract syntax (requires/ensures), proof patterns |
| `spec-to-contract` | this playbook | PM layer: turns prose specs into illustrative contract drafts with plain-English proof summaries |

The two official skills are maintained by Anthropic. They are the source of truth for Rattle and AnTT syntax.

This playbook's `spec-to-contract` skill wraps that workflow for product and builder contexts. It does not replace the official skills and does not clone their content.

## How to use

Copy a skill folder into your agent skills directory per your tool's documentation. When you invoke the agent for that task, reference the skill by name.

For real Rattle contracts, always load the official `skills/rattle` and `skills/antt` first.
