---
title: Audit Log
domain: trust-and-safety
status: illustrative
keywords: [rattle, contracts, audit log, append only, accountability]
---
# Audit Log
> Status: **Illustrative.** A sketch for learning and spec work. Not proved. See [honest limits](../start-here/honest-limits.md).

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

## Contract sketch

> **Sketch only.** There is no function body here, so nothing is proved. The notation follows the [official guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md). `×` means "and", `⊎` means "or", `→` means "implies", `≡` means "equals", `≢` means "is not equal to" and `⊥` means "impossible".

```rattle
#[derive(Drop)]
pub struct Account {
    limit: u32,
}

pub fn change_limit(account: &mut Account, log: &mut Vec<(u32, u32)>, actor: u32, new_limit: u32)
    ensures changed { account.new.limit ≡ new_limit }
    ensures recorded { log.new ≡ log.old ++ [ (actor, new_limit) ] }
{
    // body not written
}
```

## What the real rule needs

- **Stored state:** the log itself, somewhere that only allows adding entries.
- **Atomic step:** save the change and its log entry in one transaction.

## What this sketch aims at, and what it does not

**If someone wrote the body and proved it, this code would promise:** when this function returns, the limit has changed and one entry was added at the end of the log, with everything before it untouched.

**It would still not promise:** that no other code changes the limit without the log, that an administrator cannot edit the log file, or that the actor passed in is the real one.

## Failure story (made up, not a real company)

A finance tool lets support issue refunds. One refund path, added later for a new payment provider, forgets the audit call. A year of refunds through that provider has no actor attached. When a fraudulent refund surfaces, the team cannot tell a mistake from an inside job, and has to treat every refund in that window as suspect. Criterion 2 is the rule that path broke.

## Honest limits

An audit log shows what the system recorded, not what really happened in the world. It does not stop a privileged attacker with direct database access — that needs infrastructure controls outside this contract. It also says nothing about retention: how long entries are kept, and who may read them, are policy decisions the spec must state.

## Related templates

- [Permissions and roles](permissions-and-roles.md)
- [Payments and refunds](payments-and-refunds.md)
- [Data pipeline invariants](data-pipeline-invariants.md)
