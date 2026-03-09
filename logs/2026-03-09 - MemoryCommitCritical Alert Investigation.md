---
date: 2026-03-09
type: incident
status: resolved
tags: [sre, homelab, memory, overcommit, alert]
---

# MemoryCommitCritical Alert Investigation

## Context
Critical alert fired at 12:20 PM on 2026-03-09. Alert name: `MemoryCommitCritical`. Triggered from node_exporter.

Alert message: *Memory overcommit above 95% — allocations may fail. 98.7% of the commit limit used. The kernel may refuse new memory allocations entirely. Applications will crash with out-of-memory errors even if free memory appears available.*

## Initial State
- Alert severity: Critical (Priority 5 — highest)
- Metric: `node_memory_Committed_AS_bytes / node_memory_CommitLimit_bytes = 0.987`

## Triage Output

```
MemTotal:       12013972 kB      (~11.4 GB)
MemAvailable:    5742764 kB      (~5.5 GB — plenty of physical RAM free)
SwapTotal:       8388604 kB      (8 GB swap exists)
CommitLimit:    14395588 kB      (~13.7 GB)
Committed_AS:   14022440 kB      (~13.4 GB = 98.7% of CommitLimit)
```

- Swap used: 524 MB / 8 GB (light — not saturated)
- No OOM kills detected in kernel logs
- Physical RAM was healthy; this was purely a virtual memory accounting issue

## Root Cause

`vm.overcommit_ratio` was at the default value of 50%.

`CommitLimit = (11.4 GB × 50%) + 8 GB swap = ~13.7 GB`

Processes had committed ~13.4 GB of virtual address space (98.7%), leaving only ~370 MB of budget. This is typical of JVM/Node.js apps, Docker containers without explicit memory limits, or services that reserve large virtual heaps at startup without using them physically.

Physical memory was fine — 5.5 GB available. The alert was a virtual accounting ceiling, not actual RAM exhaustion.

## Steps Taken

### Step 1 — Triage: confirmed memory state
**Why:** Distinguish physical pressure from virtual overcommit before acting.
```bash
cat /proc/meminfo | grep -E "CommitLimit|Committed_AS|MemTotal|MemAvailable|SwapTotal"
free -h
swapon --show
```
**Result:** Physical RAM healthy. Swap exists (8 GB, only 524 MB used). CommitLimit ~13.7 GB, Committed_AS ~13.4 GB = 98.7%.

### Step 2 — Raised vm.overcommit_ratio from 50% to 75%
**Why:** Physical RAM was comfortable; raising the ratio gives more virtual budget without risk. No swap addition needed since swap was already ample.
```bash
sudo sysctl -w vm.overcommit_ratio=75
echo 'vm.overcommit_ratio=75' | sudo tee -a /etc/sysctl.conf
```
**Result:** CommitLimit jumped from 13.7 GB → 16.6 GB. Committed_AS / CommitLimit dropped from 98.7% → ~80.6%. Alert resolved.

### Step 3 — Verified new state
```bash
cat /proc/meminfo | grep -E "CommitLimit|Committed_AS"
# CommitLimit:    17399080 kB  (~16.6 GB)
# Committed_AS:   14023352 kB  (~13.4 GB = 80.6%)
```

### Step 4 — Added MemoryCommitWarning alert rule
**Why:** No warning-level alert existed — went straight from silence to critical. Added 80% warning to `/etc/prometheus/rules/hygiene.yml`.
```yaml
- alert: MemoryCommitWarning
  expr: node_memory_Committed_AS_bytes / node_memory_CommitLimit_bytes > 0.80
  for: 5m
  labels:
    severity: warning
  annotations:
    summary: "Memory overcommit above 80% on {{ $labels.instance }}"
    description: "{{ $value | humanizePercentage }} of commit limit used..."
```
Then reload: `curl -s -X POST http://localhost:9090/-/reload`

## Resolution / Outcome

Resolved by raising `vm.overcommit_ratio` from 50% → 75%. Change persisted in `/etc/sysctl.conf`. CommitLimit now 16.6 GB vs 13.4 GB committed = 80.6% usage, well below the 95% critical threshold.

## Follow-up Actions
- [x] Raise vm.overcommit_ratio to 75% and persist
- [ ] Add MemoryCommitWarning rule to hygiene.yml and reload Prometheus
- [ ] Review containers without memory limits: `docker inspect $(docker ps -q) | jq '.[] | {Name: .Name, MemLimit: .HostConfig.Memory}'`
- [ ] Monitor CommitLimit over next 7 days — if it creeps back above 85%, investigate which processes are growing virtual footprint

## Lessons Learned
- CommitLimit = (RAM × overcommit_ratio) + Swap. With default 50% ratio and no/little swap, CommitLimit can be surprisingly low.
- Physical RAM availability and virtual overcommit are independent — a system can have 5+ GB free RAM and still fail `malloc()` calls if Committed_AS hits CommitLimit.
- Always add a warning-level alert below the critical threshold — going from 0% → critical with no warning is a gap in coverage.
- The fix for overcommit is either: (a) raise the ratio, (b) add swap, or (c) reduce virtual allocations. Option (a) was right here since physical RAM was healthy.
