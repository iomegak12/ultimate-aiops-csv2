# Prompt 04 — Skin the UI (dependency graph + drift diff)

**Goal:** extend the shared console with this phase's view — an interactive dependency graph with the
**new edge dashed/highlighted** and Confirm/Reject controls — mounted into the shell without editing it.

**Before you run this:** the workflow from prompt 03 runs; `app/ui/shell` exists (Phase 0).

---

### Paste into GitHub Copilot Chat

```
Create app/ui/topology/ as an APIRouter that the shell mounts via its register_phase hook (do NOT edit
the shell). Import from app the topology workflow + incident_state. Provide:
- GET "/topology" -> render templates/topology.html: draw the canonical graph (topology get_topology())
  as nodes/edges; overlay the latest drift diff with NEW edges DASHED/highlighted and removed edges
  greyed; show per-edge calls/p95.
- POST "/topology/confirm" and "/topology/reject" -> drive the same guarded-update / memory path as the
  notebook workflow (Confirm mints a token + calls update_topology; Reject records the dismissal), then
  return the new version. Stream the agent trace lines to the shell's /stream SSE panel.
- show incident_state.get("topology") so the confirmed finding is visible as the "hand-off to Phase 2".
templates/topology.html — a simple force/SVG graph (vanilla JS, no build step), the drift legend
(dashed = new, grey = removed), and Confirm/Reject buttons next to each flagged edge.

Register the router with the shell on import so visiting "/topology" works after the shell is running.
```

---

### Quick check
With `serve_mcp` and the shell running, visiting `/topology` shows the four-service graph plus the dashed
**`checkout-api → promo-service`** edge with a Confirm/Reject control; Confirm bumps the version and the
edge becomes solid (canonical).

➡️ Next: **`05_run_and_prove.md`**.
