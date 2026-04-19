---
date: 2026-04-06
type: incident
status: resolved
tags: [sre, homelab, power-cut, alert-storm, docker, restart-policy]
---

> _Scrubbed for public sharing. Replace all `YOUR_*` placeholders with your own values._

# Power Cut Alert Storm Recovery

## Context
Short power cut caused the server to reboot. On startup, 16 alerts fired simultaneously across all categories. Needed to triage, identify root causes, and fix permanently.

## Initial State

16 alerts firing:
- CAdvisorDown, FireflyIIIDBDown, FireflyIIICoreDown, FireflyIIIDown
- N8nContainerDown, N8nDown, GhostBlogDown, GhostBlogNon200Response
- GhostBlogSLOBreach, SystemdServiceFailed, SystemdNotRunning
- SystemLoadCritical, HighCPUCritical, HighCPU, SystemdNotRunning, Watchdog

Load average: 27.23, 35.74, 23.30 on a 4-core machine (very high).

Container states on startup:
- `app-backend` — Exited (255) — restart policy: `no`
- `app-frontend` — Exited (255) — restart policy: `no`
- `app-db` — Exited (255) — restart policy: `no`
- `firefly_iii_core` — unhealthy (still initializing)
- `n8n-n8n-db-1` — shown unhealthy (recovered quickly)
- `cadvisor` — health: starting (just came up)

1 failed systemd unit: `your-scraper.service`

## Steps Taken

### Step 1 — Check all container states and system health
**Why:** Triage what is actually down vs. alerting from startup lag
```bash
docker ps -a --format "table {{.Names}}\t{{.Status}}\t{{.RunningFor}}"
systemctl status alertmanager alertmanager-ntfy-bridge prometheus
uptime && free -h && df -h /
```
**Result:** Monitoring stack (Alertmanager, Prometheus, ntfy bridge) all healthy — came up at boot. Load extremely high. 3 application containers dead. Disk usage normal.

### Step 2 — Identify top CPU consumers
**Why:** Very high load on 4-core machine indicated something saturating CPUs
```bash
ps aux --sort=-%cpu | head -20
```
**Result:** `ollama runner` at 118% CPU (loading LLM model post-reboot), `clamd` (ClamAV) at 13% doing startup database scan. Both are expected post-reboot behavior and will settle.

### Step 3 — Check application containers restart policy
**Why:** Containers in Exited(255) — exit 255 = container killed by system (power cut)
```bash
docker inspect YOUR_CONTAINER --format '{{.Name}}: RestartPolicy={{.HostConfig.RestartPolicy.Name}}'
```
**Result:** All three have `restart: no` — the compose file never had restart policies. Root cause confirmed.

### Step 4 — Fix docker-compose.yml restart policies
**Why:** Permanent fix so containers survive future reboots
```yaml
# Add to each service in docker-compose.yml:
restart: unless-stopped
```
**Result:** File updated.

### Step 5 — Start application containers
**Why:** Get them running again
```bash
docker compose up -d
```
**Result:** First attempt failed — DB health check not yet passing (still initializing). Waited ~9 minutes, re-ran. All 3 containers started successfully.

### Step 6 — Diagnose cron/timer script failure
**Why:** SystemdServiceFailed alert + systemd in degraded state
```bash
systemctl status your-scraper.service
tail -30 /path/to/scraper.log
```
**Result:** Timer fired during boot before PostgreSQL finished starting. Scraper got `FATAL: the database system is starting up`. Classic startup race condition.

### Step 7 — Re-run scraper manually
**Why:** PostgreSQL now ready, timer already fired and failed
```bash
pg_isready -h localhost -p 5432   # confirm DB is accepting connections
/path/to/run_scraper.sh &
```
**Result:** Scraper running successfully. Failed systemd state requires `sudo systemctl reset-failed your-scraper.service` or will auto-clear on next successful timer run.

### Step 8 — Verify self-recovering containers
**Why:** Firefly III and n8n showed unhealthy at start
```bash
docker inspect CONTAINER --format '{{.State.Health.Status}}'
```
**Result:** Both recovered on their own within ~30 minutes (needed time to fully initialize).

### Step 9 — Check web services
**Why:** Blog and service-down alerts firing
```bash
curl -s -o /dev/null -w "%{http_code}" http://localhost:PORT
systemctl is-active cloudflared
```
**Result:** Services up locally, Cloudflare tunnel active. Alerts from startup lag / tunnel re-establishing.

## Root Cause

Multiple independent root causes from the power cut:

1. **Primary**: Application compose file missing `restart: unless-stopped` — containers didn't survive reboot.
2. **Secondary**: Timer-based scraper fired before database finished initializing (startup race condition).
3. **Systemic**: High load on startup is expected — LLM model reload, AV database scan, 50+ Docker containers starting simultaneously. Not a bug.
4. **Transient**: Cascade alerts from startup lag — all self-resolved within 30-45 min.

## Resolution / Outcome

- **Application containers**: `restart: unless-stopped` added, all running.
- **Scraper**: Running successfully. Failed state clears on next successful timer run.
- **Other containers**: Self-recovered — no action needed.
- **Load/CPU**: Dropped from 27 to 7-9 as startup processes settled.
- **Alerts at end of session**: Down from 16 → 6 (Watchdog, HighCPU warning, SLO breach — all self-resolving).

## Follow-up Actions

- [ ] Run `sudo systemctl reset-failed your-scraper.service` to immediately clear systemd alerts
- [ ] Add wait-for-postgres logic to scraper startup script (this race condition recurred):
  ```bash
  # Add to run_scraper.sh before running the script:
  until pg_isready -h localhost -p 5432 -q; do
    echo "Waiting for PostgreSQL..."
    sleep 2
  done
  ```
- [ ] Audit ALL compose files for missing `restart: unless-stopped`:
  ```bash
  grep -rL "restart:" /path/to/compose-files/
  ```
- [ ] Consider raising `for:` duration on HighCPU/SystemLoad alerts from 2min to 5min to avoid false pages on reboot

## Lessons Learned

- Power cuts expose every container with `restart: no`. A one-time audit of all compose files prevents this class of alert storm entirely.
- Startup race conditions between timer jobs and databases are a recurring failure mode. Adding a wait loop is a 3-line fix.
- High load on reboot is normal for machines running LLMs + AV — factor this into alert `for:` durations.
- Cascade alerts (16 firing) can look catastrophic but most resolve on their own. Triage by checking actual service status, not alert count.
