# Prompt 01 — Point at the signal (and read the hand-off)

**Goal:** orient on the logs in this phase's slice of the incident, and read what Phase 1 concluded.

**Before you run this:** Phase 1 ended on the base incident with the promo edge **Confirmed**
(`incident_state.get("topology")` is populated); `serve_mcp` running.

---

### Paste into GitHub Copilot Chat

```
In log_anomaly_phase.ipynb, write a first orient cell:
- from app import config; from app.agents.common import incident_state, runtime, observability
- print incident_state.get("topology") — the confirmed checkout-api -> promo-service edge handed from
  Phase 1 (this phase focuses its log search on that edge).
- via telemetry-mcp get_logs(service="promo-service", since_minutes=10, kinds="exceptions,traces")
  AND get_logs for the healthy baseline window — print a few lines of each so the class SEES a message
  template in the faulty window that is absent from the baseline (the candidate novel pattern).
- comment the phase contract: "Phase 2 writes incident_state.record_finding('log_anomaly',
  {novel_cluster:{template,rate_vs_baseline,example_op_ids}, labeled:'real'|'benign'})."
```

---

### Quick check
The cell prints the handed-off topology edge and shows a faulty-window log template (e.g.
`promo.discount.timeout`) that does not appear in the healthy baseline.

➡️ Next: **`02_train_local.md`**.
