# Anthropic Rattle Playbook

**Proof over promises.**

![Anthropic Rattle Playbook — Proof over promises](visuals/hero.png)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE) [![Status: Illustrative](https://img.shields.io/badge/Status-Illustrative-orange)](start-here/honest-limits.md) [![Affiliation: Unofficial](https://img.shields.io/badge/Affiliation-Unofficial-gray)](#) [![Platform: x86-64 Linux](https://img.shields.io/badge/Platform-x86--64_Linux-lightgrey)](#)

I am Umer, an AI technical project manager in Karachi, Pakistan. When Anthropic released Rattle in December 2026 I wanted to know one thing. Can a product rule like "a refund can never be bigger than the payment" become something a machine checks?

This is my notebook from that question, open for anyone. It has 21 product rules written as contract sketches, an agent skill that turns a spec into a first draft, and guides in plain English for people who do not write compilers.

> **Honesty box**
>
> This is my own project. Anthropic did not make it, check it or approve it.
>
> The 21 templates are sketches. **None of them is proved.** Read each one as the promise a real program would have to keep, not as a promise this page keeps for you. Please do not paste them into a product.
>
> I got this wrong at first. My early pages said a small sketch could rule out double charges. It could not, and a list maintainer told me so. I am rewriting every template, a few each day. The new ones say what the code would promise, what it would not, and what has to be stored to make the real rule true.
>
> If you find a line that claims too much, [open an issue](https://github.com/umeramin-durrani/rattle-playbook/issues). I will fix it and say so in the [changelog](CHANGELOG.md).

---

## What is Rattle

Rattle is a programming language from Anthropic that looks a lot like Rust. You write what a function needs in `requires` and what it promises in `ensures`. When you build with proofs on, the build fails unless those promises are proved. The proofs are written in AnTT, the proof assistant that comes with it.

It is a research preview. Anthropic says it is not maintained, not security audited and has known holes. It makes programs for x86-64 Linux only. Building the compiler from source takes four to six hours on 12 cores and 32 GiB of memory. The [official repository](https://github.com/anthropics/rattle) is always the final word.

New to contracts? Start [here](start-here/what-is-rattle.md).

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
