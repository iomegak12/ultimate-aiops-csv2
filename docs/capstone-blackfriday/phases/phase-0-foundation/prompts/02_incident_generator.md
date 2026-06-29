# Prompt 02 — app/incident.py (the composite `promo_regression` generator)

**Goal:** the single generator that produces **one correlated incident** — every signal the seven
phases will later detect, on one timeline — plus the `--variant` flags each phase uses for its "prove
it reasons" step. This is what lets the whole capstone be *one* story instead of seven.

**Before you run this:** `app/config.py` and `app/topology.py` exist. Telemetry is written with the
Azure Monitor OpenTelemetry exporter (already added in prompt 01's deps).

> **Why one generator.** Each phase queries its own *slice* of the same telemetry — phase 1 reads the
> dependency edges, phase 2 the logs, phase 4 the before/after windows, etc. Backdating with
> `--fast-forward` lets the demo replay 25 minutes of incident in ~1–2 minutes of ingestion.

---

### Paste into GitHub Copilot Chat

```
Create app/incident.py — a synthetic telemetry generator for the Black Friday "promo_regression"
incident, written to Application Insights via the Azure Monitor OpenTelemetry exporter (configure it
from config.appinsights_connection_string(); use config.get_credential() where needed). Emit classic
signals: requests (per cloud_RoleName, with success bool + duration ms), dependencies (caller
cloud_RoleName -> target, type, duration ms), and exceptions (cloud_RoleName, type/message). Stamp
cloud_RoleInstance so per-instance analysis works, and a shared operation_Id per trace so call chains
join. Backdate timestamps when --fast-forward is set.

CLI: python -m app.incident --fault promo_regression [--fast-forward] [--minutes 25]
                            [--variant none|removed_edge|benign_log|hot_replica|not_deploy]
                            [--instances 4]

Timeline for --fault promo_regression (the base incident):
- T-3h (21:00): the Flash-Deals flag flips ON. From here, checkout-api emits dependency calls to
  promo-service (HTTP) — this EDGE DID NOT EXIST before. Light evening volume, healthy latency.
- Healthy baseline window (≈ minutes 22..12 ago): all services nominal; checkout-api p95 ~250ms,
  error-rate <1%; promo-service fast.
- Faulty window (≈ last 10 min, "midnight surge"): promo-service saturates ->
  * its dependency p95 from checkout-api jumps to ~700ms with intermittent failures,
  * checkout-api p95 climbs to ~1300ms and error-rate to ~4.6% (SLO is p95<800ms, errRate<1%),
  * a NOVEL exception/trace template "promo.discount.timeout" appears ~6x over baseline (absent from
    the healthy window),
  * promo-service runs <instances> replicas (cloud_RoleInstance promo-service-0..N) that ALL degrade
    together (a group-wide shift), one marginally worse — NOT a single peer outlier,
  * payment-service / inventory-service stay healthy (controls),
  * checkout request volume is high (so business impact is computable) and ~18% of checkouts fail.
- Also emit a concurrent LOW-priority cosmetic glitch: a small error_storm on inventory-service's
  product-image path that does NOT affect checkout success (so phase 5 can rank it below checkout).

Deploy/activation side store: write config.DEPLOYS_STORE (.deploys.json) with two records for
promo-service: a dark-launch build "9f3a1c" deployed weeks ago, and the FLAG ACTIVATION at 21:00
(changeRef "flash-deals-flag-on", version/build "9f3a1c", type "flag_activation"). Phase 4 attributes
the regression to the 21:00 activation.

Variants (override the base for each phase's "prove it reasons"):
- removed_edge   (phase 1): do NOT emit the promo edge AND remove a previously-seen edge (e.g.
  checkout-api -> inventory-service goes silent) so the drift-detector flags a REMOVED edge.
- benign_log     (phase 2): emit a NEW but harmless template "promo.cache.miss" at normal rate with NO
  latency/error regression — a novel cluster that should be labeled benign / suppressed.
- hot_replica    (phase 3): keep promo-service peers healthy EXCEPT one replica (promo-service-1) at 3x
  latency — a TRUE single peer outlier (contrast with the base group-wide shift).
- not_deploy     (phase 4): make the regression a gradual infra drift NOT aligned to the 21:00
  activation (ramp starts mid-window, no step at activation) so A/B says "not deploy-related".

Also provide emit_recovery() (and `--heal`) used by phase 6: emit a recovered window for checkout-api
(p95 back under 800ms, errRate <1%) so the self-healing Validator can confirm SLO recovery after a
rollback.

Keep it flat and readable. Print a one-line summary of what was emitted (fault, variant, windows,
instances) with flush=True.
```

---

### Quick check
`python -m app.incident --fault promo_regression --fast-forward` prints its summary; after ~1–2 min,
in App Insights `requests | where cloud_RoleName == "checkout-api" | summarize p95=percentile(duration,95)`
shows the faulty window breaching 800ms, and `.deploys.json` holds the 21:00 `flash-deals-flag-on`
activation.

➡️ Next: **`03_mcp_servers.md`**.
