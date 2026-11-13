**rag-answer-recall** keeps a RAG assistant honest when its source documents change: it versions every chunk from a CDC stream, remembers which versions each answer cited, and recalls those answers when a cited version is superseded.

## Pages

| Page | Read it when |
|---|---|
| [[Architecture]] | you want the data flow, tables and invariants |
| [[Runbook]] | something is quarantined, the gate is blocked, or reconciliation fails |
| [[Databricks Deployment]] | you are deploying the Spark job and tables with the Asset Bundle |
| [[Design FAQ]] | you want the reasoning behind the main decisions |

## Five-minute tour

```bash
pip install -e ".[dev]"
make demo        # snapshot -> questions -> messy release -> recalls -> targeted gate
make gate        # release gate over data/cdc/updates.jsonl
make reconcile   # index vs source of truth
make api         # http://127.0.0.1:8000/docs
```

The demo output is checked in at [`reports/demo_output.txt`](https://github.com/thotakrishna712-lgtm/rag-answer-recall/blob/main/reports/demo_output.txt).

## Status

- Release: [v0.1.0](https://github.com/thotakrishna712-lgtm/rag-answer-recall/releases/tag/v0.1.0)
- Roadmap: [open issues](https://github.com/thotakrishna712-lgtm/rag-answer-recall/issues) and the Roadmap project board
