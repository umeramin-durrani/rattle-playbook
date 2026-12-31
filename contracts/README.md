---
title: Contracts Index
domain: overview
status: illustrative
keywords: [rattle, contracts, index, templates]
---
# Contracts Index
> Status: **Illustrative.** Sketches for learning and spec work. None is proved. See [honest limits](../start-here/honest-limits.md).

## What this folder contains

Product rules written as contract sketches. Each one starts from a story and ends with what the sketch would not promise. Templates are moving to the format below one by one, so a few may still show the old shape.

## Template library

| Template | The rule it aims at | Status |
|----------|---------------|--------|
| [api-request-response](api-request-response.md) | Response shape matches schema | Illustrative |
| [data-pipeline-invariants](data-pipeline-invariants.md) | No silent data loss | Illustrative |
| [auth-and-sessions](auth-and-sessions.md) | Expired means expired | Illustrative |
| [rate-limiting](rate-limiting.md) | Limits actually limit | Illustrative |
| [file-upload](file-upload.md) | Size, type and name checked first | Illustrative |
| [notifications](notifications.md) | Recorded for sending at most once | Illustrative |
| [subscriptions-and-renewals](subscriptions-and-renewals.md) | Cancelled never renews | Illustrative |
| [orders-and-fulfillment](orders-and-fulfillment.md) | Delivered means shipped | Illustrative |
| [comments-and-moderation](comments-and-moderation.md) | Removed means removed everywhere | Illustrative |
| [permissions-and-roles](permissions-and-roles.md) | Access reflects policy | Illustrative |
| [payments-and-refunds](payments-and-refunds.md) | Refunds never pass the payment | Illustrative |
| [booking-no-double-book](booking-no-double-book.md) | One resource, one booking | Illustrative |
| [ai-agent-guardrails](ai-agent-guardrails.md) | Agent stays in bounds | Illustrative |
| [inventory-and-stock](inventory-and-stock.md) | Stock count never negative | Illustrative |
| [pricing-and-discounts](pricing-and-discounts.md) | Final price never negative | Illustrative |
| [webhook-delivery](webhook-delivery.md) | Delivered or dead-lettered, never dropped | Illustrative |
| [search-and-pagination](search-and-pagination.md) | Every match exactly once | Illustrative |
| [soft-delete-and-restore](soft-delete-and-restore.md) | Deleted means gone everywhere | Illustrative |
| [password-reset](password-reset.md) | One link, one use, one account | Illustrative |
| [cart-and-checkout](cart-and-checkout.md) | Charged total equals confirmed total | Illustrative |
| [audit-log](audit-log.md) | No action without its record | Illustrative |

## How to read a template

1. **The promise.** A short story that shows where the silent failure hides.
2. **Acceptance criteria.** Numbered rules that a tester can check without reading code. These are goals for the whole product.
3. **Contract sketch.** One or two functions in the notation of the [official guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md). There is no body, so there is no proof.
4. **What the real rule needs.** The stored state and the atomic step. Most product rules break here, between two calls.
5. **What it aims at, and what it does not.** What the code would promise if someone wrote and proved it, and what it still would not.
6. **Failure story.** Made up, but the kind of thing that happens.
7. **Honest limits.** What the template leaves out.

## The sketch format

- Inputs and their types go in the function's first line. They never go inside `requires`.
- `requires` and `ensures` hold conditions only.
- A function that can say no has one `ensures` for yes and one for no. The one for no gives the reason. Without it, code that says no to everybody would keep every promise on the page.
- `x.old` is the value before the call and `x.new` is the value after it, for something the function may change. `x.now` is the value of something it only reads.
- A word the language does not know, such as `specs.IsNew`, is defined on the same page.
- A rule that must hold for every value of a type goes in the type, as a `ghost` line.

## Request a template

Open an issue describing the invariant you want to encode. See [CONTRIBUTING](../CONTRIBUTING.md) for guidelines.

## From spec to contract

See [Spec to Contract](../for-pms/spec-to-contract.md) for a walkthrough on turning your PM brief into a Rattle contract template.
