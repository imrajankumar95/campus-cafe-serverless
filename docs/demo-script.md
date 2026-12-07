# Demo script: Campus Café v1.0.0

Individual demo video for the GBC T465 Work Integrated Project (STR-6). Target length **9–10 minutes**. Record it in segments, then join them.

The video is built around **cloud concepts**: each segment names the concept, shows the Azure feature that delivers it, and proves it live.

## Cloud concepts covered

| # | Cloud concept | Azure feature in this project | Segment |
|---|---|---|---|
| 1 | Service models (PaaS, serverless) + shared responsibility | Functions, Storage, Static Web Apps, Logic Apps, Communication Services (no VMs) | 1 |
| 2 | Region choice / data residency | Everything in **Canada Central** | 1 |
| 3 | Elasticity, scale to zero, pay per use | Functions **Flex Consumption** (0 → max 10 instances) | 2 |
| 4 | Event-driven, loosely coupled design | Storage **Queue** `notify` between API and email worker | 2, 3 |
| 5 | Managed integration (less custom code) | Function **bindings**, Logic App designer, ACS Email | 3 |
| 6 | Data minimization + audit trail | Queue carries only the order ID; append-only status rows | 3, 4 |
| 7 | Identity and access management, least privilege | **Managed identities** + **RBAC** roles scoped to the storage account / Function App | 5 |
| 8 | Keyless / secret-free design | Storage shared-key access **Disabled**, OIDC from GitHub | 5, 8 |
| 9 | Encryption in transit and at rest | HTTPS only, TLS 1.2; Storage encrypts at rest by default | 5 |
| 10 | Network and app protection, defense in depth | CORS locked to the website, function keys per staff member, input validation | 5 |
| 11 | Reliability: retries + dead-letter | 5 tries, then `notify-poison` queue + alert | 6 |
| 12 | Backup and disaster recovery | LRS (3 copies), Bicep rebuild into an empty resource group, rollback runbook | 6 |
| 13 | Monitoring and observability | App Insights, Log Analytics (KQL), workbook, 3 alerts | 7 |
| 14 | Infrastructure as Code | **Bicep** `infra/main.bicep` | 8 |
| 15 | DevOps: CI/CD + governance | GitHub Actions CI, OIDC deploy + smoke test, branch ruleset | 8 |
| 16 | Cost management | **Budget** $20/month with 50/80/100% alerts, shutdown runbook | 9 |

## Before recording (25 min)

**Azure**
1. Startup ([runbook 04](runbooks/04-shutdown-startup.md)): Logic App **Enable**, 3 alert rules **Enable**.
2. Clear queues `notify` and `notify-poison` so old messages don't send surprise emails.
3. Open `/api/health` once to wake the app (cold start).

**Terminal (Git Bash)**
```bash
BASE=https://func-campus-cafe-rk-htezhvffducdeahr.canadacentral-01.azurewebsites.net/api
read -s KEY      # paste the staff-rajan function key, press Enter (nothing shows)
clear
```

**Browser tabs, in this order**
1. README on GitHub (architecture diagram)
2. Website (Static Web App)
3. Test Gmail inbox
4. Portal: storage account → Storage browser → table `orders`
5. Portal: Logic App → Run history
6. Portal: storage account → Access control (IAM) → Role assignments
7. Portal: storage account → Queues
8. Portal: Log Analytics → Logs (journey query pasted, ID left blank)
9. GitHub → Actions
10. Portal: Cost Management → Budgets

**Privacy check (the video is shared):**
- Use the **test Gmail** only. Zoom the inbox so only the subject and body show.
- Hide the subscription ID: close the *Overview* blades, don't open the account menu, and crop the scope line on the Budgets and IAM pages if it shows the ID.
- Never press **Show value** on any key. Never show `echo $KEY`.
- Hide the `email` column in the table view (Edit columns → untick).
- Browser zoom **125%**, notifications off, bookmarks bar hidden.

## Shot list and narration

Say the lines in your own words. **Show** is what's on screen. **Concept** is the idea to name out loud.

### 1. Intro and architecture (0:00–1:00)

**Concept:** PaaS + serverless, shared responsibility, region.
**Show:** README → architecture diagram.

> Hi, I'm Rajan from Group 6. This is Campus Café: event-driven, serverless order tracking on Azure. A student orders online and gets an email every time staff move the order forward.
>
> There isn't a single virtual machine in this project. Everything is platform as a service or serverless: Static Web Apps for the website, Azure Functions for the API, Table and Queue Storage for data, a Logic App and Communication Services for email. That's the shared responsibility model at work: Microsoft runs and patches the servers, and I'm responsible for identity, data, configuration and code.
>
> Everything runs in **Canada Central**, so student data stays in Canada.

Point at each box: Static Web App → Function App → table + queue → Logic App → Communication Services → inbox.

### 2. Customer places an order (1:00–2:00)

**Concept:** elasticity, scale to zero, pay per use, asynchronous design.
**Show:** website → Menu → add 2 items → name `Demo`, test Gmail → **Place order**. Copy the ID.

> I'm the customer. I pick a latte and a muffin, enter my name and email, and place the order.
>
> The API runs on Functions Flex Consumption. When nobody orders, it scales to zero and costs nothing. At lunch rush it scales out automatically, up to 10 instances. I pay per execution, not per hour.
>
> It answered in under a second with HTTP 202 and an order ID. It saved the order and dropped a message on a queue, but it didn't wait for the email.

### 3. Behind the scenes (2:00–3:15)

**Concept:** event-driven, loose coupling, managed integration, data minimization.
**Show:** table `orders` → filter PartitionKey = the ID → row `order`.

> Here's the order in Table Storage. The function wrote it with an output binding, so there's no storage SDK code at all. Azure does the plumbing.

**Show:** Logic App → Run history → newest run → green steps.

> The queue decouples the API from email. If email is slow or down, customers can still order. The Logic App picks up the message, reads the email address from the table and sends it through Communication Services. The queue message carries only the order ID, never personal data.

**Show:** Gmail → **Accepted** email.

*Edit note: the Logic App polls every 3 minutes. Cut the wait, say "a moment later".*

### 4. Staff move the order forward (3:15–4:45)

**Concept:** protected API, audit trail.
**Show:** terminal. `ID=<order id>`

> Now I'm staff. Staff updates go through a protected API. I've loaded my personal staff key into a variable so it never shows on screen.

```bash
curl -i -X PUT "$BASE/orders/$ID/status" -H "x-functions-key: $KEY" -H "Content-Type: application/json" -d '{"status":"Preparing"}'
```

**Show:** `200` → website **Check status** → **Preparing**. Repeat with `"Ready"` → `200` → **Ready** → Gmail shows Preparing and Ready emails.

**Show:** table → filter by ID → rows `order`, `status-2`, `status-3`.

> Every status change adds a new row instead of overwriting. That gives a full audit trail of who moved the order and when.

### 5. Security: identity, keyless, encryption, defense in depth (4:45–6:15)

**Concept:** IAM + least privilege, keyless, encryption, layered protection.
**Show:** storage account → Access control (IAM) → Role assignments.

> Security starts with identity. The Function App logs in to storage with a **managed identity**, so there's no password anywhere. And it only gets the roles it needs: Blob, Queue and Table data roles on this one storage account. That's least privilege with Azure RBAC.

**Show:** storage account → Configuration → *Allow storage account key access: Disabled*, *Minimum TLS 1.2*, *Secure transfer required*.

> Because everything uses identity, I switched storage account keys off completely. There's no key to leak. Data is encrypted in transit with HTTPS and TLS 1.2, and Azure Storage encrypts it at rest by default.

```bash
curl -i -X PUT "$BASE/orders/$ID/status" -H "Content-Type: application/json" -d '{"status":"Collected"}'
```
**Show:** `401`.
> No key, no access: 401. Each staff member gets their own key, so one person can be removed without affecting anyone else.

```bash
curl -i -X PUT "$BASE/orders/$ID/status" -H "x-functions-key: $KEY" -H "Content-Type: application/json" -d '{"status":"Preparing"}'
```
**Show:** `409`.
> Business rules are enforced on the server: status can only move forward, so going back returns 409. On top of that, CORS only lets our own website call the API, and every input is validated. That's defense in depth, several layers, not one.

### 6. Reliability and disaster recovery (6:15–7:30)

**Concept:** retries + dead-letter, redundancy, backup and recovery.
**Show:** storage account → Queues → `notify` and `notify-poison`.

> What happens when something fails? If an email can't be sent, the Logic App retries 5 times. After that, the message moves to this poison queue, a dead-letter queue, so nothing is lost silently. An alert emails me, and a runbook shows how to replay it. I tested this: I forced a failure, the alert fired, and I replayed the message.

**Show:** `infra/main.bicep` → storage `Standard_LRS` line, then `docs/runbooks/` folder.

> For disaster recovery: storage keeps 3 copies of the data in the data centre with LRS. The whole infrastructure is code, so if the resource group is lost, I can rebuild it from Bicep. I tested that by deploying into an empty resource group and getting a working app. The code lives in GitHub, and a rollback runbook redeploys the last good version.
>
> For a real production system I'd go further: zone- or geo-redundant storage like GZRS and a second region. For a student project, LRS plus a tested rebuild was the right trade-off on cost.

### 7. Monitoring and observability (7:30–8:15)

**Concept:** logs, metrics, alerts, tracing one transaction.
**Show:** Log Analytics → journey query with the ID → **Run**.

> Application Insights and Log Analytics collect logs from the Function App and the Logic App. One KQL query traces this order end to end: the function log, then every Logic App step, all succeeded. Logs carry the order ID, never the email address.

**Show:** Monitor → Alerts → alert rules (3).

> Three alerts email me: API server errors, failed email runs, and any message landing in the poison queue.

### 8. Infrastructure as Code and DevOps (8:15–9:15)

**Concept:** IaC, CI/CD, secret-free deployment, governance.
**Show:** `infra/main.bicep` on GitHub (scroll briefly).

> The core infrastructure is one Bicep file: storage with its security settings, the managed identity and its roles, the Flex Function App, monitoring and alerts. It's repeatable: same file, same result, every time.

**Show:** GitHub → Actions → green CI run, then green Deploy API run.

> Every pull request must pass 21 unit tests and a Bicep build before it can merge, and nobody can push straight to main. Merging deploys the API with OIDC: GitHub gets a short-lived token from Azure, so no Azure password is stored in GitHub. Then a smoke test checks the live API.

### 9. Cost management (9:15–9:45)

**Concept:** cost governance, pay per use.
**Show:** Cost Management → Budgets → `budget-campus-cafe`. Crop the scope line.

> Cost is part of the design. A $20 monthly budget alerts me at 50, 80 and 100 percent. Serverless means idle costs almost nothing, and the shutdown runbook turns off the email worker and alerts between demos. The whole project stayed well under budget.

### 10. Close (9:45–10:15)

**Show:** GitHub release `v1.0.0` page, then README.

> Version 1.0.0 passed a 21-scenario test matrix. The repo has runbooks, decision records, and a deploy-your-own guide so anyone can rebuild it. The main lesson: let Azure do the work. Managed services, bindings and managed identities replace custom code and secrets, and that makes the system cheaper, safer and easier to run. Thanks for watching.

## After recording

1. Shutdown ([runbook 04](runbooks/04-shutdown-startup.md)): Logic App off, alerts off, queues cleared.
2. Edit: cut waits and mistakes. Add a caption with the concept name at the start of each segment (e.g. "Security: identity + least privilege").
3. Watch it once at phone size: is every terminal line readable?
4. Check every frame for keys, subscription ID, student ID, real email.
5. Export 1080p MP4 → submit. Board: STR-6 ✅.

## If something breaks on camera

| Problem | Quick fix |
|---|---|
| Email doesn't arrive | Logic App disabled? Check Run history. Cut and re-record that segment |
| `401` where you expected `200` | `$KEY` is empty (new terminal). `read -s KEY` again |
| First API call slow | Cold start. Wake the app before recording |
| Tracking page still shows old status | Click **Check status** again (no auto refresh) |
| IAM page shows the subscription ID | Crop in editing, or zoom into the role list only |
