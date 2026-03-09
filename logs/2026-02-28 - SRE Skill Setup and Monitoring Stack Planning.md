---
date: 2026-02-28
type: setup
status: resolved
tags: [sre, homelab, monitoring, prometheus, grafana, loki, docker]
---

# SRE Skill Setup and Monitoring Stack Planning

## Context
Initial setup session to establish production-grade SRE habits for the homelab. Created a reusable SRE skill for Claude Code and planned the observability stack rollout.

## Initial State
- No centralised monitoring in place
- Docker containers running various self-hosted apps behind Cloudflare Tunnels
- No alerting configured
- No log aggregation
- Reactive-only approach to incidents

## Steps Taken

### Step 1 — Created SRE Skill for Claude Code
**Why:** Needed a persistent, structured advisor for incident response and monitoring decisions that doesn't require re-explaining the infrastructure context each time.

**Files created:**
```
~/.claude/skills/sre-homelab/SKILL.md
~/.claude/skills/sre-homelab/references/monitoring-setup.md
~/.claude/skills/sre-homelab/references/disk-runbook.md
~/.claude/skills/sre-homelab/references/container-down-runbook.md
~/.claude/skills/sre-homelab/references/memory-runbook.md
```

**Result:** Skill registers automatically in Claude Code. Triggers on keywords: monitoring, alerting, disk space, container down, OOM, SLO.

### Step 2 — Defined Observability Stack Architecture
**Why:** Needed to choose self-hostable tools that fit a solo operator workflow without enterprise overhead.

**Stack selected:**
- Prometheus — metrics collection and alerting rules
- Grafana — dashboards (import IDs: 1860, 893, 7587, 13639)
- Alertmanager — alert routing with Slack + ntfy for mobile push
- Node Exporter — host-level metrics (CPU, memory, disk, load)
- cAdvisor — container-level metrics
- Blackbox Exporter — HTTP uptime probes for services behind Cloudflare Tunnels
- Loki + Promtail — log aggregation with 31-day retention

**Result:** Full docker-compose.yml stack with configs written to `references/monitoring-setup.md`.

### Step 3 — Established Alert Thresholds
**Why:** Needed production-grade thresholds calibrated for solo operator — avoid alert fatigue while catching real issues.

**Key thresholds set:**

| Metric | Warning | Critical |
|--------|---------|----------|
| CPU | >85% for 5min | >95% for 2min |
| Memory | >80% | >90% |
| Disk | >75% | >90% |
| HTTP probe | — | Any failure for 2min |
| Container restarts | >3 in 15min | — |

**Alertmanager routing:** Warnings repeat every 4h. Criticals repeat every 30min. Critical alerts get a separate Slack channel + ntfy mobile push.

**Result:** Alert rule YAML written and ready to deploy at `/opt/monitoring/prometheus/rules/alerts.yml`.

### Step 4 — Defined Deployment Priority Order
**Why:** Starting with dashboards before exporters is a common mistake — you need metrics flowing before visualising them.

**Correct order:**
1. Node Exporter on every host (Day 1)
2. cAdvisor for container metrics (Day 1)
3. Prometheus + Grafana + Alertmanager compose stack (Day 1-2)
4. Blackbox Exporter for service uptime (Day 2)
5. Loki + Promtail for logs (Week 1)
6. Alert rules + Alertmanager notifications (Week 1)

**Result:** Documented in skill's § Getting Started First section.

## Root Cause
N/A — this was a proactive setup session, not an incident.

## Resolution / Outcome
- SRE skill installed and operational at `~/.claude/skills/sre-homelab/`
- Full observability stack config ready to deploy at `/opt/monitoring/`
- Alert thresholds defined with rationale documented
- Incident runbooks available for: disk space, container failures, high memory
- Session logging configured as a standing rule in the skill

## Follow-up Actions
- [ ] Deploy Node Exporter on all servers
- [ ] Deploy cAdvisor on all servers
- [ ] Stand up the Prometheus + Grafana compose stack at `/opt/monitoring/`
- [ ] Import Grafana dashboards: 1860, 893, 7587
- [ ] Configure Alertmanager with Slack webhook
- [ ] Set up ntfy topic for mobile push on critical alerts
- [ ] Add Blackbox probe targets for all Cloudflare Tunnel services
- [ ] Deploy Loki + Promtail for log aggregation
- [ ] Add `/etc/cron.d/sre-maintenance` to all servers for daily Docker prune + journal vacuum
- [ ] Set `restart: unless-stopped` and health checks on all production containers

## Lessons Learned
- Alertmanager's `inhibit_rules` is critical for solo operators — prevents a host outage from generating 10 separate alerts for each metric
- The `repeat_interval` distinction between warnings (4h) and criticals (30min) prevents fatigue while keeping criticals visible
- `predict_linear` PromQL query for disk fill prediction is more useful than a static threshold — gives days-of-runway rather than just current %
