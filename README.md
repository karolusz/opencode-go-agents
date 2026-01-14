# OpenCode Go Agents (Contract First Approach)

![Go](https://img.shields.io/badge/Go-1.20%2B-blue?logo=go)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)
![OpenCode](https://img.shields.io/badge/OpenCode-compatible-purple)
![Architecture](https://img.shields.io/badge/Architecture-contract--first-orange)
![Status](https://img.shields.io/badge/Status-stable-brightgreen)

A contract-first workflow for designing, implementing, and reviewing Go systems using **OpenCode subagents**.

This repository provides:

- clear role separation (Orchestrator, Architect, Go Engineer/Builder, Reviewer)
- durable architecture contracts stored as files
- idiomatic Go implementation guidance (Effective Go)
- repeatable, objective reviews
- optional framework-specific skills (Gin, Gorilla Mux, GORM)

The goal is simple:

> Design clearly. Implement idiomatically. Review consistently.

---

## Why this exists

Most engineering workflows break down because:

- architecture decisions are implicit or lost
- implementation drifts from intent
- reviews are subjective and inconsistent

This playbook addresses that by:

- separating design from implementation
- forcing decisions into shared artifacts
- making handoffs explicit and auditable
- preventing undocumented redesigns

---

## The agents

### Orchestrator (primary)

Responsible for workflow control.

- routes work between architect, engineer, and reviewer
- enforces phase order (architecture → implementation → review)
- enforces required artifacts
- handles escalations and change orders
- never designs or implements itself

---

### Architect

Responsible for system design and contracts.

- models the domain and boundaries
- defines interfaces and concurrency strategy
- specifies error contracts
- produces the architecture contract and work order
- resolves change orders

**Outputs**

- `docs/architecture/DECISION_LOG.md`
- `docs/architecture/WORK_ORDER.md`

---

### Go Engineer

Responsible for implementation.

- implements exactly what is written in the contract
- writes idiomatic, maintainable Go
- adds appropriate tests
- escalates ambiguity instead of guessing

**Output**

- `docs/architecture/IMPLEMENTATION_REPORT.md`

---

### Reviewer

Responsible for quality and correctness.

- validates implementation against the written contract
- enforces Effective Go and concurrency safety
- uses framework-specific review checklists
- escalates contract violations or implementation issues

---

## Workflow overview

```
User Prompt
   ↓
Orchestrator
   ↓
Architect → DECISION_LOG + WORK_ORDER
   ↓
Go Engineer → Code + Tests + IMPLEMENTATION_REPORT
   ↓
Reviewer → Approve or Escalate
```

**Rule of thumb**

If it isn’t written in `docs/architecture/`, it isn’t a contract.

---

## Repository layout

```
.
├── agents/
│   ├── go-orchestrator.yaml
│   ├── go-architect.yaml
│   ├── go-builder.yaml
│   └── go-reviewer.yaml
│
├── .opencode/
│   └── skill/
│       ├── go-gin/
│       ├── go-gorilla-mux/
│       ├── go-gorm/
│       ├── go-archi-discovery/
│       ├── go-archi-decision-log/
│       ...
│
├── README.md
└── LICENSE
```

---

## Architecture artifacts

### DECISION_LOG.md

- architecture decisions (ADRs)
- domain model and boundaries
- concurrency model
- error strategy
- migration notes

### WORK_ORDER.md

- implementation checklist
- scope (files/packages)
- acceptance criteria

### IMPLEMENTATION_REPORT.md

- what was built
- tests added and commands run
- deviations or follow-ups

These files are the shared memory between agents.

---

## Example prompts

### New feature (full workflow)

```
Add a new HTTP API endpoint for creating and retrieving repayment plans.
Design the architecture first, then implement it in Go.
```

---

### Architecture only

```
Design the architecture for adding repayment plans.
Focus on domain modeling, interfaces, and error handling.
```

---

### Implementation only

```
Implement the repayment plan feature described in
docs/architecture/DECISION_LOG.md under “Repayment Plan v1”.
```

---

### Review only

```
Review the repayment plan implementation and confirm it matches the written architecture contract.
```

---

### Change request mid-implementation

```
While implementing the repayment plan feature, we realized cancellation is required.
Please update the architecture and adjust the implementation plan.
```

---

### Small refactor

```
Refactor the repayment plan HTTP handlers to improve readability and tests.
No architecture changes needed.
```

---

## Framework skills (optional)

This repository includes advisory skills for common Go frameworks:

- HTTP: Gin, Gorilla Mux
- Persistence: GORM

Each framework includes:

- implementation guidance (best practices and anti-patterns)
- reviewer checklists for consistent PR reviews (pending)

---

## Philosophy

- clarity over cleverness
- explicit contracts over tribal knowledge
- small interfaces, small packages
- errors are part of the API
- concurrency must have ownership
- reviews should be repeatable, not opinionated

---

## License

MIT — use it, adapt it, ship it.

---

## Contributing

Ideas welcome:

- additional framework skills (chi, sqlc, ent, fiber)
- CI integrations
- visualization tooling for architecture docs

Open an issue or pull request.
