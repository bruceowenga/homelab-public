---
date: 2026-03-18
type: incident
status: resolved
tags: [sre, homelab, systemd, postgres, alerting]
---

> _Scrubbed for public sharing. Replace all `YOUR_*` placeholders with your own values._

# SystemdDegraded — Scraper Startup Race Condition

## Context
Two alerts firing after resolving a separate cAdvisor incident:
- `SystemdNotRunning` (critical) — systemd reporting degraded state
- `SystemdServiceFailed` (warning) — a oneshot scraper service in failed state

## Initial State
- `systemctl is-system-running` → `degraded`
- `systemctl --failed` → one scraper service listed as failed
- Service had failed twice on the current boot

## Steps Taken

### Step 1 — Identified the failing unit
```bash
systemctl --failed
```
**Result:** One oneshot scraper service listed as failed.

### Step 2 — Read scraper log for the actual error
**Why:** The script redirects output to a log file; systemd journal only shows exit code.
```bash
tail -30 /home/your-username/your-project/scraper.log
```
**Result:**
```
ERROR: connection to server at "localhost" (127.0.0.1), port 5432 failed:
  FATAL: the database system is starting up
```
The scraper connected to Postgres before it finished initializing — a boot-time race condition.

### Step 3 — Confirmed it's a boot-time race, not an ongoing bug
Reviewed journalctl history: all scheduled runs (6-hourly) completed successfully. Only the runs immediately after the reboot failed (runtime ~7s vs normal ~48s — failed fast on DB connection error).

### Step 4 — Identified Postgres as a local systemd service
```bash
ss -tlnp | grep 5432
systemctl list-units --type=service | grep -i postgres
```
**Result:** `postgresql@16-main.service` owns port 5432.

### Step 5 — Resolution
```bash
# 1. Clear the failed state — resolves both alerts immediately
sudo systemctl reset-failed YOUR_SCRAPER.service

# 2. Edit service to wait for Postgres on boot
sudo systemctl edit --full YOUR_SCRAPER.service
# Add to [Unit] section:
# After=network.target postgresql@16-main.service

# 3. Reload
sudo systemctl daemon-reload
```

## Root Cause
The scraper timer fires on boot without any dependency on `postgresql@16-main.service`. PostgreSQL takes 60–90 seconds to finish crash recovery and accept connections. Adding `After=postgresql@16-main.service` makes systemd hold the service until Postgres is ready.

## Resolution / Outcome
- Immediate: `systemctl reset-failed` clears degraded state and resolves both alerts
- Permanent: `After=postgresql@16-main.service` in the `[Unit]` section prevents recurrence on next boot

## Follow-up Actions
- [ ] Apply the `After=` fix and verify on next reboot

## Lessons Learned
- `SystemdNotRunning` fires whenever *any* unit is in failed state — a failed oneshot timer puts the whole system into degraded
- Oneshot timer-triggered services need explicit `After=` dependencies for databases they connect to
- The application log had the real error; systemd journal only showed exit code 1
