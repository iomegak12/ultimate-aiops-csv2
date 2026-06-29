# Prompt 03 — Wire the workflow (sequential → HITL on new edges → guarded refresh → hand-off)

**Goal:** run Discovery → Verifier → Drift-detector **in sequence**, ask a human about each **new** edge,
and only on Confirm perform the **guarded** canonical update (mint a one-time token, then call
`update_topology`). Then **write the finding to `incident_state`** for Phase 2. Built in a notebook cell
(becomes `app/agents/topology/workflow.py`).

**Before you run this:** the agents from prompt 02 exist; MCP servers running; base incident generated.

---

### Paste into GitHub Copilot Chat

```
Using the Microsoft Agent Framework, write notebook code that orchestrates the topology agents as a
SEQUENTIAL discover->verify->drift workflow with a HITL gate on canonical changes, graph memory, the
guarded write, OpenTelemetry, and the incident_state hand-off. Use the shared commons:
from app.agents.common import runtime, hitl, observability, incident_state, memory
Create app/agents/topology/graph_memory.py using memory.read_json/write_json: is_rejected(caller,target)
and remember_edge_decision(caller,target,decision,at).

1. Tracing: wrap the run in observability.span("topology.discovery"); use runtime.ToolTrace already on
   the agents; collect the trace lines for the UI.

2. run_discovery(on_step) — async. Open telemetry + topology MCP tools with contextlib.AsyncExitStack,
   then SEQUENTIALLY: disc = await discovery.run(...); on_step("Discovery", disc.text);
   ver = await verifier.run("Filter + reconcile:\n"+disc.text); on_step("Verifier", ver.text);
   drift = await drift_detector.run("Diff vs canonical:\n"+ver.text); on_step("Drift-detector",
   drift.text); diff = parse_diff(drift.text). Set span attributes (new_edges, removed_edges).

3. parse_diff(text) — extract the fenced ```json {new_edges, removed_edges, changed}.

4. HITL + memory + GUARDED WRITE — for each new_edge:
   - if graph_memory.is_rejected(caller,target): skip (note "previously rejected").
   - else hitl.gate("New dependency edge", proposal=edge, evidence={calls,p95}, flavour="selective").
     * REJECT: graph_memory.remember_edge_decision(...,"rejected", now); canonical map untouched.
     * CONFIRM: graph_memory.remember_edge_decision(...,"confirmed", now); then the GUARDED update —
       change_hash = hash of the change; call topology create_approval_token(change_hash) to mint a
       one-time token; call topology update_topology(changes={"add_nodes":[{name:target,kind:"service"}]
       if new, "add_edges":[{caller,target,type}]}, approval_token=token, change_hash=change_hash,
       note="confirmed drift"); print the new version.
   Handle removed_edges symmetrically (Confirm removal -> guarded update_topology remove_edges).
   hitl.audit(...) each decision. GUARDRAIL: agents have no write tools; the ONLY way the map changes is
   this human-confirmed token mint + guarded update_topology.

5. HAND-OFF — after a Confirm, call incident_state.record_finding("topology",
   {"new_edge":{caller,target,type}, "version_after_confirm":<new version>, "confirmed":True}). This is
   what Phase 2 (and later) read.

6. Run it: on_step prints "== <label> ==\n<text>"; diff = await run_discovery(on_step); reach the
   Confirm/Reject gate; Confirm; then print topology get_topology() (new version) and
   incident_state.get("topology"). (MCP over HTTP, so top-level await works in the notebook.)
```

---

### You should get
The three agents run in order (visible in the trace), the Drift-detector flags `checkout-api →
promo-service` as **new**, you hit a **Confirm/Reject** gate, Confirm mints a token and bumps the
canonical graph, and `incident_state.get("topology")` returns the confirmed new edge — ready for Phase 2.

➡️ Next: **`04_ui_skin.md`** draws the graph + the drift diff.
