---
name: go-archi-concurrency-scan
description: Heuristic scan for risky Go concurrency patterns; outputs warnings and questions to resolve in architecture.
compatibility: opencode
metadata:
  role: architect
  phase: discovery
  output: docs
---

## What I do

I scan for concurrency smells that commonly cause leaks and production pain:

- goroutines without ownership/cancellation
- goroutines started in init()
- time.After in loops
- missing ctx.Done() in long-running select/for loops
- large shared-state structs likely needing mutex discipline

## Steps (fast heuristics)

Use ripgrep:

- `rg -n "go func\\(" internal cmd || true`
- `rg -n "func init\\(" internal cmd || true`
- `rg -n "time\\.After\\(" internal cmd || true`
- `rg -n "for\\s*\\{\\s*select" internal cmd || true`
- `rg -n "context\\.Background\\(" internal cmd || true`

## Output

Write:

- `docs/architecture/CONCURRENCY_REVIEW.md`

Include:

- Findings grouped by type (goroutine, init, timers, loops)
- For each: file:line excerpts and the risk
- A checklist of decisions needed:
  - which primitive (channel/mutex/errgroup)
  - cancellation source (entrypoint) and propagation
  - backpressure strategy

## Important

These are warnings and prompts, not hard failures. The architect decides what’s acceptable and documents it.
