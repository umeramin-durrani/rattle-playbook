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
> The 21 templates are sketches. **None of them is proved.** Three small [candidates](candidates/README.md) have a real body and a proof that an unofficial build accepted. I do not count them until a compiler built from Anthropic's source says the same. Read each template as the promise a real program would have to keep, not as a promise this page keeps for you. Please do not paste them into a product.
>
> I got this wrong at first. My early pages said a small sketch could rule out double charges. It could not, and a list maintainer told me so. Every template now says what the code would promise, what it would not, and what has to be stored to make the real rule true.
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
| **Product Managers** | [for-pms/spec-to-contract.md](for-pms/spec-to-contract.md) | Turn acceptance criteria into contract sketches |
| **AI Builders** | [agent-skills/spec-to-contract/SKILL.md](agent-skills/spec-to-contract/SKILL.md) | A skill that drafts a contract and lists what is still undecided |

---

## Before and after

**Before:** "A discount can never make the price go below zero."

**After:**

```rattle
#[total]
pub fn final_price(subtotal: u32, discount: u32) -> u32
    requires { discount ≤ subtotal }
    ensures { result + discount ≡ subtotal }
```

The types sit in the first line. `requires` holds one condition, `ensures` holds one condition, and there is no room to hide a wish. This is a sketch in the notation of the [official guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md). More of them in [before and after](examples/before-after.md).

---

## The 21 templates

Every template has the product story, the rules in plain words and a contract sketch. The middle column is the goal, not a result. They all follow [one format](contracts/README.md#the-sketch-format), which ends with what the sketch would not promise.

| Template | The rule it aims at | Status |
|---------------|-----------|--------|
| [payments-and-refunds.md](contracts/payments-and-refunds.md) | Refunds never add up to more than was captured | Illustrative |
| [booking-no-double-book.md](contracts/booking-no-double-book.md) | The same resource must not hold overlapping reservations | Illustrative |
| [permissions-and-roles.md](contracts/permissions-and-roles.md) | Only an admin can change a role | Illustrative |
| [ai-agent-guardrails.md](contracts/ai-agent-guardrails.md) | Agent actions stay within the policy envelope defined by the principal | Illustrative |
| [inventory-and-stock.md](contracts/inventory-and-stock.md) | Available stock never goes below zero after a transaction | Illustrative |
| [pricing-and-discounts.md](contracts/pricing-and-discounts.md) | Final price equals base minus applicable discounts, never negative | Illustrative |
| [api-request-response.md](contracts/api-request-response.md) | A 200 always has a body and the right version | Illustrative |
| [data-pipeline-invariants.md](contracts/data-pipeline-invariants.md) | Every row in scope arrives, and nothing else does | Illustrative |
| [auth-and-sessions.md](contracts/auth-and-sessions.md) | A session cannot be used after its expiry timestamp | Illustrative |
| [rate-limiting.md](contracts/rate-limiting.md) | Requests exceeding the window budget are rejected before processing | Illustrative |
| [file-upload.md](contracts/file-upload.md) | Uploaded bytes never exceed the declared size limit | Illustrative |
| [notifications.md](contracts/notifications.md) | An event is recorded for sending at most once | Illustrative |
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

## Agent skill

One skill ships in this repo. It helps an agent turn a product spec into a first contract draft and a list of open questions. It does not write proofs. For real Rattle, load the two official skills, `skills/rattle` and `skills/antt`, from [anthropics/rattle](https://github.com/anthropics/rattle) first.

- [spec-to-contract](agent-skills/spec-to-contract/SKILL.md)

---

## FAQ

Quick answers to common questions live in [faq.md](faq.md).

---

## Honest limits

Before you copy any template into production, read [start-here/honest-limits.md](start-here/honest-limits.md). It covers what Rattle cannot do today.

---

## Author

Umer Amin Durrani, AI Technical PM, Karachi, Pakistan.

- Website: [umer-amin.vercel.app](https://umer-amin.vercel.app)
- DEV: [dev.to/umeramindurrani](https://dev.to/umeramindurrani)
- Hashnode: [umeramindurrani.hashnode.dev](https://umeramindurrani.hashnode.dev)
- Medium: [medium.com/@umeramindurrani](https://medium.com/@umeramindurrani)

If this playbook saved you time, [star the repo](https://github.com/umeramin-durrani/rattle-playbook).

---

## Links

- [Contributing](CONTRIBUTING.md): how to suggest corrections or new templates
- [Roadmap](ROADMAP.md): where this is heading
- [License](LICENSE): MIT for this playbook
- [Attribution](ATTRIBUTION.md): upstream credits and Apache-2.0 notice
