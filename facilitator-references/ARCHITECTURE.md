# Architecture — Black Friday Promo-Regression AIOps Capstone

This document describes the **as-built** reference application in `app/`: an agentic AIOps
platform that detects, diagnoses, and heals one realistic incident (Contoso Retail's Black
Friday "promo regression"), with a human in control of the steps that matter.

It is the companion to [FACILITATOR_GUIDE.md](FACILITATOR_GUIDE.md) (the teaching script)
and the design spec at
[capstone-blackfriday/CAPSTONE_blackfriday_promo_regression.md](capstone-blackfriday/CAPSTONE_blackfriday_promo_regression.md).

---

## 1. System overview

```mermaid
graph TD
    OP["👤 Operator (HITL)"]

    subgraph UI["UI shell — FastAPI + SSE (app/ui)"]
        CONSOLE["Console: incident card · live trace · assistant box"]
        SKINS["Per-phase views + /capstone full-story runner"]
    end

    subgraph RT["Agent runtime — Microsoft Agent Framework (app/agents)"]
        AGENTS["Capability agent teams (phases 1–7)"]
        GOV["governance.policy_agent (Lab 12 supervisor)"]
        COMMON["agents/common: runtime · hitl · guardrails · memory · incident_state · observability"]
    end

    subgraph MCP["Federated MCP servers — FastMCP / Streamable HTTP (app/mcp)"]
        TEL["telemetry-mcp :8101"]
        TOP["topology-mcp :8102 🔒"]
        DEP["deployments-mcp :8103 🔒"]
        ML["ml-mcp :8104 (local)"]
        REM["remediation-mcp :8105 🔒"]
        NOT["notify-mcp :8106"]
    end

    subgraph AZ["Azure"]
        AI["Application Insights + Log Analytics"]
        AOAI["Azure OpenAI — gpt-5.1"]
    end

    MLLOCAL["Local scikit-learn models (app/ml)\nlog: TF-IDF char-ngram + NN\npeer: StandardScaler + PCA"]
    GEN["incident.py — synthetic incident generator"]
    PROD[("Production services (simulated)")]
    CH["Teams / PagerDuty (drafts)"]

    OP <--> CONSOLE
    OP <--> SKINS
    CONSOLE <--> AGENTS
    SKINS <--> AGENTS
    AGENTS --- COMMON
    AGENTS --> GOV
    AGENTS --> TEL
    AGENTS --> TOP
    AGENTS --> DEP
    AGENTS --> ML
    AGENTS --> REM
    AGENTS --> NOT
    AGENTS -. reasoning .-> AOAI
    GEN -. OTel spans .-> AI
    TEL --> AI
    TOP --> AI
    DEP --> AI
    ML -. loads .-> MLLOCAL
    REM -. guarded action .-> PROD
    NOT --> CH
    COMMON -. OTel spans .-> AI
```

**One package, grown cumulatively:** `app/`. Foundation modules at the root (`config.py`,
`topology.py`, `incident.py`), then subpackages added phase by phase (`mcp/`, `agents/`,
`ml/`, `ui/`, `configs/`). Each phase imports and extends the foundation; it never rebuilds it.

**The spine that makes it one application:** `incident_state` — a JSON hand-off object each
phase reads (prior findings) and writes (its own verdict), so the seven capabilities form
one causal chain rather than seven demos.

---

## 2. The incident generator (`app/incident.py`)

A synthetic telemetry generator that emits **one correlated incident** to Application
Insights via the Azure Monitor OpenTelemetry exporter — every signal the seven phases
later detect, on one timeline.

| Mapping (OTel → App Insights) | |
|---|---|
| `SpanKind.SERVER` | `requests` (cloud_RoleName, success, duration, resultCode) |
| `SpanKind.CLIENT` | `dependencies` (caller cloud_RoleName → target, type, duration) |
| `span.record_exception` | `exceptions` (cloud_RoleName, type, message) |
| Resource `service.name` / `service.instance.id` | `cloud_RoleName` / `cloud_RoleInstance` |
| trace_id | `operation_Id` (joins a transaction's call chain) |

- **Timeline:** 21:00 `flash-deals-flag-on` activation → healthy baseline (≈22–12 min ago)
  → midnight surge (≈10–0 min ago) where `promo-service` saturates and `checkout-api`
  breaches SLO (p95 > 800ms, err > 1%), a novel `promo.discount.timeout` template surges,
  all promo replicas degrade together, and a concurrent cosmetic inventory glitch appears.
- **`--fast-forward`** backdates everything into recent windows so the demo replays ~25
  minutes of incident in ~1–2 minutes of ingestion.
- **Variants** (the "prove it reasons" inputs): `removed_edge`, `benign_log`,
  `hot_replica`, `not_deploy`; plus `emit_recovery()` / `--heal` for the Phase 6 Validator.
- **`.deploys.json`** side-store: the weeks-old dark-launch binary `9f3a1c` and the 21:00
  flag activation (the release that actually matters).

---

## 3. MCP servers (`app/mcp/`)

Six small **FastMCP** servers over Streamable HTTP, launched together by
`python -m app.mcp.serve_mcp`. Each tool returns a structured envelope
`{ok, data, error, evidence_ref}` (`base_server.ok/err`). 🔒 = guarded (destructive).

| Server | Port | Role | Key tools |
|---|---|---|---|
| **telemetry-mcp** | 8101 | Read-only Application Insights access (KQL on the resource scope, scoped to the platform's services so framework spans are excluded). | `query_kql`, `get_service_health`, `get_dependency_latency`, `get_exceptions`, `compare_windows`, `list_services`, `infer_edges`, `get_instance_metrics`, `get_logs` |
| **topology-mcp** 🔒 | 8102 | The canonical, **versioned** service graph (`.topology.json`), seeded from the declared graph (promo edge absent). | `get_topology`, `get_topology_history`, `update_topology` 🔒, `revert_topology` 🔒 |
| **deployments-mcp** 🔒 | 8103 | The deploy/activation history (`.deploys.json`) and the guarded rollback. | `recent_deployments`, `deployment_diff`, `request_rollback` 🔒 (emits the recovery window) |
| **ml-mcp** | 8104 | Scores against **local** scikit-learn models in-process (no Azure ML). Each score wrapped in an OTel span. | `score(model="log"|"peer", payload)`, `list_models` |
| **remediation-mcp** 🔒 | 8105 | Production-touching actions, single-service blast radius. | `restart` 🔒, `scale` 🔒, `drain` 🔒 |
| **notify-mcp** | 8106 | Drafting/record-only notifications (no external calls). | `page_oncall`, `create_ticket`, `draft_teams` |

### The guard-token mechanism (`base_server.py`) — the safety spine

Every destructive tool refuses to act without a **human-minted, one-time, change-scoped
token**:

- `create_approval_token(change_hash)` — mints a random token into `.approvals.json`.
  **Called only by a human-confirmed workflow step; never given to an agent.**
- `consume_token(token, change_hash)` — returns `True` only if the token exists, is unused,
  and its `change_hash` matches the action being attempted; then marks it used.

Agents are built with read-only MCP tools (`approval_mode="never_require"`) and have **no
write tools**. The only way production state changes is: human approves → workflow mints a
token → guarded tool consumes it. The token store is a shared file, so the (separate) MCP
server process validates tokens minted by the agent-runtime process.

---

## 4. Local ML models (`app/ml/`)

Two genuinely different ML *styles*, both trained and scored **locally** (scikit-learn +
mlflow, `serialization_format="cloudpickle"`), loaded in-process by `ml-mcp`. No Azure ML
workspace, endpoint, or quota.

### 4.1 Log-anomaly model — `app/ml/log_embeddings/`
- **What:** detects log templates that are *new* relative to a healthy baseline.
- **How:** `featurize.py` pulls healthy-window traces/exceptions and normalizes each line to
  a template (strip ids/numbers/guids/timestamps). `train_local.py` fits a
  **character n-gram TF-IDF (analyzer="char_wb", 3–5)** vectorizer + a **NearestNeighbors**
  index. Novelty score = euclidean distance to the *nearest healthy line*; a small threshold
  (≈ "is this essentially a known template?") flags anything new.
- **Why char n-grams:** word-level TF-IDF silently drops out-of-vocabulary tokens, so a novel
  error's unseen words ("timeout", "aborted") would be invisible; character n-grams capture them.
- **Division of labour:** the model flags *any* new template; whether it *matters* (a real
  error vs a benign new line like `promo.cache.miss`) is decided by its **rate-vs-baseline**
  and the **human label** — not the embedding. That is the Phase 2 teaching point.

### 4.2 Peer-outlier model — `app/ml/peer_pca/`
- **What:** decides whether one replica is diverging, or the whole peer group shifted together.
- **How:** `featurize.py` builds per-instance feature vectors `[p50, p95, errRate, reqRate]`
  (binned by minute) over the healthy window. `train_local.py` fits **StandardScaler → PCA**;
  the score is the **reconstruction error in scaled space**; a high-percentile threshold flags
  outliers.
- **The lesson:** a group-wide shift yields *similar* recon errors across all replicas (the
  Verifier reads it as a service regression, takes no node action); a hot replica yields **one
  dominant** error (a true peer outlier → drain candidate).

The `ml-mcp` peer scorer accepts either explicit `features` arrays or raw metric dicts (it
builds the vector from the model's `feature_order`), so the agent just forwards what
`get_instance_metrics` returns.

---

## 5. Agent runtime (`app/agents/common/`)

| Module | Responsibility |
|---|---|
| `runtime.py` | `chat_client()` → one Azure-routed gpt-5.1 client; `mcp_tool(name, approval_mode)` → an MCP tool bound to a server; `ToolTrace` (a `FunctionMiddleware`) records every tool call into a shared `TRACE` sink the UI streams. |
| `hitl.py` | `gate(title, proposal, evidence, confidence, flavour)` → human approve/reject (ipywidgets in notebooks, `input()` at a terminal, `CAPSTONE_HITL` env for scripted runs); `audit(entry)` → append to `.audit.log`. |
| `guardrails.py` | `read_policy()` / `evaluate(action)` — baseline policy helpers (Phase 6 formalizes them into the governance agent). |
| `memory.py` | `read_json` / `write_json` — backs every phase's domain memory. |
| `incident_state.py` | **The hand-off.** `record_finding(phase, finding)`, `get_findings()`, `get(phase)`, `reset()`. Persisted to `.incident_state.json`. |
| `observability.py` | Configures OpenTelemetry once (TracerProvider, `service.name="capstone-agents"`, Azure Monitor exporter); `span(name)` wraps each phase run so it is visible in App Insights. |

**Model:** Microsoft Agent Framework `Agent` + `MCPStreamableHTTPTool` + `FunctionMiddleware`,
on Azure OpenAI gpt-5.1 (`DefaultAzureCredential`, no API key).

---

## 6. Capability agent teams (per phase)

| Phase (lab) | Agents | Tools / model | HITL gate | Writes to incident_state |
|---|---|---|---|---|
| 1 · Topology (09) | Discovery → Verifier → Drift-detector | telemetry, topology (read) | confirm new edge (selective) → guarded `update_topology` | `topology` {new_edge, version} |
| 2 · Log anomaly (07) | Parser → Detector → Explainer | telemetry, **ml (log)** | label real/benign (selective) | `log_anomaly` {novel_cluster, labeled} |
| 3 · Outlier (14) | Outlier-finder → Verifier | telemetry, **ml (peer)** | drain (only if true peer outlier) → guarded `drain` | `outlier` {group_wide, recon_errors} |
| 4 · Faulty deploy (08) | Comparator → Attributer → Decision | telemetry, deployments, notify | none (rollback deferred to Phase 6) | `faulty_deploy` {culprit_change, recommend} |
| 5 · Impact (10) | Impact-scorer (×N, concurrent) → Prioritizer | telemetry, topology + `business_value_map.yaml` | weight override (selective) | `impact` {ranked, top, revenue_at_risk} |
| 6 · Self-heal + guardrails (05+12) | Diagnoser, Remediator ⇄ Risk-reviewer (group-chat), Approver | telemetry, topology + **governance.policy_agent** | **mandatory token approval** | `self_healing` {action, approved_by, recovered} |
| 7 · Assistant (06) | Router → Querier → Explainer → Summarizer | none (workflow runs validated KQL) | pre-publish | `assistant` {postmortem, published} |

**Notes on Phase 6 (the safety centerpiece):**
- `governance/policy_agent.evaluate_action(action)` routes every proposed action to
  **auto_approve / require_approval / block / escalate** against `app/configs/policy.yaml`
  (blast-radius cap blocks "scale 4×"; low confidence forces approval; change-freeze
  escalates), and writes a `PolicyDecision` audit event.
- **Executor and Validator are workflow code, not LLM agents** — the token is minted only
  after the human approves, the guarded `request_rollback` runs from the workflow, and the
  Validator polls `get_service_health` until SLO recovery (p95 < 800ms, err < 1%) or pages
  on-call. Agents never mint tokens or write to production.

**Notes on Phase 7 (the narrator is not a back door):** the agents have **no MCP tools**;
the workflow is the *only* thing that runs KQL, and always through
`assistant/kql_guardrails.validate_kql` (allow-listed tables, injected default time window,
row cap, blocked mutating verbs).

---

## 7. UI (`app/ui/`)

- **Shell** (`ui/shell/`): FastAPI + SSE console — incident card (live SLO breach), the
  reasoning/tool-call trace (`/stream`), `/state`, the assistant box, and a
  `register_phase(router)` hook. `_load_phase_uis()` auto-imports every `app/ui/<phase>/`
  package on startup, so phases mount without editing the shell.
- **Per-phase skins:** `/topology`, `/log-anomaly`, `/outlier`, `/faulty-deploy`, `/impact`,
  `/self-healing` (+ `/governance`), `/assistant/postmortem`.
- **Full-story runner** (`ui/capstone/`, page `/capstone`): runs all seven phases in the
  browser, streams the live trace, lights up a 7-phase checklist, surfaces the one mandatory
  approval as a button, then shows recovery + the published postmortem. The console's
  **Investigate** button opens it.

---

## 8. End-to-end hand-off chain

```mermaid
flowchart LR
    G[incident.py\nemits one incident] --> AI[(App Insights)]
    AI --> T1["1 Topology\nnew edge"]
    T1 --> T2["2 Log anomaly\nnovel cluster"]
    T2 --> T3["3 Outlier\ngroup_wide=true"]
    T3 --> T4["4 Faulty deploy\nculprit=flash-deals-flag-on"]
    T4 --> T5["5 Impact\ncheckout fix-first, $/hr"]
    T5 --> T6["6 Self-heal\nblock scale4x · approve · rollback · recover"]
    T6 --> T7["7 Assistant\npostmortem"]
    T1 -. writes .-> S[(incident_state)]
    T2 -. writes .-> S
    T3 -. writes .-> S
    T4 -. writes .-> S
    T5 -. writes .-> S
    T6 -. writes .-> S
    T7 -. reads all .-> S
```

The only place execution touches production is the **Phase 6 approval** (one mandatory,
token-gated human decision). Everything before it is read-only diagnosis; everything is an
OTel span + audit event.

---

## 9. State files (capstone root)

| File | Owner | Purpose |
|---|---|---|
| `.incident_state.json` | incident_state | the phase-to-phase hand-off |
| `.topology.json` | topology-mcp | versioned canonical graph (history included) |
| `.deploys.json` | incident.py | deploy/activation history |
| `.approvals.json` | base_server | one-time guard tokens |
| `.audit.log` | hitl / policy | HITL decisions, PolicyDecision, RemediationAction |
| `.graph_memory.json` / `.cluster_memory.json` / `.instance_memory.json` / `.deploy_memory.json` / `.impact_memory.json` | per-phase memory | remembered decisions / labels / overrides |

Local model dirs: `app/ml/log_embeddings/local_model/`, `app/ml/peer_pca/local_model/`
(+ `threshold.json` sidecars). None of these are committed (see `.gitignore`).

---

## 10. Tech stack

- **Language / tooling:** Python 3.12, `uv`.
- **Agent runtime:** Microsoft Agent Framework (`agent-framework-core`, `agent-framework-openai`).
- **LLM:** Azure OpenAI **gpt-5.1** (AAD via `DefaultAzureCredential`).
- **Telemetry:** Azure Application Insights + Log Analytics (KQL via `azure-monitor-query`);
  ingestion via `azure-monitor-opentelemetry-exporter`.
- **MCP:** `fastmcp` (Streamable HTTP).
- **ML (local):** scikit-learn, numpy, pandas, mlflow, joblib.
- **UI:** FastAPI, uvicorn, Jinja2, sse-starlette (vanilla JS, no build step).
- **Observability:** OpenTelemetry → App Insights; custom `PolicyDecision` / `RemediationAction`
  audit events.
