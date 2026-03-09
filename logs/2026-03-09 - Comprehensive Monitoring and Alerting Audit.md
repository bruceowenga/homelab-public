> _Scrubbed for public sharing. Replace all `YOUR_*` placeholders with your own values._

---
date: 2026-03-09
type: maintenance
status: resolved
tags: [sre, homelab, monitoring, alerting, audit, prometheus, alertmanager]
---

# Comprehensive Monitoring and Alerting Audit

## Context
Proactive audit of the full monitoring stack and alerting configuration. No incident triggered.

## Initial State
All core services active:
- `prometheus.service` — active, running since 2026-03-06
- `alertmanager.service` — active, running since 2026-03-06
- `alertmanager-ntfy-bridge.service` — active, running since 2026-03-09
- `alloy.service` — active, running since 2026-03-06
- `blackbox_exporter.service` — active, running since 2026-03-06

Active alerts: Watchdog only (expected). 44 alert rules loaded across 8 files. All others inactive.

## Steps Taken

### Step 1 — Read all alert rule files
**Why:** Enumerate every rule, find logic bugs, missing coverage, and threshold issues.

Files reviewed:
- `host.yml` — Watchdog, HighCPU, DiskAlmostFull, ServiceDown, GhostBlogDown, SSHBruteForce
- `hygiene.yml` — NodeExporterDown, inodes, DiskFillPrediction, swap, load, NTP, MemoryCommitWarning
- `ghost.yml` — Non200, redirect loop, content length drop, DB down
- `slo.yml` — Recording rules + SLO breach alerts + SSL expiry + latency
- `memory.yml` — MemoryWarning, MemoryCritical, MemoryCommitHigh, MemoryCommitCritical, SlabCacheHigh
- `systemd.yml` — SystemdNotRunning, SystemdServiceFailed, PrometheusDown, AlertmanagerDown, AlloyDown, BlackboxExporterDown, ClaudeCodeExporterServiceDown, CodeServerDown
- `n8n-firefly.yml` — n8n and Firefly III complete coverage
- `claude-code.yml` — Exporter health + usage anomaly alerts

**Result:** 44 alert rules confirmed via Prometheus API.

### Step 2 — Read Alertmanager config
**Why:** Verify routing, receivers, inhibit rules, and notification channels.

Route tree:
- Watchdog → `null` (silenced correctly)
- `severity: critical` → `critical-all` (email + Slack + ntfy, repeat 30m)
- `category: security` → `security-all` (email + Slack + ntfy, no resolved, repeat 30m)
- default → `default-all` (email + Slack + ntfy, repeat 4h)

**Result:** Found routing bug (SSHBruteForce) and dead inhibit rules.

### Step 3 — Check secrets file permissions
**Why:** Verify credentials are properly protected.

```bash
ls -la /home/your-username/scripts/bridge-secrets.env
ls -la /home/your-username/scripts/alertmanager-secrets.env
```
**Result:** Both files were 664 (world-readable). Security issue — fix with `chmod 600`.

Live config secrets correctly protected (640, root:alertmanager group).

Staging alertmanager.yml contained plaintext SMTP password and Slack webhook with no special permissions.

### Step 4 — Audit Alloy scrape targets vs alert coverage
**Why:** Identify scraped targets with no corresponding alert rules.

Scraped targets:
- node_exporter (9100) ✓ alerted
- cAdvisor (9094) ✓ used by container alerts
- postgresql (9187) — no down alerts
- redis (9121) — no down alerts
- apache (9117) — no down alerts
- mysql (9104) — no down alerts
- blackbox probes: your-blog, your-automation-tool, your-iii, your-tools-app, portainer, termix
- ollama custom (9500) — no alert rules
- process_exporter (9256)

**Result:** Several scraped targets have no corresponding down/absent alerts.

### Step 5 — Verify Prometheus rules state via API
```bash
curl -s http://localhost:9090/api/v1/rules
```
**Result:** All 44 rules confirmed loaded. 8 groups. All inactive except Watchdog.

## Root Cause
N/A — proactive audit.

## Resolution / Outcome
Audit complete. 15 findings across 4 priority levels.

### P0 — Security
1. **Secrets files world-readable**: Working copies of secrets env files had 664 permissions. Fix: `chmod 600`.
2. **Staging config has plaintext secrets**: SMTP password and webhook URL in an unprotected staging config file.

### P1 — Bugs (alerts not working as intended)

**3. `ServiceDown` never fires**

```yaml
# host.yml
expr: up == 0
```
Prometheus is in **remote-write-receiver** mode — all metrics are pushed in by Alloy, so Prometheus never emits `up` metrics. This alert is dead. Use `absent()` or `node_systemd_unit_state` checks instead (which the systemd.yml rules correctly do).

**4. Security alert hits wrong receiver due to route ordering**

```yaml
routes:
  - match: { severity: critical }   # matches SSHBruteForce first
    receiver: 'critical-all'        # sends_resolved: true — wrong for security alerts
  - match: { category: security }   # never reached
    receiver: 'security-all'        # send_resolved: false — the intended behavior
```

Fix: Add `continue: true` to the critical route so the security route also matches:
```yaml
routes:
  - match: { severity: critical }
    receiver: 'critical-all'
    continue: true                  # ← add this
    repeat_interval: 30m
  - match: { category: security }
    receiver: 'security-all'
    repeat_interval: 30m
```

**5. Dead inhibit rules**

```yaml
inhibit_rules:
  - source_match: { alertname: 'HostDown' }       # doesn't exist
  - source_match: { alertname: 'PostgreSQLDown' }  # doesn't exist
```
Remove both. Neither alert name exists in any rule file.

**6. `DiskAlmostFull` fires on Docker overlay/tmpfs mounts**

```yaml
# Missing fstype filter — matches all filesystems
expr: (node_filesystem_size_bytes - node_filesystem_free_bytes) / node_filesystem_size_bytes * 100 > 85
```

Fix:
```yaml
expr: >
  (node_filesystem_size_bytes{fstype!~"tmpfs|overlay|squashfs|devtmpfs"}
   - node_filesystem_free_bytes{fstype!~"tmpfs|overlay|squashfs|devtmpfs"})
  / node_filesystem_size_bytes{fstype!~"tmpfs|overlay|squashfs|devtmpfs"} * 100 > 85
```

### P2 — Coverage Gaps

**7. Services probed by blackbox but not alerted**

Blackbox generates `probe_success` for several services but no alert rules consume it. Add:
```yaml
- alert: ServiceProbeDown
  expr: probe_success{instance=~"your-service-a|your-service-b|your-service-c"} == 0
  for: 3m
  labels:
    severity: warning
  annotations:
    summary: "{{ $labels.instance }} is not responding to HTTP probe"
```

**8. No Loki down alert**

Log-based alerts (SSH brute force detection) depend on Loki being up. If Loki dies, the metric stops updating silently — no alert fires.

```yaml
- alert: LokiDown
  expr: absent(loki_build_info)
  for: 5m
  labels:
    severity: critical
  annotations:
    summary: "Loki is down — log-based alerts are blind"
    description: "SSH brute force detection and all log-derived alerts are no longer functioning."
```

**9. No critical disk threshold**

Only 85% warning exists (`DiskAlmostFull`). No alert fires at 90-92%+ which is the actual danger zone where writes start failing.

```yaml
- alert: DiskCritical
  expr: >
    (node_filesystem_size_bytes{fstype!~"tmpfs|overlay|squashfs|devtmpfs"}
     - node_filesystem_free_bytes{fstype!~"tmpfs|overlay|squashfs|devtmpfs"})
    / node_filesystem_size_bytes{fstype!~"tmpfs|overlay|squashfs|devtmpfs"} * 100 > 92
  for: 2m
  labels:
    severity: critical
  annotations:
    summary: "Disk {{ $labels.mountpoint }} above 92% on {{ $labels.instance }}"
```

**10. Exporter scrape targets with no health alerts**

PostgreSQL, Redis, Apache, MySQL exporters are all scraped. If any exporter is down, Alloy fails the scrape silently. No alert fires. Apply `absent()` pattern for each deployed exporter.

### P3 — Improvements

**11. `info` severity hits the full notification pipeline**

Low-priority informational alerts (activity staleness, token budget thresholds) fall through to the default receiver which emails you. Add a dedicated receiver:
```yaml
- name: 'info-ntfy-only'
  webhook_configs:
    - url: 'http://127.0.0.1:5001'
      send_resolved: false

# Route:
- match: { severity: info }
  receiver: 'info-ntfy-only'
```

**12. Memory commit double-alerting**

`hygiene.yml` has `MemoryCommitWarning` (>80%). `memory.yml` has `MemoryCommitHigh` (>90%) and `MemoryCommitCritical` (>95%). At the 80-90% range, two separate alerts fire simultaneously for the same condition. Remove `MemoryCommitWarning` from `hygiene.yml`.

**13. Exporter double-alerts**

Two alerts for the same exporter failure:
- `ClaudeCodeExporterDown` in `claude-code.yml` — uses `absent(metric)`, fires after 3m
- `ClaudeCodeExporterServiceDown` in `systemd.yml` — uses systemd state, fires after 3m

Both fire within seconds of each other. Add an inhibit rule or remove the absent-metric version.

**14. Prometheus listening on all interfaces**

```
--web.listen-address=0.0.0.0:9090
```
Verify firewall blocks external access to port 9090:
```bash
sudo ufw status | grep 9090
```
If no rule blocks it, add one or restrict to 127.0.0.1:9090.

**15. n8n has no container memory limit**

The n8n alert annotations note "no limit set." Without a memory limit, n8n can consume all host RAM and trigger host-level OOM that kills other containers. Set a limit in the n8n compose service:
```yaml
services:
  n8n:
    mem_limit: 2g
```

## Follow-up Actions
- [ ] `chmod 600` on working-copy secrets files
- [ ] Protect or restructure staging alertmanager.yml secrets
- [ ] Add `continue: true` to critical route in alertmanager.yml
- [ ] Delete dead inhibit rules
- [ ] Add fstype filter to DiskAlmostFull
- [ ] Add DiskCritical alert at 92%
- [ ] Add ServiceProbeDown for unmonitored blackbox targets
- [ ] Add LokiDown alert
- [ ] Add `info-ntfy-only` receiver + route in alertmanager
- [ ] Remove MemoryCommitWarning from hygiene.yml
- [ ] Add inhibit rule for Claude exporter double-alerts
- [ ] Verify UFW on port 9090
- [ ] Set mem_limit on n8n container

## Lessons Learned
- Alertmanager route ordering matters: when an alert matches multiple conditions, only the first matching route fires unless `continue: true` is set.
- Prometheus remote-write mode invalidates any `up == 0` based alerts — always use `absent()` or systemd state checks.
- Scrape target inventory should be cross-checked against alert rules periodically — it's easy to scrape a target and add no alert rules for it.
- Working copies / staging files for configs that contain secrets need the same permission hardening as the deployed files.
