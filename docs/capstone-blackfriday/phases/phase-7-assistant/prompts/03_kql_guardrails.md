# Prompt 03 — KQL guardrails

**Goal:** keep the assistant safe and read-only — validate every generated query before it runs
(allow-listed tables, bounded time, capped rows, no destructive operations). The assistant binds the
phases together *without* becoming a side-channel that bypasses the safety story.

**Before you run this:** the agents (prompt 02) exist.

---

### Paste into GitHub Copilot Chat

```
Create app/agents/assistant/kql_guardrails.py. Provide validate_kql(kql) -> {ok, reason, safe_kql}:
- ALLOW only read queries over an allow-list of tables: requests, dependencies, exceptions, traces,
  customEvents. Reject anything referencing other tables.
- REQUIRE a bounded time filter (where timestamp > ago(...) or a between(...) window); if absent, inject
  a default (e.g. last 60m) into safe_kql.
- CAP rows: ensure a `| take <=1000` (append if missing).
- BLOCK control/management or mutating verbs and cross-resource calls (.create, .drop, .alter, .set,
  .append, .ingest, external_data, .show with management scope, etc.) -> ok:False with a clear reason.
Wire the Querier to call validate_kql BEFORE query_kql and to run only safe_kql; on ok:False, return the
reason to the user instead of running anything.
```

---

### Quick check
`validate_kql("requests | where timestamp > ago(1h) | take 10")` -> ok:True;
`validate_kql(".drop table requests")` -> ok:False with a reason; a query with no time filter comes back
with a default window injected into `safe_kql`.

➡️ Next: **`04_workflow.md`**.
