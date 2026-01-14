---
name: go-gorm
description: Best practices, patterns, and anti-patterns for GORM (context, transactions, eager loading, errors, model mapping).
compatibility: opencode
metadata:
  role: go-engineer
  domain: persistence
  framework: gorm
---

## Goal

Use GORM predictably: explicit queries, clear transactions, controlled context, and safe error mapping.

This skill does NOT impose architecture. It focuses on sound GORM usage.

---

## Use when

- Implementing repositories/adapters using GORM
- Adding transactions
- Debugging performance problems (N+1, large preloads)
- Defining error-mapping strategy

---

## Recommended patterns

### 1) Always use context for DB operations

Prefer:

- `db.WithContext(ctx)` (or equivalent) for every request-scoped operation
- deadlines/timeouts defined at the boundary (request or job runner)

Avoid:

- background contexts for request work
- long-running queries without cancellation

---

### 2) Prefer transaction helper patterns

Prefer:

- `db.Transaction(func(tx *gorm.DB) error { ... })`
  - explicit success/failure
  - automatic commit/rollback

Avoid:

- manual Begin/Commit sprinkled across many call sites
- very large transaction scopes

---

### 3) Keep DB models explicit (and map intentionally)

Prefer:

- DB/persistence structs that reflect schema concerns
- explicit mapping into/out of domain types when domain invariants matter

Avoid:

- GORM tags and hooks inside core domain entities
- letting schema shape dictate domain shape

---

### 4) Prevent N+1 with eager loading (carefully)

Prefer:

- `Preload` (separate queries) when you need associations
- `Joins` when you want join-based eager load and it fits the model

Guideline:

- preload only what you need
- avoid “preload everything” by default

Avoid:

- lazy association access in loops that causes N+1 queries
- preloading deep graphs by default without measuring

---

### 5) Error handling and translation

Prefer:

- check `result.Error` on every operation
- map DB constraint errors to stable application errors
- treat not-found as a first-class case (not a generic 500)

Avoid:

- returning raw GORM/driver errors directly to callers
- string matching on error messages
- assuming all “not found” situations behave the same across query methods

---

### 6) Performance and operational hygiene

Prefer:

- explicit indexes in migrations (outside GORM)
- logging configured consciously (avoid overly chatty logs in prod)
- avoid running migrations implicitly on startup unless explicitly intended

Avoid:

- AutoMigrate in production paths unless you’ve committed to it as a strategy
- giant repository methods that become mini-services

---

## Common anti-patterns checklist

- Global \*gorm.DB used everywhere without explicit wiring
- No WithContext; queries can’t be cancelled
- Transaction scope includes external API calls
- N+1 queries from per-row association loading
- GORM callbacks used to enforce core business rules
- Domain structs covered in gorm tags

---

## Output

Guidance only (no files written).
