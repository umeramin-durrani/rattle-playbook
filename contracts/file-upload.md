---
title: File Upload
domain: File Handling
status: illustrative
keywords: [rattle, contracts, file upload, quarantine, validation]
---
# File Upload
> Status: **Illustrative** — contract sketch for learning/spec work, not compiled or verified in Rattle. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief) — scenario, hidden failure

A user uploads `report.pdf.exe`. The extension check sees `.pdf` and allows it. The file executes on a downstream consumer's machine. A path traversal uploads to `../../etc/cron.d/malicious`. The virus scanner runs after the file is already moved to a public bucket.

Hidden failure: validation happens in the wrong order. Extension check before content check. Path resolution after the file is stored. Ownership not verified before the file is linked to a user's account.

## Acceptance criteria — numbered testable rules

1. A file is stored only if both its declared type and its magic bytes match an allowed type list.
2. Files exceeding the size limit are rejected before any bytes are written to storage.
3. The stored path contains no user-controlled path separators — no `../`, no absolute paths.
4. A file in quarantine cannot be served or downloaded until it clears virus scan.
5. Every stored file is attributed to exactly one user, and that user is authenticated.

## Contract sketch — illustrative pseudocode in Rattle style

```rust
// File: upload/validate.rt
requires
    req.file.size <= max_size,
    req.user.is_authenticated()
ensures
    result == UploadResult.Stored implies
        result.file.type in allowed_types,
        !result.file.path.contains_traversal(),
        result.file.owner == req.user.id,
        result.file.state == FileState.Quarantine,
```

**Notes:** The `requires` block rejects oversize files at the gate — no bytes written. The postcondition checks type (not just extension), path safety, ownership, and quarantine state. The quarantine requirement means the file must be scanned before it becomes accessible, not after.

## What this proves

Type validation and path safety are **every-case**. The prover checks that no allowed input can produce a stored file with a mismatched type or a traversal path. This goes beyond testing a handful of known-bad filenames — it covers all possible path inputs, including unicode tricks and double-encoding.

## Failure story

**Illustrative scenario.** A document management platform allowed uploads where the content-type header was set to `image/png` but the file was actually a PHP script. The magic-byte check existed but ran after the file was saved to a web-accessible directory. An attacker uploaded a webshell. Path safety and content-type ordering in the contract would have required the prover to show that no stored file has a type mismatch with its magic bytes.

## Honest limits

- This contract does not define virus-scan coverage — it only enforces the quarantine state machine.
- It does not cover image processing exploits (e.g., ImageTragick) that pass type checks.
- It does not verify that the storage backend itself is secure against path injection.
- Ownership verification assumes the user ID in the request is authoritative — session hijacking is a separate concern.

## Related templates

- [permissions-and-roles] — who can access uploaded files after quarantine clears
- [auth-and-sessions](auth-and-sessions.md) — upload requires authenticated session
- [notifications](notifications.md) — notify user when scan completes or fails
