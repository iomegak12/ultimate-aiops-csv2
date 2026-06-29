# Prompt 01 — Point at the signal (and read the hand-off)

**Goal:** orient on the per-instance picture of `promo-service`, and read what Phase 2 concluded.

**Before you run this:** Phase 2 ended on the base incident with the cluster labeled real; `serve_mcp` running.

---

### Paste into GitHub Copilot Chat

```
In outlier_phase.ipynb, write a first orient cell:
- from app import config; from app.agents.common import incident_state, runtime, observability
- print incident_state.get("log_anomaly") — the novel cluster handed from Phase 2 (we now ask: is the
  promo problem one bad replica, or the whole service?).
- via telemetry-mcp get_instance_metrics(service="promo-service", since_minutes=15) print the per-
  instance p95/errRate so the class SEES all replicas elevated together (a group-wide pattern), not one
  lone spike.
- comment the phase contract: "Phase 3 writes incident_state.record_finding('outlier',
  {group_wide:bool, worst_instance, recon_errors}) — group_wide=True bridges to Phase 4 (deploy)."
```

---

### Quick check
The cell prints the handed-off cluster and a per-instance table where every `promo-service-N` is
elevated similarly (no single dominant outlier in the base incident).

➡️ Next: **`02_train_local.md`**.
