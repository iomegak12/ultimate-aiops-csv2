# Prompt 05 — Run end-to-end & prove it reasons

**Goal:** the checkpoint and the proof. Run the topology phase on the base incident, then **inject a
removed edge** and show the agents flag a *different* drift — proving they reason over live telemetry,
not a script.

---

### Run the phase (base incident)

```powershell
python -m app.incident --fault promo_regression --fast-forward   # once; wait ~1-2 min
python -m app.mcp.serve_mcp                                       # leave running
```
Then in `topology_phase.ipynb`: run the orient cell → agents → workflow → (optional) UI. Expected: the
Drift-detector flags `checkout-api → promo-service` as a **new** edge; you **Confirm**; the canonical
graph bumps a version; `incident_state.get("topology")` holds the confirmed edge.

### Prove it reasons (move the fault)

```powershell
python -m app.incident --fault promo_regression --variant removed_edge --fast-forward
```
Wait ~1–2 min, re-run the workflow. Now the Drift-detector should flag a **removed** edge (a
previously-seen dependency went silent) instead of — or in addition to — the new one. Same agents, no
code change. Optionally:

```
Re-run the topology workflow against the new data and summarize, in one sentence each, how Discovery,
Verifier, and Drift-detector conclusions changed now that an edge disappeared instead of appearing.
```

### Talk track
*"Same three agents, nothing rewritten — we changed the graph and they followed the evidence. And notice
what they did NOT do: they never edited the map themselves. The only way the canonical graph changed was
a human confirming and a one-time token. That guard is the pattern every destructive action in this
capstone will use."*

### Reset for the next phase
```powershell
python -m app.incident --fault promo_regression --fast-forward
```
Re-run the workflow and **Confirm** the promo edge so `incident_state` carries the new edge into Phase 2.

➡️ Next: **`../../phase-2-log-anomaly/`** — the novel error nobody wrote a regex for.
