# Phase 2 — Log Anomaly Detection (Checkpoint #3 · Lab 07)

> First ML capability. It reasons over the **same incident**, reads Phase 1's confirmed new edge from
> `incident_state`, and surfaces the novel error pattern on the promo calls — no regex required.

## What you'll build (added to `app/`)

- `app/ml/log_embeddings/` — `featurize.py` + `train_local.py` (TF-IDF + clustering over a healthy log
  corpus, trained **locally** with scikit-learn), persisted to `local_model/` and scored **in-process**
  by `ml-mcp` (returns `{template, nearest_cluster, distance, is_novel}`). No Azure ML.
- `app/agents/log_anomaly/agents.py` — **Parser → Detector → Explainer** (built in the notebook).
- `app/agents/log_anomaly/workflow.py` — sequential, **HITL to label** the novel cluster, OTel, and the
  `incident_state` hand-off.
- `app/agents/log_anomaly/cluster_memory.py` — remembers labeled clusters (benign ones auto-suppress).
- `app/ui/log_anomaly/` — the cluster view (novel cluster highlighted, rate vs baseline, example traces).

## The story beat

Reads `incident_state.get("topology")` (the confirmed `checkout-api → promo-service` edge), pulls the
faulty-window logs via `telemetry-mcp.get_logs`, scores them with the **local** embeddings+clustering
model via `ml-mcp`, and flags a **novel cluster** (`promo.discount.timeout`, ~6× over baseline) on promo calls.
You **label** it real; the finding (`novel_cluster`) is written to `incident_state`.

## Build sequence (prompts/)

| # | Prompt | Produces |
|---|--------|----------|
| 01 | `01_phase_signal.md` | orient; read the topology hand-off; pull the novel-looking logs |
| 02 | `02_train_local.md` | embeddings + clustering model trained **locally** (scikit-learn), persisted to `local_model/` |
| 03 | `03_agents.md` | Parser / Detector / Explainer — **in the notebook** |
| 04 | `04_workflow.md` | sequential + HITL label + OTel + write `incident_state` |
| 05 | `05_ui_skin.md` | the cluster view + example traces |
| 06 | `06_run_and_prove.md` | run it; then feed a **benign** new template to prove it discriminates |

## Checkpoint

The Detector flags a **novel** cluster absent from the healthy corpus, the Explainer ties it to
`promo-service` calls, you label it real, and `incident_state.get("log_anomaly")` holds the novel
cluster for Phase 3.

> **Pre-class:** run `02_train_local` **before** the session (trains in seconds; no Azure ML).

See **`FACILITATOR.md`**.  ➡️ Next: **`../phase-3-outlier/`**.
