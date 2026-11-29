# Campus Café — Serverless Order Tracking on Azure

> Event-driven, keyless order tracking: a student orders online and gets an email each time staff move the order forward (**Accepted → Preparing → Ready**). Nothing runs, or costs money, when nobody is ordering.

[![CI](https://github.com/imrajankumar95/campus-cafe-serverless/actions/workflows/ci.yml/badge.svg)](https://github.com/imrajankumar95/campus-cafe-serverless/actions/workflows/ci.yml)
[![Deploy API](https://github.com/imrajankumar95/campus-cafe-serverless/actions/workflows/deploy.yml/badge.svg)](https://github.com/imrajankumar95/campus-cafe-serverless/actions/workflows/deploy.yml)

**Live site:** https://mango-beach-0a485860f.5.azurestaticapps.net · **API health:** [`/api/health`](https://func-campus-cafe-rk-htezhvffducdeahr.canadacentral-01.azurewebsites.net/api/health)
**Tech:** Azure Functions (Flex Consumption, Python 3.12) · Storage Tables + Queues · Logic Apps · Communication Services Email · Static Web Apps · Bicep · GitHub Actions (OIDC) · Application Insights + Log Analytics

> **Status:** `v1.0.0` feature-complete (Nov 29, 2026). GBC T465 Work Integrated Project, Group 6. To save credit, the email worker is switched off outside demos, so orders still save but emails may not arrive.

---

## What it does

- **Orders in under a second.** The API saves the order, drops a message on a queue and answers `202`. It never waits for email.
- **Emails survive outages.** If email fails, the message stays on the queue and is retried 5 times, then parked in a poison queue and raises an alert. No order is silently lost.
- **No secrets anywhere.** Every service logs in to the next with a managed identity + an IAM role. Storage shared keys are **disabled**. GitHub deploys with OIDC: no stored password.
- **Every change is tested and shipped automatically.** A PR must pass unit tests + `bicep build`. A merge to `main` deploys the API and runs a smoke test.

## Architecture

```mermaid
flowchart LR
    U["Student<br/>browser"] --> W["Static Web App<br/>(frontend)"]
    W -->|"POST /api/orders"| F["Function App<br/>Flex Consumption · Python"]
    S["Staff"] -->|"PUT .../status<br/>(function key)"| F
    F -->|"insert row"| T[("Table<br/>orders")]
    F -->|"small message<br/>(orderId, status)"| Q[["Queue<br/>notify"]]
    Q --> L["Logic App<br/>(email worker)"]
    L -->|"read email + name"| T
    L -->|"send"| A["Communication Services<br/>Email"]
    A --> E["Student inbox"]
    L -.->|"fails 5×"| P[["Queue<br/>notify-poison"]]

    F -.-> AI["App Insights +<br/>Log Analytics"]
    L -.-> AI
    AI -.->|"3 alerts"| AG["Action group<br/>(email)"]
```

Full design (proposal, diagrams, security and DR views): [`docs/design/`](docs/design). Plain-English tour of every resource: [`docs/onboarding/`](docs/onboarding/00-start-here.md).

### One order, end to end

1. The browser calls `POST /api/orders`. The function validates the input, **inserts** the order row via a Table output binding and puts `{orderId, status, rank}` on the `notify` queue via a Queue output binding. No storage SDK code.
2. The Logic App picks up the message, reads the email address from the table (the queue never carries personal data) and sends the email through Communication Services.
3. Staff call `PUT /api/orders/{id}/status` (function key required). The status only moves forward one step; anything else returns `409`. Each change **appends** a `status-<rank>` row (output bindings can only insert) and queues a new email.
4. The customer polls `GET /api/orders/{id}`, which returns the highest-rank row and never returns the email address.

Traced live in Log Analytics: function log → Logic App steps → email in ~2.5 min ([`docs/monitoring.md`](docs/monitoring.md)).

## Tech stack

| Layer | Service | Why |
|---|---|---|
| Frontend | Azure Static Web Apps (Free) | Free hosting, auto-deploys from GitHub |
| API | Azure Functions, **Flex Consumption**, Python 3.12 | Scales to zero; identity-based storage connections |
| Data + messaging | Storage **Table** `orders` + **Queues** `notify`, `notify-poison` | Cheapest durable store; the queue decouples the API from email |
| Email worker | **Logic App** (Consumption) | Retries, poison handling and run history with no code |
| Email | Azure Communication Services (managed domain) | Sends with managed identity, no API key |
| Identity | User-assigned managed identity + RBAC | No connection strings, shared keys off |
| IaC | **Bicep** (`infra/main.bicep`) | One command builds the stack in an empty resource group |
| CI/CD | **GitHub Actions** + OIDC federated credential | Required checks on PRs, deploy + smoke test on merge |
| Observability | Application Insights (workspace-based, Entra auth) + Log Analytics, workbook, 3 alerts | One query shows an order's whole journey |

## Key design decisions

| Decision | Reason | Record |
|---|---|---|
| Platform features over code (bindings, Logic App, RBAC) | Cloud project: Azure does the work, Python stays small | [ADR-0001](docs/adr/0001-cloud-first-design.md) |
| Email in a Logic App, not a function | Built-in retries + poison queue + run history; no email SDK or secrets | ADR-0001 |
| Append-only status rows | Output bindings can only insert, so history comes free | [`docs/api.md`](docs/api.md) |
| Queue carries IDs only, never email | Personal data stays in one place (the table) | [`docs/api.md`](docs/api.md) |
| Logic App kept as exported JSON, not Bicep | Time-boxed; import guide instead | [`logicapp/README.md`](logicapp/README.md) |

## Security

- **Keyless:** Function App → Storage and App Insights with a user-assigned identity. Logic App → Storage and Email with its system identity. Storage `allowSharedKeyAccess: false`.
- **HTTPS only, TLS 1.2**, anonymous blob access off.
- **CORS** allows only the Static Web Apps URL. The staff route needs a function key (no key → `401`).
- **Input limits + email allow-list**; emails sent as plain text (no HTML injection). 21 unit tests.
- **GitHub → Azure via OIDC:** a federated credential pinned to this repo's immutable ID and the `main` branch only, with **Website Contributor on the Function App only** (least privilege).
- **Logs carry `orderId`, never email.**

## CI/CD

| Workflow | Trigger | What it does |
|---|---|---|
| [`ci.yml`](.github/workflows/ci.yml) | Every PR to `main` | `pytest` (21 tests) + `az bicep build`. Both are **required** checks: a red PR can't merge |
| [`deploy.yml`](.github/workflows/deploy.yml) | Merge to `main` touching `src/**` | OIDC login → deploy to the Flex Function App (remote build) → smoke test: `/api/health` = 200 and an unknown order = 404 (no side effects) |
| [`azure-static-web-apps-*.yml`](.github/workflows) | Push / PR | Deploys `frontend/` to Static Web Apps (PRs get a preview) |

## Observability

- **Application Insights** (workspace-based, Entra ID auth, no ingestion key) for API requests and logs.
- **Logic App diagnostics** go to Log Analytics (`AzureDiagnostics`).
- **Workbook** `Campus Cafe Ops`: API calls and Logic App run results.
- **3 alerts → action group email:** API 5xx ≥ 5 in 5 min, failed email runs, message moved to poison queue. Tested: the email-failure alert fired, emailed and resolved.
- Queries: [`docs/monitoring.md`](docs/monitoring.md).

## Run locally

Needs Python 3.12, [Azure Functions Core Tools 4](https://learn.microsoft.com/azure/azure-functions/functions-run-local) and [Azurite](https://learn.microsoft.com/azure/storage/common/storage-use-azurite).

```bash
git clone https://github.com/imrajankumar95/campus-cafe-serverless.git
cd campus-cafe-serverless/src
python -m venv .venv && source .venv/Scripts/activate   # Windows Git Bash; Linux/macOS: .venv/bin/activate
pip install -r requirements-dev.txt
python -m pytest -q                                      # 21 passed
```

Then start Azurite (VS Code: *Azurite: Start*). Create `src/local.settings.json` (git-ignored, never commit it):

```json
{
  "IsEncrypted": false,
  "Values": {
    "FUNCTIONS_WORKER_RUNTIME": "python",
    "AzureWebJobsStorage": "UseDevelopmentStorage=true",
    "OrdersStorage": "UseDevelopmentStorage=true"
  }
}
```

```bash
func start
curl http://localhost:7071/api/health      # {"status": "ok", "version": "1.0.0"}
```

Create the `orders` table and the `notify` queue in Azurite first (VS Code Azure panel or Storage Explorer). Locally there is no email: check the queue message instead.

## Deploy your own

Step-by-step guide for your own Azure subscription (~90 min): **[`docs/deploy-your-own.md`](docs/deploy-your-own.md)**

In short: resource group → `az deployment group create -f infra/main.bicep` → deploy code → email service + Logic App import → Static Web App → (optional) CI/CD with OIDC.

## Evidence

Every board item is proven with a screenshot in [`evidence/`](evidence). Highlights:

| What | Screenshot |
|---|---|
| Browser order → email, end to end in Azure | [`cld9-03`](evidence/sprint-1/cld9-03-browser-order-placed.png), [`cld9-04`](evidence/sprint-1/cld9-04-browser-order-email.png) |
| Retries then poison queue | [`cld7-07`](evidence/sprint-1/cld7-07-poison-run2-moved-to-poison.png) |
| App still works with storage keys off | [`sec-02`](evidence/sprint-2/sec-02-storage-keys-off-tls12.png), [`sec-04`](evidence/sprint-2/sec-04-email-works-keys-off.png) |
| Order journey in one KQL query | [`obs-10`](evidence/sprint-2/obs-10-order-journey-kql.png) |
| Alert fired + email received | [`obs-08`](evidence/sprint-2/obs-08-alert-fired.png), [`obs-09`](evidence/sprint-2/obs-09-alert-email.png) |
| Empty resource group → working app from Bicep | [`iac-02`](evidence/sprint-2/iac-02-deploy-succeeded.png), [`iac-04`](evidence/sprint-2/iac-04-health-and-order.png) |
| Required CI checks + deploy and smoke test green | [`cicd-02`](evidence/sprint-2/cicd-02-required-checks.png), [`cicd-06`](evidence/sprint-2/cicd-06-deploy-smoke-green.png) |

## Repository layout

```
src/          Function App (Python): function_app.py, core/ (validation, menu, status rules), tests/
infra/        main.bicep: storage, Flex Function App, identity + RBAC, App Insights, alerts
logicapp/     Exported email workflow + import guide
frontend/     Home, menu, order + tracking pages (vanilla JS); config.js = API URL
docs/         onboarding/, design/, adr/, api.md, monitoring.md, board.md, deploy-your-own.md
evidence/     Screenshots proving each board item, per sprint
.github/      Workflows, issue and PR templates
```

## What I learned

- **GitHub OIDC changed in 2026.** Repos created after Jul 15, 2026 send an *immutable* subject (`repo:owner@<ownerId>/repo@<repoId>:ref:...`), so the Azure federated credential needs the numeric IDs. It blocks "subject recycling" if a repo is deleted and its name reused.
- **Output bindings can only insert.** I couldn't update a status in place, so I made status changes append-only rows. That turned into a free audit trail.
- **App Insights counts 4xx as success.** My "API failures" alert only fires on 5xx, so validation errors don't page anyone.
- **Flex Consumption + keys off needs identity everywhere:** `AzureWebJobsStorage__*`, the deployment container and App Insights (`APPLICATIONINSIGHTS_AUTHENTICATION_STRING`). One missed setting = the app silently doesn't start.
- **KQL `has` matches whole terms only.** `has "workflowAction"` missed `workflowActionCompleted`. Switched to `contains`.

## Known limits / future work

- Logic App + Communication Services are not in Bicep yet (exported JSON + import guide).
- Staff page in the browser (today staff use the API with a key).
- Availability test and private endpoints (stretch).

## License

[MIT](LICENSE)
