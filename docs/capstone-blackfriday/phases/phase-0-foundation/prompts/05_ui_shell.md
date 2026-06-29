# Prompt 05 — app/ui/shell (the console every phase skins)

**Goal:** the shared FastAPI + SSE console — incident card, live reasoning stream, HITL controls, and a
stub for the 06 assistant console — that each later phase extends with its own view. Built once here.

**Before you run this:** prompts 01–04 done. `uv add fastapi uvicorn jinja2 sse-starlette`.

---

### Paste into GitHub Copilot Chat

```
Create app/ui/__init__.py and app/ui/shell/ — a FastAPI app that is the shared console for the capstone.
Import shared bits with `from app import config` and `from app.agents.common import incident_state`.

app/ui/shell/app.py — a FastAPI() app, runnable as `python -m app.ui.shell.app`
(uvicorn.run("app.ui.shell.app:app", ...)) or `uvicorn app.ui.shell.app:app --reload`. Provide:
- GET "/" -> render templates/base.html: the INCIDENT CARD (title "Black Friday Doorbuster", the
  triggering signal — checkout-api SLO breach pulled live from telemetry-mcp get_service_health), an
  "Investigate" button, an empty live-reasoning panel, a verdict/HITL panel, and an audit line. This is
  the foundation's "triggering signal" — the human clicks Investigate to start a phase (as in the labs).
- GET "/stream" (SSE via sse-starlette EventSourceResponse) -> yield agent reasoning / tool-call lines
  to the reasoning panel. For phase 0 this can stream a heartbeat / the current incident summary; later
  phases push their ToolTrace lines here.
- POST "/hitl" -> accept an approve/reject decision (used by later phases' gates) and append to the
  audit line.
- GET "/state" -> return incident_state.get_findings() as JSON (so the console shows what each phase has
  concluded so far — the growing story).
- a registry hook register_phase(router) so each later phase mounts its own APIRouter (e.g.
  app/ui/topology/routes.py) without editing this file — keep the shell open for extension.

app/ui/shell/templates/base.html — minimal, clean HTML+JS: the incident card, the Investigate button,
an SSE-fed reasoning log, a verdict/HITL area, and a left-nav listing phases (added as they're built).
Include a collapsible "Ask the assistant" box wired to a /assistant endpoint that for now returns
"assistant arrives in Phase 7" (the stub the 06 phase completes).
app/ui/shell/static/styles.css + app.js — basic styling and the SSE client + button handlers.

Keep it framework-light (vanilla JS, no build step). Comment where later phases plug in.
```

---

### Quick check
`python -m app.ui.shell.app` serves the console; opening it shows the **incident card** with the live
checkout-api breach, the Investigate button, an empty reasoning stream, and the "Ask the assistant"
stub. `/state` returns `{}` (no phase has concluded anything yet).

➡️ Next: **`06_run_and_prove.md`**.
