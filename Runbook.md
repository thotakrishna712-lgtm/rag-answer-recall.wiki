## An event is in quarantine

`GET /v1/quarantine` (or the `quarantine` Delta table) lists each reject with a reason code.

| Reason | What to do |
|---|---|
| `PII_DETECTED` | Ask the policy owner to remove the personal data from the source row. The corrected update arrives with a new LSN and applies normally. The stored payload is already redacted. |
| `MISSING_REQUIRED_FIELD` | Fix the source row (usually `effective_date`). |
| `SCHEMA_VALIDATION_FAILED` | Check the connector config and envelope version; compare with `data/cdc/updates.jsonl`. |
| `MALFORMED_ENVELOPE` | Converter settings changed (e.g. `schemas.enable`). Both wrapped and unwrapped payloads are accepted; anything else is a connector problem. |

Quarantined LSNs are recorded in `applied_events`, so replaying the topic does not duplicate quarantine rows.

## Replaying the topic

Safe at any time. Reset the consumer group to earliest (or delete the Spark checkpoint) and restart. Already-applied LSNs are skipped as duplicates, older LSNs are `SKIPPED_STALE`, and state converges to the same result.

```bash
rpk group seek ragrecall-indexer --to start --topics dbserver.public.policies
```

## The release gate is blocked

Open the job summary or `reports/release.json`.

- `REGRESSION` on an untouched section: a code or data change broke retrieval or answers. Fix before merging.
- `GOLDEN_REVIEW_REQUIRED`: the source section changed in this release. Confirm the new expected answer with the policy owner and update `data/golden/golden.jsonl` in the same PR. This does not block on its own.

## Reconciliation fails

```bash
python -m ragrecall.reconcile --events <snapshot.jsonl> <updates.jsonl> --db var/ragrecall.db
```

- `unexpected_in_target`: sections still live that the source deleted. Usually a missed delete event; replay the topic.
- `checksum_mismatch`: index holds older text. Check consumer lag and the `policies.last_lsn` watermark.
- `missing_in_target`: new sections never indexed. Look for quarantined events for that policy.

## A burst of recalls

Expected after a large policy edit. Check `GET /v1/recalls?since_id=<cursor>`; each notice shows the superseded and replacement text, so reviewers can see at a glance whether the change was material (see the semantic-diff issue on the roadmap).
