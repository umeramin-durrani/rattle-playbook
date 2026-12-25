---
title: Audit Log
domain: trust-and-safety
status: illustrative
keywords: [rattle, contracts, audit log, append only, accountability]
---
# Audit Log
> Status: **Illustrative** — contract sketch for learning/spec work, not compiled or verified in Rattle. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief)

Something goes wrong in an admin panel. A customer's account was changed, a refund was issued, a permission was granted. Everyone asks the same question — who did this, and when? — and the log has a gap exactly where the answer should be, because one code path forgot to write an entry, or someone edited the log itself.

The promise is simple. Every sensitive action writes an audit entry as part of the same operation, entries can never be edited or deleted through the product, and a missing entry means the action did not happen.

## Acceptance criteria

1. Every action on the sensitive list — permission changes, money movement, account changes, data exports — writes exactly one audit entry.
2. The entry is written in the same transaction as the action. There is no state where the action succeeded but the entry is missing, or the entry exists but the action rolled back.
3. Each entry records who acted, what they did, what it affected, and when, with the actor taken from the authenticated session — never from a field the client can set.
4. Entries are append-only. No product surface, including admin tools, can edit or delete an existing entry.
5. Failed attempts at sensitive actions are logged too, marked as failed, so probing is visible instead of invisible.
6. Entries are ordered and tamper-evident enough that a removed entry leaves a detectable gap.

## Contract sketch — illustrative pseudocode in Rattle style

```rust
requires {
    action.is_sensitive,
    actor.is_authenticated,
}
ensures {
    result.action_applied == result.audit_entry_written,
    result.audit_entry.actor == actor,
    audit_log.entries.only_grew,
    audit_log.previous_entries.unchanged,
}
```

## What this proves, in plain English

"Who did this?" always has an answer, because the action and its record succeed or fail together. And the record can be trusted in an argument, because nobody — including your own admins — has a product path that rewrites history.

## Failure story

A finance tool lets support issue refunds. One refund path, added later for a new payment provider, forgets the audit call. A year of refunds through that provider has no actor attached. When a fraudulent refund surfaces, the team cannot tell a mistake from an inside job, and has to treat every refund in that window as suspect. Criterion 2 makes that class of bug impossible to ship quietly.

## Honest limits

An audit log proves what the system recorded, not what really happened in the world. It does not stop a privileged attacker with direct database access — that needs infrastructure controls outside this contract. It also says nothing about retention: how long entries are kept, and who may read them, are policy decisions the spec must state.

## Related templates

- [Permissions and roles](permissions-and-roles.md)
- [Payments and refunds](payments-and-refunds.md)
- [Data pipeline invariants](data-pipeline-invariants.md)
