---
date: 2026-03-06
type: setup
status: resolved
tags: [sre, homelab, prometheus, grafana, claude-code, observability]
---

> _Scrubbed for public sharing. Replace all `YOUR_*` placeholders with your own values._

# Claude Code Prometheus Monitoring Setup

## Context
User wanted to monitor Claude Code terminal usage using the existing Prometheus + Grafana stack. Goal: dashboards and alerts for session activity, token usage, and usage patterns.

## Initial State
- Existing Prometheus stack (remote-write receiver, port 9090) with Grafana
- `~/.claude/stats-cache.json` identified as the primary data source
- No existing Claude Code monitoring
- Data available: 80 sessions, 19,647 messages since 2026-01-04 across 25 active days
- Models used: claude-opus-4-5, claude-sonnet-4-5, claude-opus-4-6
- Peak day: 2,271 messages; most active hours: 17:00–18:00

## Steps Taken

### Step 1 — Wrote Prometheus exporter script
**Why:** Prometheus cannot natively read JSON files. A small HTTP server translates the JSON data into Prometheus text format.

Created `/home/your-username/scripts/claude-code-exporter.py`:
- Pure Python (no external dependencies)
- Reads `~/.claude/stats-cache.json` and `~/.claude/history.jsonl`
- Serves Prometheus text format on port 9200 at `/metrics`
- Exposes ~20 metric families:
  - `claude_code_total_sessions`, `claude_code_total_messages`, `claude_code_days_active`
  - `claude_code_last_day_messages/sessions/tool_calls`
  - `claude_code_7d_messages/sessions/tool_calls_total`
  - `claude_code_longest_session_messages/duration_seconds`
  - `claude_code_daily_messages/sessions/tool_calls{date="..."}` (all historical days)
  - `claude_code_model_tokens_lifetime{model="...", type="input|output|cache_read|cache_creation"}`
  - `claude_code_daily_tokens{date="...", model="..."}`
  - `claude_code_sessions_by_hour{hour="HH"}`
  - `claude_code_last_activity_timestamp`, `claude_code_days_since_last_activity`

**Result:** `curl http://localhost:9200/metrics` confirmed all metrics serving correctly.

### Step 2 — Created systemd service
**Why:** Keep the exporter running across reboots.

Created `/home/your-username/scripts/claude-code-exporter.service`:
```
User=your-username, PYTHONUNBUFFERED=1, Restart=on-failure
```

```bash
sudo cp /home/your-username/scripts/claude-code-exporter.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now claude-code-exporter
```
**Result:** Service active (running), exporter listening on :9200/metrics.

### Step 3 — Added scrape job to Prometheus
**Why:** Prometheus was running as a remote-write receiver with no scrape_configs — needed to add a local scrape for the exporter.

Added to `/etc/prometheus/prometheus.yml`:
```yaml
scrape_configs:
  - job_name: 'claude-code'
    scrape_interval: 60s
    static_configs:
      - targets: ['localhost:9200']
```

```bash
sudo cp /home/your-username/scripts/prometheus-claude-code.yml /etc/prometheus/prometheus.yml
curl -s -X POST http://localhost:9090/-/reload
```

Verified: `curl http://localhost:9090/api/v1/targets` showed `claude-code` target `up`.

### Step 4 — Created alert rules
Created `/home/your-username/scripts/claude-code.yml` with 4 rules:

| Alert | Expression | Purpose |
|---|---|---|
| `ClaudeCodeExporterDown` | `absent(claude_code_total_sessions)` for 3m | Exporter health |
| `ClaudeCodeInactive7d` | `days_since_last_activity > 7` for 1h | Activity tracking |
| `ClaudeCodeHighDailyUsage` | `7d_messages_total > 3000` for 30m | Runaway loop detection |
| `ClaudeCodeOpusTokensHigh` | `sum(opus input tokens) > 10M` | Cost awareness |

```bash
sudo cp /home/your-username/scripts/claude-code.yml /etc/prometheus/rules/claude-code.yml
curl -s -X POST http://localhost:9090/-/reload
```

### Step 5 — Built and imported Grafana dashboard
Created `/home/your-username/scripts/claude-code-dashboard.json` (uid: `claude-code-usage`).

**Rows:**
- **Overview stats** — Total sessions, total messages, active days, 7d messages/sessions, days since last activity (green/yellow/red thresholds)
- **Today** — Last-day messages/sessions/tool calls, longest session stats
- **Token Usage** — Pie charts of input/output by model, horizontal bar of all token types
- **Historical Daily Activity** — Table of all days + bar chart using `labelsToFields` transform
- **Usage Patterns** — Sessions-by-hour gradient bar chart (shows peak productivity hours)

**Key fix during import:** First dashboard version used range queries without `instant: true`. Stat panels returned "No data" because Prometheus only had seconds of history. Fix: added `"instant": true` and `"refId"` to all targets; replaced time series panels with table/barchart panels using `labelsToFields` transform so historical data from labeled gauges shows immediately.

Imported via Grafana: Dashboards → New → Import → Upload JSON.
**Result:** All panels populated with data.

## Root Cause
N/A — greenfield setup.

## Resolution / Outcome
Full Claude Code observability stack live:
- Exporter: `/home/your-username/scripts/claude-code-exporter.py` → port 9200
- Service: `claude-code-exporter.service` (enabled, running)
- Prometheus: scraping every 60s, target `up`
- Alert rules: `/etc/prometheus/rules/claude-code.yml` (4 rules, all inactive on healthy state)
- Dashboard: `claude-code-usage` in Grafana

## Follow-up Actions
- [ ] Container-level alerts: OOM killed, crash loop, CPU throttling, memory near limit (cAdvisor)
- [ ] Observability stack health alerts: Prometheus scrape failures, Alertmanager notification failures

## Lessons Learned
- `instant: true` is required on Prometheus targets in Grafana stat panels when Prometheus has little history — without it, the 30d range query finds no data points even if the current value exists
- Date-labeled gauges (`{date="2026-01-04"}`) cannot drive Grafana time series charts (X axis is time, not label values). Use `barchart` + `labelsToFields` transform instead
- `7d_messages_total = 0` is correct when the last activity was 17 days ago — always verify against the raw data before debugging
