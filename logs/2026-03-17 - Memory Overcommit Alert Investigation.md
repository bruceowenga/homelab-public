---
date: 2026-03-17
type: incident
status: resolved
tags: [sre, homelab, memory, overcommit, node-exporter]
---

> _Scrubbed for public sharing. Replace all `YOUR_*` placeholders with your own values._

# Memory Overcommit Alert Investigation

## Context
Prometheus alert `MemoryCommitHighSummary` fired: "Memory overcommit at 91.42% on localhost:9100". Alert description suggested new memory allocations may start failing.

## Initial State

```
MemTotal:       12,014,000 kB  (11.5 GiB)
MemFree:           177,276 kB
MemAvailable:    4,047,948 kB  (3.9 GiB available — physical health OK)
SwapTotal:       8,388,604 kB  (8.0 GiB)
SwapFree:        7,180,440 kB  (1.2 GiB used — low)
CommitLimit:    17,399,104 kB  (16.6 GiB)
Committed_AS:   16,254,068 kB  (15.5 GiB — 93.4% commit ratio)
```

Load average: 3.23, 2.80, 2.68
Swap used: 1.2 GiB / 8.0 GiB (not under pressure)
No OOM kills found in journalctl.

## Steps Taken

### Step 1 — Read /proc/meminfo
**Why:** Verify the raw kernel commit metrics that triggered the alert.
```bash
cat /proc/meminfo | grep -E 'Commit|MemFree|MemTotal|MemAvailable|SwapTotal|SwapFree'
```
**Result:** CommitLimit = 16.6 GiB, Committed_AS = 15.5 GiB. Physical RAM had 3.9 GiB available. Swap barely used. Physical memory healthy; virtual commit budget exhausted.

### Step 2 — Check container memory usage
**Why:** Identify if any container is leaking or has no limits.
```bash
docker stats --no-stream --format "table {{.Name}}\t{{.MemUsage}}\t{{.MemPerc}}"
```
**Result:**
- `YOUR_FRONTEND_CONTAINER`: 1.347 GiB RSS, 11.75% — **no memory limit set**
- `n8n`: 583 MiB, 38% of its 1.5 GiB cap — capped, healthy
- Other containers: <200 MiB each

### Step 3 — Check for OOM kills
**Why:** Determine if any process had already been killed.
```bash
journalctl -k --since "2 hours ago" | grep -i "oom\|killed\|out of memory"
```
**Result:** No output. No OOM events.

### Step 4 — Identify top processes by VSZ and RSS
**Why:** Find what's consuming CommittedAS.
```bash
ps aux --sort=-vsz | head -20
```
**Result:**
- Multiple Electron/Node processes: ~70 GiB VSZ each (mmap-heavy, most doesn't count against CommittedAS)
- `YOUR_GATEWAY_SERVICE`: ~23 GiB VSZ, 4.7% RSS
- `next-server`: ~22 GiB VSZ, 12.2% RSS (~1.47 GiB RSS — largest single RSS consumer)
- `n8n`: ~25 GiB VSZ
- `ollama` runner: 114% CPU, 531 MiB RSS

### Step 5 — Check overcommit policy
**Why:** CommitLimit = RAM + Swap × overcommit_ratio. Raising the ratio raises the budget.
```bash
cat /proc/sys/vm/overcommit_memory  # → 0 (heuristic mode)
cat /proc/sys/vm/overcommit_ratio   # → 75
```
**Result:** Policy is mode 0 (heuristic). CommitLimit = 11.5 GiB + 8.0 GiB × 75% = 16.6 GiB. Raising ratio to 100 would give 19.5 GiB, dropping the commit ratio to ~79%.

## Root Cause

Virtual commit budget (`Committed_AS`) is at 93.4% of `CommitLimit` due to:
1. **Multiple idle editor/IDE sessions** — each Node/Electron process holds several hundred MB RSS and large VSZ
2. **Next.js frontend container has no memory limit** — running at 1.35 GiB RSS uncapped
3. **`next-server`** consuming 1.47 GiB RSS
4. **`ollama` runner** active at 531 MiB RSS, 114% CPU

Physical RAM is not the problem (3.9 GiB available). The risk is that if existing processes try to grow their heap, or if a new process requests a large allocation, the kernel may deny it with ENOMEM even though physical RAM is free, because `Committed_AS` would exceed `CommitLimit`.

## Resolution / Outcome

Recommended actions:

1. **Raise `overcommit_ratio`** to 100 (no restart needed, raises CommitLimit to ~19.5 GiB):
   ```bash
   sudo sysctl vm.overcommit_ratio=100
   echo 'vm.overcommit_ratio=100' | sudo tee -a /etc/sysctl.d/99-memory-tuning.conf
   ```

2. **Close idle editor/IDE sessions** to reclaim RSS and reduce CommittedAS.

3. **Add memory limit to your Next.js frontend container**:
   ```yaml
   deploy:
     resources:
       limits:
         memory: 1.5g
   ```

4. **Stop ollama if not in active use** (reclaims ~530 MiB RSS, reduces CPU):
   ```bash
   sudo systemctl stop ollama
   ```

## Follow-up Actions
- [ ] Apply `vm.overcommit_ratio=100` and persist in sysctl.d
- [ ] Set memory limits on uncapped containers
- [ ] Close idle IDE sessions after each work session
- [ ] Consider running ollama on-demand instead of as a persistent service
- [ ] Review alert threshold — 91% commit warning may be too aggressive; consider raising to 95%

## Lessons Learned
- High `Committed_AS` ≠ high physical memory pressure. Always check both metrics when this alert fires — look at `MemAvailable` and `SwapFree` before panicking.
- Next.js / Node.js apps should always have memory limits in Docker — they can grow unbounded.
- Multiple simultaneous IDE sessions each hold significant RSS. Close them habitually.
- `ollama` running 24/7 wastes ~530 MiB when not in active use — consider running it on-demand.
- The kernel `CommitLimit` formula: `RAM + Swap × (overcommit_ratio / 100)`. Tuning `overcommit_ratio` is a safe, no-restart way to raise headroom when swap is underutilized.
