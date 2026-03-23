---
date: 2026-03-18
type: incident
status: resolved
tags: [sre, homelab, cadvisor, alerting, n8n, firefly]
---

> _Scrubbed for public sharing. Replace all `YOUR_*` placeholders with your own values._

# n8n and Firefly False-Positive Alerts Fixed

## Context
Alerts for n8n and Firefly III were firing. Investigation triggered to determine root cause.

## Initial State
Four false-positive alerts firing in Prometheus:
- `N8nContainerDown` (critical) — `absent(container_last_seen{name="n8n-n8n-1"})`
- `FireflyIIICoreDown` (critical) — `absent(container_last_seen{name="firefly_iii_core"})`
- `FireflyIIIDBDown` (critical) — `absent(container_last_seen{name="firefly_iii_db"})`
- `FireflyIIICronDown` (warning) — `absent(container_last_seen{name="firefly_iii_cron"})`

All four containers were actually running and healthy per `docker ps`.

## Steps Taken

### Step 1 — Confirmed containers are up
**Why:** Distinguish false positive from real outage before digging deeper.
```bash
docker ps --format "table {{.Names}}\t{{.Status}}" | grep -E "n8n|firefly"
```
**Result:** All five containers showing `Up About an hour (healthy)`.

### Step 2 — Inspected cAdvisor metrics in Prometheus
**Why:** The alert rule uses `absent(container_last_seen{name=...})`. If cAdvisor isn't emitting those labels, the absent() expression returns 1 and the alert fires regardless of container state.
```
curl -s "http://localhost:9090/api/v1/query?query=container_last_seen"
```
**Result:** Only a single result: `{id="/"}` — the root cgroup. No per-container `name` labels at all.

### Step 3 — Checked raw cAdvisor metrics and container logs
**Why:** Determine if this is a scraping issue or a cAdvisor issue.
```bash
curl -s "http://localhost:9094/metrics" | grep container_last_seen
docker logs cadvisor --tail=30
```
**Result:** Logs revealed the root cause — cAdvisor had been restarted and the Docker socket timed out during startup:
```
Registration of the docker container factory failed:
  failed to validate Docker info: failed to detect Docker info:
  Get "http://%2Fvar%2Frun%2Fdocker.sock/...": context deadline exceeded
```
Without the Docker factory, cAdvisor falls back to raw cgroup reporting only (root `/`), so no per-container `name` labels are emitted.

### Step 4 — Restarted cAdvisor
**Why:** Docker daemon was now fully up. A restart gives cAdvisor another chance to register the Docker factory.
```bash
cd /home/your-username/compose-files/cadvisor && docker compose restart cadvisor
```
**Result:** Logs confirmed successful registration. Per-container metrics immediately appeared for all containers.

### Step 5 — Verified alerts cleared
**Why:** Confirm Prometheus picked up the new metrics and re-evaluated the rules.
```bash
curl -s "http://localhost:9090/api/v1/alerts"
```
**Result:** After ~35s (next scrape cycle), all four false-positive alerts resolved.

### Step 6 — Added healthcheck to cAdvisor compose to prevent recurrence
**Why:** The race condition (cAdvisor starts before Docker socket is ready) will happen again on host restarts.
```yaml
healthcheck:
  test: ["CMD-SHELL", "wget -qO- http://localhost:8080/metrics | grep -q 'container_last_seen{.*name=' && exit 0 || exit 1"]
  interval: 30s
  timeout: 5s
  retries: 3
  start_period: 15s
```
**Result:** Compose updated. Applied with `docker compose up -d --no-recreate`.

## Root Cause
Race condition on startup: cAdvisor restarted before the Docker daemon's socket was accepting connections. cAdvisor's Docker factory registration has a short timeout; on failure it continues without Docker support — silently degrading to raw cgroup metrics only. This caused all `absent(container_last_seen{name=...})` rules to fire as false positives.

## Resolution / Outcome
- Restarted cAdvisor → Docker factory registered → per-container metrics restored
- Added healthcheck to `docker-compose.yml` that checks for per-container metrics. If cAdvisor starts in degraded mode, Docker marks it unhealthy after 3 failures (90s) and restarts it automatically.

## Follow-up Actions
- [ ] Investigate unrelated `SystemdNotRunning` and `SystemdServiceFailed` alerts
- [ ] Consider `--docker_retry_interval` flag if available in cAdvisor v0.55.x

## Lessons Learned
- `absent(metric{label=...})` alerts fire immediately on any exporter degradation — the underlying service can be healthy while alerts fire
- cAdvisor fails silently when Docker factory registration fails; no `up` metric signals the problem, only the absence of per-container metrics
- Always check cAdvisor logs first when per-container container alerts fire but containers are visibly running
