# Phase 0 — Foundation (Checkpoint #1)

> **Build this once.** Every later phase imports and extends what you create here; none of them rebuild
> it. This is the difference between the capstone and the standalone labs.

## What you'll build

The shared `app/` package that the whole incident runs on:

- `config.py` — settings, one Azure credential, the six MCP URLs.
- `topology.py` — the checkout graph **plus** the flag-gated `promo-service` edge.
- `incident.py` — the composite **`promo_regression`** generator: one correlated timeline that emits
  every signal the seven phases will later detect (new edge activation, novel log template, group-wide
  promo regression with per-instance variation, post-activation A/B-detectable regression, and
  checkout business impact) — plus `--variant` flags for each phase's "prove it reasons" step.
- `mcp/` — the six MCP servers (telemetry, topology 🔒, deployments 🔒, ml [local], remediation 🔒, notify)
  on Streamable HTTP, with the shared guard-token mechanism for the destructive ones.
- `agents/common/` — the shared runtime: `runtime` (gpt-5.1 client + MCP tools), `hitl`, `guardrails`,
  `memory`, **`incident_state`** (the phase-to-phase hand-off), `observability` (OTel → App Insights).
- `ui/shell/` — the FastAPI + SSE console: incident card, live reasoning stream, HITL controls, and a
  stub for the 06 assistant console (completed in Phase 7).

## Build sequence (prompts/)

| # | Prompt | Produces |
|---|--------|----------|
| 00 | `00_provision_azure.md` | PowerShell scripts → provision (reuse-first) Log Analytics + App Insights + Azure OpenAI (gpt-5.1); write `.env` (no Azure ML — ML is local) |
| 01 | `01_config_and_topology.md` | `app/config.py`, `app/topology.py` (incl. `promo-service`) |
| 02 | `02_incident_generator.md` | `app/incident.py` (composite `promo_regression` + variants) |
| 03 | `03_mcp_servers.md` | `app/mcp/*_server.py` (six servers) + `app/mcp/serve_mcp.py` + guard tokens |
| 04 | `04_agents_common.md` | `app/agents/common/*` (runtime, hitl, guardrails, memory, incident_state, observability) |
| 05 | `05_ui_shell.md` | `app/ui/shell/` (FastAPI + SSE console + assistant stub) |
| 06 | `06_run_and_prove.md` | start it all; confirm telemetry flows, MCP answers, the incident card renders |

## Checkpoint (definition of done for Phase 0)

```powershell
python -m app.incident --fault promo_regression --fast-forward   # once; wait ~1-2 min for ingestion
python -m app.mcp.serve_mcp                                       # leave running in its own terminal
python -m app.ui.shell.app                                        # open the console
```

You should see: telemetry in App Insights, all six MCP servers printing one clean startup line each,
`telemetry` confirming the checkout SLO breach, and the **incident card** rendering in the UI. Nothing
diagnoses yet — that starts in Phase 1.

See **`FACILITATOR.md`** for how to teach this checkpoint.

➡️ Next: **`../phase-1-topology/`**.
