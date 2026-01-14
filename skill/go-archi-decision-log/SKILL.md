---
name: go-archi-decision-log
description: Create or update docs/architecture/DECISION_LOG.md templates, Mermaid diagrams, and required sections.
compatibility: opencode
metadata:
  role: architect
  phase: documentation
  output: docs
---

## What I do

I ensure architecture documentation exists and is consistent.

## Steps

1. Ensure directories exist:

- `mkdir -p docs/architecture`

2. If `docs/architecture/DECISION_LOG.md` does not exist, create it with:

- Decision template (date/context/decision/status)
- Mermaid component diagram template
- Mermaid sequence diagram template
- Sections for:
  - Dependency rules
  - Concurrency plan
  - Error taxonomy
  - Tradeoffs & alternatives
  - Migration plan

3. If it exists, do not rewrite—append a new “Decision Template” section if missing.

## Output rules

- Keep templates copy/pasteable.
- No project-specific claims unless already confirmed by repo evidence.
