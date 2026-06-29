# Prompt 05 — Skin the UI (fix-first board)

**Goal:** extend the console with the impact view — a ranked "fix-first" board showing each incident's
users, affected %, and revenue-at-risk, with the weight-override control — mounted via `register_phase`.

**Before you run this:** the workflow from prompt 04 runs; `app/ui/shell` exists.

---

### Paste into GitHub Copilot Chat

```
Create app/ui/impact/ as an APIRouter mounted via the shell's register_phase hook (do NOT edit the
shell). Import the impact workflow + incident_state. Provide:
- GET "/impact" -> render templates/impact.html: a ranked board of active incidents (checkout on top,
  cosmetic inventory below) with users, affected %, and $-at-risk bars; a weight slider per journey wired
  to the same impact_memory + re-rank path as the notebook.
- stream agent trace lines to the shell's /stream SSE panel.
- show incident_state.get("impact") as the hand-off to Phase 6.
templates/impact.html — simple vanilla-JS ranked list + $-bars + weight sliders; no build step.
```

---

### Quick check
Visiting `/impact` shows checkout ranked first with ~$760K/hr at risk and the cosmetic glitch far below;
dragging the checkout weight down re-ranks the board live.

➡️ Next: **`06_run_and_prove.md`**.
