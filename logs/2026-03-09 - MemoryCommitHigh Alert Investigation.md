---
date: 2026-03-09
type: investigation
status: resolved
tags: [sre, homelab, memory, overcommit, ollama, alert-tuning]
---

# MemoryCommitHigh Alert Investigation

## Context
Alert fired: `[FIRING] MemoryCommitHigh` — Memory overcommit at 92.24%.
Alert description: "92.24% of the kernel's virtual memory commit limit is in use. New memory allocations may start failing."
Severity: warning

## Initial State
Alert indicated `Committed_AS / CommitLimit` at 92.24%, suggesting virtual memory saturation.

## Steps Taken

### Step 1 — Read /proc/meminfo for commit and physical memory state
**Why:** Distinguish between virtual commit pressure (Committed_AS) and actual physical RAM pressure (MemAvailable).
```bash
cat /proc/meminfo | grep -E 'Commit|MemTotal|MemFree|MemAvailable|SwapTotal|SwapFree'
```
**Result:**
```
MemTotal:       12013972 kB   (~11.5 GB)
MemFree:          191224 kB
MemAvailable:    5713888 kB   (~5.4 GB available — healthy)
SwapTotal:       8388604 kB   (8 GB)
SwapFree:        8108956 kB   (~7.7 GB free)
CommitLimit:    14395588 kB   (~13.7 GB)
Committed_AS:   13375332 kB   (~12.7 GB = 92.9%)
```

### Step 2 — Check physical memory pressure and swap activity
**Why:** Confirm whether the system is actually under memory pressure or just has inflated virtual reservations.
```bash
free -h && swapon --show && vmstat 1 3
```
**Result:**
- Physical RAM: 6 GB used / 11.5 GB total = **50%** — no pressure
- Swap: 273 MB used / 8 GB = **3%** — trivial
- vmstat si/so columns: **0/0** — no active swapping occurring
- Conclusion: Physical memory is completely healthy

### Step 3 — Check kernel overcommit mode
**Why:** `vm.overcommit_mode=2` strictly enforces CommitLimit (allocations fail at 100%). Mode 0 (default) is heuristic — the limit is a soft guide, not enforced.
```bash
cat /proc/sys/vm/overcommit_memory
cat /proc/sys/vm/overcommit_ratio
```
**Result:** Mode `0` (heuristic), ratio `50`. CommitLimit = (12 GB × 50%) + 8 GB swap = ~14 GB.
**Implication:** At mode 0, allocations will NOT actually fail at 92%. The alert condition is misleading.

### Step 4 — Find top virtual memory consumers
**Why:** Identify what's inflating Committed_AS.
```bash
ps aux | sort -k5 -rn | head -20
```
**Result (top VSZ consumers):**
| Process | VSZ | RSS |
|---|---|---|
| ollama runner (LLM inference) | 74 GB | 984 MB |
| claude (×3 instances) | 74 GB each | 360–410 MB each |
| code-server node (×4) | 33 GB each | 190–280 MB each |
| n8n | 22 GB | 561 MB |
| node (Ghost/other) | 22 GB | 220 MB |

These huge VSZ values are normal for: Ollama (memory-maps model weights into address space), Node.js/V8 (pre-reserves large virtual heap), and native binaries like Claude Code.

### Step 5 — Check for OOM kills
**Why:** Verify no processes have actually been killed.
```bash
journalctl -k --since "2 hours ago" | grep -iE "oom|killed|out of memory"
```
**Result:** No OOM events. System is stable.

### Step 6 — Check Ollama CPU (104% sustained)
**Why:** Ollama was showing 104% CPU — actively running inference during the investigation.
**Result:** Likely serving a model request. Not a memory issue, but worth monitoring if sustained.

## Root Cause
The alert is a **false positive** in its current form.

`Committed_AS` is inflated by Ollama, Claude Code, and multiple Node.js/code-server processes that reserve large virtual address spaces (for model mmap, V8 heap pre-reservation, etc.) without actually backing them with physical RAM. This is expected behavior for these process types.

Physical RAM usage is 50%, swap is 3%, and the kernel overcommit mode (0 = heuristic) does not actually enforce the CommitLimit — allocations will not fail.

The alert rule fires on `Committed_AS / CommitLimit > 0.90` without cross-checking physical availability, making it noisy on a system with Ollama + multiple Node.js runtimes.

## Resolution / Outcome
No remediation needed. Alert is a false positive.

**Recommended alert rule fix** — add a physical RAM condition to suppress noise:
```yaml
- alert: MemoryCommitHigh
  expr: >
    (node_memory_Committed_AS_bytes / node_memory_CommitLimit_bytes > 0.90)
    and
    (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes < 0.15)
  for: 5m
  labels:
    severity: warning
  annotations:
    summary: "Memory overcommit high AND physical RAM tight on {{ $labels.instance }}"
    description: >
      Virtual commit at high % with less than 15% physical RAM available.
      Risk of allocation failure.
```

## Follow-up Actions
- [ ] Update the MemoryCommitHigh alert rule to require both high commit AND low MemAvailable
- [ ] Reload Prometheus after rule change: `curl -s -X POST http://localhost:9090/-/reload`
- [ ] Monitor Ollama CPU — if sustained >90% for long periods, consider setting process limits or scheduling idle model unload

## Lessons Learned
- `Committed_AS` and physical RAM pressure are independent metrics. Always check both before acting on a commit alert.
- `vm.overcommit_mode=0` is the default — CommitLimit is advisory, not enforced. Mode 2 is the only mode where hitting 100% causes actual allocation failures.
- Ollama + Node.js workloads are VSZ-heavy by design. A system running both will routinely show high `Committed_AS` without real memory risk. Alert thresholds need to account for this.
- Physical memory health indicators that actually matter: `MemAvailable < 10% of MemTotal`, swap si/so > 0 sustained, OOM events in dmesg/journalctl.
