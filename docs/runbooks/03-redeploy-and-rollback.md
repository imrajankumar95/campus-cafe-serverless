# 03 · Redeploy and roll back

**Use it when:** you need to push the API again without a code change, or a bad release reached production.

**Background:** workflow [`deploy.yml`](../../.github/workflows/deploy.yml) deploys `src/` to `func-campus-cafe-rk` on every merge to `main` that touches `src/**`, then runs a smoke test (`/api/health` = 200, unknown order = 404). It logs in to Azure with OIDC: no password stored.

**Time:** ~5–10 min.

## A. Redeploy what's on `main` (no code change)

Use after a manual portal change broke something, or to re-check the pipeline.

1. GitHub → **Actions** → **Deploy API** → **Run workflow** → branch `main` → **Run workflow**.
2. Wait for both jobs.

**Check:** `deploy` and `smoke` are green. Browser → `https://<api-host>/api/health` → `{"status": "ok", "version": "…"}`.

## B. Roll back a bad release

The safe way is a **revert PR**: it undoes the change with a new commit, so history stays honest and the pipeline still tests it.

1. GitHub → **Pull requests** → **Closed** → open the PR that caused the problem.
2. Click **Revert** (bottom of the PR). GitHub creates a branch and opens a new PR.
3. Wait for the required checks (`test`, `bicep`) to go green → **Squash and merge**.
4. The merge touches `src/**`, so **Deploy API** runs automatically.

Locally afterwards: `git checkout main` → `git pull`.

**Check:** `deploy` + `smoke` green. `/api/health` shows the **previous** `version`. The broken behaviour is gone.

> Why not `git push --force` to undo? `main` is protected (no direct pushes), and force-push rewrites history that teammates already pulled.

## C. Pipeline itself is broken (emergency)

Only if GitHub Actions can't deploy (e.g. OIDC fails) and production is down.

From your laptop, on the last good code:

```bash
git checkout main
git pull
cd src
func azure functionapp publish func-campus-cafe-rk --python
```

Then fix the pipeline in a PR. Common OIDC errors are in the troubleshooting table of [`deploy-your-own.md`](../deploy-your-own.md#troubleshooting).

**Check:** `/api/health` = 200 with the expected `version`. Place a test order → `202`.

## Infrastructure changes (Bicep)

`main.bicep` is **not** auto-deployed. To apply an infrastructure change:

```bash
az deployment group what-if -g <resource-group> -f infra/main.bicep -p suffix=<suffix> alertEmail="<your alert email>"
az deployment group create  -g <resource-group> -f infra/main.bicep -p suffix=<suffix> alertEmail="<your alert email>"
```

Read the `what-if` before `create`. Roll back the same way: revert the PR, then run `create` again.
