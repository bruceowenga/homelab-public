---
date: 2026-03-06
type: setup
status: resolved
tags: [sre, homelab, prometheus, alerting, memory, systemd, code-server]
---

> _Scrubbed for public sharing. Replace all `YOUR_*` placeholders with your own values._

# Memory and Systemd Alerts Setup

## Context
Added tiered memory alerts and systemd service health monitoring. During deployment, discovered and fixed a long-running code-server port conflict that had kept code-server@your-username.service in failed state since 2026-03-04.

## Initial State
- `host.yml` had `LowMemory` alert at <10% available — only a single critical threshold, no warning tier
- No systemd unit health monitoring
- `code-server@your-username.service` had been in failed state for ~2 days (undetected until now)
- Memory: 11.5 GB total, 46% used, Committed_AS at 92.5% of CommitLimit

## Steps Taken

### Step 1 — Audited existing memory coverage and available metrics
Confirmed `node_memory_*` metrics available via node exporter. Key findings:
- `node_memory_MemAvailable_bytes` / `node_memory_MemTotal_bytes` = 53.9% free (healthy)
- `node_memory_Committed_AS_bytes` / `node_memory_CommitLimit_bytes` = 92.5% — already in warning zone
- `node_memory_SUnreclaim_bytes` = 183 MB (well below threshold)

### Step 2 — Created memory.yml
Created `/home/your-username/scripts/memory.yml` with 5 alerts:

| Alert | Threshold | Severity |
|---|---|---|
| `MemoryWarning` | Available < 25% for 5m | warning |
| `MemoryCritical` | Available < 10% for 2m | critical |
| `MemoryCommitHigh` | Committed_AS > 90% of CommitLimit for 10m | warning |
| `MemoryCommitCritical` | Committed_AS > 95% of CommitLimit for 5m | critical |
| `SlabCacheHigh` | SUnreclaim > 1 GB for 15m | warning |

Removed duplicate `LowMemory` from `host.yml` — `MemoryCritical` replaces it with better annotations and a consistent 2m `for:` duration.

### Step 3 — Audited systemd metrics
`node_systemd_unit_state` available with full state tracking. Confirmed:
- `code-server@your-username.service` — **failed** (had been failed since 2026-03-04)
- `code-server.service` — active (root cause of the conflict)
- All infra services active: prometheus, alertmanager, alloy, blackbox_exporter, claude-code-exporter

### Step 4 — Created systemd.yml
Created `/home/your-username/scripts/systemd.yml` with 8 alerts:

| Alert | Expression | Severity |
|---|---|---|
| `SystemdNotRunning` | `node_systemd_system_running != 1` | critical |
| `SystemdServiceFailed` | Any `*.service` in failed state | warning |
| `PrometheusDown` | prometheus.service not active | critical |
| `AlertmanagerDown` | alertmanager.service not active | critical |
| `AlloyDown` | alloy.service not active | critical |
| `BlackboxExporterDown` | blackbox_exporter.service not active | critical |
| `ClaudeCodeExporterServiceDown` | claude-code-exporter.service not active | warning |
| `CodeServerDown` | code-server@your-username.service not active | critical |

### Step 5 — Deployed and found CodeServerDown firing
```bash
sudo cp /home/your-username/scripts/memory.yml /etc/prometheus/rules/memory.yml
sudo cp /home/your-username/scripts/systemd.yml /etc/prometheus/rules/systemd.yml
sudo cp /home/your-username/scripts/host.yml /etc/prometheus/rules/host.yml
curl -s -X POST http://localhost:9090/-/reload
```

`CodeServerDown` and `MemoryCommitHigh` fired immediately — both legitimate.

### Step 6 — Diagnosed and fixed code-server port conflict
```bash
journalctl -u code-server@your-username -n 50
# → error listen EADDRINUSE: address already in use YOUR_SERVER_IP:8443
```

```bash
ss -tlnp | grep 8443
# → users:(("node",pid=1496,...))

ps -p 1496
# → /usr/lib/code-server/lib/node — owned by code-server.service (PID 986, running since Mar 04)
```

**Root cause:** Two code-server service units both configured to bind port 8443:
- `code-server.service` — plain unit at `/etc/systemd/system/code-server.service`, had been running since Mar 04 holding the port
- `code-server@your-username.service` — templated user unit, the intended one, kept crash-looping because the port was taken

**Fix:**
```bash
sudo systemctl stop code-server.service
sudo systemctl disable code-server.service
sudo systemctl start code-server@your-username.service
```

**Result:** `code-server@your-username.service` active (running), memory 974 MB.

## Root Cause
`code-server.service` (a plain non-templated unit) had been silently running alongside `code-server@your-username.service` since at least March 4th, holding port 8443. The `@your-username` instance kept failing on start. The conflict was invisible until the `CodeServerDown` alert fired during this setup session — the alert found an issue that had been undetected for nearly 2 days.

## Resolution / Outcome
- `/etc/prometheus/rules/memory.yml` — 5 alerts (MemoryWarning fires at 25%, MemoryCommitHigh already firing at 92.5%)
- `/etc/prometheus/rules/systemd.yml` — 8 alerts, all inactive except CodeServerDown (now resolved)
- `host.yml` updated — `LowMemory` removed, replaced by `memory.yml`
- `code-server@your-username.service` running correctly, `code-server.service` disabled

## Follow-up Actions
- [ ] Monitor `MemoryCommitHigh` — currently at 92.5%. If it stays high, investigate which processes are over-allocating virtual memory
- [ ] Container-level alerts: OOM killed, crash loop, CPU throttling for remaining stacks
- [ ] Observability stack health alerts: Prometheus scrape failures, Alertmanager notification failures

## Lessons Learned
- Alerting on systemd unit state catches silent failures that operational checks miss — code-server had been broken for 2 days with no visible error
- `EADDRINUSE` in code-server logs points immediately to a port conflict — always check `ss -tlnp | grep <port>` and then `systemctl status <pid>` to identify the owner
- When two systemd units serve the same purpose, the plain unit silently wins by starting first — disable the one you don't want rather than relying on start order
- `MemoryCommitHigh` is a more actionable signal than `LowMemory` alone — a process can exhaust commit headroom before physical memory visibly drops
