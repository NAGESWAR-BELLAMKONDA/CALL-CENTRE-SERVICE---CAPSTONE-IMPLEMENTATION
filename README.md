# CALLCENTRE IQ — Call-Centre Service Performance Analysis Using t-Test for Difference of Means

**Subject:** UBA0906 – Probability and Statistics  
**Project:** Call-Centre Service Performance Analysis Using t-Test for Difference of Means  
**Application:** CALLCENTRE IQ – Service Performance Intelligence

A full-stack capstone implementation aligned with the TEAM 10 presentation. It provides a glass-style analytics dashboard, data preprocessing, descriptive group comparisons, independent-samples t-tests, result interpretation, CSV workflows, a Node.js API, a simulated Server-Sent Events feed, and optional CRM/telephony and PostgreSQL integrations.

## Academic modules

1. **Call-Centre Data Collection & Preprocessing** — import call-centre records; validate Agent ID, Group, Calls Handled, Talk Time, Hold Time, Handling Time and CSAT Score; identify missing/invalid values and duplicate IDs; prepare clean Group A and Group B datasets.
2. **Descriptive Statistics & Group Comparison** — calculate sample size, mean, standard deviation, variance, minimum and maximum for Calls Handled, Talk Time, Hold Time, Handling Time and CSAT Score; compare Group A and Group B with summary tables and charts.
3. **t-Test for Difference of Means & Result Interpretation** — run an independent-samples, two-tailed t-test using Welch's unequal-variance method or Student's pooled-variance method; select alpha; inspect t-statistic, degrees of freedom, p-value, confidence interval, effect size and calculation trace; reject or fail to reject the null hypothesis based on the selected significance level.
4. **Results, Discussion & Performance Insights** — review group scorecards, statistical conclusions, performance distributions, evidence-aware recommendations, audit events and printable analysis reports.

The Executive Overview and Live Operations screens support the four academic modules; they are supporting application workspaces rather than additional academic modules.

## Technology

- Front end: HTML, CSS, JavaScript and Chart.js
- Backend: Node.js 20+, Express and Server-Sent Events
- Optional persistence: PostgreSQL; local JSON storage is the demo fallback
- Data exchange: CSV import/export and JSON REST API
- CI/CD: GitHub Actions
- Hosting: GitHub Pages for the static frontend and Render for the full-stack Node service

## Run locally

Requires Node.js 20+.

```bash
npm install
cp .env.example .env
npm start
```

Open `http://localhost:8080`. The Node service serves the dashboard and API from the same origin. Without an external provider configured, it starts in clearly labelled demo mode and emits simulated agent updates. Simulated events are not real call-centre activity.

## Core API routes

| Method | Route | Purpose |
|---|---|---|
| GET | `/api/health` | Health, mode and configuration status |
| GET | `/api/config` | Safe configuration status (never returns secrets) |
| GET | `/api/agents` | Current dataset |
| GET | `/api/agents/:id` | One agent record |
| POST | `/api/agents` | Add a validated record |
| POST | `/api/agents/bulk` | Replace dataset with a validated JSON array |
| GET | `/api/metrics` | Descriptive group summaries |
| GET | `/api/events` | Recent event history |
| GET | `/api/stream` | Server-Sent Events stream |
| POST | `/api/demo/start` / `/api/demo/stop` | Control simulated updates |
| POST | `/api/integrations/ingest` | Authenticated external push ingestion |
| GET | `/api/report` | Machine-readable report snapshot |

## Deployment

### 1. GitHub Pages — frontend preview

The `.github/workflows/deploy.yml` workflow runs dataset validation, a backend API/SSE smoke test, JavaScript syntax checks and the frontend entry-point check. After validation, it publishes the static site to GitHub Pages on every push to `main` and on manual workflow dispatch.

GitHub Pages hosts only the static frontend; it cannot run `server.js`. On the Pages version, open **Live Operations** and enter the HTTPS URL of the separately hosted Render backend to connect the live API.

### 2. Render — full-stack application

1. In Render, create a new **Blueprint** and connect this repository. Render reads the root `render.yaml` and provisions the Node web service.
2. Wait for the first deployment to finish. Open the Render service URL; the same-origin dashboard and `/api/health` endpoint should both be available.
3. For automatic backend deploy triggers from GitHub Actions, open the Render service settings and create/copy its Deploy Hook.
4. In GitHub, open **Settings → Secrets and variables → Actions → New repository secret**. Name it `RENDER_DEPLOY_HOOK` and paste the hook URL as its value. Do not commit the hook URL.
5. Push to `main`. The workflow validates the project, deploys GitHub Pages, and triggers Render when the secret is configured. If it is absent, the backend trigger is deliberately skipped and the workflow explains why.

The first Render Blueprint creation and secret configuration require a one-time manual action. The GitHub workflow cannot provision a Render account or create its secrets. Render's free service may sleep when idle and can have a cold start.

### 3. Optional production integrations

- Set `DATABASE_URL` on Render to a managed PostgreSQL connection string for shared persistent storage. Without it, the backend uses a local JSON file, which is not durable shared storage across ephemeral instances.
- Set `UPSTREAM_API_URL` and, if needed, `UPSTREAM_API_KEY` to an approved HTTPS CRM/telephony endpoint that returns a JSON array or an object containing `data`, `agents` or `records`.
- Set `INGEST_API_KEY` to a long random value to enable authenticated push ingestion.
- Restrict `APP_ORIGIN` to the exact frontend origin if the frontend and backend are hosted separately. Keep credentials only in the hosting provider's environment settings.

A genuine real-time production feed is not connected by default: no authorized CRM/telephony endpoint or credentials were supplied. The demo stream is simulated and must be described as simulated during evaluation. Do not upload customer names, telephone numbers, call recordings, payment information or other personal data into the college demo.

## Dataset provenance and academic reconciliation

The 30 sample observations are transcribed from **page 6** of the supplied TEAM 10 presentation, with 15 observations in each group. The fields are Agent_ID, Group, Calls_Handled, Talk_Time_min, Hold_Time_min, Handling_Time_min and CSAT_Score.

Recalculation of the page-6 Handling_Time_min rows gives:

- Group A mean: **5.0667 minutes**
- Group B mean: **5.1067 minutes**
- Welch t-statistic: **−0.0798**
- Degrees of freedom: **27.0794**
- Two-sided p-value: approximately **0.9370**

Page 10 instead reports means around 4.2 and 5.6 minutes, t around 3.45 and p = 0.002. Those figures do not reconcile with the page-6 table. The application calculates from the page-6 observations and does not hard-code the page-10 results. Confirm the intended authoritative dataset and results with the project guide before final submission.

The page-6 table does not include a training-status column. Do not label Group A as trained and Group B as untrained unless the guide confirms that grouping. The app therefore uses neutral Group A / Group B labels.

## Quality checks

Run the same checks used by CI locally:

```bash
python scripts/validate_dataset.py
node scripts/smoke_test.mjs
node --check server.js
python scripts/check_frontend.py
```

The smoke test checks health, the seeded 30-row dataset, record creation, metrics and an SSE update. CI also checks parity between the presentation CSV and the browser seed.
