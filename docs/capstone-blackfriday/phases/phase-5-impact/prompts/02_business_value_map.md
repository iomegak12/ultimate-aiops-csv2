# Prompt 02 — app/configs/business_value_map.yaml

**Goal:** the config that turns technical signals into business value — which services serve which user
journeys, which journeys bear revenue, and what a transaction is worth. This is the "no ML, by design"
heart of the phase: priority is **configured judgment**, not a trained model.

**Before you run this:** `uv add pyyaml`.

---

### Paste into GitHub Copilot Chat

```
Create app/configs/business_value_map.yaml describing the Contoso Retail checkout platform for impact
scoring. Include:
- journeys: a list, each {name, services:[...], revenue_bearing:bool, value_per_txn_usd, weight}.
  * "checkout" -> services [frontend-web, checkout-api, payment-service, promo-service, payments-sql-db],
    revenue_bearing: true, value_per_txn_usd: ~120, weight: 1.0  (the money path)
  * "browse_inventory" -> services [inventory-service, inventory-sql-db], revenue_bearing: false,
    value_per_txn_usd: 0, weight: 0.2  (cosmetic / non-revenue)
- peak_revenue_per_hour_usd: 4200000
- defaults: how to compute revenue_at_risk from affected-txn-rate x value_per_txn x weight.
Keep it readable and commented so a facilitator can edit weights live in the "prove it reasons" step.
```

---

### Quick check
`python -c "import yaml,app.config as c; print(yaml.safe_load(open(c.BUSINESS_VALUE_MAP))['journeys'][0]['name'])"`
prints `checkout`.

➡️ Next: **`03_agents.md`**.
