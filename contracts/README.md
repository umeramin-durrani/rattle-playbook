---
title: Contracts Index

![Anatomy of a contract template](../visuals/contract-anatomy.png)

domain: overview
status: illustrative
keywords: [rattle, contracts, index, templates]
---
# Contracts Index
> Status: **Illustrative** — template library for learning and spec work, not verified in Rattle. See [honest limits](../start-here/honest-limits.md).

## What this folder contains

Contract templates that express PM-level invariants as Rattle requires/ensures contracts. Each template maps a business rule to a verifiable contract sketch. All are illustrative — none have been compiled or verified in Rattle.

## Template library

| Template | Core invariant | Status |
|----------|---------------|--------|
| [api-request-response](api-request-response.md) | Response shape matches schema | Illustrative |
| [data-pipeline-invariants](data-pipeline-invariants.md) | No silent data loss | Illustrative |
| [auth-and-sessions](auth-and-sessions.md) | Expired means expired | Illustrative |
| [rate-limiting](rate-limiting.md) | Limits actually limit | Illustrative |
| [file-upload](file-upload.md) | Only safe files land | Illustrative |
| [notifications](notifications.md) | Sent once, right user | Illustrative |
| [subscriptions-and-renewals](subscriptions-and-renewals.md) | Cancelled never renews | Illustrative |
| [orders-and-fulfillment](orders-and-fulfillment.md) | Delivered means shipped | Illustrative |
| [comments-and-moderation](comments-and-moderation.md) | Removed means removed everywhere | Illustrative |
| [permissions-and-roles](permissions-and-roles.md) | Access reflects policy | Illustrative |
| [payments-and-refunds](payments-and-refunds.md) | Money moves exactly once | Illustrative |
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

1. **The promise** — scenario showing where silent failures hide.
2. **Acceptance criteria** — numbered rules a QA engineer can check without reading code.
3. **Contract sketch** — pseudocode in Rattle style. Inputs are listed separately; `requires` holds conditions that must hold before the call and `ensures` holds conditions the call is meant to leave true. The sketch is not valid Rattle and has not been compiled.
4. **What this sketch is aiming at** — plain English, kept no stronger than the sketch itself. A contract on one call cannot rule out what a second call does, so rules that need stored state between calls are named as such instead of being claimed as proved.
5. **Failure story** — realistic incident this contract would have caught.
6. **Honest limits** — what this contract does not cover.

## Request a template

Open an issue describing the invariant you want to encode. See [CONTRIBUTING](../CONTRIBUTING.md) for guidelines.

## From spec to contract

See [Spec to Contract](../for-pms/spec-to-contract.md) for a walkthrough on turning your PM brief into a Rattle contract template.
