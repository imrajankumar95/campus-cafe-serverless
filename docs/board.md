# Project board

A Jira-style view of every step needed to finish the project. Update the **Status** column as work moves. When an item is Done, its "Done when" must be true and provable (screenshot in `evidence/`, merged PR, or test output).

**Legend:** ✅ Done · 🔄 In progress · ⬜ To do · ⏸ Stretch (after feedback)

## Progress

| Sprint | Dates | Goal | Status |
|---|---|---|---|
| S0 Setup | Nov 3–10 | Account, repo, tools, email, frontend | ✅ Mostly done |
| S1 Build | Nov 11–25 | Backend working locally, then in Azure with real email | ✅ Browser order → email works end to end in Azure (Nov 25) |
| S2 Harden + release | Nov 16–29 | CI/CD, security, monitoring, tests, `v1.0.0` | ✅ Security, IaC, CI/CD (Nov 29), runbooks, ADR-0002, test matrix all passed (Dec 1); `v1.0.0` tagged |
| UAT | ~Nov 21 | Submit to professor for feedback | ⬜ |
| S3 Iterate | Nov 22–Dec 12 | Feedback fixes, stretch items, demo video | ⬜ |

> Dates were re-planned on Nov 11: S0 ran 5 days late, so the feedback build moved from Nov 19 to ~Nov 21.

---

## E1 · Platform setup (S0)

| ID | Task | Status | Done when |
|---|---|---|---|
| PLAT-1 | Check allowed region | ✅ | Canada Central passes validation |
| PLAT-2 | Check Static Web Apps availability | ✅ | Free SWA deployed in test RG (then deleted) |
| PLAT-3 | Budget alert | ✅ | `budget-campus-cafe` $20/month with 50/80/100% + forecast alerts |
| PLAT-4 | Register resource providers | ✅ | Web, Storage, Insights, OperationalInsights, ManagedIdentity registered |
| PLAT-5 | Create ACS Email + managed domain | ✅ | Test email received on GBC + Gmail |
| PLAT-6 | Install dev tools | ✅ | Python 3.12, Core Tools 4, Azurite, Bicep, VS Code extensions |
| PLAT-7 | Check remaining credit | ⏸ | Credit not visible on student sub; budget alert covers it |
| PLAT-8 | Delete `rg-swa-test` | ⬜ | RG no longer listed |

## E2 · Repo + ways of working (S0)

| ID | Task | Status | Done when |
|---|---|---|---|
| REPO-1 | Create repo + skeleton | ✅ | `campus-cafe-serverless` public on GitHub |
| REPO-2 | Git identity = imrajankumar95 | ✅ | Commits show imrajankumar95 |
| REPO-3 | Merge settings (squash only, auto-delete branches) | 🔄 | Settings → General saved |
| REPO-4 | Ruleset on `main` (PR + 1 approval) | ✅ | Direct push to `main` is rejected (proved: it blocked Azure's direct workflow commit, 409) |
| REPO-5 | Invite 4 teammates | 🔄 | 4 collaborators accepted |
| REPO-6 | Decision records (ADRs) | ✅ | `docs/adr/` 0001 cloud-first design, 0002 hybrid build + append-only status + Logic App outside Bicep (target cut from 4 to 2: the other decisions are covered inside these) |
| REPO-7 | API contract | 🔄 | `docs/api.md` merged |

## E3 · Frontend

| ID | Task | Status | Done when |
|---|---|---|---|
| WEB-1 | Home, Menu, Order pages | ✅ | PR #1 + #2 merged |
| WEB-2 | Connect to real API | ✅ | `config.js` points at Function App; order placed from browser |
| WEB-3 | Host on Static Web Apps | ✅ | Public URL works (see CLD-8; CORS tracked in CLD-8b) |
| WEB-4 | Staff page (move order to next status) | ⬜ | Staff can advance an order from the browser |

## E4 · Backend core (S1)

| ID | Task | Status | Done when |
|---|---|---|---|
| API-1 | Functions project skeleton in `src/` | ✅ | `func start` runs; `GET /api/health` returns 200 locally |
| API-2 | Core logic: menu, validation, status rules | ✅ | Unit tests pass (`pytest`) |
| API-3 | `SubmitOrder` (POST) using **Table + Queue output bindings** (no storage SDK code) | ✅ | Order saved in table + message in `notify` queue; bad input → 400 (proved locally on Azurite; Azure run in CLD-9). See `docs/learning/how-submit-order-works.md` |
| API-4 | `GetOrderStatus` (GET) using a **Table input binding** | ✅ | Returns status, never email; unknown id → 404 |
| API-5 | `UpdateOrderStatus` (PUT) | ✅ | Needs function key; next status only, else 409; message queued (append-only status rows; tested locally and in Azure: no key → 401) |
| ~~API-6~~ | ~~`SendNotification` function~~ | — | Replaced by Logic App (CLD-7), see ADR-0001 |

## E4b · Azure infrastructure, built in the portal (S1) — the core of the project

| ID | Task | Status | Done when |
|---|---|---|---|
| CLD-1 | Storage account: table `orders`, queues `notify` + `notify-poison`; HTTPS only, TLS 1.2, no public blob access | ✅ | Visible in portal; screenshot in `evidence/sprint-1/` |
| CLD-2 | Log Analytics workspace + Application Insights (workspace-based) | ✅ | Both created, daily cap set |
| CLD-3 | Function App: Flex Consumption, Python 3.12, linked to App Insights | ✅ | `/api/health` returns 200 on the Azure URL |
| CLD-4 | User-assigned managed identity + role assignments (Storage Blob Data Owner, Queue Data Contributor, Table Data Contributor) | ✅ | IAM blade shows the 3 roles on the storage account |
| CLD-5 | App settings: identity-based storage connection (no keys) | ✅ | `OrdersStorage__queueServiceUri` / `__tableServiceUri` / `__credential` / `__clientId`; no connection strings (`EMAIL_SENDER` not needed: the Logic App sends email) |
| CLD-6 | Deploy function code (VS Code Azure panel → Deploy) | ✅ | 4 functions live; real order saved in Azure table (Nov 19) |
| CLD-7 | **Logic App email workflow** (designer UI): queue trigger → read order → ACS send email | ✅ | Email arrives for Accepted, Preparing, Ready; Collected skipped; failing messages move to `notify-poison` after 5 tries (evidence `evidence/sprint-1/cld7-*`) |
| CLD-8 | Static Web Apps hosts `frontend/` via GitHub Actions (SWA deploy token stored as a GitHub secret, created by Azure) | ✅ | Live at https://mango-beach-0a485860f.5.azurestaticapps.net; Actions run green |
| CLD-8b | CORS on Function App allows only the Static Web Apps URL | ✅ | Order placed from the public URL (Nov 25) |
| CLD-9 | **Walking skeleton in Azure** | ✅ | Browser order → table row → queue → Logic App → email (Nov 25, evidence `cld9-*`) |
| CLD-10 | Storage: disable shared-key access once everything uses identity | ✅ | App still works with keys off (browser order → email, Nov 25) |

## E5 · Infrastructure as code (S1–S2, teammate) — Bicep version of E4b

| ID | Task | Status | Done when |
|---|---|---|---|
| IAC-1 | Bicep: storage, table, queue | ✅ | Deployed from laptop with `az deployment group create` to `rg-campus-cafe-iac` (Nov 28) |
| IAC-2 | Bicep: Flex plan, Function App, managed identity, RBAC | ✅ | `func-campus-cafe-rkiac` runs with no connection strings: health 200, order 202 (Nov 28) |
| IAC-3 | Bicep: Log Analytics + App Insights | ✅ | Function requests (200/202) visible in App Insights, sent with Entra ID auth, no ingestion key (`evidence/sprint-2/iac-06`) |
| IAC-4 | Bicep: action group + API-failures alert | ✅ | Deployed; alert email address passed as a parameter, never committed (`iac-05`). Re-run what-if shows no changes (`iac-01`) |
| IAC-5 | **Walking skeleton from code** | ✅ | Empty RG → `az deployment group create` → code deployed → health 200, order 202, read 200 (`iac-02..04`); RG deleted after (Nov 28) |
| ~~IAC-6~~ | ~~Logic App + ACS in Bicep~~ | — | Skipped (known limit): Logic App kept as exported `logicapp/notify-workflow.json` + import guide; email path proven in the main RG (`cld9-*`) |

## E6 · CI/CD (S2)

| ID | Task | Status | Done when |
|---|---|---|---|
| CICD-1 | CI on every PR: tests, `bicep build` | ✅ | PR can't merge if CI fails: `test` (21 pytest) + `bicep` jobs required by the `main` ruleset (`evidence/sprint-2/cicd-01`, `cicd-02`) |
| CICD-2 | OIDC login from GitHub to Azure | ✅ | No password stored: user-assigned identity `id-campus-cafe-github` + federated credential (immutable subject, `main` only) + Website Contributor on the Function App only (`cicd-03..05`, login `cicd-07`) |
| CICD-3 | CD on merge: deploy function code (frontend already via SWA workflow; Bicep deployed manually) | ✅ | Merge to `main` touching `src/**` runs `deploy.yml` and updates the Function App (`cicd-06`) |
| CICD-4 | Smoke test after deploy | ✅ | Pipeline fails if `/api/health` isn't 200 or an unknown order isn't 404 (no POST, so no test orders or emails) (`cicd-06`) |

## E7 · Security (S2)

| ID | Task | Status | Done when |
|---|---|---|---|
| SEC-1 | Input limits, email allow-list, escaped email templates | ✅ | Bad input rejected; 21 unit tests; emails sent as plain text (no HTML injection) |
| SEC-2 | Keyless: storage shared-key off, HTTPS only, TLS 1.2 | ✅ | Shared key disabled, TLS 1.2, anonymous blob access off; every service uses managed identity |
| SEC-3 | CORS locked to the frontend URL | ✅ | Only the Static Web Apps URL allowed; credentials off; staff route needs a function key (no key → 401) |

## E8 · Monitoring (S2)

| ID | Task | Status | Done when |
|---|---|---|---|
| OBS-1 | Logs carry `orderId`, never email | ✅ | KQL query shows an order's full journey: function log → Logic App steps → email in ~2.5 min (`evidence/sprint-2/obs-10-*`, query in `docs/monitoring.md`) |
| OBS-2 | Alerts: function failures, failed email runs, poison queue | 🔄 | 3 rules + action group created (`obs-01..03`, `obs-07`); `alert-email-runs-failed` fired, emailed and resolved (Nov 25, `obs-08`, `obs-09`); `alert-api-failures` counts 5xx only (4xx = success in App Insights) |
| OBS-3 | Dashboard (workbook) + availability test | 🔄 | Workbook `Campus Cafe Ops` saved (`obs-11`); availability test not done |

## E9 · Release v1.0.0 (S2)

| ID | Task | Status | Done when |
|---|---|---|---|
| REL-1 | Test matrix run end to end | ✅ | 21 scenarios in `docs/test-matrix.md`: 17 run live and passed, 4 reuse earlier evidence (`evidence/release/rel1-*`, Dec 1) |
| REL-2 | README with architecture, setup, screenshots | ✅ | A stranger could run it from the README: README + `docs/deploy-your-own.md` (10 steps, checks, troubleshooting) |
| REL-3 | Runbooks (poison replay, add staff key, redeploy) | ✅ | 4 runbooks in `docs/runbooks/`: poison replay, staff keys, redeploy + rollback, shutdown + startup. Each ends with a check |
| REL-4 | Tag `v1.0.0` + GitHub Release | ✅ | Release page `v1.0.0` exists (Dec 1) |
| REL-5 | Submit to professor | 🔄 | Release + video links emailed Dec 7. Waiting for feedback; log it as issues |

## E10 · Stretch + final (S3)

| ID | Task | Status | Done when |
|---|---|---|---|
| STR-1 | Professor feedback fixes | ⬜ | All feedback issues closed |
| STR-2 | Private endpoints toggle (on for demo only) | ⏸ | Storage unreachable from internet; app still works |
| STR-3 | DR redeploy to second region | ⏸ | Bicep deploys there; recovery time recorded |
| STR-4 | Nightly cleanup timer | ⏸ | Orders > 30 days purged |
| STR-5 | Rate limits | ⏸ | Too many orders → 429 |
| STR-6 | Demo video | 🔄 | Recorded and submitted by Dec 12. Script: `docs/demo-script.md` |
| STR-7 | Tear down Azure resources | ⬜ | Evidence saved first; RG deleted; cost stops |

---

## How to use this board

1. Start of session: pick the top ⬜ item in the current sprint → set it to 🔄.
2. Create a branch named after it, e.g. `feat/API-3-submit-order`.
3. Finish → check "Done when" → PR → merge → set ✅ (in the same PR).
4. Max 2 items 🔄 at once.
5. Friday: update the Progress table.
