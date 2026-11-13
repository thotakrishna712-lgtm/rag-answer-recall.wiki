## Data flow

```
Policy DB --Debezium--> Kafka topic --> consumer (commit after apply)
                                          |
                                          v
                    parse + validate (Pydantic, PII scan) --reject--> quarantine (redacted)
                                          |
                     LSN idempotency / stale check (policies.last_lsn)
                                          |
                          heading-aware chunker + checksums
                                          |
             diff vs current versions: added / modified / removed / unchanged
                                          |
          close superseded versions --> recall answers that cited them
          insert new versions        --> retriever index generation += 1
```

## Tables

| Table | Grain | Notes |
|---|---|---|
| `policies` | one row per policy | `last_lsn` is the ordering watermark; `is_deleted` for tombstoned policies |
| `applied_events` | one row per source LSN | `APPLIED`, `SKIPPED_STALE`, `QUARANTINED`; makes redelivery a no-op |
| `chunk_versions` | one row per version of a section | SCD2: `valid_from_lsn`, `valid_to_lsn`, `is_current`, `close_reason` |
| `answers` | one row per served answer | `FRESH` or `RECALLED` |
| `answer_citations` | answer x version | the exact versions an answer used |
| `recalls` | answer x closed version | reason (`SECTION_MODIFIED`, `SECTION_REMOVED`, `POLICY_DELETED`) and LSN |
| `quarantine` | one row per rejected event | reason code and PII-redacted payload |

## Invariants

1. **One current version per chunk key.** Enforced by a partial unique index (`WHERE is_current = 1`), not just by code.
2. **Apply is atomic.** Idempotency check, version writes, recalls and LSN mark run in one `BEGIN IMMEDIATE` transaction.
3. **Recall once.** An answer moves `FRESH -> RECALLED` a single time; later changes to other sections it cited do not raise duplicate notices.
4. **Retrieval sees only current versions,** filtered by entitlement before scoring.
5. **Spark parity.** The Spark planner must end in the same state as the SQLite reference (`tests/spark`).

## Request path

`POST /v1/ask` -> groups -> allowed departments -> BM25 over current versions in those departments -> refuse if top score < 2.0 or query coverage < 0.5 -> extractive answer from one section -> ledger the cited version ids.
