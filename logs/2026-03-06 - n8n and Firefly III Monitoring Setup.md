---
date: 2026-03-06
type: setup
status: resolved
tags: [sre, homelab, prometheus, alerting, n8n, firefly-iii, cadvisor, blackbox]
---

> _Scrubbed for public sharing. Replace all `YOUR_*` placeholders with your own values._

# n8n and Firefly III Monitoring Setup

## Context
Added HTTP probes and alert rules for n8n (workflow automation) and Firefly III (personal finance). Both were running unmonitored — no probe targets, no alert coverage.

## Initial State
- n8n: `n8n-n8n-1` running on port 5678, 275 MB memory, no limits set
- Firefly III: `firefly_iii_core` (port 85), `firefly_iii_db` (PostgreSQL), `firefly_iii_cron` — all healthy
- cAdvisor already scraping all containers via Alloy → Prometheus remote-write
- Blackbox exporter running at localhost:9115 (existing probes: ghost-blog, portainer, and other services)
- No probes or alert rules for n8n or Firefly III

## Steps Taken

### Step 1 — Discovered infrastructure layout
**Why:** Needed to understand how existing probes were configured before adding new ones.

Found that Grafana Alloy (`/etc/alloy/config.alloy`) handles all scraping and remote-writes to Prometheus. The `blackbox_http` block in Alloy config defines all HTTP probe targets.

Confirmed health endpoints:
- n8n: `http://localhost:5678/healthz` → 200
- Firefly III: `http://localhost:85/health` → 200

Baseline memory (from cAdvisor via Prometheus):
- `n8n-n8n-1`: 275 MB (no memory limit)
- `firefly_iii_core`: 42 MB
- `firefly_iii_db`: 16 MB
- `firefly_iii_cron`: 1 MB

### Step 2 — Added HTTP probes to Alloy config
Added two entries to the `blackbox_http` block in `/etc/alloy/config.alloy`:

```alloy
{
  "__address__" = "localhost:9115",
  "__param_target" = "http://localhost:5678/healthz",
  "__param_module" = "http_2xx",
  "instance" = "n8n",
},
{
  "__address__" = "localhost:9115",
  "__param_target" = "http://localhost:85/health",
  "__param_module" = "http_2xx",
  "instance" = "firefly-iii",
},
```

```bash
sudo cp /home/your-username/scripts/alloy-config-updated.alloy /etc/alloy/config.alloy
sudo systemctl reload alloy
```

### Step 3 — Created alert rules
Created `/home/your-username/scripts/n8n-firefly.yml` with 12 alert rules.

| Alert | Expression | Severity |
|---|---|---|
| `N8nDown` | `probe_success{instance="n8n"} == 0` for 2m | critical |
| `N8nContainerDown` | `absent(container_last_seen{name="n8n-n8n-1"})` for 2m | critical |
| `N8nCrashLoop` | `changes(container_start_time_seconds{name="n8n-n8n-1"}[15m]) > 2` for 5m | warning |
| `N8nOOMKilled` | `increase(container_oom_events_total{name="n8n-n8n-1"}[5m]) > 0` | critical |
| `N8nHighMemory` | memory > 800 MB for 10m | warning |
| `N8nHighMemoryCritical` | memory > 1.5 GB for 5m | critical |
| `FireflyIIIDown` | `probe_success{instance="firefly-iii"} == 0` for 2m | critical |
| `FireflyIIICoreDown` | `absent(container_last_seen{name="firefly_iii_core"})` for 2m | critical |
| `FireflyIIIDBDown` | `absent(container_last_seen{name="firefly_iii_db"})` for 1m | critical |
| `FireflyIIICronDown` | `absent(container_last_seen{name="firefly_iii_cron"})` for 5m | warning |
| `FireflyIIICrashLoop` | `changes(container_start_time_seconds{name="firefly_iii_core"}[15m]) > 2` for 5m | warning |
| `FireflyIIIOOMKilled` | `increase(container_oom_events_total{name=~"firefly_iii_core\|firefly_iii_db"}[5m]) > 0` | critical |

```bash
sudo cp /home/your-username/scripts/n8n-firefly.yml /etc/prometheus/rules/n8n-firefly.yml
curl -s -X POST http://localhost:9090/-/reload
```

### Step 4 — Verified
```
probe_success: n8n=1, firefly-iii=1 (both passing)
All 12 rules: inactive (correct on healthy system)
```

## Root Cause
N/A — gap-filling setup, no incident.

## Resolution / Outcome
- `/etc/prometheus/rules/n8n-firefly.yml` — 12 alert rules, all inactive
- Alloy config updated with 2 new HTTP probes
- Alert rule file: `/home/your-username/scripts/n8n-firefly.yml`
- Staging Alloy config: `/home/your-username/scripts/alloy-config-updated.alloy`

## Follow-up Actions
- [ ] Container-level alerts for remaining stacks (OOM, crash loop, CPU throttling)
- [ ] Observability stack health alerts (Prometheus scrape failures, Alertmanager notification failures)

## Lessons Learned
- Always verify health endpoints exist before pointing a probe at the root URL — both n8n (`/healthz`) and Firefly III (`/health`) have dedicated health endpoints that return clean 200s without redirects
- `changes(container_start_time_seconds[15m]) > 2` is the correct crash loop detection for Docker containers — cAdvisor does not expose a restart count metric like Kubernetes does
- `FireflyIIICronDown` is a high-value alert: if the cron container stops, recurring transactions silently stop running with no visible error in the UI
