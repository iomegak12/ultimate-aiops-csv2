# Prompt 04 — Skin the UI (before/after A/B view)

**Goal:** extend the console with the faulty-deploy view — the pre/post A/B split at the activation time,
the attributed change, and the recommended rollback — mounted via `register_phase`.

**Before you run this:** the workflow from prompt 03 runs; `app/ui/shell` exists.

---

### Paste into GitHub Copilot Chat

```
Create app/ui/faulty_deploy/ as an APIRouter mounted via the shell's register_phase hook (do NOT edit
the shell). Import the faulty_deploy workflow + incident_state. Provide:
- GET "/faulty-deploy" -> render templates/faulty_deploy.html: a timeline with a vertical marker at the
  21:00 activation; before/after bars for checkout-api p95 + errRate; the attributed change card
  (flash-deals-flag-on, 9f3a1c) and the recommended action ("roll back the activation"), clearly marked
  "recommendation — gated in Phase 6".
- stream agent trace lines to the shell's /stream SSE panel.
- show incident_state.get("faulty_deploy") as the hand-off to Phase 6.
templates/faulty_deploy.html — simple vanilla-JS bars + the activation marker; no build step.
```

---

### Quick check
Visiting `/faulty-deploy` shows the step at 21:00, the attributed activation, and a rollback
**recommendation** explicitly labelled as gated in Phase 6.

➡️ Next: **`05_run_and_prove.md`**.
