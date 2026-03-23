---
date: 2026-03-16
type: investigation
status: resolved
tags: [sre, homelab, cadvisor, alertmanager, prometheus, docker]
---

> _Scrubbed for public sharing. Replace all `YOUR_*` placeholders with your own values._

# Alerts Not Resolving - cAdvisor Docker Socket Read-Only

## Context
Multiple Prometheus/Alertmanager alerts were permanently firing (container-down alerts) even though the affected containers were confirmed running. Alerts had been firing since server startup with no signs of resolving.

## Initial State
- Alertmanager and alertmanager-ntfy bridge: both active and running
- Firing alerts: container-down alerts for several containers, systemd health alerts
- All affected containers: confirmed running via `docker ps`
- cAdvisor container: Up (healthy) on port 9094

## Steps Taken

### Step 1 — Check Prometheus for container_last_seen metric
**Why:** Alerts use `absent(container_last_seen{name="..."})` — if this metric exists in Prometheus, the alert would resolve.
```bash
curl -s "http://localhost:9090/api/v1/query?query=container_last_seen%7Bname%3D%22your-container-name%22%7D"
# Result: empty — no series found
curl -s "http://localhost:9090/api/v1/query?query=container_last_seen"
# Result: only 1 series, id="/", no name label
```
**Result:** `container_last_seen` only exists for the root cgroup. No per-container metrics at all.

### Step 2 — Check cAdvisor metrics endpoint directly
**Why:** Rule out Prometheus scrape issues vs cAdvisor not emitting metrics.
```bash
curl -s "http://localhost:9094/metrics" | grep "container_last_seen"
# Result: only id="/" — confirming cAdvisor is not collecting per-container data
```

### Step 3 — Check cAdvisor logs
**Why:** Understand why cAdvisor isn't collecting container data.
```bash
docker logs cadvisor --tail=30
```
**Result:** Critical error:
```
Registration of the docker container factory failed: failed to validate Docker info:
failed to detect Docker info: Get "http://%2Fvar%2Frun%2Fdocker.sock/v1.51/info": context deadline exceeded
```

### Step 4 — Inspect compose file and socket permissions
**Why:** Timeout (not permission denied) suggests the socket is visible but not writable.
```bash
# docker-compose.yml had:
- /var/run:/var/run:ro
- /var/run/docker.sock:/var/run/docker.sock:ro
```
**Result:** Docker socket mounted read-only. Unix sockets require write access to send data. All Docker API calls from cAdvisor silently timed out.

### Step 5 — Fix and verify
```yaml
# /home/your-username/compose-files/cadvisor/docker-compose.yml
volumes:
  - /var/run:/var/run:rw                           # was :ro
  - /var/run/docker.sock:/var/run/docker.sock:rw   # was :ro
```
```bash
docker compose up -d --force-recreate
docker logs cadvisor --tail=5
# "Registration of the docker container factory successfully"
curl -s "http://localhost:9094/metrics" | grep 'container_last_seen.*name='
# All containers now visible
```

## Root Cause
The cAdvisor compose file had the Docker socket mounted `:ro`. Unix domain sockets require write permission to send data. cAdvisor could see the socket file but all API calls timed out, so the Docker factory failed to register. Without it, cAdvisor only reported the root cgroup — emitting no per-container metrics. Every `absent()`-based alert evaluated to true permanently.

## Resolution / Outcome
Changed `/var/run` and `/var/run/docker.sock` from `:ro` to `:rw`. Recreated container. Docker factory registered successfully. Per-container metrics now flowing. Alerts auto-resolved within 5 minutes.

## Follow-up Actions
- [ ] Verify all spurious alerts resolved in Alertmanager UI
- [ ] Add pipeline health canary: `count(container_last_seen) < N` alert
- [ ] Document: after any cAdvisor restart, verify per-container metrics exist before considering it healthy

## Lessons Learned
- `context deadline exceeded` on a Docker socket = likely mounted `:ro`, not a real permission error
- When all `absent()`-based alerts fire simultaneously at startup, check the metrics pipeline first — not the containers
- Consider a cAdvisor pipeline health alert: `count(container_last_seen) < 5` as a canary
