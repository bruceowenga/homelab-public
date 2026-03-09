# homelab-public

Public logs and notes from running a self-hosted homelab. Everything here is scrubbed of personal details — IPs, domains, credentials, and usernames are replaced with `YOUR_*` placeholders.

## What this is

A running record of how I set up, operate, and troubleshoot my homelab. Logs cover real incidents, setup sessions, and maintenance work — written as they happened, not cleaned up after the fact.

The goal is to document the decisions and commands that actually worked, so both future-me and anyone running a similar setup can follow along.

## Stack

- **OS:** Ubuntu 24.04.4 LTS x86_64
- **Kernel:** 6.8.0-101-generic
- **Workloads:** Docker containers behind Cloudflare Tunnels
- **Metrics:** Prometheus + Grafana Alloy (remote-write)
- **Dashboards:** Grafana
- **Alerting:** Alertmanager → Slack + email (Mailgun) + push notifications (ntfy)
- **Logs:** Loki + Grafana Alloy
- **Exporters:** Node Exporter, cAdvisor, Blackbox Exporter, Process Exporter, mysqld_exporter, postgres_exporter, redis_exporter, apache_exporter

## Services monitored

- Ghost blog (HTTP probes, SLO, SSL, DB health)
- n8n (HTTP probe, container health, OOM detection)
- Firefly III (HTTP probe, app + DB + cron containers)
- Portainer, IT Tools, Termix (HTTP probes)
- Host-level: CPU, memory, disk, inodes, swap, load, NTP, systemd units

## Logs

All logs follow this format:

```
YYYY-MM-DD - <Descriptive Title>.md
```

| Type | Description |
|------|-------------|
| `setup` | First-time configuration of a tool or service |
| `incident` | Something broke and had to be fixed |
| `investigation` | Digging into unexpected behaviour that may or may not be a problem |
| `maintenance` | Planned work: audits, upgrades, tuning |

### Index

| Date | Title | Type |
|------|-------|------|
| 2026-02-28 | SRE Skill Setup and Monitoring Stack Planning | setup |
| 2026-03-06 | Claude Code Prometheus Monitoring Setup | setup |
| 2026-03-06 | Ghost Blog SLO Investigation and Dashboard | incident |
| 2026-03-06 | Host Hygiene and Ghost Blog Alerts Setup | setup |
| 2026-03-06 | Memory and Systemd Alerts Setup | setup |
| 2026-03-06 | n8n and Firefly III Monitoring Setup | setup |
| 2026-03-06 | Slack and ntfy Alerting Setup | setup |
| 2026-03-09 | MemoryCommitCritical Alert Investigation | investigation |
| 2026-03-09 | MemoryCommitHigh Alert Investigation | investigation |
| 2026-03-09 | Comprehensive Monitoring and Alerting Audit | maintenance |

## Using these logs

Each log documents the exact commands run and what they produced. To adapt a log to your own setup:

1. Replace every `YOUR_*` placeholder with your actual value — the placeholder name tells you what it is (e.g. `YOUR_NTFY_TOKEN`, `YOUR_SERVER_IP`)
2. Check service and container names — mine may differ from yours
3. Ports are generally left as-is since they're standard defaults

## Alerting setup

Alerts flow through three channels simultaneously:

```
Prometheus → Alertmanager → Slack (#odin-alert-manager)
                          → Email (Mailgun SMTP)
                          → ntfy (push notifications, via custom bridge)
```

Severity routing:
- `critical` — all three channels, repeat every 30 minutes until resolved
- `warning` / default — all three channels, repeat every 4 hours
- `security` — all three channels, no resolved notification
- `info` — ntfy only, no repeat

## Contributing

This is a personal log, not a collaborative project. But if something here helped you, feel free to open an issue with questions or corrections.
