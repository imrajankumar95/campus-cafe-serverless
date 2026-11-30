# 04 · Shutdown and startup

**Use it when:** you end a work session (shutdown) or start one (startup).

**Why:** the Function App and storage cost almost nothing when idle (Flex Consumption scales to zero). The **Logic App** polls the queue every 3 minutes and that's billed (~$1.80/month), and the **log alerts** are billed per evaluation. Turning them off between sessions saves credit and stops alert emails from test leftovers.

**Time:** ~5 min each.

## Shutdown (end of session)

1. **Logic App** `logic-campus-cafe-notify-rk` → Overview → **Disable**.
2. **Alerts:** Monitor → **Alerts** → **Alert rules** → tick `alert-api-failures`, `alert-email-runs-failed`, `alert-poison-message` → **Disable**.
3. **Queues:** storage account `stcampuscaferk` → **Storage browser** → Queues:
   - `notify` → **Clear queue** (leftover test messages would all send emails at the next startup).
   - `notify-poison` → read what's there first. A real failure? Note the cause (see [01](01-replay-poison-messages.md)) → then **Clear queue**.
4. **Local:** stop `func start` (Ctrl+C) and Azurite if running.

**Check:** Logic App status = **Disabled**. All 3 alert rules = **Disabled**. Both queues show 0 messages.

## Startup (before testing or a demo)

1. **Logic App** → Overview → **Enable**.
2. **Alerts:** Monitor → Alerts → Alert rules → tick the 3 rules → **Enable**.
3. Browser → `https://<api-host>/api/health` → `200`. (The first call after idle can take a few seconds: cold start.)

**Check:** place one order from the website → order ID shown → email arrives within ~3 minutes → Logic App **Run history** shows a green run.

## What keeps running when "shut down"

| Resource | Cost when idle | Action |
|---|---|---|
| Function App (Flex) | ~$0, scales to zero | Nothing |
| Storage (table + queues) | Cents | Nothing |
| Static Web App (Free) | $0 | Nothing |
| Log Analytics / App Insights | Only what's ingested (0.1 GB/day cap) | Nothing |
| Logic App | Billed per poll | **Disable** |
| Log alert rules | Billed per evaluation | **Disable** |

End of project: save evidence, then delete the resource group (see [`deploy-your-own.md` step 10](../deploy-your-own.md#10-save-money-then-tear-down)).
