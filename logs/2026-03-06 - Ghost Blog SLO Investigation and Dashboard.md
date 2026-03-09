---
date: 2026-03-06
type: incident
status: resolved
tags: [sre, homelab, ghost, slo, prometheus, grafana, alerting]
---

> _Scrubbed for public sharing. Replace all `YOUR_*` placeholders with your own values._

# Ghost Blog SLO Investigation and Dashboard

## Context
`GhostBlogSLOFastBurn` alert had been firing since 2026-03-04 18:03 UTC. Investigated root cause, fixed the recording rule bug, added comprehensive alerting coverage, and built a full SLO Grafana dashboard.

## Initial State
- `GhostBlogSLOFastBurn` active and routing to `critical-all` (email + Slack + ntfy) every 30 minutes
- Ghost container `ghost-blog-ghost-1` running normally (Up 2 hours)
- MySQL container `ghost-blog-db-1` healthy
- `probe_success{instance="ghost-blog"}` = 1 (probe passing)
- `job:probe_success:rate5m` = 0 (recording rule returning wrong value)

## Steps Taken

### Step 1 — Pulled alert details from Alertmanager API
**Why:** Understand what expression is firing and what labels/annotations it carries.
```bash
curl -s http://localhost:9093/api/v2/alerts | python3 -m json.tool
```
**Result:** Alert confirmed active since Mar 04. `generatorURL` showed the PromQL expression: `(1 - job:probe_success:rate5m) > (14.4 * (1 - 0.995))`

### Step 2 — Queried Prometheus to check probe and recording rule values
**Why:** If probe_success = 1 but the alert is firing, the recording rule must be producing a wrong value.
```bash
curl -s "http://localhost:9090/api/v1/query?query=probe_success{instance=\"ghost-blog\"}"
# → 1 (probe passing)
curl -s "http://localhost:9090/api/v1/query?query=job:probe_success:rate5m"
# → 0 (recording rule returning 0 despite probe passing)
```
**Result:** Confirmed the recording rule was producing 0 while the probe was succeeding — ghost was fine, the alert was a false positive.

### Step 3 — Read the SLO rules file and identified the bug
**Why:** Understand how `job:probe_success:rate5m` was being calculated.
```bash
cat /etc/prometheus/rules/slo.yml
```
**Result:** Recording rule used `rate(probe_success[5m])`. `probe_success` is a **gauge** (0 or 1), not a counter. `rate()` calculates per-second change — on a constant value, this is always 0. So `1 - 0 = 1.0` (100% error rate) triggered the alert even with perfect uptime.

### Step 4 — Fixed recording rule: rate() → avg_over_time()
**Why:** `avg_over_time()` correctly averages a gauge over the window, returning ~1.0 when probe is consistently passing.

Changed `/etc/prometheus/rules/slo.yml`:
- `rate(probe_success[5m])` → `avg_over_time(probe_success[5m])`
- Renamed `job:probe_success:rate5m` → `job:probe_success:avg5m`
- Added multi-window recording rules: avg1h, avg6h, avg24h, avg7d
- Added `job:probe_success:error_budget_consumed` recording rule
- Added new alerts: `GhostBlogSLOFastBurn1h`, `GhostBlogErrorBudgetExhausted`, `GhostBlogSSLExpiringSoon`, `GhostBlogSSLExpiryCritical`, `GhostBlogLatencyHigh`

**Result:** After Prometheus restart and 2-minute `for:` window, `GhostBlogSLOFastBurn` resolved.

### Step 5 — Enabled Prometheus lifecycle API
**Why:** `/etc/prometheus/rules/*.yml` changes were requiring full service restarts. Added `--web.enable-lifecycle` flag so future changes can use `curl -X POST http://localhost:9090/-/reload`.
```bash
sudo cp /home/your-username/scripts/prometheus.service /etc/systemd/system/prometheus.service
sudo systemctl daemon-reload && sudo systemctl restart prometheus
```
**Result:** `curl -s -X POST http://localhost:9090/-/reload` now works. No more restarts needed for rule changes.

### Step 6 — Added Ghost Blog HTTP/DB alert rules
Created `/etc/prometheus/rules/ghost.yml` with 4 new alerts:

| Alert | Expression | Threshold |
|---|---|---|
| `GhostBlogNon200Response` | `probe_http_status_code != 200 and != 0` | 2m |
| `GhostBlogRedirectLoop` | `probe_http_redirects > 3` | 5m |
| `GhostBlogContentLengthDrop` | body < 40% of 6h avg, probe passing | 5m |
| `GhostBlogDBDown` | `time() - container_last_seen{name="ghost-blog-db-1"} > 90` | 1m |

Calibrated `ContentLengthDrop` against live baseline: `probe_http_uncompressed_body_length` = 43,840 bytes. Threshold fires below ~17KB.

### Step 7 — Built Ghost Blog SLO Grafana dashboard
Created `/home/your-username/scripts/ghost-slo-dashboard.json` with 17 panels:

| Row | Content |
|---|---|
| Stats | Status · 30d Availability · Error Budget % · Error Budget Time · SSL Expiry · Response Time |
| Multi-window | 1h · 6h · 24h · 7d availability |
| Burn Rates | 5m · 1h · 6h gauge with threshold markers |
| Error Rate | Error rate over time · HTTP status code history |
| Latency | Response time with 3s SLO line · HTTP phase breakdown |

Outage annotations auto-mark time series panels when `probe_success == 0`.

Imported via Grafana UI: Dashboards → New → Import → Upload JSON.

## Root Cause
The `job:probe_success:rate5m` recording rule incorrectly used `rate()` on a gauge metric. `rate()` calculates per-second delta of a counter — applied to a constant gauge value of 1, it always returns 0. This caused the SLO fast burn expression `(1 - 0) = 1.0` to permanently exceed the `0.072` threshold, firing a critical alert for 2+ days despite zero actual downtime.

## Resolution / Outcome
- `GhostBlogSLOFastBurn` false positive resolved
- Recording rules corrected: `avg_over_time()` used throughout
- 14 total alert rules across `ghost_blog` and `slo_ghost_blog` groups
- Full SLO dashboard live in Grafana (uid: `ghost-blog-slo`)
- Prometheus lifecycle API enabled for hot reloads

## Follow-up Actions
- [ ] Add remaining alert tiers: host hygiene (disk inodes, fill prediction, swap, load), container-level (OOM killed, crash loop, CPU throttling, memory limit), observability stack health
- [ ] Add Ghost blog panels to the SLO dashboard for DB container status
- [ ] Consider adding `probe_http_content_length` trend to existing dashboard

## Lessons Learned
- `rate()` is for counters only — never use it on a gauge. Use `avg_over_time()` for gauges, `increase()` or `rate()` only for monotonically increasing counters
- When an SLO alert fires but the service appears healthy, always check the recording rule expression first before investigating the service
- Always enable `--web.enable-lifecycle` on Prometheus from day one to avoid restart disruption when tuning rules
- Calibrate content-length anomaly thresholds against live baseline values before deploying, not theoretical numbers
