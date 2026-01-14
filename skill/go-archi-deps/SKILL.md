---
name: go-archi-deps
description: Build dependency evidence for a go project and flag import cycles or resolution failures.
compatibility: opencode
metadata:
  role: architect
  phase: discovery
  output: artifacts
---

## What I do

I generate a dependency snapshot and detect obvious cycle/build failures.

## Steps

1. Run:

- `go list -deps -json ./... > .opencode/artifacts/go_deps.json`

If it fails, capture stderr:

- `go list -deps -json ./... 1> .opencode/artifacts/go_deps.json 2> .opencode/artifacts/go_deps.err`

2. If failure occurred:

- summarize the likely cause (cycle vs build tag vs missing toolchain)
- write a short note into `docs/architecture/INVENTORY.md` under “Build blockers”

## Notes

- This skill is evidence-gathering. It does not refactor anything.
- If cycles exist, recommend: extract shared types/interfaces into a third package or invert dependency via ports.
