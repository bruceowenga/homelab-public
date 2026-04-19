> _Scrubbed for public sharing. Replace all `YOUR_*` placeholders with your own values._

---
date: 2026-04-07
type: incident
status: resolved
tags: [sre, homelab, docker, django, redis]
---

# Django App Not Loading — Missing Package + Missing Redis URL

## Context
A Django + Next.js app (frontend on port 3131, backend on 8001) stopped loading. The frontend was up but couldn't reach the backend API. Triggered by user report.

## Initial State
- Frontend container — Up, port bound, responding but all API proxy calls failing with `ECONNREFUSED`
- Backend container — Up but marked **unhealthy**
- DB container — healthy

## Steps Taken

### Step 1 — Check container states and port binding
**Why:** Confirm containers are running and the port is actually bound before going deeper.
```bash
docker ps -a --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
ss -tlnp | grep 3131
```
**Result:** Frontend and port were up. Backend was `(unhealthy)`. Port bound. Problem is the backend.

### Step 2 — Read backend logs
**Why:** Backend was unhealthy — need the error.
```bash
docker logs --tail=50 <backend-container>
```
**Result:**
```
ModuleNotFoundError: No module named 'django_redis'
django.core.cache.backends.base.InvalidCacheBackendError: Could not find backend 'django_redis.cache.RedisCache'
```
Django crashed on startup because `django_redis` was not installed in the container image.

### Step 3 — Confirm package missing in container
**Why:** `django-redis` is in requirements — why isn't it installed?
```bash
docker exec <backend-container> pip show django-redis
```
**Result:** `WARNING: Package(s) not found: django-redis` — image was built before the package was added to requirements.

### Step 4 — Rebuild backend image
**Why:** `./backend` is volume-mounted for code changes, but pip packages are baked at build time. The old image was missing the package.
```bash
docker compose build backend
```
**Result:** Build succeeded, `django-redis` installed.

### Step 5 — Restart backend and check health
**Why:** Deploy new image.
```bash
docker compose up -d backend
curl -s http://localhost:8001/api/health/
```
**Result:** Health endpoint returning 503:
```json
{"status":"degraded","checks":{"database":{"status":"ok"},"cache":{"status":"degraded","latency_ms":null}}}
```
Database OK, cache degraded. Backend up but Redis unreachable via Django.

### Step 6 — Diagnose Redis connectivity
**Why:** Raw Redis ping works but Django cache fails — must be wrong hostname.
```bash
docker exec <backend-container> env | grep REDIS   # nothing
grep -i redis .env                                  # nothing
```
**Result:** `REDIS_URL` was not set in `.env`. Django settings defaulted to `redis://localhost:6379/0`, but inside the Docker network Redis is reachable at `redis:6379` (the compose service name). With `IGNORE_EXCEPTIONS: True`, the set call silently failed and get returned `None`.

### Step 7 — Add REDIS_URL to .env and recreate container
**Why:** `docker compose restart` does not reload `env_file` changes — need `up -d` to recreate.
```bash
echo "REDIS_URL=redis://redis:6379/0" >> .env
docker compose up -d backend
```
**Result:**
```json
{"status":"ok","checks":{"database":{"status":"ok","latency_ms":34.64},"cache":{"status":"ok","latency_ms":0.9}}}
```
Both checks pass. Frontend serving correctly.

## Root Cause
Two compounding issues:
1. **Missing package in image**: `django-redis` was added to `requirements/base.txt` after the Docker image was last built. Volume mounts don't update pip packages — image rebuild was required.
2. **Missing REDIS_URL env var**: `.env` never had `REDIS_URL` set. Django defaulted to `localhost:6379`, which doesn't resolve inside Docker containers. Correct value: `redis://redis:6379/0` (the compose service name).

## Resolution / Outcome
- Rebuilt backend image
- Added `REDIS_URL=redis://<redis-service-name>:6379/0` to `.env`
- Recreated backend container with `docker compose up -d`
- Both database and cache healthy; frontend serving on port 3131

## Follow-up Actions
- [ ] Add `REDIS_URL` to `.env.example` so it's not omitted in future setups
- [ ] Comment required env vars in `docker-compose.yml`

## Lessons Learned
- When a Django container starts but crashes immediately on import, check if all packages in requirements are actually installed in the running image — a stale build is the common cause.
- `docker compose restart` does **NOT** reload `env_file` changes. Always use `docker compose up -d` to pick up new environment variables.
- `IGNORE_EXCEPTIONS: True` in django-redis config prevents hard crashes but silently swallows cache errors. The health check endpoint was the only signal that Redis wasn't working — without it, this would have gone unnoticed.
