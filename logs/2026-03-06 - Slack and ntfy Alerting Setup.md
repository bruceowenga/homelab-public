---
date: 2026-03-06
type: setup
status: resolved
tags: [sre, homelab, alerting, slack, ntfy, alertmanager, prometheus]
---

> _Scrubbed for public sharing. Replace all `YOUR_*` placeholders with your own values._

# Slack and ntfy Alerting Setup

## Context
User requested alert routing to two new channels: a Slack monitoring channel and a self-hosted ntfy instance. Alertmanager was previously configured for email-only routing via Mailgun/SMTP. ntfy had not been set up yet.

## Initial State
- Alertmanager 0.31.1 running as systemd service, config at `/etc/alertmanager/alertmanager.yml`
- Config had three email-only receivers: `default-email`, `critical-email`, `security-email`
- No ntfy container running
- No Slack webhook configured
- Stack: Prometheus + Alertmanager (systemd), Docker-based workloads

## Steps Taken

### Step 1 — Audited existing Alertmanager config and service state
**Why:** Understand what's already in place before making changes.
```bash
find /etc -name "alertmanager.yml"
systemctl status alertmanager
cat /etc/alertmanager/alertmanager.yml
```
**Result:** Active systemd service, email-only receivers, SMTP via Mailgun. Config path confirmed at `/etc/alertmanager/alertmanager.yml`.

### Step 2 — Created ntfy Docker Compose stack
**Why:** ntfy was not yet deployed. Needed a self-hosted push notification server.
```bash
mkdir -p /home/your-username/compose-files/ntfy/data
# Wrote /home/your-username/compose-files/ntfy/docker-compose.yml
cd /home/your-username/compose-files/ntfy && docker compose up -d
```
**Result:** ntfy 2.17.0 container running on port 8070, healthy. Auth default set to `deny-all` for security.

### Step 3 — Created ntfy admin user and access token
**Why:** ntfy auth is deny-all; the bridge needs a token to publish messages.
```bash
docker exec -it ntfy-ntfy-1 ntfy user add --role=admin your-username
docker exec ntfy-ntfy-1 ntfy token add --label="alertmanager-bridge" your-username
```
**Result:** Admin user created. Token generated (never expires) — store this in a secrets file, not in the bridge script directly.

### Step 4 — Built alertmanager-ntfy bridge (Python script + systemd service)
**Why:** Alertmanager's `webhook_configs` sends Prometheus JSON format; ntfy expects its own JSON format. A bridge is required to translate between them.

Files created:
- `/home/your-username/scripts/alertmanager-ntfy-bridge.py` — listens on `127.0.0.1:5001`, translates AM payloads, posts to ntfy with Bearer token auth
- `/home/your-username/scripts/alertmanager-ntfy-bridge.service` — systemd unit

```bash
sudo cp /home/your-username/scripts/alertmanager-ntfy-bridge.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now alertmanager-ntfy-bridge
```
**Result:** Bridge running and listening on 127.0.0.1:5001. Added `PYTHONUNBUFFERED=1` to service to fix missing journal logs.

### Step 5 — Got Slack Incoming Webhook URL
**Why:** Alertmanager's native `slack_configs` requires a Slack app webhook URL.

Steps: Slack > api.slack.com/apps > New App > Incoming Webhooks > Add to Workspace > channel `#your-alert-manager`.

**Result:** Webhook URL obtained and injected into Alertmanager config global section.

### Step 6 — Updated Alertmanager config with Slack + ntfy receivers
**Why:** Replace email-only receivers with fan-out receivers that send to email + Slack + ntfy.

New receivers written to `/home/your-username/scripts/alertmanager.yml` then copied to `/etc/alertmanager/alertmanager.yml`:
- `default-all` — warning/info: email + Slack + ntfy, repeat 4h
- `critical-all` — critical: email + Slack + ntfy, repeat 30m
- `security-all` — security: email + Slack + ntfy (no resolved notification), repeat 30m
- `null` — Watchdog suppressor

```bash
sudo cp /home/your-username/scripts/alertmanager.yml /etc/alertmanager/alertmanager.yml
sudo systemctl reload alertmanager
```
**Result:** First reload failed (`unsupported scheme "" for URL` — Slack placeholder not yet replaced). Second reload after URL injection succeeded.

### Step 7 — Verified full pipeline end-to-end
**Why:** Confirm all three channels fire correctly.
```bash
# Test ntfy directly
curl -H "Authorization: Bearer YOUR_NTFY_TOKEN" -d "test" http://localhost:8070/your-alerts
# → 200 OK

# Test bridge directly with fake AM payload
curl -X POST http://127.0.0.1:5001 -H "Content-Type: application/json" -d '{...}'
# → ntfy messages_published went from 1 to 2

# Fire test alert through Alertmanager
curl -X POST http://localhost:9093/api/v2/alerts -H "Content-Type: application/json" -d '[{...}]'
# → Bridge log: "Forwarded alert: CRITICAL: TestAlert"
```
**Result:** Full chain confirmed. Alertmanager → bridge → ntfy working. Slack notification visible in `#your-alert-manager`.

### Step 8 — Fixed ntfy showing raw JSON in mobile app
**Why:** ntfy app was displaying the full JSON object as message text instead of a formatted notification.

**Root cause:** The bridge was POSTing to the topic URL (`http://localhost:8070/your-alerts`). When posting to a topic-specific URL, ntfy treats the entire body as plain text. Structured JSON format requires posting to the **root endpoint** (`http://localhost:8070`) with the `topic` field inside the JSON body.

```python
# Before (wrong — topic URL, body treated as raw text)
NTFY_URL = "http://localhost:8070/your-alerts"

# After (correct — root URL, ntfy parses JSON and extracts title/message/priority/tags)
NTFY_URL = "http://localhost:8070"
```
**Result:** ntfy mobile app now shows proper push notifications with title, message body, priority, and tags.

## Root Cause
No gap — this was a new capability setup. Previous config was email-only by design. One bug introduced during build: bridge POSTed to topic URL instead of root URL, causing ntfy to treat JSON as raw text.

## Resolution / Outcome
All three alert channels are fully live and tested:
- **Email** — via Mailgun SMTP
- **Slack** — `#your-alert-manager` via Incoming Webhook
- **ntfy** — self-hosted at `https://ntfy.yourdomain.com`, mobile app confirmed working

All severity levels (default, critical, security) fan out to all three channels.

## Follow-up Actions
- [ ] Configure Cloudflare Tunnel for ntfy → `localhost:8070`
- [ ] Subscribe to your alert topic in ntfy mobile app
- [ ] Rotate ntfy access token and store securely (not in plain Python script)
- [ ] Move secrets (Slack webhook, ntfy token, SMTP password) to environment file loaded by systemd

## Lessons Learned
- Alertmanager's `webhook_configs` always sends Prometheus JSON — a bridge script is required for any destination that doesn't speak that format natively (ntfy, PagerDuty custom, etc.)
- Python `print()` is line-buffered when not in a TTY — always add `PYTHONUNBUFFERED=1` to systemd service Environment for reliable journald logging
- Alertmanager config reload is safe (falls back to old config on error) — always check logs after reload, not just service status
- Fan-out to multiple channels is cleanest when done within a single receiver (multiple `*_configs` blocks) rather than duplicate routing tree entries
- **POST to root URL, not topic URL** — `POST http://localhost:8070` with `{"topic": "your-alerts", ...}` in the body. Posting to `http://localhost:8070/your-alerts` treats the body as raw text.
