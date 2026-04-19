> _Scrubbed for public sharing. Replace all `YOUR_*` placeholders with your own values._

---
date: 2026-04-02
type: maintenance
status: resolved
tags: [sre, homelab, alerting, prometheus, mailcow, ntfy, containers]
---

# Alert Coverage Gap Analysis and New Rules

## Context
Routine review of all existing Prometheus alert rules to identify gaps. Compared running containers (from `docker ps`) against existing rule files to find services with no coverage.

## Initial State
Existing rule files:
- `host.yml` — CPU (warning only), disk, service probes (termix, it-tools, portainer, ghost, SSH brute force)
- `hygiene.yml` — node exporter, inodes, disk fill prediction, swap, load, NTP/clock, backing service exporters
- `ghost.yml` — HTTP quality, redirect loop, content length drop, DB container
- `slo.yml` — Ghost SLO burn rates, error budget, SSL expiry (Ghost only), latency
- `n8n-firefly.yml` — n8n and Firefly III with probe + container + crash loop + OOM + memory alerts
- `systemd.yml` — systemd state, failed services, Prometheus/Alertmanager/Alloy/Blackbox/Loki/code-server
- `claude-code.yml` — exporter health, inactivity, usage anomaly, Opus token burn
- `memory.yml` — memory warning/critical, commit pressure, slab cache

## Gaps Identified

### Critical gaps
1. **Notification container** — push notification channel has zero coverage; if the ntfy container dies, Alertmanager webhooks appear to succeed but notifications are never delivered
2. **cAdvisor container** — if cAdvisor goes down, `container_last_seen`, OOM events, and all container memory metrics disappear; all container-level alerts silently stop firing
3. **Notification bridge not running** — `SystemdServiceFailed` only fires in `failed` state; the bridge could be stopped (`inactive`) and no alert would trigger
4. **CPU Critical tier missing** — only a warning at 85%/10m; no critical threshold

### Medium gaps
5. **Mail server stack** (15+ containers) with zero alerting — nginx, postfix, dovecot, mysql are the critical path for mail delivery
6. **SSL expiry for non-Ghost services** — other probed services have no cert expiry alerts
7. **Filesystem read-only** — disk I/O errors can silently remount the root FS read-only; writes fail with no alert

### Minor gaps
8. **Network interface errors** — no NIC error rate monitoring
9. **Other app containers** — several running services with no coverage
10. **General container restart catch-all** — services not covered by specific rules have no restart rate alert

## Steps Taken

### Step 1 — Inventoried running containers
**Why:** Need ground truth of what's actually running vs. what's monitored
```bash
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```
**Result:** 35+ containers running including full mail stack, notification container, cAdvisor — none with dedicated alert rules.

### Step 2 — Queried Prometheus for known instances and container name labels
**Why:** Confirm which metrics are available and what the exact container `name` label values are
```bash
curl -s 'http://localhost:9090/api/v1/label/instance/values'
curl -s 'http://localhost:9090/api/v1/label/name/values'
```
**Result:** Confirmed all container names present in cAdvisor metrics.

### Step 3 — Wrote new/updated rule files to staging
**Why:** `/etc/prometheus/rules/` is root-owned; stage in a user-writable path first
- `host.yml` — added `HighCPUCritical` (>95%, 2m, critical)
- `hygiene.yml` — added `FilesystemReadOnly` and `NetworkInterfaceErrors` (primary NIC)
- `systemd.yml` — added explicit active check for notification bridge (not relying on SystemdServiceFailed)
- `containers.yml` (new) — cAdvisor down, ntfy down, mail server core containers, app containers, general restart catch-all
- `ssl.yml` (new) — generic SSL expiry warning (<14d) and critical (<7d) for all probed instances except the one with dedicated SSL rules

### Step 4 — Applied with sudo
```bash
sudo bash /home/your-username/scripts/apply-prometheus-rules.sh
```
**Result:** Rules validated with `promtool check rules`, Prometheus reloaded via POST /-/reload.

## Root Cause
N/A — proactive review, not incident-triggered.

## Resolution / Outcome
Added 17 new alert rules across 5 files:
- 1 new alert in `host.yml`
- 2 new alerts in `hygiene.yml`
- 1 new alert in `systemd.yml`
- 12 new alerts in `containers.yml` (new file)
- 2 new alerts in `ssl.yml` (new file)

## Follow-up Actions
- [ ] Add HTTP probe targets for mail server webmail/admin URL to scrape config
- [ ] Add HTTP probe targets for other running app containers
- [ ] Consider adding a Postfix queue depth exporter for deeper mail monitoring
- [ ] Review SSL expiry alert thresholds after first firing (CDN-managed certs may auto-renew and never hit 14d)

## Lessons Learned
- `container_last_seen` is a reliable alerting primitive for containers without HTTP health endpoints, but **requires cAdvisor to be working** — the CAdvisorDown alert is therefore the most important new alert added.
- The ntfy/notification pipeline has a failure mode where Alertmanager thinks it succeeded (bridge received the webhook) but the message was never delivered — the bridge service needs an explicit active-state check, not just a crash-detection check.
- Periodically running `docker ps` alongside your alert rule files and doing a simple diff is a fast way to find unmonitored services.
