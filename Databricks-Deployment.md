## Prerequisites

- Unity Catalog metastore and a catalog per environment (`policy_dev`, `policy_prod`)
- Confluent (or any Kafka) cluster with the Debezium topic `dbserver.public.policies`
- Databricks CLI with bundle support, authenticated to the workspace

## 1. Create the tables

Run `databricks/sql/001_tables.sql` with `catalog` set (SQL warehouse or notebook). It creates:

- `chunk_versions` with an identity `version_id`, liquid clustering on `(policy_id, is_current)` and Change Data Feed on
- `chunks_current` view, the Delta Sync source for Mosaic AI Vector Search
- ledger, recall and quarantine tables
- a row filter on `department` driven by `group_departments` and `is_account_group_member`

## 2. Deploy

```bash
cd databricks
databricks bundle validate -t dev
databricks bundle deploy -t dev
databricks bundle run -t dev cdc_chunk_versions
```

The bundle builds the wheel from the repo root, uploads it, and deploys two serverless jobs:

| Job | What it does |
|---|---|
| `cdc_chunk_versions` | continuous `readStream` from Kafka -> `foreachBatch(plan_batch + apply_plan)` |
| `release_gate` | runs `ragrecall-gate` against the synced data files |

## 3. Vector Search (optional)

Create a Delta Sync index on `chunks_current` with `department` as a filterable column. Because the view only exposes current versions, superseded text is dropped from the index on the next sync.

## Promotion

`databricks bundle deploy -t prod` uses `mode: production`; set `kafka_bootstrap` and secrets per target. The checkpoint path is per target, so dev and prod never share stream state.

> Status: the planner is tested on local Spark in CI; the Delta write path is tracked in the roadmap issue for a Delta integration test.
