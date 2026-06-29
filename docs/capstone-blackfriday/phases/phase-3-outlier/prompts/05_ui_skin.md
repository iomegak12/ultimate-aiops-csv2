# Prompt 05 — Skin the UI (per-instance grid)

**Goal:** extend the console with the outlier view — a per-instance grid with reconstruction-error bars,
the worst instance marked, and a clear "group-wide vs single outlier" verdict — mounted via
`register_phase`.

**Before you run this:** the workflow from prompt 04 runs; `app/ui/shell` exists.

---

### Paste into GitHub Copilot Chat

```
Create app/ui/outlier/ as an APIRouter mounted via the shell's register_phase hook (do NOT edit the
shell). Import the outlier workflow + incident_state. Provide:
- GET "/outlier" -> render templates/outlier.html: a grid of promo-service instances with
  reconstruction-error bars; show the verdict banner "GROUP-WIDE SHIFT (service regression)" vs "PEER
  OUTLIER: <instance>"; when a true outlier, show a Drain/Replace/Dismiss control wired to the same
  guarded path as the notebook.
- stream agent trace lines to the shell's /stream SSE panel.
- show incident_state.get("outlier") as the hand-off to Phase 4.
templates/outlier.html — simple SVG/vanilla-JS bars + the verdict banner; no build step.
```

---

### Quick check
Visiting `/outlier` on the base incident shows all promo replicas elevated together and a **GROUP-WIDE
SHIFT** banner (no action control); the `hot_replica` variant shows one towering bar and a **PEER
OUTLIER** banner with a Drain control.

➡️ Next: **`06_run_and_prove.md`**.
