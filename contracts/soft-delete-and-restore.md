---
title: Soft Delete and Restore
domain: data
status: illustrative
keywords: [rattle, contracts, soft-delete, restore, retention, privacy]
---
# Soft Delete and Restore
> Status: **Illustrative.** A sketch for learning and spec work. Not proved. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief)

A user deletes a project. It disappears from their list, but it still shows up in search, in a teammate's shared view, and in the weekly email digest. Another user restores a deleted file and finds the file back but its comments and permissions gone, because restore only brought back one row.

The promise is simple. Deleted means gone from every surface, and restore brings back the whole thing or clearly says what it cannot.

## Acceptance criteria

1. A soft-deleted record appears in no list, search result, export, digest, or API response, unless the caller explicitly asks for deleted records and is allowed to see them.
2. Deleting a parent hides its children everywhere the parent was visible.
3. Restore returns the record with its relationships and permissions intact, or fails loudly instead of restoring half of it.
4. A record past its retention period is hard-deleted, including copies in backups on the stated schedule.
5. Only someone with delete permission can delete, and only someone with restore permission can restore. Every delete and restore is written to the audit log.

## Contract sketch

> **Sketch only.** There is no function body here, so nothing is proved. The notation follows the [official guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md). `×` means "and", `⊎` means "or", `→` means "implies", `≡` means "equals", `≢` means "is not equal to" and `⊥` means "impossible".

```rattle
#[derive(Drop)]
pub struct Note {
    id: u32,
    is_deleted: bool,
}

pub fn visible(notes: &[Note]) -> Vec<u32>
    ensures { result ≡ specs.visible_ids notes.now }
{
    // body not written
}

pub fn delete(note: &mut Note, may_delete: bool) -> bool
    ensures deleted { result ≡ true → (may_delete ≡ true × note.new.is_deleted ≡ true) }
    ensures refused { result ≡ false → (may_delete ≡ false × note.new.is_deleted ≡ note.old.is_deleted) }
    ensures same_note { note.new.id ≡ note.old.id }
{
    // body not written
}
```

The clause uses a word that Rattle does not know. A real crate would define it in `specs/Lib.antt`, where `CRATE` is the crate's name:

```antt
from Rattle.CRATE.types use Note
from RattleGenerated.Prelude use List, [], cond, ℕ, ◌++◌, ◌∷◌

abbrev pub visible_ids : List Note → List ℕ
visible_ids [] = []
visible_ids (note ∷ rest) = cond note.is_deleted [] [ note.id ] ++ visible_ids rest
```

## What the real rule needs

- **Stored state:** the deleted mark on each record, and a time stamp if records are removed for good later.
- **Atomic step:** set the mark on the parent and its children together.

## What this sketch aims at, and what it does not

**If someone wrote the body and proved it, this code would promise:** the visible list is exactly the records that are not deleted, and a delete that says yes had permission and set the mark. A delete that says no had no permission.

**It would still not promise:** that every screen, export and digest uses the visible list. That is the part teams get wrong, and it is about who calls this function, not what is inside it.

## Failure story (made up, not a real company)

A clinic deletes a patient note that was filed under the wrong patient. The note leaves the chart view, so everyone assumes it is gone. Weeks later it surfaces in a search result on another patient's file. The delete worked on the screen everyone checked. It failed on the screen nobody checked.

## Honest limits

This sketch does not decide your retention period, legal hold rules, or what "delete my account" means across every system you run. Privacy law and your own policy set those numbers. The contract only makes the system keep whatever promise the spec states.

## Related templates

- [Comments and moderation](comments-and-moderation.md)
- [Permissions and roles](permissions-and-roles.md)
- [Search and pagination](search-and-pagination.md)
