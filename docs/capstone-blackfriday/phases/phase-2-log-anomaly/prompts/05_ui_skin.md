# Prompt 05 — Skin the UI (cluster view)

**Goal:** extend the shared console with the log-anomaly view — the novel cluster highlighted, its rate
vs baseline, and example traces — mounted via the shell's `register_phase` hook.

**Before you run this:** the workflow from prompt 04 runs; `app/ui/shell` exists.

---

### Paste into GitHub Copilot Chat

```
Create app/ui/log_anomaly/ as an APIRouter mounted via the shell's register_phase hook (do NOT edit the
shell). Import the log_anomaly workflow + incident_state. Provide:
- GET "/log-anomaly" -> render templates/log_anomaly.html: list clusters with the NOVEL one highlighted,
  show rate-vs-baseline bars, and link example traces (operation_Id). Show the label control
  (real/benign) wired to the same cluster_memory + incident_state path as the notebook.
- stream the agent trace lines to the shell's /stream SSE panel.
- show incident_state.get("log_anomaly") as the hand-off to Phase 3.
templates/log_anomaly.html — simple vanilla JS/SVG bars + a label toggle; no build step.
```

---

### Quick check
Visiting `/log-anomaly` shows the `promo.discount.timeout` cluster highlighted with its ~6× bar and
example traces, and a real/benign label control.

➡️ Next: **`06_run_and_prove.md`**.
