---
date: 2026-03-06
type: setup
status: resolved
tags: [sre, homelab, alerting, prometheus, ghost, host-hygiene]
---

> _Scrubbed for public sharing. Replace all `YOUR_*` placeholders with your own values._

# Host Hygiene and Ghost Blog Alerts Setup

## Context
Continuing from the Ghost Blog SLO investigation. Added two new alert rule files covering Ghost Blog HTTP/DB health and host-level hygiene signals that were missing from the existing `host.yml` coverage.

## Initial State
Existing alert coverage:
- `host.yml`: HighCPU, LowMemory, DiskAlmostFull, ServiceDown, GhostBlogDown, SSHBruteForce
- `slo.yml`: SLO burn rates, SSL expiry, latency (from previous session)
- No coverage for: inode exhaustion, disk fill prediction, swap, system load, NTP, content quality, DB container

## Steps Taken

### Step 1 — Created Ghost Blog HTTP/DB alert rules
**Why:** Ghost can be reachable (probe_success=1) but serving error pages, caught in redirect loops, or serving broken content — none of which were detected.

Calibrated thresholds against live values:
- `probe_http_status_code` = 200
- `probe_http_redirects` = 0
- `probe_http_uncompressed_body_length` = 43,840 bytes (baseline for content drop alert)
- `container_last_seen{name="ghost-blog-db-1"}` confirmed present via cAdvisor

Created `/etc/prometheus/rules/ghost.yml`:

| Alert | Expression | Threshold |
|---|---|---|
| `GhostBlogNon200Response` | status_code > 0 and != 200 | for: 2m |
| `GhostBlogRedirectLoop` | redirects > 3 | for: 5m |
| `GhostBlogContentLengthDrop` | body < 40% of 6h avg, probe passing | for: 5m |
| `GhostBlogDBDown` | time() - container_last_seen > 90s | for: 1m |

### Step 2 — Identified remote-write architecture
**Why:** Needed to write `NodeExporterDown` correctly — checked for active scrape targets but found none.

```bash
curl -s "http://localhost:9090/api/v1/targets" | python3 -c "..."
# → Count: 0 active targets
```
**Result:** Prometheus is running with `--web.enable-remote-write-receiver`. Metrics are pushed in from a remote agent, not scraped locally. Standard `up{job="node"} == 0` alert won't work — must use `absent(node_exporter_build_info)` instead.

### Step 3 — Calibrated host hygiene thresholds
```bash
# Inodes: 25.5M free of 30.5M total → 16% used
# Swap: 6286MB free of 8191MB total → 23% used
# CPU count: 4, load1: 1.86
# NTP: sync_status=1, offset=-5.47ms
# Disk: 199.4GB free of 456.3GB total
```

### Step 4 — Created host hygiene alert rules
Created `/etc/prometheus/rules/hygiene.yml` with 10 alerts:

| Alert | Threshold | Notes |
|---|---|---|
| `NodeExporterDown` | `absent(node_exporter_build_info)` for 3m | Remote-write safe |
| `DiskInodesHigh` | >80% inodes used | warning |
| `DiskInodesCritical` | >90% inodes used | critical |
| `DiskFillPrediction` | predict_linear < 0 in 7d AND <50% free | warning |
| `HighSwapUsage` | >60% swap used for 10m | warning |
| `HighSwapUsageCritical` | >80% swap used for 5m | critical |
| `SystemLoadHigh` | load15 > 2× CPU count for 15m | warning |
| `SystemLoadCritical` | load5 > 3× CPU count for 5m | critical |
| `NTPSyncLost` | node_timex_sync_status == 0 for 5m | warning |
| `ClockSkewHigh` | abs(offset) > 300ms for 5m | warning |

### Step 5 — Deployed and verified
```bash
sudo cp /home/your-username/scripts/ghost.yml /etc/prometheus/rules/ghost.yml
sudo cp /home/your-username/scripts/hygiene.yml /etc/prometheus/rules/hygiene.yml
curl -s -X POST http://localhost:9090/-/reload
```
**Result:** All 14 new rules loaded. All `inactive` on healthy host — correct.

## Root Cause
N/A — gap-filling setup, no incident.

## Resolution / Outcome
Alert rule files now in `/etc/prometheus/rules/`:
- `host.yml` — CPU, memory, disk space, service down, SSH brute force
- `hygiene.yml` — inodes, disk fill prediction, swap, load, NTP (10 rules)
- `ghost.yml` — HTTP quality, redirects, content drop, DB container (4 rules)
- `slo.yml` — SLO burn rates, error budget, SSL expiry, latency (14 rules)

Total: 28+ alert rules across 4 files.

## Follow-up Actions
- [ ] Container-level alerts: OOM killed, crash loop, CPU throttling, memory near limit (requires cAdvisor scrape config verification)
- [ ] Observability stack alerts: Prometheus scrape failures, Alertmanager notification failures
- [ ] Add host hygiene panels to a host overview Grafana dashboard

## Lessons Learned
- In remote-write setups there is no `up` metric per scrape target — use `absent(metric_that_always_exists)` for "exporter down" alerts
- `DiskFillPrediction` needs a guard condition (`< 50% free`) to avoid false positives when disk is near-empty and the 6h trend is noisy
- Always query live metric values before writing thresholds — calibrated alerts fire when you need them, not constantly
