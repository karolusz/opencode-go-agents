---
name: go-archi-discovery
description: Discover go repo topology (modules, packages, entrypoints) and write a concise architecture inventory for planning.
compatibility: opencode
metadata:
  role: architect
  phase: discovery
  output: docs
---

## What I do

I gather objective facts about the Go repo so architectural planning is grounded:

- module(s), replace directives, major dependencies
- package layout and entrypoints
- build/test posture
- obvious layering smells (quick signals)

## When to use me

Use at the start of architectural work or before a major refactor.

## Steps (run exactly)

1. Determine module roots:

- `go env GOMOD`
- If monorepo, locate multiple `go.mod` files.

2. Capture dependency + package inventory:

- `go list -m all`
- `go list ./...`

3. Capture tree overview (not too deep):

- `find . -maxdepth 4 -print`

4. Write findings to:

- `docs/architecture/INVENTORY.md`

## Output format (INVENTORY.md)

Include:

- Modules found (+ paths)
- Entrypoints under `cmd/`
- Top-level package groups (`internal/domain`, `internal/app`, `internal/infra`, `internal/transport` if present)
- Notable risks: cycles (if go list fails), domain importing infra, giant packages

Keep it short (<= 1 page). Prefer bullets.
