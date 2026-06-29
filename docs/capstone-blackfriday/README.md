# Capstone — Black Friday Doorbuster: the promo that nearly broke checkout

> **You build this capstone from prompts**, the same way as the individual labs — but with one
> difference: this is **one application that grows**. You build the foundation **once**, then each
> phase **adds a capability onto the same running incident**. At the end you have a single, complete,
> working reference implementation that plays the whole incident end-to-end.

This capstone weaves the new capabilities (Labs 05–14) into **one real incident** so experienced
practitioners see how they *cooperate*, not how they work in isolation. The narrative, the seven
phases, the agents, the MCP servers, and where the human gate sits are all specified in the case
study: **[`CAPSTONE_blackfriday_promo_regression.md`](CAPSTONE_blackfriday_promo_regression.md)** (in this folder) — read it first.

## The story in one paragraph

It's Black Friday at **Contoso Retail**. At 21:00 the night before, a `Flash-Deals` **feature flag**
is flipped on, activating a new `promo-service` that `checkout-api` now calls on every cart. It only
ever ran under light staging load. At **midnight** the sale opens, `promo-service` saturates, and
checkout starts failing — the revenue path that earns ~$4.2M/hour at peak. The agentic platform
detects it, diagnoses it across seven capabilities, and heals it with a human approving the one
irreversible action.

## How this capstone works (cumulative, not seven islands)

1. **Phase 0 builds the foundation once** — `config`, `topology` (incl. `promo-service`), the composite
   `promo_regression` incident, the MCP servers, the shared agent runtime, and the UI shell. Everything
   lives in one package: **`app/`**.
2. **Each later phase imports and *extends* `app/`** — it never rebuilds the foundation. A small
   **`incident_state`** hand-off object carries each phase's findings (service, window, verdict) to the
   next. *That hand-off is what makes this one app instead of seven.*
3. **Every phase ends with a working demo checkpoint** (`run_and_prove`) — you see it work, then you
   **move the fault / vary the input** and watch the agents reach a *different, evidence-backed*
   conclusion. Pause, discuss, continue.

## The 8 checkpoints (one incident clock)

| # | Phase | Capability | Lab | Adds to `app/` | Human gate |
|---|-------|------------|-----|----------------|------------|
| 1 | `phase-0-foundation` | Foundation + composite incident | — | the whole `app/` base | — |
| 2 | `phase-1-topology` | Topology & dependency drift | 09 | `agents/topology`, guarded `update_topology` | selective: confirm new edge |
| 3 | `phase-2-log-anomaly` | Log anomaly (novel cluster) | 07 | `agents/log_anomaly`, local embeddings+clustering model | selective: label cluster |
| 4 | `phase-3-outlier` | Peer-group outlier | 14 | `agents/outlier`, local PCA model | (action gate; none here) |
| 5 | `phase-4-faulty-deploy` | Faulty-deploy attribution | 08 | `agents/faulty_deploy`, guarded `request_rollback` | deferred to phase 6 |
| 6 | `phase-5-impact` | Business/user impact | 10 | `agents/impact`, `business_value_map.yaml` | selective: weight override |
| 7 | `phase-6-self-healing` | Closed-loop self-heal + guardrails | 05 + 12 | `agents/self_healing`, `agents/governance`, guarded `remediation` | **mandatory pre-action token** |
| 8 | `phase-7-assistant` | GenAI Ops assistant + postmortem | 06 | `agents/assistant`, the console | pre-publish |
| ★ | `capstone-run` | The full incident, end-to-end | all | — | the single mandatory gate |

## Project layout & imports

The capstone is **one Python package, `app/`**. Foundation modules (`config.py`, `topology.py`,
`incident.py`) sit at the package root; capabilities live in subpackages (`app/mcp`, `app/agents`,
`app/ui`, `app/ml`). Run everything **from this folder** as modules, e.g.:

```powershell
python -m app.incident --fault promo_regression --fast-forward    # generate the incident
python -m app.mcp.serve_mcp                                        # start the MCP servers
python -m app.ui.shell.app                                         # or: uvicorn app.ui.shell.app:app
```

Each phase's notebook (`phases/phase-N-*/...ipynb`) imports from `app` and adds that phase's agents,
workflow, and UI live, exactly as the individual labs build inside their notebooks.

## How to run a teaching session

1. Provision once (Phase 0, prompt `00`) — reuse-first, idempotent across labs.
2. Work the phases **in order**. For each phase: open its `README.md`, paste the prompts in `prompts/`
   into Copilot/Claude Code, fill the notebook cells, hit the `run_and_prove` checkpoint, **pause**.
3. Finish with `capstone-run/` — the whole incident plays `09 → 07 → 14 → 08 → 10 → 05+12 → 06`.

## Prerequisites

PowerShell 7+ with the Az modules, Azure CLI (`az login`), Python 3.12 (this is a **uv** project — add
deps with `uv add`, not `pip install`), and an Azure subscription with **Azure OpenAI access (gpt-5.1)**.
**No Azure ML is required** — the two ML phases (07, 14) train **locally** with scikit-learn and score
in-process via `ml-mcp`. This capstone is about *assembling* the new capabilities to solve one real incident.

**What you need (this folder is self-contained):**
- **Azure OpenAI** with a **gpt-5.1** deployment + `az login` (Phase 0 provisions App Insights + AOAI). No Azure ML.
- **Python 3.12** with **`uv`**; libraries are added via `uv add` as each prompt calls for them (`requirements.txt` is the manifest).
- **A coding assistant** (GitHub Copilot or Claude Code) — the prompts are *pasted into the assistant*, which generates each file; you then run it.
- **Prior Microsoft Agent Framework familiarity** (`Agent`, `MCPStreamableHTTPTool`, `FunctionMiddleware`). *Assumed from Labs 01–04.* If you haven't done those, read `docs/00_foundation_and_architecture.md` once for the runtime background — it's the only optional outside reading; nothing else outside this folder is needed.

**New here? Start with [`START_HERE.md`](START_HERE.md).**

See **`FACILITATOR.md`** for the master run-of-show across all eight checkpoints.
