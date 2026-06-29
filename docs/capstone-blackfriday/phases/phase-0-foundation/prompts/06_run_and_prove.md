# Prompt 06 — Run the foundation & prove it's live

**Goal:** the Phase 0 checkpoint. No agents diagnose yet — the proof here is that the **one incident**
is real and every piece of the substrate responds. This is the base every later phase hangs off.

---

### Run the foundation

```powershell
# 1) provision once (reuse-first) if you haven't
pwsh app/provision/00_check_prereqs.ps1
pwsh app/provision/01_provision.ps1
pwsh app/provision/02_write_dotenv.ps1

# 2) generate the composite incident (once; wait ~1-2 min for ingestion)
python -m app.incident --fault promo_regression --fast-forward

# 3) start the six MCP servers (leave running in its own terminal)
python -m app.mcp.serve_mcp

# 4) open the console
python -m app.ui.shell.app
```

### What you should see (the checkpoint)

- `serve_mcp` prints **six** clean startup lines (telemetry/topology/deployments/ml/remediation/notify).
- In App Insights, `requests | where cloud_RoleName=="checkout-api"` shows the faulty window breaching
  the SLO (p95 > 800ms, errRate > 1%); the healthy baseline window is clean.
- `.topology.json` is seeded from the **declared** graph (promo edge **absent** — it's "new" until
  Phase 1), and `.deploys.json` holds the **21:00 `flash-deals-flag-on`** activation.
- The console renders the **incident card** with the live breach and an **Investigate** button; the
  "Ask the assistant" box shows the Phase 7 stub; `/state` returns `{}`.

### Prove it's a faithful substrate (not a hard-coded card)

```powershell
python -m app.incident --fault promo_regression --variant removed_edge --fast-forward
```
Re-query telemetry: the promo edge no longer appears and a previously-seen edge goes silent — proving
the incident card and the topology come from **live telemetry**, not a fixture. (Re-run the base fault
before Phase 1 so the new-edge story is in place.)

### Talk track
*"Everything we build from here hangs off this one incident. We didn't script seven demos — we generated
one Black Friday and we'll let seven capabilities take turns reasoning over it. Next session, the first
capability: the topology that notices a service it's never seen before."*

> Tidy demo tip: generate the incident **once** per session and run within ~10 minutes; repeated
> generation stacks backdated windows and blurs the before/after contrast.

➡️ Next: **`../../phase-1-topology/`**.
