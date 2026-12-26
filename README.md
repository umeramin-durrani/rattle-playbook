# Anthropic Rattle Playbook

**Proof over promises.**

![Anthropic Rattle Playbook — Proof over promises](visuals/hero.png)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE) [![Status: Illustrative](https://img.shields.io/badge/Status-Illustrative-orange)](start-here/honest-limits.md) [![Affiliation: Unofficial](https://img.shields.io/badge/Affiliation-Unofficial-gray)](#) [![Platform: x86-64 Linux](https://img.shields.io/badge/Platform-x86--64_Linux-lightgrey)](#)

> **Honesty box:** This playbook is **unofficial and illustrative**. It is not affiliated with Anthropic. The templates are spec sketches for learning and discussion. They are not valid Rattle code, none of them has been compiled or proved, and they should not be copied into a codebase as contracts. Where a page describes a rule, read it as the goal a real implementation would have to meet, not as something the sketch already guarantees. Always check the [official Rattle repo](https://github.com/anthropics/rattle) for the current state of the language and the real syntax.

---

## What is Rattle

Rattle is Anthropic's research-preview language: a Rust-like, dependently-typed system where you write `requires` / `ensures` contracts in AnTT, write `.rt` files with `specs/` and `proofs/` alongside, and build with Bazel. It targets x86-64 Linux. The compiler requires 4-6 hours and 32 GiB RAM. It has known gaps and is not security audited.

If you have never seen a contract before, start [here](start-here/what-is-rattle.md).

---

## Pick your door

![Choose your door: Everyone, Product Managers, AI Builders](visuals/three-doors.png)

| Who you are | Start here | What you get |
|-------------|-----------|--------------|
| **Everyone** | [what-is-rattle.md](start-here/what-is-rattle.md) | Mental model, vocabulary, honest limits |
| **Product Managers** | [for-pms/spec-to-contract.md](for-pms/spec-to-contract.md) | Turn acceptance criteria into AnTT contracts |
| **AI Builders** | [agent-skills/spec-to-contract/SKILL.md](agent-skills/spec-to-contract/SKILL.md) | Structured skill for Claude to generate Rattle contracts |

---

## Before and after

A spec sentence becomes a contract.

![Before and after: from natural language spec to Rattle contract](visuals/before-after.png)

*Before: "No double booking for the same resource."*
*After: `ensures result.conflicts.is_empty()` — one line that states the rule precisely (illustrative sketch).*

---

## Template grid

![Anatomy of a contract template: PM brief, acceptance criteria, contract, what this proves, status](visuals/contract-anatomy.png)

Each contract below is a **markdown illustration**. None is valid, compiled Rattle. They follow the same structure so you can see patterns across domains, and the invariant column states the goal each sketch is aiming at, not a proven result.

| Contract file | Invariant | Status |
|---------------|-----------|--------|
| [payments-and-refunds.md](contracts/payments-and-refunds.md) | A payment and its refund must not both succeed without a state transition | Illustrative |
| [booking-no-double-book.md](contracts/booking-no-double-book.md) | The same resource must not hold overlapping reservations | Illustrative |
| [permissions-and-roles.md](contracts/permissions-and-roles.md) | Every operation checks the caller's role before execution | Illustrative |
| [ai-agent-guardrails.md](contracts/ai-agent-guardrails.md) | Agent actions stay within the policy envelope defined by the principal | Illustrative |
| [inventory-and-stock.md](contracts/inventory-and-stock.md) | Available stock never goes below zero after a transaction | Illustrative |
| [pricing-and-discounts.md](contracts/pricing-and-discounts.md) | Final price equals base minus applicable discounts, never negative | Illustrative |
| [api-request-response.md](contracts/api-request-response.md) | Every response shape matches the declared schema for its status code | Illustrative |
| [data-pipeline-invariants.md](contracts/data-pipeline-invariants.md) | Records lost between stages are zero at steady state | Illustrative |
| [auth-and-sessions.md](contracts/auth-and-sessions.md) | A session cannot be used after its expiry timestamp | Illustrative |
| [rate-limiting.md](contracts/rate-limiting.md) | Requests exceeding the window budget are rejected before processing | Illustrative |
| [file-upload.md](contracts/file-upload.md) | Uploaded bytes never exceed the declared size limit | Illustrative |
| [notifications.md](contracts/notifications.md) | Every event that matches a subscription fires exactly one notification | Illustrative |
| [subscriptions-and-renewals.md](contracts/subscriptions-and-renewals.md) | A cancelled subscription never renews or charges again | Illustrative |
| [orders-and-fulfillment.md](contracts/orders-and-fulfillment.md) | An order is never delivered before everything shipped | Illustrative |
| [comments-and-moderation.md](contracts/comments-and-moderation.md) | Removed comments stay removed on every surface | Illustrative |
| [webhook-delivery.md](contracts/webhook-delivery.md) | Every event is delivered or parked in dead letter, never dropped | Illustrative |
| [search-and-pagination.md](contracts/search-and-pagination.md) | Paging shows every matching record exactly once | Illustrative |
| [soft-delete-and-restore.md](contracts/soft-delete-and-restore.md) | Deleted means gone from every surface | Illustrative |
| [password-reset.md](contracts/password-reset.md) | A reset link works once, briefly, for one account only | Illustrative |
| [cart-and-checkout.md](contracts/cart-and-checkout.md) | Screen, card, and receipt totals are the same number | Illustrative |
| [audit-log.md](contracts/audit-log.md) | Every sensitive action leaves a record nobody can rewrite | Illustrative |

---

## Agent skills

Two skills ship in this repo, modeled on the official `skills/rattle` and `skills/antt` from the [anthropics/rattle](https://github.com/anthropics/rattle) repository. They give Claude a structured way to generate Rattle specs and AnTT proofs from natural-language requirements.

- [skills/rattle/SKILL.md](agent-skills/spec-to-contract/SKILL.md) — spec-to-contract skill

These are illustrative adaptations, not mirrors of the official skill definitions.

---

## FAQ

Quick answers to common questions live in [faq.md](faq.md).

---

## Honest limits

Before you copy any template into production, read [start-here/honest-limits.md](start-here/honest-limits.md). It covers what Rattle cannot do today.

---

## Author

Umer Amin Durrani — AI Technical PM.

- Website: [umer-amin.vercel.app](https://umer-amin.vercel.app)
- DEV: [dev.to/umeramindurrani](https://dev.to/umeramindurrani)
- Hashnode: [umeramindurrani.hashnode.dev](https://umeramindurrani.hashnode.dev)
- Medium: [medium.com/@umeramindurrani](https://medium.com/@umeramindurrani)

If this playbook saved you time, [star the repo](https://github.com/umeramin-durrani/rattle-playbook).

---

## Links

- [Contributing](CONTRIBUTING.md) — how to suggest corrections or new templates
- [Roadmap](ROADMAP.md) — where this is heading
- [License](LICENSE) — MIT for this playbook
- [Attribution](ATTRIBUTION.md) — upstream credits and Apache-2.0 notice
