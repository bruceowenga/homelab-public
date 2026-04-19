---
date: 2026-04-08
type: incident
status: resolved
tags: [sre, homelab, cloudflare, tunnel]
---

> _Scrubbed for public sharing. Replace all `YOUR_*` placeholders with your own values._

# Public Subdomain Not Accessible Despite Container Running

## Context
A newly deployed service was unreachable externally. Triggered manual investigation.

## Initial State
- Public subdomain returning error to external visitors
- No monitoring alert had fired

## Steps Taken

### Step 1 — Check container state
**Why:** Rule out the container being down or crash-looping before looking further up the stack.
```bash
docker ps -a --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}" | grep -i <service>
```
**Result:** Container running and healthy on expected host port.

### Step 2 — Test local HTTP response
**Why:** Container running doesn't guarantee the app is responding.
```bash
curl -s -o /dev/null -w "%{http_code}" http://localhost:YOUR_PORT
```
**Result:** `200` — app fully serving locally.

### Step 3 — Check cloudflared service
**Why:** If app is fine locally, Cloudflare Tunnel is the only layer between internet and the container.
```bash
systemctl status cloudflared
```
**Result:** Active. 4 tunnel connections registered to Cloudflare edge.

### Step 4 — Identify tunnel mode
**Why:** Determine whether ingress rules are in a local config or the Cloudflare dashboard.
```bash
cat /proc/$(pgrep cloudflared)/cmdline | tr '\0' ' '
```
**Result:** `cloudflared --no-autoupdate tunnel run --token YOUR_TUNNEL_TOKEN` — token-only mode. No local `config.yml`. Ingress rules live entirely in the Cloudflare Zero Trust dashboard.

## Root Cause
The public hostname was never added in the Cloudflare Zero Trust dashboard. The tunnel had no ingress rule for the subdomain. The container was running correctly the entire time — the gap was purely in Cloudflare configuration.

## Resolution / Outcome
Added public hostname in Cloudflare dashboard:
- Subdomain: `your-subdomain`
- Domain: `yourdomain.com`
- Service: HTTP → `localhost:YOUR_PORT`

No container restart or code change needed.

## Follow-up Actions
- [ ] Add blackbox probe for the new public URL so Prometheus alerts on downtime
- [ ] Document all Cloudflare public hostname entries alongside each service's compose file

## Lessons Learned
- Token-only cloudflared has no local source of truth for routing. A service can be running perfectly and unreachable with no server-side failure signal.
- Any public-facing service needs a Blackbox Exporter probe configured at the same time it's deployed — not after the first outage.
