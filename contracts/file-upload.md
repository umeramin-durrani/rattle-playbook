---
title: File Upload
domain: File Handling
status: illustrative
keywords: [rattle, contracts, file upload, quarantine, validation]
---
# File Upload
> Status: **Illustrative.** A sketch for learning and spec work. Not proved. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief)

A user uploads `report.pdf.exe`. The extension check sees `.pdf` and allows it. The file executes on a downstream consumer's machine. A path traversal uploads to `../../etc/cron.d/malicious`. The virus scanner runs after the file is already moved to a public bucket.

Hidden failure: validation happens in the wrong order. Extension check before content check. Path resolution after the file is stored. Ownership not verified before the file is linked to a user's account.

## Acceptance criteria

1. A file is stored only if both its declared type and its magic bytes match an allowed type list.
2. Files exceeding the size limit are rejected before any bytes are written to storage.
3. The stored path contains no user-controlled path separators — no `../`, no absolute paths.
4. A file in quarantine cannot be served or downloaded until it clears virus scan.
5. Every stored file is attributed to exactly one user, and that user is authenticated.

## Contract sketch

> **Sketch only.** There is no function body here, so nothing is proved. The notation follows the [official guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md). `×` means "and", `⊎` means "or", `→` means "implies", `≡` means "equals", `≢` means "is not equal to" and `⊥` means "impossible".

```rattle
pub fn may_store(size: u32, max_size: u32, name: &[u8], type_matches: bool) -> bool
    ensures accepted { result ≡ true → (size ≤ max_size × type_matches ≡ true × specs.HasNoSlash name.now) }
    ensures refused { result ≡ false → (max_size < size ⊎ type_matches ≡ false ⊎ (specs.HasNoSlash name.now → ⊥)) }
{
    // body not written
}
```

The clause uses a word that Rattle does not know. A real crate would define it in `specs/Lib.antt`, where `CRATE` is the crate's name:

```antt
from RattleGenerated.Prelude use List, [], ℕ, ⊤, ◌∷◌, ◌≢◌

-- 47 is the byte for a forward slash
abbrev pub HasNoSlash : List ℕ → Type 0
HasNoSlash [] = ⊤
HasNoSlash (byte ∷ rest) = (byte ≢ 47) × HasNoSlash rest
```

## What the real rule needs

- **Stored state:** a state for each file, such as in quarantine or cleared, if nothing may be served before the scan.
- **Atomic step:** check first, then store. Moving a file from quarantine to public has to happen only after the scan result is saved.

## What this sketch aims at, and what it does not

**If someone wrote the body and proved it, this code would promise:** a yes means the size is within the limit, the caller said the type matched, and the name has no forward slash in it. A no means at least one of those three failed.

**It would still not promise:** that the type check itself is good, that the scanner finds anything, or that odd encodings of a slash are caught by a later layer. A backslash is not covered either.

## Failure story (made up, not a real company)

A document management platform allowed uploads where the content-type header was set to `image/png` but the file was actually a PHP script. The magic-byte check existed but ran after the file was saved to a web-accessible directory. An attacker uploaded a webshell. Checking the content before storing the file, not after, is the whole rule.

## Honest limits

- Quarantine and virus scanning are not in the sketch. Criterion 4 is still open.
- It does not cover image processing exploits (e.g., ImageTragick) that pass type checks.
- It does not verify that the storage backend itself is secure against path injection.
- Who owns the file is not in the sketch either, so criterion 5 is open.

## Related templates

- [permissions-and-roles](permissions-and-roles.md) — who can access uploaded files after quarantine clears
- [auth-and-sessions](auth-and-sessions.md) — upload requires authenticated session
- [notifications](notifications.md) — notify user when scan completes or fails
