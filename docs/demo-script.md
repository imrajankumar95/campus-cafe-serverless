# Demo script: Campus Café v1.0.0

Individual final video for the GBC T465 Work Integrated Project (STR-6).

## What the professor asked for

| Requirement | Where in this script |
|---|---|
| Your **face and voice** in the video | Webcam on the whole time (corner bubble), on full screen for intro and close |
| **Demo** of the product | Part 3 |
| Explain the **design** and **why** you made those decisions | Part 2 |
| Show **all resources** built in Azure, explain **how each works and why** | Part 4 |
| Upload the video **and documents** | [Documents to upload](#documents-to-upload) |

Target length **12–15 minutes**. Record in parts, then join them.

## Recording setup

**Tool: OBS Studio.** Set it up once (15 min), then do a 30-second test recording.

**Settings** (File → Settings):
- **Video:** Base and Output resolution **1920x1080**, FPS **30**.
- **Output → Recording:** format **Fragmented MP4** (or MKV, then File → Remux Recordings → MP4). Either one keeps the file if OBS crashes; plain MP4 can be lost.
- **Hotkeys:** set Start/Stop Recording and Pause Recording (e.g. F9 / F10) so you don't have to switch windows.

**Scene 1: `Camera`** (Part 1 intro and Part 6 close)
- Source: **Video Capture Device** → your webcam, full screen.

**Scene 2: `Screen + camera`** (everything else)
- Source: **Display Capture** → your main monitor.
- Source: **Video Capture Device** → same webcam (right-click → Add existing), resized to a small box in the **bottom-right corner** so it doesn't cover portal menus on the left. Webcam must sit **above** Display Capture in the Sources list.

**Audio**
- Mic: Audio Mixer → ⚙ → Filters → add **Noise Suppression** (RNNoise).
- Talk normally: the mic meter should peak in the yellow, never red.
- Mute **Desktop Audio** so notification sounds don't get recorded.

**Before you hit record**
- Windows: turn on **Focus assist → Alarms only** so no pop-ups appear on Display Capture.
- Close Teams, Outlook, WhatsApp and anything else that can pop up.
- Good light on your face, quiet room.
- Record **one file per part**. A mistake costs you one part, not the whole video. Switch scenes with a click in OBS (or a scene hotkey).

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
1. Architecture diagram: `docs/design/Campus-Cafe-v5-high-level-architecture.svg` (or the README)
2. Website (Static Web App)
3. Test Gmail inbox
4. Portal: resource group `rg-campus-cafe-prod` → resource list
5. Portal: Log Analytics → Logs (journey query pasted, ID left blank)
6. GitHub: repo → `infra/main.bicep`
7. GitHub → Actions
8. Portal: Cost Management → Budgets

**Privacy check (the video is shared):**
- Use the **test Gmail** only. Zoom the inbox so only the subject and body show.
- The subscription ID shows on Overview pages and IAM/Budget scope lines. Either don't open those parts, or blur them in editing.
- Never press **Show value** on any key or connection string. Never show `echo $KEY`.
- Hide the `email` column in the table view (Edit columns → untick).
- Browser zoom **125%**, notifications off, bookmarks bar hidden.

---

## Part 1. Intro, on camera (0:00–0:45)

**Show:** your face full screen (or large), then switch to the architecture diagram.

> Hi, I'm Rajan Kumar from Group 6, Cloud Computing at George Brown. My project is Campus Café: an event-driven, serverless order tracking system on Azure.
>
> The problem: students order at the campus café and wait without knowing when their food is ready. With Campus Café, a student orders online and gets an email every time staff move the order forward: Accepted, Preparing, Ready.
>
> In this video I'll explain the design and why I made each decision, demo the product, and then walk through every Azure resource I built: what it does, how it works, and why I chose it.

---

## Part 2. Design and decisions (0:45–3:30)

**Show:** architecture diagram. Point at each box as you name it.

> Here's the flow. The website runs on **Static Web Apps**. It calls an API on **Azure Functions**. The API saves the order in **Table Storage** and puts a message on a **queue**. A **Logic App** reads the queue and sends the email through **Azure Communication Services**. Everything logs in with **managed identities**, is monitored with **Application Insights and Log Analytics**, is built with **Bicep**, and is deployed by **GitHub Actions**. Everything runs in **Canada Central**, so student data stays in Canada.

Then explain the decisions. One sentence for **what**, one for **why**, one for **what I didn't pick**.

| # | Decision | Why | Alternative I rejected |
|---|---|---|---|
| 1 | **Serverless / PaaS only**, no VMs | A café has rush hours and long quiet times. Serverless scales to zero and I pay only per request. Microsoft patches the servers. | VMs or AKS: always on, always billed, and I'd have to patch them |
| 2 | **Let Azure do the work** (ADR-0001) | Bindings, Logic Apps and built-in retries replace custom code. Less code = fewer bugs, and the project shows cloud skills, not just Python | Writing everything in Python with the storage and email SDKs |
| 3 | **Queue between API and email** (event-driven) | The customer gets an answer in under a second. If email is slow or down, ordering still works, and the message waits in the queue | API sends the email directly: slow, and one email failure breaks the order |
| 4 | **Table Storage** for orders | Orders are simple key–value lookups by order ID. Table Storage costs cents | Azure SQL or Cosmos DB: more power than needed, more cost |
| 5 | **Append-only status rows** (ADR-0002) | Output bindings can only insert, so every status change is a new row. That turned a limitation into a free audit trail | Updating one row: needs SDK code and loses history |
| 6 | **Keyless: managed identity + RBAC** | No passwords or connection strings anywhere, so nothing to leak or rotate. Each identity gets only the roles it needs (least privilege) | Storage keys and connection strings in app settings |
| 7 | **Bicep + GitHub Actions** | Infrastructure is repeatable and reviewed like code. Deploys use OIDC, so GitHub stores no Azure password | Clicking everything in the portal by hand every time |
| 8 | **LRS storage + rebuild from Bicep** for recovery | Right cost for a student project; I proved I can rebuild the whole thing in an empty resource group | GZRS + second region: what I'd add in production, but costs more |

> In short: managed services, no secrets, pay only when used, and everything rebuildable from code.

---

## Part 3. Product demo (3:30–6:30)

### 3a. Customer places an order

**Show:** website → Menu → add a latte and a muffin → name `Demo`, test Gmail → **Place order**. Copy the ID.

> I'm the customer. I pick a latte and a muffin, enter my name and email, and place the order. I get an order ID and the status Accepted, in under a second. The API returned HTTP 202: it saved the order and queued the email, but didn't wait for it.

**Show:** Gmail → **Accepted** email.

> A moment later, the confirmation email arrives.

*Edit note: the Logic App checks the queue every 3 minutes. Cut the wait.*

### 3b. Staff move the order forward

**Show:** terminal. `ID=<order id>`

> Now I'm staff. Staff use a protected API that needs a personal function key. My key is loaded into a variable so it never appears on screen.

```bash
curl -i -X PUT "$BASE/orders/$ID/status" -H "x-functions-key: $KEY" -H "Content-Type: application/json" -d '{"status":"Preparing"}'
```

**Show:** `200` → website → Track → paste ID → **Preparing**. Repeat with `"Ready"` → **Ready** → Gmail shows Preparing and Ready emails.

> The tracking page reads the table directly, so it's instant. The email follows through the queue.

### 3c. Rules and security in action

```bash
curl -i -X PUT "$BASE/orders/$ID/status" -H "Content-Type: application/json" -d '{"status":"Collected"}'
```
**Show:** `401`.
> Without a key, staff updates are refused: 401.

```bash
curl -i -X PUT "$BASE/orders/$ID/status" -H "x-functions-key: $KEY" -H "Content-Type: application/json" -d '{"status":"Preparing"}'
```
**Show:** `409`.
> Status can only move forward one step. Going back returns 409 Conflict. The rules live on the server, not in the browser.

---

## Part 4. Every Azure resource: what, how, why (6:30–12:30)

**Show:** portal → resource group `rg-campus-cafe-prod` → resource list.

> Everything lives in one resource group, so I can monitor, secure and delete the whole project as one unit. Let me go through each resource.

Open each resource, show the one screen in **Show**, say the three lines.

### Front end

**1. Static Web App** (`mango-beach-…`)
- **Show:** Overview → URL, then GitHub Actions deployment history.
- **What / how:** hosts the website's HTML, CSS and JavaScript on a global network. Every merge to `main` redeploys it through GitHub Actions.
- **Why:** free tier, HTTPS built in, no server to manage for a static site.

### Compute

**2. App Service plan** (`asp-campus-cafe-rk`, **Flex Consumption FC1**)
- **Show:** Overview → plan type.
- **What / how:** the hosting plan for the Function App. Flex Consumption scales from zero up to 10 instances (2 GB each) based on traffic.
- **Why:** pay per execution, nothing when idle. It's Microsoft's current serverless plan for Functions.

**3. Function App** (`func-campus-cafe-rk`, Python 3.12)
- **Show:** Overview → Functions list (4 functions), then Settings → Environment variables (names only, never values) → CORS.
- **What / how:** the API. 4 small HTTP functions: health, place order, get order, update status. **Bindings** write to the table and queue, so there's no storage code. App settings point to storage by URL plus managed identity: no connection strings. CORS allows only our website.
- **Why:** serverless API with built-in security keys per function. `update_order_status` needs a function key; each staff member has their own (`staff-rajan`), so one person can be removed without affecting others.

### Data and messaging

**4. Storage account** (`stcampuscaferk`)
- **Show:** Configuration → *Allow storage account key access: Disabled*, *Minimum TLS 1.2*, *Secure transfer required*, then Redundancy: **LRS**.
- **What / how:** one account holding the table, the queues and the function's deployment package. HTTPS only, TLS 1.2, encrypted at rest by default. Shared keys are **off**, so the only way in is an identity with a role.
- **Why:** cheapest durable storage for this size. LRS keeps 3 copies in one data centre.

**5. Table `orders`**
- **Show:** Storage browser → Tables → `orders` → filter PartitionKey = your order ID → rows `order`, `status-2`, `status-3`.
- **What / how:** PartitionKey = order ID, so all rows for one order sit together and load in one fast query. Every status change adds a row.
- **Why:** simple, cheap, and the extra rows are a full audit trail.

**6. Queues `notify` and `notify-poison`**
- **Show:** Storage browser → Queues → both queues.
- **What / how:** the API drops `{orderId, status}` on `notify`. The Logic App picks it up. If sending fails 5 times, the message moves to `notify-poison`, a dead-letter queue, and an alert fires.
- **Why:** decouples the API from email, and nothing is lost when something breaks. The message carries only the order ID, never personal data. Runbook 01 shows how to replay a poison message; I tested it.

### Email

**7. Logic App** (`logic-campus-cafe-notify-rk`, Consumption)
- **Show:** Logic app designer (the steps), then Run history → newest green run → open it.
- **What / how:** checks the queue every 3 minutes → parses the message → skips `Collected` → reads the email address from the table → sends the email through Communication Services → deletes the message. It logs in with its own **system-assigned managed identity**.
- **Why:** a visual workflow with built-in retries and run history, instead of writing and maintaining email code.

**8. Email Communication Service** + **Azure managed domain**
- **Show:** Provision domains → the domain (Status: Verified).
- **What / how:** owns the sending domain and the `DoNotReply` address, with SPF and DKIM set up by Azure.
- **Why:** a verified sending domain with no DNS work and no third-party email account.

**9. Communication Services** (`acs-campus-cafe-…`)
- **Show:** Email → Domains → connected domain.
- **What / how:** the service that actually sends the email, using the connected domain. The Logic App calls it with its managed identity.
- **Why:** Azure-native email, keyless, no SendGrid API key to protect.

### Identity and access

**10. Managed identity** (`id-campus-cafe-rk`, user-assigned)
- **Show:** storage account → Access control (IAM) → Role assignments (blur the scope line if it shows the subscription ID).
- **What / how:** the Function App's identity. Roles on the storage account: **Storage Blob Data Owner** (deployment package), **Storage Queue Data Contributor** (send messages), **Storage Table Data Contributor** (read/write orders), plus **Monitoring Metrics Publisher** to send telemetry to App Insights without a key.
- **Why:** least privilege. Each role matches one job, scoped to this one resource.

**11. Logic App identity roles** (system-assigned)
- **Show:** same IAM list → the Logic App's roles.
- **What / how:** Queue Data Message Processor + Queue Data Reader (read and delete messages), Table Data Reader (read only), Message Sender on `notify-poison` only, and Communication and Email Service Owner on ACS.
- **Why:** the email worker can read orders but never change them.

**12. GitHub deploy identity** (`id-campus-cafe-github`)
- **Show:** identity → Federated credentials.
- **What / how:** GitHub Actions logs in with OIDC: Azure trusts tokens only from this repo's `main` branch. Its only role is Website Contributor on the Function App.
- **Why:** no Azure password stored in GitHub, and even if the pipeline were abused, it can only deploy code to one app.

### Monitoring

**13. Log Analytics workspace** (`log-campus-cafe-rk`)
- **Show:** Logs → run the journey query with your order ID.
- **What / how:** the central log store, 30-day retention with a daily cap. One KQL query traces the order: function log → every Logic App step → succeeded.
- **Why:** one place to troubleshoot the whole system. Logs carry the order ID, never the email.

**14. Application Insights** (`appi-campus-cafe-rk`)
- **Show:** Overview → requests and failures chart.
- **What / how:** collects requests, failures and response times from the Function App, stored in the workspace above. The Function App sends it with its managed identity (Entra ID auth).
- **Why:** see errors and slow calls without adding logging code.

**15. Action group + 3 alert rules** (`ag-campus-cafe-rk`)
- **Show:** Monitor → Alerts → Alert rules.
- **What / how:** alerts on API server errors, failed Logic App runs, and messages in the poison queue. The action group emails me.
- **Why:** I find out about problems before users do. I tested it: forced a failure, the alert fired, emailed me and resolved.

**16. Workbook** (`Campus Cafe Ops`)
- **Show:** open it briefly.
- **What / how / why:** one dashboard with the key charts, so daily checks take a minute.

### Governance and cost

**17. Budget** (`budget-campus-cafe`)
- **Show:** Cost Management → Budgets (blur scope line).
- **What / how:** $20 per month, alerts at 50%, 80% and 100%, plus a forecast alert.
- **Why:** cost control on a student subscription. Serverless keeps idle cost near zero, and the shutdown runbook turns off the Logic App and alerts between demos.

---

## Part 5. Infrastructure as Code and CI/CD (12:30–13:45)

**Show:** GitHub → `infra/main.bicep`, scroll slowly.

> The core infrastructure is one Bicep file: storage with its security settings, the identity and its roles, the Flex Function App, monitoring and alerts. Same file, same result, every time. I proved it by deploying into an empty resource group and getting a working app. That's also my disaster recovery plan: if the resource group is lost, I rebuild from code.
>
> The Logic App and the email services were built in the portal and documented step by step, because their connections need manual setup. ADR-0002 records that trade-off.

**Show:** GitHub → Actions → green CI run → green Deploy API run.

> Every pull request must pass 21 unit tests and a Bicep build before it can merge, and nobody can push straight to main. Merging deploys the API with OIDC and then runs a smoke test against the live API.

---

## Part 6. Close, on camera (13:45–14:30)

**Show:** GitHub release `v1.0.0`, then your face full screen.

> Version 1.0.0 passed a 21-scenario test matrix, and the repo includes runbooks, decision records and a deploy-your-own guide.
>
> What I learned: design so that Azure does the work. Managed services, bindings and managed identities replaced custom code and secrets, and that made the system cheaper, safer and easier to run. If I took it to production, I'd add zone-redundant storage, a second region and API Management in front of the API.
>
> Thanks for watching.

---

## Documents to upload

Upload these with the video (export Markdown to PDF from GitHub or VS Code if a PDF is needed):

| Document | File |
|---|---|
| Final proposal | `docs/design/Campus-Cafe-Proposal-Final.pdf` |
| Architecture diagrams | `docs/design/Campus-Cafe-v5-*.svg` |
| README (overview, setup) | `README.md` |
| Design decisions | `docs/adr/0001-…`, `docs/adr/0002-…` |
| Test results | `docs/test-matrix.md` |
| Operations | `docs/runbooks/` |
| Repo + release links | github.com/imrajankumar95/campus-cafe-serverless · release `v1.0.0` |

## After recording

1. Shutdown ([runbook 04](runbooks/04-shutdown-startup.md)): Logic App off, alerts off, queues cleared.
2. Edit: OBS doesn't edit, so join the part files in **Clipchamp** (built into Windows): import all MP4s → drag onto the timeline in order → cut waits and mistakes. Add a caption at each part ("Part 4: Azure resources") and each resource name.
3. Watch it once at phone size: is every terminal line readable? Is your face visible the whole time?
4. Check every frame for keys, subscription ID, student ID, real email. Blur anything that slipped through.
5. Export 1080p MP4 → upload with the documents. Board: STR-6 ✅.

## If something breaks on camera

| Problem | Quick fix |
|---|---|
| Email doesn't arrive | Logic App disabled? Check Run history. Cut and re-record that part |
| `401` where you expected `200` | `$KEY` is empty (new terminal). `read -s KEY` again |
| First API call slow | Cold start. Wake the app before recording |
| Tracking page still shows old status | Click **Check status** again (no auto refresh) |
| A page shows the subscription ID | Blur it in editing, or zoom into the part you need |
| You lose your place | Pause, then restart the sentence. Cut it in editing |
