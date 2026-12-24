---
title: Soft Delete and Restore
domain: data
status: illustrative
keywords: [rattle, contracts, soft-delete, restore, retention, privacy]
---
# Soft Delete and Restore
> Status: **Illustrative** — contract sketch for learning/spec work, not compiled or verified in Rattle. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief)

A user deletes a project. It disappears from their list, but it still shows up in search, in a teammate's shared view, and in the weekly email digest. Another user restores a deleted file and finds the file back but its comments and permissions gone, because restore only brought back one row.

The promise is simple. Deleted means gone from every surface, and restore brings back the whole thing or clearly says what it cannot.

## Acceptance criteria

1. A soft-deleted record appears in no list, search result, export, digest, or API response, unless the caller explicitly asks for deleted records and is allowed to see them.
2. Deleting a parent hides its children everywhere the parent was visible.
3. Restore returns the record with its relationships and permissions intact, or fails loudly instead of restoring half of it.
4. A record past its retention period is hard-deleted, including copies in backups on the stated schedule.
5. Only someone with delete permission can delete, and only someone with restore permission can restore. Every delete and restore is written to the audit log.

## Contract sketch — illustrative pseudocode in Rattle style

```rust
requires {
    caller.can_delete(record),
    record.state == Active,
}
ensures {
    result.state == Deleted,
    !visible_on_any_surface(result),
    audit_log.contains(delete_event(result, caller)),
}
```

## What this proves, in plain English

Visibility stops depending on every query remembering a `deleted_at is null` check. If being deleted is part of the record's state and every surface respects that state, the one forgotten query cannot leak a deleted record back into view.

## Failure story

A clinic deletes a patient note that was filed under the wrong patient. The note leaves the chart view, so everyone assumes it is gone. Weeks later it surfaces in a search result on another patient's file. The delete worked on the screen everyone checked. It failed on the screen nobody checked.

## Honest limits

This sketch does not decide your retention period, legal hold rules, or what "delete my account" means across every system you run. Privacy law and your own policy set those numbers. The contract only makes the system keep whatever promise the spec states.

## Related templates

- [Comments and moderation](comments-and-moderation.md)
- [Permissions and roles](permissions-and-roles.md)
- [Search and pagination](search-and-pagination.md)
