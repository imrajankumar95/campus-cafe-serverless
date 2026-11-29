# Deploy your own Campus Café

Build the whole project in **your own** Azure subscription, in order. About **90 minutes**. Every step ends with a check, so don't move on until it passes.

Read [`onboarding/00-start-here.md`](onboarding/00-start-here.md) first if you don't know the architecture yet.

## What gets built, and how

| Part | Built by | Step |
|---|---|---|
| Storage (table + 2 queues), Log Analytics, App Insights, identity + roles, Flex Function App, action group + API alert | **Bicep** (`infra/main.bicep`) | 2 |
| Function code | Core Tools or VS Code | 3 |
| Email: Communication Services + email domain | Portal | 4 |
| Email worker (Logic App) | Portal + import JSON | 5 |
| Website | Static Web Apps (portal, linked to your fork) | 6 |
| Auto-deploy on merge | GitHub Actions + OIDC | 8 (optional) |
| Logic App logs, 2 more alerts, workbook | Portal | 9 (optional) |

## 0. Before you start

- An Azure subscription where you are **Owner** (Azure for Students works).
- Installed: [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli) (`az bicep install`), Python 3.12, [Functions Core Tools 4](https://learn.microsoft.com/azure/azure-functions/functions-run-local), Git, VS Code (optional).
- Your own copy of the repo: **Fork** on GitHub → `git clone` your fork.
- Resource providers registered (Subscription → Resource providers): `Microsoft.Web`, `Microsoft.Storage`, `Microsoft.Insights`, `Microsoft.OperationalInsights`, `Microsoft.ManagedIdentity`, `Microsoft.Logic`, `Microsoft.Communication`.
- Recommended: a budget alert (Cost Management → Budgets, e.g. $20/month).

Pick a **suffix** for your names: your initials plus 2 letters, lowercase, no dashes, e.g. `xyab`. Storage and Function App names must be unique across all of Azure.

## 1. Check the Bicep builds

No file editing needed. `infra/main.bicep` takes two parameters:

| Parameter | What | Default |
|---|---|---|
| `suffix` | Added to every resource name, e.g. `xyab` → `stcampuscafexyab`, `func-campus-cafe-xyab`. 2–8 characters, **lowercase letters and numbers only** (storage names allow nothing else) | `rkiac` (Rajan's) |
| `frontendUrl` | Website URL the API allows (CORS) | Rajan's site. You set yours in step 6 |

**Check:** `az bicep build --file infra/main.bicep` prints nothing (and `echo $?` = `0`). Delete the generated `infra/main.json`.

## 2. Deploy the infrastructure

```bash
az login
az account show --query name -o tsv          # is this the right subscription?

az group create -n rg-campus-cafe-<suffix> -l canadacentral

az deployment group what-if -g rg-campus-cafe-<suffix> -f infra/main.bicep -p suffix=<suffix> alertEmail="you@example.com"
az deployment group create  -g rg-campus-cafe-<suffix> -f infra/main.bicep -p suffix=<suffix> alertEmail="you@example.com"
```

- `what-if` shows what *would* be created. Read it, then run `create`.
- `suffix` must match the one you chose. If you forget it, you get Rajan's names and the deploy fails because they're taken.
- `alertEmail` is where alert emails go. It's passed at deploy time and **never committed**.
- Takes 3–5 min.

**Check:** the portal resource group shows a storage account, Function App, plan, identity, Log Analytics, App Insights, action group and alert rule. Storage → Configuration → *Allow storage account key access* = **Disabled**.

## 3. Deploy the function code

```bash
cd src
func azure functionapp publish func-campus-cafe-<suffix> --python
```

Or in VS Code: Azure panel → your Function App → right-click → **Deploy to Function App**. Both use a remote build (Azure installs the packages on Linux).

Get your API host name (Function App → Overview → **Default domain**). It may look like `func-campus-cafe-<suffix>-<random>.canadacentral-01.azurewebsites.net`.

**Check:**
```bash
HOST=<your default domain>
curl https://$HOST/api/health                      # {"status": "ok", "version": "1.0.0"}
curl -X POST https://$HOST/api/orders -H "Content-Type: application/json" \
  -d '{"pickupName":"Test","email":"you@georgebrown.ca","items":[{"id":"latte","qty":1}]}'
```
Expect `202` with an `orderId`, a new row in table `orders`, and a message in queue `notify` (Storage → Storage browser).

> A `500` right after deploy usually means role assignments are still propagating. Wait 5 minutes and retry.
> The email must use an allowed domain (`georgebrown.ca` or `gmail.com`, set in `ALLOWED_EMAIL_DOMAINS` in `src/core/orders.py`). Anything else returns `400`.

## 4. Email: Communication Services

Portal only, ~15 min.

1. **Create** → *Email Communication Services* → your RG, name `ecs-campus-cafe-<suffix>`, data location **Canada**.
2. Open it → **Provision domains** → **Add domain → Azure managed domain**. Wait until it shows *Verified*.
3. **Create** → *Communication Services* → name `acs-campus-cafe-<suffix>`, same data location.
4. Open it → **Email → Domains → Connect domain** → pick the managed domain from step 2.
5. Note two values for step 5:
   - **Endpoint** host: Communication Services → Overview (e.g. `acs-campus-cafe-<suffix>.canada.communication.azure.com`).
   - **MailFrom** address: Email Communication Service → Provision domains → your domain (e.g. `DoNotReply@<guid>.azurecomm.net`).

**Check:** Communication Services → Email → **Try Email** → send to yourself → it arrives (check spam).

## 5. Email worker: Logic App

Follow **[`logicapp/README.md`](../logicapp/README.md)** (~20 min). It covers: creating the Logic App, turning on its identity, 5 role assignments, two managed-identity connections, pasting the workflow with your 3 values, and a test message.

**Check:** the order from step 3 (or a new one) sends an email. Logic App → **Run history** shows a green run.

## 6. Website: Static Web Apps

1. **Create** → *Static Web App* → plan **Free**, source **GitHub**, your fork, branch `main`.
2. Build details: preset **Custom**, app location `/frontend`, API location *(empty)*, output location *(empty)*.
3. Azure commits a workflow file to your fork and deploys. Wait for the Actions run to go green.
4. Edit `frontend/config.js` → `apiBaseUrl: "https://<your API default domain>"` (no trailing slash). Commit to `main`, and the site redeploys.
5. Allow your site to call the API: re-run the step 2 `create` command with one more parameter: `frontendUrl=https://<your-site>.azurestaticapps.net` (no trailing slash). Or set it in the portal: Function App → **CORS**.

> Your `main` may have branch protection. Then make these changes through a PR.

**Check:** open the website → Menu → place an order → you get an order ID and the tracking page shows **Accepted** → the email arrives. If the browser console says *CORS*, recheck step 6.5.

## 7. Staff: move an order forward

Function App → **Functions → App keys** → copy the `default` key. Treat it like a password: never commit it or paste it in chat.

```bash
curl -X PUT "https://$HOST/api/orders/<orderId>/status" \
  -H "x-functions-key: <key>" -H "Content-Type: application/json" \
  -d '{"status":"Preparing"}'
```

**Check:** `200`, a *Preparing* email arrives, and the tracking page updates. Skipping a step (e.g. Accepted → Ready) returns `409`. With no key you get `401`.

## 8. (Optional) Auto-deploy with GitHub Actions + OIDC

GitHub logs in to Azure with a short-lived token: no password stored.

1. **Identity:** Managed Identities → Create → your RG, name `id-campus-cafe-github`.
2. **Trust:** identity → **Federated credentials → Add** → scenario *GitHub Actions deploying Azure resources* → your GitHub user, repo, entity **Branch**, branch `main`, name `github-main`.
   - New repos use **immutable subjects**: the portal asks for the **Organization ID** and **Repository ID**. Get them from `https://api.github.com/repos/<you>/<repo>`: `owner.id` and `id`.
3. **Permission:** Function App → **Access control (IAM)** → Add role assignment → **Website Contributor** → Managed identity → `id-campus-cafe-github`.
4. **Secrets:** GitHub repo → Settings → Secrets and variables → Actions → add:

   | Name | Where |
   |---|---|
   | `AZURE_CLIENT_ID` | Identity → Overview → Client ID |
   | `AZURE_TENANT_ID` | `az account show --query tenantId -o tsv` |
   | `AZURE_SUBSCRIPTION_ID` | `az account show --query id -o tsv` |

5. Edit [`.github/workflows/deploy.yml`](../.github/workflows/deploy.yml): `app-name` → your Function App, `BASE_URL` → your default domain + `/api`.
6. (Recommended) Settings → Rules → Rulesets → protect `main` → require status checks `test` and `bicep`.

**Check:** Actions → *Deploy API* → **Run workflow** → `deploy` and `smoke` go green. The login step says *Login successful*.

## 9. (Optional) Monitoring extras

- Logic App → **Diagnostic settings** → send *WorkflowRuntime* logs to your Log Analytics workspace.
- Create the 2 log alerts (failed email runs, message moved to poison) and the workbook. Queries are in [`monitoring.md`](monitoring.md).

## 10. Save money, then tear down

- **Between sessions:** Logic App → **Disable** (its 3-minute polling is billed). Disable the alert rules. Clear queues `notify` and `notify-poison`.
- **When finished:** save your evidence screenshots first, then:
  ```bash
  az group delete -n rg-campus-cafe-<suffix> --yes
  az group exists -n rg-campus-cafe-<suffix>        # false
  ```

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `az login` → *Decryption failed* | Corrupted Azure CLI token cache (Windows) | Rename `~/.azure/msal_token_cache.bin` and `msal_http_cache.bin`, then log in again |
| Deploy says *Succeeded* but nothing was created | File not saved | Save `main.bicep` (turn on Auto Save) and redeploy |
| Storage name error on deploy | Name taken, or the suffix has dashes or capitals | Pick a different lowercase suffix (letters and numbers only) |
| Deploy fails: names already exist | `-p suffix=` forgotten, so Rajan's default names were used | Add `-p suffix=<yours>` |
| API `500` / `403` on storage after a fresh deploy | Role assignments not propagated yet | Wait 5 min, retry |
| Browser order fails with a CORS error | API CORS still has Rajan's URL | Step 6.5 (`frontendUrl` parameter) |
| Logic App run fails on *Parse JSON* | Queue message added in the portal with Base64 on | Untick *Encode the message body in Base64* |
| GitHub login: `AADSTS70021 No matching federated identity record` | Subject mismatch (branch, repo or immutable IDs) | Recheck step 8.2; the workflow must run on `main` |
| GitHub deploy: `AuthorizationFailed` | Missing role | Step 8.3: Website Contributor on the Function App |
| Order saved but no email | Logic App disabled, or a role missing | Enable it; check Run history; recheck `logicapp/README.md` step 3 |
