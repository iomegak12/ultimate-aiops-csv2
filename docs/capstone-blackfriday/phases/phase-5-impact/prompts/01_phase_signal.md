# Prompt 01 — Point at the signal (and read the hand-off)

**Goal:** orient on who's affected, and read Phase 4's confirmed cause.

**Before you run this:** Phase 4 ended on the base incident with `incident_state.get("faulty_deploy")`
set; `serve_mcp` running.

---

### Paste into GitHub Copilot Chat

```
In impact_phase.ipynb, write a first orient cell:
- from app import config; from app.agents.common import incident_state, runtime, observability
- print incident_state.get("faulty_deploy") — the confirmed cause (the 21:00 activation). Now we ask:
  how much does it matter, and what do we fix first?
- via telemetry-mcp: checkout-api request volume + failure count for the faulty window, and the
  concurrent inventory-service product-image error_storm. Print both so the class sees two simultaneous
  problems competing for attention.
- comment the phase contract: "Phase 5 writes incident_state.record_finding('impact',
  {ranked:[{incident,score,users,revenue_at_risk}], top:'checkout', revenue_at_risk})."
```

---

### Quick check
The cell prints the handed-off cause and two live problems — the checkout failures and the cosmetic
inventory glitch — that the next steps will rank by business impact.

➡️ Next: **`02_business_value_map.md`**.
