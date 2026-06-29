# Prompt 00 — Provision Azure (reuse-first)

**Goal:** the Azure resources the capstone runs on — Log Analytics + Application Insights + Azure
OpenAI (gpt-5.1) — then write `.env`. (No Azure ML — the two ML phases train locally.) This is
**reuse-first**: if you already ran an earlier lab, it keeps your resource group + App Insights +
Azure OpenAI and **creates nothing twice**.

**Before you run this:** PowerShell 7+ with the Az modules, Azure CLI logged in (`az login`), and an
Azure subscription with **Azure OpenAI access**.

---

### Paste into GitHub Copilot Chat

```
Create three idempotent PowerShell scripts under app/provision/ for an AIOps capstone. Reuse-first:
every step checks for an existing resource by name and only creates what is missing. Use the Az
PowerShell modules; fail with a clear message if `az login` / Az context is missing.

00_check_prereqs.ps1 — verify: pwsh 7+, Az modules present, `az account show` works, and the caller
has a role that can read App Insights and call Azure OpenAI. Print a checklist with OK/MISSING.

01_provision.ps1 — parameters: -ResourceGroup (default "rg-aiops-labs"), -Location (default "eastus").
Ensure, in order, creating only if absent:
- the resource group,
- a Log Analytics workspace,
- an Application Insights component (workspace-based) -> capture its ConnectionString and ResourceId,
- an Azure OpenAI account + a "gpt-5.1" deployment -> capture its endpoint.
Print every resource name and whether it was REUSED or CREATED. Remind the operator to assign
themselves "Cognitive Services OpenAI User" on the OpenAI resource (AAD data-plane) if not already.

02_write_dotenv.ps1 — read back the resource properties and write a .env in the capstone root with:
APPLICATIONINSIGHTS_CONNECTION_STRING, APPINSIGHTS_RESOURCE_ID, AZURE_OPENAI_ENDPOINT,
AZURE_OPENAI_DEPLOYMENT=gpt-5.1, AZURE_OPENAI_API_VERSION=<latest GA/preview supporting gpt-5.1>,
AZURE_RESOURCE_GROUP, AZURE_LOCATION. Never overwrite an existing non-empty .env without a -Force
switch; otherwise merge missing keys only.
```

---

### Quick check
`pwsh app/provision/00_check_prereqs.ps1` prints all-OK, and after `01_provision.ps1` + `02_write_dotenv.ps1`
your `.env` has a non-empty `APPLICATIONINSIGHTS_CONNECTION_STRING` and `AZURE_OPENAI_ENDPOINT`.

➡️ Next: **`01_config_and_topology.md`**.
