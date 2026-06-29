# Prompt 01 — Point at the signal (and the hand-off)

**Goal:** orient this phase on its slice of the **existing** incident and establish the hand-off
contract. No new telemetry is generated — Phase 0 already emitted everything.

**Before you run this:** Phase 0 checkpoint is green (incident generated, `serve_mcp` running). If you
ran a "prove it reasons" variant at the end of Phase 0, regenerate the base incident first:
`python -m app.incident --fault promo_regression --fast-forward` (wait ~1–2 min).

---

### Paste into GitHub Copilot Chat

```
In topology_phase.ipynb, write a short first cell that orients this phase:
- import: from app import config, topology; from app.agents.common import incident_state, runtime,
  observability
- print incident_state.get_findings() to show the hand-off so far (empty {} — this is the first phase).
- with a telemetry-mcp call (infer_edges, lookback_hours=24) print the inferred edges, and contrast
  with topology.declared_graph()["edges"] — visibly, checkout-api -> promo-service is present in the
  inferred set but ABSENT from the declared/canonical graph. That gap is what this phase resolves.
- state the phase contract in a comment: "Phase 1 writes incident_state.record_finding('topology',
  {new_edge:{caller,target,type}, version_after_confirm}) for Phase 2 to consume."
```

---

### Quick check
The cell prints `{}` for the current findings and shows `checkout-api → promo-service` among the inferred
edges but not in the declared graph — the drift this phase will surface.

➡️ Next: **`02_agents.md`**.
