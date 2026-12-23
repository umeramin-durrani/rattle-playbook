---
title: Comments and Moderation
domain: community
status: illustrative
keywords: [rattle, contracts, comments, moderation, community]
---
# Comments and Moderation
> Status: **Illustrative** — contract sketch for learning/spec work, not compiled or verified in Rattle. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief)

A moderator removes a harmful comment. It disappears from the post page but still shows in search results, email digests, and the author's profile. Someone screenshots it and asks why the platform is still hosting content it claimed to remove.

The promise is simple. Removed means removed everywhere a reader can see it, and only people with the right role can remove or restore it.

## Acceptance criteria

1. A removed comment is not visible in post pages, search, digests, or profiles.
2. Only the author, a moderator, or an admin can remove a comment. Only a moderator or admin can restore one.
3. A banned user cannot post, edit, or react until the ban ends.
4. Every moderation action records who did it, when, and why.
5. Editing a comment never changes its author or its original posting time.

## Contract sketch — illustrative pseudocode in Rattle style

```rust
requires {
    actor.role == Moderator || actor.role == Admin || actor.id == comment.author_id,
    comment.state == Visible,
}
ensures {
    result.state == Removed,
    removed_comments_are_not_publicly_visible(),
    moderation_log_contains(actor, comment, reason),
}
```

## What this proves, in plain English

Removal is one rule applied everywhere, not a filter someone remembered to add to one page. Permission checks live in the contract, so a new surface like a digest or an API cannot accidentally leak removed content.

## Failure story

A team adds a weekly email digest that pulls top comments. Nobody tells the digest query about removed comments. Harmful content that moderators already handled lands in thousands of inboxes, with the platform logo on top.

## Honest limits

This sketch does not decide what counts as harmful, how appeals work, or how long logs are kept. Policy comes first. The contract only enforces the policy you wrote down.

## Related templates

- [Permissions and roles](permissions-and-roles.md)
- [Notifications](notifications.md)
- [Rate limiting](rate-limiting.md)
