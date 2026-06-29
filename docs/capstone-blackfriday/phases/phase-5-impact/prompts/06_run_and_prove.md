# Prompt 06 — Run end-to-end & prove it reasons

**Goal:** the checkpoint and the proof. Rank checkout fix-first on the base incident, then **reweight the
value map** and show the ranking change — proving priority is *configured business judgment*, not a
hard-coded verdict.

---

### Run the phase (base incident)

```powershell
python -m app.incident --fault promo_regression --fast-forward   # once; wait ~1-2 min
python -m app.mcp.serve_mcp                                       # leave running
```
In `impact_phase.ipynb`: orient → value map → agents → workflow → (optional) UI. Expected: checkout
ranked **fix-first** (~$760K/hr at risk) above the cosmetic inventory glitch;
`incident_state.get("impact")` set.

### Prove it reasons (change the business view)

This variant is **config-driven** (no generator flag) — edit `app/configs/business_value_map.yaml`:

```
Lower the "checkout" journey weight (or raise "browse_inventory" value_per_txn) and re-run the impact
workflow. Summarize, in one sentence, how the fix-first ranking changed and why.
```

The ranking should reorder to match the new business weights — *the agents priced what you told them to
value*. Restore the original weights afterward.

### Talk track
*"Severity is technical; priority is business. Notice the ranking followed the value map — change what the
business values and the 'fix-first' answer changes. That's a knob your leadership owns, not a number
baked into the agent."*

### Carry on to the next phase
No reset needed (the impact phase reads no generator variant). Ensure `incident_state.get("impact")` shows
checkout on top before Phase 6.

➡️ Next: **`../../phase-6-self-healing/`** — heal it, under control.
