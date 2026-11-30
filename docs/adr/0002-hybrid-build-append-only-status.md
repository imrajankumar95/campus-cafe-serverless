# 0002. Hybrid build, append-only status rows, Logic App outside Bicep

- Status: Accepted
- Date: 2026-11-30 (records decisions made Nov 19–28)

## Context

[ADR-0001](0001-cloud-first-design.md) chose platform features over code. Building it raised three follow-up questions:

1. **Where does each piece run?** The API needs request validation and status rules (code). Email needs retries, a poison queue and run history (platform).
2. **How is a status change saved?** Table **output bindings can only insert** a new entity. They can't update or upsert an existing row. Updating in place would need the storage SDK, which ADR-0001 removed.
3. **What goes in Bicep?** Time is limited (final due Dec 12). Logic App connections that use managed identity (API connections + their access policies) are fiddly to write in Bicep and were not yet proven.

## Decision

### 1. Hybrid build

| Part | Runs on | Why |
|---|---|---|
| HTTP API (submit, read, update status, health) | **Azure Functions**, Flex Consumption, Python 3.12, with **bindings** | Validation + status rules need code; bindings do all storage I/O |
| Email worker | **Logic App** (Consumption) | Queue trigger, retries, poison handling and run history without code or secrets |
| Website | **Static Web Apps** (Free) | Free, auto-deploys from GitHub |

The queue `notify` is the only link between the API and email. The API never waits for email.

### 2. Append-only status rows

- An order is one **partition** (`PartitionKey` = `orderId`).
- `SubmitOrder` inserts row `order` (name, email, items) carrying the first status, Accepted (rank 1).
- Each status change **inserts** a new row `status-<rank>` (2 Preparing, 3 Ready, 4 Collected). Nothing is updated or deleted.
- `GetOrderStatus` reads the partition and returns the **highest rank**. It never returns the email.
- `UpdateOrderStatus` only allows the **next** rank. Anything else returns `409`. Inserting an existing row key fails, so the same step can't be recorded twice.
- The queue message carries `{orderId, status, rank}` only. The Logic App reads the email from the `order` row, so personal data lives in one place.

### 3. Logic App kept outside Bicep

- `infra/main.bicep` builds: storage (table + 2 queues), Log Analytics, App Insights, user-assigned identity + roles, Flex plan + Function App, action group + API-failures alert.
- The Logic App is kept as exported JSON (`logicapp/notify-workflow.json`, placeholders instead of account values) plus an import guide (`logicapp/README.md`).
- Communication Services, the 2 log alerts and the workbook are created in the portal (`docs/deploy-your-own.md` steps 4, 5, 9).

## Alternatives considered

- **Email in a Python function (queue trigger + ACS SDK):** all in one Function App and one Bicep file. Rejected: more code, an SDK and exactly-once logic to write and test (see ADR-0001).
- **Update the status in place with the Table SDK:** one row per order. Rejected: brings back SDK code, needs concurrency handling (ETags) and loses the history.
- **Logic App + API connections in Bicep:** full one-command deploy. Deferred: high effort, little new learning value compared to the rest of the stack. Listed as a known limit.

## Consequences

- **Free audit trail:** every status change is a timestamped row. Useful in the demo and for disputes.
- **Reads cost a little more:** `GetOrderStatus` reads up to 4 small rows instead of 1. Irrelevant at this scale.
- **Rows only grow.** A cleanup timer (STR-4) would purge old orders. Not built.
- **Deploying from scratch is 2 parts:** Bicep (one command) + portal steps for email (~35 min). Documented with checks in `docs/deploy-your-own.md`.
- **Two places to monitor:** Function logs in App Insights, Logic App runs in Log Analytics (`AzureDiagnostics`). One KQL query joins them by `orderId` (`docs/monitoring.md`).
- **Future work:** move the Logic App, its connections and Communication Services into Bicep.
