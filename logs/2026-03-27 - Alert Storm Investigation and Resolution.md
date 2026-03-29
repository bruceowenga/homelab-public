---
date: 2026-03-27
type: incident
status: resolved
tags: [sre, homelab, cadvisor, alerting, memory, docker]
---

> _Scrubbed for public sharing. Replace all `YOUR_*` placeholders with your own values._

# Alert Storm Investigation and Resolution

## Context
Multiple Prometheus alerts fired simultaneously. Investigation and resolution of all alerts in a single session.

Firing alerts at start:
- `FireflyIIICoreDown` (critical)
- `FireflyIIIDBDown` (critical)
- `FireflyIIICronDown` (warning)
- `N8nContainerDown` (critical)
- `MemoryCommitHigh` (warning)
- `MemoryCommitCritical` (critical)
- `Watchdog` (none — intentional heartbeat, expected to always fire)

## Initial State
All Firefly III and n8n containers were actually Up and healthy per `docker ps`. Memory: ~5.2 GB available (44% of 11.5 GB total). The container-down alerts were false positives from a broken cAdvisor.

## Steps Taken

### Step 1 — Query Prometheus API for all firing alerts
**Why:** Get exact alert names, labels, and current values before touching anything.
```bash
curl -s http://localhost:9090/api/v1/alerts | python3 -m json.tool
```
**Result:** Container alerts showed `absent(container_last_seen{name=...})` evaluating to 1. Memory alerts showed `Committed_AS / CommitLimit = 1.154`.

### Step 2 — Verify actual container status
**Why:** Container-down alerts use `absent()` on cAdvisor metrics, not Docker directly. Must confirm whether containers are actually down.
```bash
docker ps -a --format "table {{.Names}}\t{{.Status}}\t{{.RunningFor}}"
```
**Result:** All flagged containers Up and healthy. Confirmed as false positives.

### Step 3 — Query cAdvisor metrics directly
**Why:** The alert expressions require `container_last_seen{name="..."}` — check if cAdvisor is emitting those labels.
```bash
curl -s "http://localhost:YOUR_CADVISOR_PORT/metrics" | grep "container_last_seen"
```
**Result:** Only one series existed: `{id="/"}` — the root cgroup. Zero per-container metrics with `name` labels.

### Step 4 — Inspect cAdvisor logs for Docker factory errors
**Why:** cAdvisor discovers containers via its Docker factory. If that fails, it falls back to raw/systemd factories which only expose the root cgroup.
```bash
docker logs cadvisor 2>&1 | grep -iE "docker|factory|version|register" | grep "I0326"
```
**Result:** Every startup attempt shows:
```
Registration of the docker container factory failed: failed to validate Docker info:
failed to detect Docker info: Get "http://%2Fvar%2Frun%2Fdocker.sock/v1.51/info": context deadline exceeded
```
Docker socket connection times out consistently. Docker factory never registers → no per-container metrics.

### Step 5 — Confirm Docker version
**Why:** Identify whether this is a version incompatibility between cAdvisor and Docker Engine.
```bash
curl -s --unix-socket /var/run/docker.sock http://localhost/version | grep -E "Version|ApiVersion"
```
**Result:** Docker Engine 29.3.1, API v1.54. cAdvisor was `latest` = v0.55.1, which uses a Docker client expecting API v1.51 and times out during socket initialization with Docker 29.x.

### Step 6 — Diagnose memory alert
**Why:** Determine if the commit-ratio alert reflects real allocation risk.
```bash
cat /proc/meminfo | grep -E "CommitLimit|Committed_AS|MemAvailable|MemTotal"
cat /proc/sys/vm/overcommit_memory
```
**Result:**
- Committed_AS = 115.4% of CommitLimit
- **overcommit_memory = 0** (heuristic mode — kernel does NOT enforce CommitLimit)
- MemAvailable = 44% of total — zero actual memory pressure
- Alert was firing based on a ratio that only matters with `overcommit_memory=2`

### Step 7 — Fix cAdvisor: pin to v0.49.2
**Why:** v0.49.2 is the last stable release before the Docker 29.x socket regression.
```bash
# In compose file: change image to gcr.io/cadvisor/cadvisor:v0.49.2
docker pull gcr.io/cadvisor/cadvisor:v0.49.2
cd /path/to/cadvisor && docker compose down && docker compose up -d
```
**Result:** cAdvisor v0.49.2 started healthy. `container_last_seen` with `name` labels flowing within 35 seconds. All container alerts resolved after next Prometheus scrape.

### Step 8 — Fix memory rules: add MemAvailable guard
**Why:** The commit-ratio alert is meaningless with `overcommit_memory=0`. Add a dual condition so it only fires when commit is high AND RAM is genuinely constrained.

**Before:**
```yaml
- alert: MemoryCommitHigh
  expr: node_memory_Committed_AS_bytes / node_memory_CommitLimit_bytes > 0.90
```

**After:**
```yaml
- alert: MemoryCommitHigh
  expr: >
    (node_memory_Committed_AS_bytes / node_memory_CommitLimit_bytes > 0.90)
    and
    (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes < 0.30)
```

Apply with:
```bash
sudo cp /path/to/staging/memory.yml /etc/prometheus/rules/memory.yml
curl -s -X POST http://localhost:9090/-/reload
```

## Root Cause

**False-positive container alerts:** cAdvisor `latest` (v0.55.1) regressed Docker container discovery with Docker Engine 29.x. The Docker factory's HTTP client times out connecting to the Docker socket, causing cAdvisor to fall back to root-cgroup-only metrics. All `absent(container_last_seen{name=...})` alert expressions evaluate to true permanently.

**Memory commit alerts:** Alert thresholds designed for `overcommit_memory=2` (strict enforcement) but system runs `overcommit_memory=0` (heuristic). At 115.4% commit ratio with 44% MemAvailable, no allocation risk exists. Alerts are noise.

## Resolution / Outcome

| Alert | Status | Fix |
|---|---|---|
| `Watchdog` | Firing (intentional) | No action |
| `FireflyIIICoreDown` | Resolved | cAdvisor pinned to v0.49.2 |
| `FireflyIIIDBDown` | Resolved | cAdvisor pinned to v0.49.2 |
| `FireflyIIICronDown` | Resolved | cAdvisor pinned to v0.49.2 |
| `N8nContainerDown` | Resolved | cAdvisor pinned to v0.49.2 |
| `MemoryCommitHigh` | Pending Prometheus reload | memory.yml updated |
| `MemoryCommitCritical` | Pending Prometheus reload | memory.yml updated |

## Follow-up Actions
- [ ] Apply memory rule and reload Prometheus
- [ ] Pin ALL `latest` image tags in compose stacks — `latest` caused this outage
- [ ] Add a `cadvisor_healthy` alert that fires if `container_last_seen` series count drops to 1 (root only) — catches silent cAdvisor Docker factory failures
- [ ] Review other monitoring-stack images (Prometheus, Alertmanager, Loki) for unpinned `latest` tags

## Lessons Learned
- **Never use `latest` for monitoring infrastructure** — a routine pull can silently break metric collection. Pin everything.
- **`absent()` alerts are fragile** — they fire when the exporter fails, not just when the monitored resource is down. The alert is indistinguishable from a real container outage without checking `docker ps`.
- **Check `overcommit_memory` before alerting on CommitLimit** — the ratio only matters in strict mode (2). With mode 0 or 1, `MemAvailable` is the accurate risk indicator.
- **cAdvisor Docker factory failures are silent** — no metric exists for "cAdvisor discovered 0 containers". A count-based alert on `container_last_seen` series would catch this.
