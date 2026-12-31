---
title: Comments and Moderation
domain: community
status: illustrative
keywords: [rattle, contracts, comments, moderation, community]
---
# Comments and Moderation
> Status: **Illustrative.** A sketch for learning and spec work. Not proved. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief)

A moderator removes a harmful comment. It disappears from the post page but still shows in search results, email digests, and the author's profile. Someone screenshots it and asks why the platform is still hosting content it claimed to remove.

The promise is simple. Removed means removed everywhere a reader can see it, and only people with the right role can remove or restore it.

## Acceptance criteria

1. A removed comment is not visible in post pages, search, digests, or profiles.
2. Only the author, a moderator, or an admin can remove a comment. Only a moderator or admin can restore one.
3. A banned user cannot post, edit, or react until the ban ends.
4. Every moderation action records who did it, when, and why.
5. Editing a comment never changes its author or its original posting time.

## Contract sketch

> **Sketch only.** There is no function body here, so nothing is proved. The notation follows the [official guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md). `×` means "and", `⊎` means "or", `→` means "implies", `≡` means "equals", `≢` means "is not equal to" and `⊥` means "impossible".

```rattle
#[derive(Drop)]
pub struct Comment {
    author: u32,
    is_removed: bool,
}

pub fn remove(comment: &mut Comment, actor: u32, is_moderator: bool) -> bool
    ensures removed { result ≡ true → ((is_moderator ≡ true ⊎ actor ≡ comment.old.author) × comment.new.is_removed ≡ true) }
    ensures refused { result ≡ false → (is_moderator ≡ false × actor ≢ comment.old.author × comment.new.is_removed ≡ comment.old.is_removed) }
    ensures same_author { comment.new.author ≡ comment.old.author }
{
    // body not written
}
```

## What the real rule needs

- **Stored state:** the removed mark on each comment, and a log entry for each moderation action.
- **Atomic step:** set the mark and write the log entry together.

## What this sketch aims at, and what it does not

**If someone wrote the body and proved it, this code would promise:** a removal that says yes came from a moderator or the author and sets the mark, a refusal means the person was neither and changes nothing, and the author never changes.

**It would still not promise:** that search, the digest and the profile page respect the mark. Each place that shows comments has to read them through one function that hides removed ones. [Soft delete](soft-delete-and-restore.md) sketches that function.

## Failure story (made up, not a real company)

A team adds a weekly email digest that pulls top comments. Nobody tells the digest query about removed comments. Harmful content that moderators already handled lands in thousands of inboxes, with the platform logo on top.

## Honest limits

This sketch does not decide what counts as harmful, how appeals work, or how long logs are kept. Policy comes first. The contract only enforces the policy you wrote down.

## Related templates

- [Permissions and roles](permissions-and-roles.md)
- [Notifications](notifications.md)
- [Rate limiting](rate-limiting.md)
