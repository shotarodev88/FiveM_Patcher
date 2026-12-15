# FiveM Patcher

Unofficial Windows asset distribution tooling for FiveM servers.

## Scope
Rust desktop admin uploader first; player patcher is a separate Codex implementation.

## Uploader design
- Configurable S3-compatible endpoint, bucket and public HTTPS base URL.
- Credentials stored locally using Windows Credential Manager; never committed or embedded in player builds.
- Explicitly approved client asset directory only; preview before publishing. Never publish server scripts, secrets, private cache or cache databases.
- SHA-256 content-addressed objects, incremental uploads, progress and retry.
- Publish manifest last after successful object uploads. Preserve previous releases for rollback.

## Status
Design only; no compiled application yet. FiveM cache compatibility must be validated before any installation into client cache directories.
