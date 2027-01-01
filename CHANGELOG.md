# Changelog

## Unreleased

- Every template moved to one sketch format: inputs in the function's first line, conditions only in `requires` and `ensures`, and the stored state and atomic step named. No template is proved.
- Every sketch that can say no also says when a no is allowed, so code that refuses everyone breaks the contract. The push to check this came from [hculap](https://github.com/umeramin-durrani/rattle-playbook/discussions/2#discussioncomment-20807672).
- Guides corrected against the official repository: what AnTT is, where contracts and specs live, and what takes four to six hours. Removed invented syntax and the claim that proofs go through Z3.
- Hero, social preview and the three doors image no longer say "verified contracts".
- Earlier in this release: claims audit of payments, pricing, inventory and the skill, after a maintainer of an awesome list pointed out invalid contracts.
- Three new illustrative contract templates: password-reset, cart-and-checkout, audit-log (21 templates total)
- Three new illustrative contract templates: webhook-delivery, search-and-pagination, soft-delete-and-restore (18 templates total); contracts index stale "Planned" rows corrected
- Three new illustrative contract templates: subscriptions-and-renewals, orders-and-fulfillment, comments-and-moderation (15 templates total)

## v1.0.0 — 2026-12-20

Initial release.

- README with hero, badges, three-doors table, before-after visual, template grid, agent skill section, FAQ link, honest-limits link, author block
- Twelve illustrative contract templates: payments-and-refunds, booking-no-double-book, permissions-and-roles, ai-agent-guardrails, inventory-and-stock, pricing-and-discounts, api-request-response, data-pipeline-invariants, auth-and-sessions, rate-limiting, file-upload, notifications
- Agent skill: agent-skills/spec-to-contract/SKILL.md
- Start-here guide: what-is-rattle.md
- Honest-limits document
- PM guide: for-pms/spec-to-contract.md
- FAQ with ten questions
- Resources page with official and community links
- Attribution with MIT license and Apache-2.0 upstream notice
- Upstream reference README
- Security policy
- Contributing guide
- Roadmap
