# Prompt 02 — Train the log-anomaly model **locally** (embeddings + clustering)

**Goal:** turn a healthy log corpus into a novelty detector **locally** with scikit-learn — no Azure ML
workspace, no managed endpoint, no compute quota, no billing. Persist it to `app/ml/log_embeddings/local_model/`
so `ml-mcp` loads it and scores **in-process**. (This is the third ML *style* in the series — text
featurization — trained and scored entirely locally, no Azure ML.)

**Before you run this:** the incident is generated (so a healthy baseline window exists in App Insights);
`uv add scikit-learn numpy pandas mlflow joblib`; `az login` (to read the healthy logs).

---

### Paste into GitHub Copilot Chat

```
Create app/ml/log_embeddings/{featurize.py, train_local.py} that train a NOVEL-log detector locally and
persist it for ml-mcp. Import shared bits with `from app import config`.

featurize.py — build a HEALTHY log corpus from Application Insights: query the healthy-window
traces/exceptions for topology.SERVICES via azure-monitor-query (config.appinsights_resource_id(),
config.get_credential()); normalize each line to a template (strip ids/numbers/guids/timestamps). Return
the deduped templates (+ counts).

train_local.py — the driver (run as `python -m app.ml.log_embeddings.train_local`):
- featurize the healthy templates; fit a scikit-learn TF-IDF vectorizer over them; fit a clustering /
  nearest-neighbour model (KMeans or NearestNeighbors) on the vectors; compute a NOVELTY THRESHOLD =
  a high percentile of healthy nearest-cluster distances (so healthy lines sit under it).
- persist with mlflow.sklearn.save_model(<pipeline-or-estimator>, config.LOG_MODEL_DIR), and write a JSON
  sidecar next to it: threshold.json = {novelty_threshold, fitted_at}. (ml-mcp reads this when scoring:
  distance > threshold => is_novel.)
- print the saved path + the threshold + a head() of the healthy templates.

Keep both files flat and self-contained (meant to be read by an SRE). NO Azure ML — local only.
```

---

### Quick check
`python -m app.ml.log_embeddings.train_local` writes `app/ml/log_embeddings/local_model/` (the MLmodel +
`threshold.json`). Then `ml-mcp.score(model="log", payload=<a few templates>)` returns `is_novel=False`
for a known healthy line and `True` for the `promo.discount.timeout` template.

> If you regenerate the healthy window, **re-run `train_local`** so the model learns the new baseline.

➡️ Next: **`03_agents.md`**.
