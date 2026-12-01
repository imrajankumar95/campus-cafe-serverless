# Test matrix: v1.0.0 release (REL-1)

End-to-end checks against the **live** Azure deployment before tagging `v1.0.0`. Unit tests (21, `pytest`) cover the rules in `src/core/`. This matrix proves the deployed system: website, API, storage, Logic App, email, security and monitoring together.

**Run date:** 2026-11-30 · **Tester:** Rajan · **Environment:** `rg-campus-cafe-prod`, Canada Central

## Before you start

1. Run the **startup** steps in [runbook 04](runbooks/04-shutdown-startup.md) (Logic App on, alerts on).
2. Open Git Bash and set two variables. `read -s` hides the key as you paste it, so it never shows on screen or in screenshots:

   ```bash
   BASE=https://func-campus-cafe-rk-htezhvffducdeahr.canadacentral-01.azurewebsites.net/api
   read -s KEY      # paste a staff function key (runbook 02), press Enter
   ```

3. Use a **test Gmail** for orders. Crop screenshots: no subscription ID, student ID, real email or key.
4. Save screenshots in `evidence/release/` as `rel1-<NN>-<short-name>.png`.

## Results

Legend: ✅ pass · ❌ fail · ♻️ evidence reused from an earlier sprint (same build, not re-run to save time and credit)

### A. Customer flow (website)

| # | Scenario | Steps | Expected | Result | Evidence |
|---|---|---|---|---|---|
| 1 | Health check | Browser → `$BASE/health` | `200`, `{"status": "ok", "version": "1.0.0"}` | ✅ | `rel1-01` |
| 2 | Place an order from the website | Website → Menu → add items → name + test Gmail → Place order | Order ID shown, status **Accepted** | ✅ | `rel1-02` |
| 3 | Order saved + message queued | Portal → Storage browser → table `orders` (row `order` for the ID) | Row exists with name, items, status Accepted. Queue `notify` got a message (or the Logic App already took it) | ✅ | `rel1-03` |
| 4 | Accepted email | Wait ≤ 3 min → inbox. Logic App → Run history | Green run, **Accepted** email received | ✅ | `rel1-02-order-placed-email`, `rel1-04` |
| 5 | Tracking page | Website → Track → paste order ID | Shows **Accepted** on the progress bar. No email shown | ✅ | `rel1-05` |

### B. Staff flow (API with key)

Set the order ID first: `ID=<order ID from #2>`

| # | Scenario | Command | Expected | Result | Evidence |
|---|---|---|---|---|---|
| 6 | Move to Preparing | `curl -i -X PUT "$BASE/orders/$ID/status" -H "x-functions-key: $KEY" -H "Content-Type: application/json" -d '{"status":"Preparing"}'` | `200`, Preparing email arrives, tracking page shows **Preparing** | ✅ | `rel1-06` |
| 7 | Move to Ready | Same with `"Ready"` | `200`, Ready email, tracking page **Ready** | ✅ | `rel1-07` |
| 8 | Move to Collected | Same with `"Collected"` | `200`, tracking page **Collected**, **no** email (by design) | ✅ | `rel1-08` |
| 9 | Table history | Storage browser → table `orders`, filter PartitionKey = ID | 4 rows: `order`, `status-2`, `status-3`, `status-4` (append-only, [ADR-0002](adr/0002-hybrid-build-append-only-status.md)) | ✅ | `rel1-09` |

### C. Rules and errors

| # | Scenario | Command | Expected | Result | Evidence |
|---|---|---|---|---|---|
| 10 | Bad input | `curl -i -X POST "$BASE/orders" -H "Content-Type: application/json" -d '{"pickupName":"T","email":"x@hotmail.com","items":[{"id":"latte","qty":1}]}'` | `400`, message about allowed email domains | ✅ | `rel1-10` |
| 11 | Unknown order | `curl -i "$BASE/orders/00000000-0000-0000-0000-000000000000"` | `404` | ✅ | `rel1-10` |
| 12 | Not a GUID | `curl -i "$BASE/orders/abc"` | `400` | ✅ | `rel1-10` |
| 13 | Skip a step | New order (website or POST), then PUT `"Ready"` straight from Accepted | `409` "Cannot move from Accepted to Ready" | ✅ | `rel1-12` |

### D. Security

| # | Scenario | Command / check | Expected | Result | Evidence |
|---|---|---|---|---|---|
| 14 | No staff key | PUT from #6 **without** the `x-functions-key` header | `401` | ✅ | `rel1-12` |
| 15 | CORS: other website blocked | `curl -s -D - -o /dev/null -H "Origin: https://evil.example" "$BASE/health" \| grep -i access-control` | No output (no `Access-Control-Allow-Origin` header) | ✅ | `rel1-14` |
| 16 | CORS: our website allowed | Same with `-H "Origin: https://mango-beach-0a485860f.5.azurestaticapps.net"` | `Access-Control-Allow-Origin: https://mango-beach-…` | ✅ | `rel1-14` |
| 17 | Keyless storage | Storage account → Configuration | *Allow storage account key access* = **Disabled**, TLS 1.2. App works (#2–#8 passed) | ♻️ | `sec-02`, `sec-04` |

### E. Resilience and operations

| # | Scenario | Check | Expected | Result | Evidence |
|---|---|---|---|---|---|
| 18 | Email failure → retries → poison | Done in sprint 1 (forced failure) | 5 tries, message in `notify-poison`, run failed | ♻️ | `cld7-07` |
| 19 | Alert fires and emails | Done in sprint 2 | `alert-email-runs-failed` fired, email received, resolved | ♻️ | `obs-08`, `obs-09` |
| 20 | Order journey in logs | Log Analytics → journey query from [`monitoring.md`](monitoring.md) with the ID from #2 | Function log → Logic App steps, all Succeeded | ✅ | `rel1-15` |
| 21 | CI/CD | GitHub → Actions | Latest CI + Deploy API runs green | ♻️ | `cicd-02`, `cicd-06` |

## After the run

- Fill the **Result** column. Any ❌ → open a GitHub issue, fix, re-run that row.
- Run the **shutdown** steps in [runbook 04](runbooks/04-shutdown-startup.md).
- Board: REL-1 ✅.

## Summary

| Area | Rows | Passed |
|---|---|---|
| Customer flow | 1–5 | 5/5 ✅ |
| Staff flow | 6–9 | 4/4 ✅ |
| Rules and errors | 10–13 | 4/4 ✅ |
| Security | 14–17 | 3/3 ✅ + 1 ♻️ |
| Resilience and ops | 18–21 | 1/1 ✅ + 3 ♻️ |
| **Total** | **21** | **17 run live, all passed · 4 reused · 0 failed** |

Run on Nov 30 – Dec 1, 2026. Staff tests used a per-person function key (`staff-rajan`, [runbook 02](runbooks/02-staff-keys.md)), not a host key.
