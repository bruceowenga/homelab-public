---
date: 2026-02-28
type: setup
status: resolved
tags: [sre, homelab, monitoring, prometheus, grafana, celery, pipeline, scraping, docker]
---

> _Scrubbed for public sharing. Replace all `YOUR_*` placeholders with your own values._

# Scraping Pipeline Monitoring Setup

## Context
User requested monitoring and alerting for the `your-scraping-pipeline` project — a production Celery-based distributed scraper running up to 4 workers. Goal: visibility into throughput, failures, queue depth, and worker health. Grafana dashboards also requested.

## Initial State
- No Prometheus or Grafana monitoring connected to the pipeline
- Flower 2.0.1 already deployed and already exposes `/metrics` at port 5555 — not yet scraped
- Sentry SDK present for exception tracking
- PostgreSQL `host_pipeline_jobs` table tracking every job stage/status — not surfaced as metrics
- No alerting configured
- Workers run via `uv run celery -A scraping_pipeline.celery_app worker --loglevel=info`
- No local `docker-compose.yml` — workers run directly via makefile/scripts

## Steps Taken

### Step 1 — Evaluated the codebase
**Why:** Need to understand the exact pipeline stages, task names, existing monitoring hooks, and database schema before designing metrics.

**Findings:**
- Stack: Python 3.12 + Celery 5.4 + Redis (broker) + PostgreSQL (job tracking) + S3 (output)
- Pipeline stages: `generate_index → chunkify_index → scrape_index_chunk → enhance_scrape_result_chunk`
- Full Celery task names:
  - `scraping_pipeline.tasks.generate_index.generate_index`
  - `scraping_pipeline.tasks.generate_index.chunkify_index`
  - `scraping_pipeline.tasks.scrape_index.scrape_index_chunk`
  - `scraping_pipeline.tasks.enhance_scrape.enhance_scrape_result_chunk`
  - `scraping_pipeline.tasks.scrape_enhance_chain.distribute_index_to_scrape_enhance_chain`
- Flower 2.0.1 already in requirements — exposes Prometheus metrics at `:5555/metrics` with zero code changes
- `host_pipeline_jobs` table has: `provider_id`, `scrape_id`, `pipeline_stage`, `status` (running/completed/failed), `retries`, `error_message`, `created_at`, `updated_at`
- Sentry DSN already configured in `settings.py` — error tracking already active

**Result:** Designed a 3-layer monitoring strategy using Flower, redis_exporter, and postgres_exporter — zero changes to scraper code required.

---

### Step 2 — Created monitoring stack directory
**Why:** Isolate all monitoring config from the scraper source so it can be started/stopped independently.

**Path created:**
```
your-scraping-pipeline/monitoring/
├── docker-compose.yml
├── .env.monitoring.example
├── alertmanager/alertmanager.yml
├── prometheus/
│   ├── prometheus.yml
│   └── rules/pipeline-alerts.yml
├── postgres-exporter/queries.yml
└── grafana/
    ├── provisioning/datasources/datasources.yml
    ├── provisioning/dashboards/dashboard.yml
    └── dashboards/pipeline-overview.json
```

**Result:** All config in `monitoring/` subdirectory.

---

### Step 3 — Configured Prometheus to scrape Flower
**Why:** Flower 2.0.1 exposes `/metrics` with full Celery worker and task metrics at port 5555. This is the highest-value data source and requires no code changes.

**File:** `monitoring/prometheus/prometheus.yml`

**Scrape targets configured:**
```yaml
- job_name: 'celery-flower'
  static_configs:
    - targets: ['host.docker.internal:5555']
  metrics_path: /metrics
```

**Metrics this unlocks (from Flower):**
- `flower_workers_online` — live worker count gauge
- `flower_task_received_total{task, worker}` — tasks received per task name
- `flower_task_succeeded_total{task, worker}` — completed tasks
- `flower_task_failed_total{task, worker}` — failed tasks
- `flower_task_retried_total{task, worker}` — retried tasks
- `flower_task_runtime_seconds{task, quantile}` — P50/P75/P95/P99 runtime summary
- `flower_task_prefetch_count{worker}` — tasks prefetched per worker

**Result:** Prometheus config written. Flower must be running and workers must emit events (`--events` flag, or default in Celery 5.x).

---

### Step 4 — Added redis_exporter for queue depth
**Why:** Celery uses a Redis list named `celery` (default queue) as its task queue. Queue depth = backlog. A growing queue with active workers signals a throughput problem; a growing queue with no workers signals a crash.

**In docker-compose.yml:**
```yaml
redis-exporter:
  image: oliver006/redis_exporter:latest
  environment:
    - REDIS_ADDR=${REDIS_URL}
```

**Key metric exposed:** `redis_list_length{key="celery"}` — number of tasks waiting in queue.

**Result:** redis_exporter added to compose stack, scrape target added to prometheus.yml.

---

### Step 5 — Added postgres_exporter with custom pipeline queries
**Why:** The `host_pipeline_jobs` table is a goldmine — every job stage, status, retry count, and error message is logged there. Surfacing this as Prometheus metrics gives a DB-level view that Flower (which only tracks live worker events) cannot provide.

**File:** `monitoring/postgres-exporter/queries.yml`

**Queries written:**
| Metric | What it shows |
|--------|---------------|
| `pg_pipeline_jobs_24h_count{stage, status}` | Jobs by stage+status in last 24h |
| `pg_pipeline_jobs_1h_count{stage, status}` | Same, last 1 hour (for alerting) |
| `pg_pipeline_stuck_jobs_count{stage}` | Jobs in 'running' > 2h (dead worker indicator) |
| `pg_pipeline_failure_rate_1h_failure_rate_pct{stage}` | DB-calculated failure % per stage |
| `pg_pipeline_active_scrapes_count` | Distinct active scrape IDs |
| `pg_pipeline_sites_scraped_7d_sites_count{stage}` | Sites completing each stage in 7d |

**Result:** Custom queries written, postgres_exporter configured in compose stack.

---

### Step 6 — Wrote Prometheus alert rules
**Why:** Proactive notification for worker loss, failure rate spikes, queue backlog, stuck jobs, and performance degradation — calibrated to this pipeline's characteristics.

**File:** `monitoring/prometheus/rules/pipeline-alerts.yml`

**Alerts defined:**

| Alert | Threshold | Severity | Rationale |
|-------|-----------|----------|-----------|
| `NoWorkersOnline` | 0 workers for 2m | Critical | Pipeline fully stopped |
| `WorkerCountLow` | <2 workers for 5m | Warning | Below expected capacity |
| `HighIndexFailureRate` | >30% failures for 5m | Warning | Target site likely down |
| `HighScrapeFailureRate` | >20% failures for 5m | Warning | Rate limiting / site changes |
| `CriticalScrapeFailureRate` | >50% failures for 2m | Critical | Pipeline significantly degraded |
| `HighEnhanceFailureRate` | >20% failures for 5m | Warning | ML model / enhancement issue |
| `HighScrapeRetryRate` | >0.1/sec for 10m | Warning | Rate limiting signal |
| `PipelineStalled` | 0 successes in 30m with workers up | Warning | Broker/queue issue |
| `StuckPipelineJobs` | Any jobs running >2h | Warning | Dead workers holding tasks |
| `CeleryQueueBacklog` | >50 queued for 10m | Warning | Throughput bottleneck |
| `CeleryQueueCritical` | >200 queued for 5m | Critical | Scale up workers needed |
| `SlowScrapeTasksP95` | P95 >20min for 15m | Warning | Slow target sites / Selenium |
| `SlowEnhanceTasksP95` | P95 >30min for 15m | Warning | ML inference slow |

**Alertmanager config:** Warning → `#pipeline-alerts` Slack channel (repeat 4h). Critical → `#pipeline-alerts-critical` (repeat 30m). Inhibit rules prevent duplicate alerts when critical already firing.

**Result:** 13 alerts covering all major failure modes of the pipeline.

---

### Step 7 — Built Grafana dashboard
**Why:** Visual overview of all pipeline metrics for at-a-glance health and trend analysis.

**File:** `monitoring/grafana/dashboards/pipeline-overview.json`

**Dashboard panels (importable JSON, auto-provisions from compose):**

| Row | Panels |
|-----|--------|
| Status Bar | Workers Online, Tasks Succeeded (1h), Failure Rate (10m), Queue Depth, Active Scrapes, Stuck Jobs |
| Throughput | Tasks completed/min by stage — Index / Chunkify / Scrape / Enhance |
| Failures & Retries | Failure rate % by stage (time series) + Retry rate by stage |
| Task Duration | P50 by stage + P95 by stage (highlights slow scraping or ML bottlenecks) |
| Queue & Infrastructure | Redis queue depth over time + Workers online over time |
| DB — Job Tracking | Bar gauge: jobs by stage+status last 24h + Failure rate from DB (1h rolling) |

**Result:** Dashboard auto-loads from provisioning config at `http://localhost:3000`.

---

## Root Cause
N/A — proactive setup, no incident.

## Resolution / Outcome
Full monitoring stack created at `monitoring/` within the scraper project. No code changes to the scraper itself required.

**To start monitoring:**
```bash
cd your-scraping-pipeline/monitoring
cp .env.monitoring.example .env.monitoring
# Edit .env.monitoring with your Redis URL, PostgreSQL DSN, and Grafana password

# Ensure Flower is running alongside your workers:
uv run celery -A scraping_pipeline.celery_app flower --port=5555

# Start monitoring stack
docker compose --env-file .env.monitoring up -d

# Access Grafana
open http://localhost:3000  # admin / YOUR_GRAFANA_PASSWORD
```

## Follow-up Actions
- [ ] Fill in `.env.monitoring` with Redis URL and PostgreSQL DSN
- [ ] Start Flower alongside workers: `uv run celery -A scraping_pipeline.celery_app flower --port=5555`
- [ ] Deploy monitoring stack: `docker compose --env-file .env.monitoring up -d`
- [ ] Add Slack webhook URL to `alertmanager/alertmanager.yml`
- [ ] Verify Flower metrics are flowing: `curl http://localhost:5555/metrics | head -30`
- [ ] Import Grafana dashboard and confirm all panels have data
- [ ] Tune `SlowScrapeTasksP95` alert threshold after observing real P95 values for a week
- [ ] Consider adding `--events` flag to worker start command to ensure Flower receives all task events: `uv run celery -A scraping_pipeline.celery_app worker --loglevel=info --events`
- [ ] Consider adding `flower_task_runtime_seconds` baseline recordings per scraper type (CKAN vs ArcGIS can differ significantly)

## Lessons Learned
- Flower 2.0.1 already includes a Prometheus `/metrics` endpoint — this is often overlooked but eliminates the need for any custom instrumentation in Celery projects
- The `host_pipeline_jobs` PostgreSQL table doubles as a monitoring data source via postgres_exporter custom queries — no extra logging code needed
- The `+ 0.001` denominator guard in failure rate PromQL is essential to avoid division-by-zero when no tasks are flowing (avoids false `NaN` alerts)
- Stuck job detection (running > 2h in DB) catches a failure mode Flower cannot see: a worker that died while holding a task — Flower shows the worker as gone but the DB row remains `running`
