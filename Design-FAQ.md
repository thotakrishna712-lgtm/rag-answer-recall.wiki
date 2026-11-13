**Why version chunks instead of re-indexing documents?**
A recall has to say exactly what text the user saw. Re-indexing in place destroys that. SCD2 versions keep every state, and the partial unique index guarantees only one is live.

**Why is idempotency keyed on the source LSN and not a content hash?**
A hash cannot tell "same event delivered twice" from "the policy was edited back to an earlier text". The log position can, and it also gives ordering for late events.

**Why apply entitlements before ranking?**
If you rank first and filter after, restricted chunks can surface through scores, ordering, snippets or the refusal decision. Filtering first means restricted chunks are never scored or returned.

**Why refuse on low query coverage?**
BM25 rewards a single rare shared word. After the incident runbook was deleted, the Sev-1 question started matching a break-glass sentence that mentions "incident". The coverage check (share of the question's IDF weight present in the top hit) came out of that failing test.

**Why does a golden failure sometimes not block the release?**
If the section the golden case depends on changed in this release, the expected answer may be outdated. Blocking would stop every legitimate policy update; ignoring would hide regressions. So those cases go to the policy owner as `GOLDEN_REVIEW_REQUIRED`, and only failures on untouched content block.

**Why is the default generator extractive?**
Every word is traceable to one cited section, it runs offline in CI, and it makes the groundedness metric meaningful once an LLM generator is plugged in through the `Generator` protocol.

**Why keep a SQLite implementation if production is Databricks?**
It is the executable specification. It runs in milliseconds, the Spark planner is tested against it, and the demo works on any laptop.

**What is not done yet?**
See the roadmap issues: Delta integration test for `apply_plan`, hybrid retrieval, recall notifications, semantic diff, JWT auth, published container image.
