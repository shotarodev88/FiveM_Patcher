# Manifest v1

Publish `manifest.json` only after all referenced objects exist. HTTPS base URL is configurable. Objects use immutable keys `objects/<sha256>`; retain old objects for rollback.

```json
{"schema_version":1,"release_id":"2026-12-15.1","files":[{"path":"example.bin","size":3,"sha256":"ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad","object_key":"objects/ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad"}]}
```

Paths are relative to an explicitly approved staging directory, not arbitrary Windows paths. Reject traversal, absolute paths, drive prefixes, symlinks, Windows reserved names and case-insensitive collisions. Verify byte size and SHA-256 before atomic replacement. Never delete unrelated files. Download to staging first; actual FiveM cache mapping requires separate validation. Do not distribute private cache, server scripts or credentials. Use HTTPS; production clients should verify a signed manifest with a pinned public key (signature format pending). Serve manifest with revalidation and immutable objects with long cache lifetime.
