# Snapshot Feed — SYNTHETIC ONLY

This repository carries **synthetic** observability snapshots used to validate a
read-only channel between a local observer and a cloud assistant.

## Status

- All records in this repository are **fabricated fixtures**.
- No real session data, prompts, logs, source code, host paths, credentials,
  or business identifiers are present, and none may be added.
- This repository is intentionally isolated: it is not a fork, and it shares no
  history or configuration with any source code repository.

## Read path

```
latest.json
```

`latest.json` lives at the repository root on the default branch and is the only
file a reader needs. `history/` keeps byte-identical copies for manual diffing.

## Structure

```json
{
  "envelope_version": "1",
  "snapshot_seq": 1,
  "snapshot_id": "snap_<12 hex>",
  "generated_at": "<UTC ISO8601>",
  "valid_until": "<UTC ISO8601>",
  "verification": {
    "nonce": "<16 hex>",
    "echo_required": true,
    "content_digest": "<16 hex>"
  },
  "coverage_note": "…",
  "snapshot": { "schema_version": "2.0", "sessions": [ … ] }
}
```

The outer envelope is deliberately separate from `snapshot`. The inner object is
an unmodified cloud snapshot contract whose session records carry exactly 16
fields; it forbids unknown keys, so channel-specific metadata cannot be added
inside it.

### Field semantics

| Field | Meaning |
|---|---|
| `snapshot_seq` | Monotonic version number. A decrease indicates a stale or mismatched read. |
| `generated_at` | Moment the payload was produced (UTC). |
| `valid_until` | Absolute expiry. Readers compare timestamps; no clock arithmetic on TTLs. |
| `verification.nonce` | Re-drawn on every publish. Identical `snapshot_seq` must carry an identical nonce. |
| `verification.content_digest` | First 16 hex of SHA-256 over the canonicalized `snapshot` object. |

### Canonicalization

```python
json.dumps(snapshot, sort_keys=True, separators=(",", ":"), ensure_ascii=False)
```

Compute `content_digest` over that string, UTF-8, SHA-256, first 16 hex chars.

## Reading contract

- Read `latest.json` from the **default branch root**. Sub-paths and other
  branches are not part of the contract.
- Report `snapshot_seq`, `nonce`, `content_digest`, `generated_at`, the session
  count, and the first record's `session_ref` **as read**, without inference.
- A `null` field means "not applicable / not available". It does not mean
  "missing" and must not be substituted with a plausible value.
- There is no background polling. Content is retrieved on demand, per request.

## Write policy

Single writer. Pull requests, issues, wiki and discussions are disabled.
