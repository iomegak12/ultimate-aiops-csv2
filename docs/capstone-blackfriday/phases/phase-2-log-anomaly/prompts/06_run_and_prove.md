# Prompt 06 — Run end-to-end & prove it reasons

**Goal:** the checkpoint and the proof. Detect the novel cluster on the base incident, then feed a
**benign** new template and show the agents *don't* cry wolf — proving they discriminate novelty that
matters, not just "anything new."

---

### Run the phase (base incident)

```powershell
python -m app.incident --fault promo_regression --fast-forward   # once; wait ~1-2 min
python -m app.mcp.serve_mcp                                       # leave running
```
In `log_anomaly_phase.ipynb`: orient → agents → workflow → (optional) UI. Expected: the
`promo.discount.timeout` cluster flagged **novel**, you label it real, `incident_state.get("log_anomaly")`
populated.

### Prove it reasons (a benign novelty)

```powershell
python -m app.incident --fault promo_regression --variant benign_log --fast-forward
```
Wait ~1–2 min, re-run the workflow. A **new but harmless** template (`promo.cache.miss`) appears with no
latency/error regression. The Detector may surface it, but with no rate spike/impact the Explainer
should present it as low-signal and you **label it benign** — and `cluster_memory` suppresses it next
run. Same agents, different judgement.

### Talk track
*"It didn't just match a regex — it measured distance from what 'healthy' looks like, and it told the
difference between a new error that matters and a new line that doesn't. That discrimination is why this
needs a model, where topology didn't."*

### Reset for the next phase
```powershell
python -m app.incident --fault promo_regression --fast-forward
```
Re-run, label the real cluster, so `incident_state` carries it into Phase 3.

➡️ Next: **`../../phase-3-outlier/`** — is it one bad node, or the whole service?
