# Prompt 02 — Train the PCA peer-outlier model **locally**

**Goal:** learn the normal **peer subspace** with a PCA model **locally** (scikit-learn) so an instance
far from it (high reconstruction error) is the outlier — no Azure ML workspace, endpoint, or quota.
Persist to `app/ml/peer_pca/local_model/` so `ml-mcp` scores it **in-process**. (This is the fourth ML
*style* in the series — PCA/subspace — trained and scored entirely locally, no Azure ML.)

**Before you run this:** the incident is generated (a healthy multi-instance window exists);
`uv add scikit-learn numpy pandas mlflow joblib`; `az login`.

---

### Paste into GitHub Copilot Chat

```
Create app/ml/peer_pca/{featurize.py, train_local.py} that train a PCA peer-outlier model locally and
persist it for ml-mcp. Import shared bits with `from app import config`.

featurize.py — build a training set of HEALTHY per-instance feature vectors across a peer group: query
the healthy window via azure-monitor-query for per cloud_RoleInstance p50/p95/errRate/reqRate of a
service; return a pandas DataFrame of vectors.

train_local.py — the driver (run as `python -m app.ml.peer_pca.train_local`):
- fit sklearn.decomposition.PCA on the healthy per-instance vectors (capture the normal peer subspace);
  compute reconstruction error for the training rows and a THRESHOLD = a high percentile of those errors
  (so healthy peers sit under it). Note: a whole peer group shifting together stays LOW relative to each
  other, so a group-wide regression is correctly NOT flagged — that distinction is the lesson.
- persist with mlflow.sklearn.save_model(pca, config.PEER_MODEL_DIR) and write threshold.json =
  {recon_threshold, feature_order, fitted_at} next to it. (ml-mcp reads this: recon_error > threshold
  => is_outlier.)
- print the saved path + the threshold.

Keep both files flat and self-contained. NO Azure ML — local only.
```

---

### Quick check
`python -m app.ml.peer_pca.train_local` writes `app/ml/peer_pca/local_model/` (MLmodel + `threshold.json`).
Then `ml-mcp.score(model="peer", payload=<per-instance vectors>)` returns per-instance `recon_error`; on
the base incident no instance crosses the threshold (group-wide), while the `hot_replica` variant makes
`promo-service-1` cross it.

➡️ Next: **`03_agents.md`**.
