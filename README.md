# Week 11 Day 1: GitHub Actions Basics

![CI](https://github.com/Abdisamad6378/week-11-day-1-assignment/actions/workflows/ci.yml/badge.svg)
![PR Check](https://github.com/Abdisamad6378/week-11-day-1-assignment/actions/workflows/pr-check.yml/badge.svg)
![Scheduled Health Check](https://github.com/Abdisamad6378/week-11-day-1-assignment/actions/workflows/scheduled.yml/badge.svg)

This repo is a small Express API that I used to practise GitHub Actions. The app itself is simple on purpose. The interesting part is the `.github/workflows` folder, which has three workflows:

1. **CI**: lints the code on every push to any branch.
2. **PR Check**: runs lint and then tests on every pull request to `main`, so broken code can't be merged without it showing up red.
3. **Scheduled Health Check**: calls a health endpoint every Monday at 9:00 AM East Africa Time and reports the result.

## The app

| Route | What it returns |
|-------|-----------------|
| `GET /` | A short welcome message |
| `GET /api/health` | `{ status: "ok", uptime, timestamp }` |
| anything else | `404 { error: "Not found" }` |

`app.js` builds the Express app and exports it, and `server.js` only starts it. Keeping them apart means the tests can import the app without opening a port.

## Running it locally

You need Node.js 20 (20.19 or newer).

```bash
npm install
npm start        # http://localhost:3000
npm run lint     # ESLint
npm test         # Vitest
```

## Project structure

```
.github/workflows/
  ci.yml            Lint on every push
  pr-check.yml      Lint, then test, on PRs to main
  scheduled.yml     Weekly health check (cron + manual)
tests/
  example.test.js   1 + 1 sanity check
  health.test.js    /api/health and 404 tests (supertest)
app.js              Express app
server.js           Starts the server
eslint.config.js    ESLint flat config
```

## Workflow 1: CI (`ci.yml`)

- **Trigger:** `on: push` with no branch filter, so every push to every branch runs it.
- **Runner:** `ubuntu-latest`.
- **Steps:**
  1. `actions/checkout@v4` gets the code onto the runner.
  2. `actions/setup-node@v4` installs Node 20. `cache: 'npm'` caches the npm download folder, keyed on `package-lock.json`, so later runs install faster.
  3. `npm ci` installs exactly what the lock file says. It's stricter and faster than `npm install`, which is what you want in CI.
  4. `npm run lint` runs ESLint. If ESLint finds an error the step exits with a non-zero code and the run turns red.

## Workflow 2: PR Check (`pr-check.yml`)

- **Trigger:** `pull_request` with `branches: [main]`. It runs when a PR to `main` is opened, gets new commits, or is reopened.
- **Two jobs:**
  - `lint`: checkout, set up Node 20 with caching, `npm ci`, `npm run lint`.
  - `test`: the same setup, then `npm test`.
- **Order:** jobs normally run in parallel. `needs: lint` on the test job makes it wait for lint. If lint fails, the test job is skipped, so there's no point running tests on code that doesn't even lint.
- **Environment variable:** the test job has `env: NODE_ENV: test` at job level, so every step in that job sees it. One of the tests checks that `NODE_ENV` really is `test`.
- Each job runs on a fresh machine, which is why the checkout and setup steps appear in both jobs.

To test it I created a branch called `test-pr-workflow`, made a small change, pushed it and opened a pull request to `main`. Both jobs ran on the PR and passed.

## Workflow 3: Scheduled Health Check (`scheduled.yml`)

- **Triggers:**
  - `schedule` with cron `'0 6 * * 1'`. The five fields are minute, hour, day of month, month, day of week, so this means minute 0, hour 6, any day, any month, Monday. GitHub cron runs in UTC, and 06:00 UTC is 09:00 EAT (UTC+3).
  - `workflow_dispatch` adds a "Run workflow" button in the Actions tab so it can be tested without waiting for Monday.
- **Steps:**
  1. **Check health endpoint**: `curl -f` fetches the URL. `-f` makes curl fail on HTTP errors like 404 or 500, not just on network errors. On success or failure the step writes `result=up` or `result=down` to `$GITHUB_OUTPUT`, so later steps can read it.
  2. **Log health check result**: prints the time, the job status and the up/down result. `if: always()` makes it run even if an earlier step failed.
  3. **Notify Discord**: posts the same message to a Discord webhook with `curl` and a JSON body. It only runs if the `DISCORD_WEBHOOK_URL` secret is set, so the workflow still passes without one.

### Settings it uses

| Name | Type | Where to set it | Needed? |
|------|------|-----------------|---------|
| `HEALTH_CHECK_URL` | Repository variable | Settings > Secrets and variables > Actions > Variables | No. Falls back to `https://your-api.railway.app/api/health` |
| `DISCORD_WEBHOOK_URL` | Repository secret | Settings > Secrets and variables > Actions > Secrets | No. Without it the result is only logged |

The webhook URL is a secret because anyone who has it can post to the channel. GitHub hides secret values in the logs.

Because this API isn't deployed, the default URL is a placeholder and the log shows `API: down`. The run is still green because a failed health check is reported, not treated as a broken workflow. Pointing `HEALTH_CHECK_URL` at a deployed API's `/api/health` turns it into a real uptime check.

## Things I ran into

- **YAML and colons:** a line like `run: echo "Status: ok"` can confuse the YAML parser, because `: ` usually starts a key. Using a block scalar (`run: |`) on the next line avoids that.
- **Quotes in the Discord command:** if the JSON is wrapped in single quotes, the shell won't expand `$(date)`, and Discord gets the literal text `$(date)`. I wrapped the JSON in double quotes and escaped the inner ones.
- **`job.status` inside the job:** while the job is still running, `job.status` is `success` unless a step has already failed. That's why the health step saves its own up/down result as a step output.
- **Secrets in `if:`:** you can't use `secrets.X` directly in an `if:` condition, so the secret is copied into a job-level `env` variable and the condition checks `env.DISCORD_WEBHOOK_URL != ''`.

## Author

Abdisamad ([@Abdisamad6378](https://github.com/Abdisamad6378))
