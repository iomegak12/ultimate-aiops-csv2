# Prompt 04 — app/agents/common (the shared agent runtime)

**Goal:** the reusable pieces every phase's agents are built on — the gpt-5.1 client + MCP tool factory,
the HITL gate, the guardrail helpers, memory, the **`incident_state` hand-off object** (what binds the
phases into one app), and OpenTelemetry wiring.

**Before you run this:** prompts 01–03 done. Notebook/agent deps:
`uv add agent-framework-core agent-framework-openai ipywidgets ipykernel` — do **NOT** install the
`agent-framework` meta-package (its `[all]` extras pull an unsatisfiable `azure-search-documents` pin).

---

### Paste into GitHub Copilot Chat

```
Create app/agents/__init__.py and app/agents/common/__init__.py, then these flat modules under
app/agents/common/. Import shared bits with `from app import config`.

runtime.py — the shared model client + MCP tools:
- chat_client(): config.force_azure_routing() first, then return ONE
  agent_framework.openai.OpenAIChatCompletionClient(model=config.azure_openai_deployment(),
  azure_endpoint=config.azure_openai_endpoint(), api_version=config.azure_openai_api_version(),
  credential=config.get_credential()). (Forces Azure routing — do NOT use AzureOpenAIChatClient or an
  api_key.)
- mcp_tool(name, approval_mode="never_require"): return agent_framework.MCPStreamableHTTPTool(name=name,
  url=config.mcp_url(name), approval_mode=approval_mode). Read-only servers use "never_require".
- ToolTrace(agent_name): an agent_framework.FunctionMiddleware subclass whose
  `async def process(self, context, call_next)` reads context.function.name + context.arguments, awaits
  call_next(), reads context.result, and records "<agent> -> <tool>(<args>) -> <short result>". A shared
  trace sink (list) the notebooks can print. Attach per agent via Agent(..., middleware=[ToolTrace(name)]).

hitl.py — the human approval gate, reusable across phases:
- gate(title, proposal, evidence, confidence=None, flavour="selective"): present the proposal + evidence
  (ipywidgets buttons if available, else input()); return a decision dict {decision: approve|reject,
  at, by}. flavour is one of "selective" | "pre_action" | "pre_publish" (for labelling/audit only here).
- audit(entry): append a line (timestamp + fields) to config.AUDIT_LOG.

guardrails.py — policy helpers used by phase 6 (and importable earlier):
- read_policy(): load config.POLICY_FILE (yaml) if present, else sane defaults
  {confidence_threshold:0.7, blast_radius_max:1, action_allow_list:[restart,scale,drain,rollback],
   change_freeze:false}.
- evaluate(action): return one of "auto_approve" | "require_approval" | "block" | "escalate" given the
  action's {name, blast_radius, confidence} vs the policy. (Phase 6 formalizes this into a full agent;
  here provide the function so the foundation is complete.)

memory.py — light JSON persistence helpers (read_json/write_json on a path) used by every phase's
domain memory (graph decisions, labeled clusters, deploy outcomes, etc.).

incident_state.py — THE PHASE-TO-PHASE HAND-OFF (this is what makes the capstone one app, not seven):
- persisted to config.INCIDENT_STATE (.incident_state.json).
- record_finding(phase, finding): merge {phase: {finding..., at}} into the store. Each phase writes its
  verdict here (e.g. topology -> {new_edge}, log_anomaly -> {novel_cluster}, faulty_deploy ->
  {culprit_change}, impact -> {priority, revenue_at_risk}).
- get_findings(): return the whole accumulated dict. get(phase): one phase's finding.
- A later phase reads prior findings to seed its own task (e.g. self-healing reads faulty_deploy's
  culprit_change to propose the rollback).

observability.py — configure OpenTelemetry ONCE: TracerProvider with Resource service.name=
"capstone-agents", BatchSpanProcessor + AzureMonitorTraceExporter(connection_string=
config.appinsights_connection_string()); expose tracer = get_tracer("capstone-agents") and a
span(name) helper. Every phase wraps its run in a span so each run is visible in App Insights.
```

---

### Quick check
`python -c "from app.agents.common import runtime, incident_state; print(incident_state.get_findings())"`
prints `{}` (empty hand-off, ready for Phase 1), and `runtime.chat_client()` builds without error after
`az login`.

➡️ Next: **`05_ui_shell.md`**.
