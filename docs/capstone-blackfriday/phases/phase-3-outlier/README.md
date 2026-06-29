# Phase 3 — Peer-Group Outlier Detection (Checkpoint #4 · Lab 14)

> The phase that takes **no action** — and earns its place anyway. It rules out the cheap explanation
> ("one bad node") and thereby points the story at a service-wide regression → "who changed promo?"

## What you'll build (added to `app/`)

- `app/ml/peer_pca/` — `featurize.py` + `train_local.py` (PCA over healthy per-instance vectors, trained
  **locally** with scikit-learn), persisted to `local_model/` and scored **in-process** by `ml-mcp`
  (returns `{instance, recon_error, is_outlier}`). The **fourth ML style** in the series (PCA / subspace),
  run locally — no Azure ML.
- `app/agents/outlier/agents.py` — **Outlier-finder → Verifier** (built in the notebook).
- `app/agents/outlier/workflow.py` — sequential; HITL gates a drain/replace **action** (not taken in the
  base incident); OTel; `incident_state` hand-off.
- `app/ui/outlier/` — a per-instance grid with reconstruction-error bars.

## The story beat

Reads `incident_state.get("log_anomaly")` and gathers per-instance vectors for `promo-service`'s replicas
via `telemetry-mcp.get_instance_metrics`. The PCA model scores them. The Verifier applies the decisive
check: **one diverging replica, or the whole peer group shifting together?** In the base incident it's
the latter — so this is a **regression, not a peer outlier**, and no node action is taken. The finding
(`group_wide: true`) is handed to Phase 4.

## Build sequence (prompts/)

| # | Prompt | Produces |
|---|--------|----------|
| 01 | `01_phase_signal.md` | orient; read the log-anomaly hand-off; pull per-instance vectors |
| 02 | `02_train_local.md` | PCA model over healthy per-instance vectors, trained **locally**, persisted to `local_model/` |
| 03 | `03_agents.md` | Outlier-finder / Verifier — **in the notebook** |
| 04 | `04_workflow.md` | sequential + HITL action gate + OTel + write `incident_state` |
| 05 | `05_ui_skin.md` | per-instance reconstruction-error grid |
| 06 | `06_run_and_prove.md` | run it (group-wide → no action); then inject a **hot replica** to flag a true outlier |

## Checkpoint

The grid shows all promo replicas elevated together; the Verifier concludes **group-wide shift (a
service issue, not a peer outlier)**; no drain/replace is taken; `incident_state.get("outlier")` holds
`{group_wide: true}` — the bridge to Phase 4.

> **Pre-class:** run `02_train_local` before the session (trains in seconds; no Azure ML).

See **`FACILITATOR.md`**.  ➡️ Next: **`../phase-4-faulty-deploy/`**.
