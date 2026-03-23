---
date: 2026-03-10
type: maintenance
status: resolved
tags: [sre, homelab, ghost, docker, update, migration]
---

> _Scrubbed for public sharing. Replace all `YOUR_*` placeholders with your own values._

# Ghost Blog Update 6.2.0 → 6.21.0

## Context
Routine Ghost CMS version update requested to stay current. SLO concern — wanted minimal downtime as blog uptime is tracked via Prometheus blackbox probe and SLO burn rate rules.

## Initial State
- Ghost: `ghost:6.2.0` running as `ghost-blog-ghost-1`
- MySQL: `mysql:8.0` running as `ghost-blog-db-1` (healthy)
- Compose file: `/home/your-username/compose-files/ghost-blog/docker-compose.yml`
- Blog serving 200s at https://yourdomain.com
- Latest available image: `ghost:6.21.0`

## Steps Taken

### Step 1 — Create backups directory
**Why:** `/home/your-username/backups/` did not exist; dump command failed.
```bash
mkdir -p /home/your-username/backups
```
**Result:** Directory created.

### Step 2 — Dump Ghost database
**Why:** Pre-update backup in case migration fails or rollback is needed.

First attempt using `ghost` user via socket failed (Access Denied). Root via socket also failed. Root cause: MySQL inside the container defaults to unix socket auth; fix is to use `-h 127.0.0.1` to force TCP connection. Also: passwords with `+` and `=` break shell substitution in `-p"..."` syntax — use `MYSQL_PWD` env var instead.

```bash
GHOST_PASS=$(grep -m1 'DB_PASSWORD' /home/your-username/compose-files/ghost-blog/.env | cut -d= -f2-)
docker exec -e MYSQL_PWD="$GHOST_PASS" ghost-blog-db-1 \
  mysqldump -u ghost -h 127.0.0.1 ghost \
  > /home/your-username/backups/ghost-db-$(date +%Y%m%d-%H%M).sql
```
**Result:** Exit 0. Harmless PROCESS privilege warning (tablespace metadata skipped — all data captured). Ghost also creates its own internal JSON backup during migration under `/var/lib/ghost/content/data/`.

### Step 3 — Pre-pull new image
**Why:** Pull while old container still serves traffic to minimise restart window.
```bash
docker pull ghost:6.21.0
```
**Result:** Image pulled successfully.

### Step 4 — Update compose file
```bash
sed -i 's/ghost:6.2.0/ghost:6.21.0/' /home/your-username/compose-files/ghost-blog/docker-compose.yml
```
**Result:** Image tag updated.

### Step 5 — Restart Ghost only (DB untouched)
```bash
docker compose -f /home/your-username/compose-files/ghost-blog/docker-compose.yml up -d --no-deps ghost
```
**Result:** Container started in 8.2s. Ghost ran DB migrations automatically on boot.

### Step 6 — Verify
```bash
docker logs -f ghost-blog-ghost-1
curl -s -o /dev/null -w "%{http_code}" https://yourdomain.com
```
**Result:** 200 OK. Ghost booted in 60s (migration-heavy first boot). Subsequent restarts ~1s.

## Root Cause
N/A — planned maintenance update.

## Resolution / Outcome
Ghost successfully updated from 6.2.0 to 6.21.0. Migrations applied cleanly:
- New tables: `outbox`, `automated_emails`, `automated_email_recipients`
- New columns: `tokens.otc_used_count`, `emails.csd_email_count`, `email_batches.fallback_sending_domain`, `members.commenting`, `members_stripe_customers_subscriptions.discount_start/end`, `offers.redemption_type`
- New settings: `members_otc_secret`, `indexnow_api_key`, `transistor_portal_*`, `stripe_billing_portal_configuration_id`
- New integration: Transistor

Actual downtime: ~8s (container restart) + ~60s migration boot = ~68s total.

## Non-Critical Items
1. **Theme warning**: Active theme missing `@page.show_title_and_feature_image` for beta page editor (`GS110-NO-MISSING-PAGE-BUILDER-USAGE`). Non-fatal. Check for a newer theme release.
2. **ActivityPub error**: `Could not get webhook secret` — Ghost Social Web / Fediverse feature not configured. Not relevant unless you want Fediverse federation.

## Follow-up Actions
- [ ] Check theme repo for a release that supports `@page.show_title_and_feature_image`
- [ ] Confirm SLO burn rate alerts did not fire during the update window
- [ ] Consider a reusable mysqldump script using `MYSQL_PWD` + `-h 127.0.0.1`

## Lessons Learned
- Pre-pull the new image before stopping the old container — keeps restart window to seconds
- `--no-deps` on `docker compose up` is essential when only updating one service in a multi-container stack
- Ghost auto-runs migrations and creates its own JSON backup — a useful secondary safety net
- MySQL in Docker: use `-h 127.0.0.1` (TCP) not `localhost` (socket) for scripted dumps; use `MYSQL_PWD` env var to avoid shell escaping with special characters in passwords
