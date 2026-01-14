---
name: go-gin
description: Best practices, patterns, and anti-patterns for the Gin web framework (routing, middleware, binding, error handling).
compatibility: opencode
metadata:
  role: go-engineer
  domain: http
  framework: gin
---

## Goal

Use Gin as a transport layer efficiently and safely, keeping handlers thin and behavior explicit.

This skill does NOT impose architecture; it focuses on pragmatic Gin usage.

---

## Use when

- Creating or modifying Gin routes/handlers/middleware
- Introducing binding/validation
- Standardizing error mapping

---

## Recommended patterns

### 1) Prefer explicit engine configuration

Prefer:

- `r := gin.New()`
- explicitly add middleware you want (logger, recovery, request ID, etc.)

Avoid:

- relying on implicit defaults if you don’t know what they do

---

### 2) Keep handlers thin

Handlers should:

- parse input (params/query/body)
- validate
- call use-case/core logic
- map errors to responses

Avoid:

- passing `*gin.Context` into deeper layers
- business logic inside handlers
- direct DB calls inside handlers

---

### 3) Binding + validation (be deliberate)

Prefer:

- `ShouldBind...` variants so you control the response on error
- explicit validation and explicit JSON responses

Be careful:

- “Must bind” methods can abort and write headers early; avoid mixing with custom response writes.

Avoid:

- binding directly into domain entities
- accepting unknown/unvalidated fields silently (unless explicitly desired)

---

### 4) Centralize error mapping

Prefer:

- one error-handling middleware that:
  - reads accumulated errors
  - maps to consistent status codes + JSON error schema

Avoid:

- inconsistent per-handler error formatting
- leaking raw internal errors to clients

---

### 5) Context usage

Prefer:

- `ctx := c.Request.Context()` for downstream calls
- derive timeouts/deadlines at request boundaries

Avoid:

- storing context on structs
- spawning goroutines without cancellation and ownership

---

### 6) Testing approach

Use `httptest.NewRecorder()` and `http.NewRequest()` with the Gin engine.

Avoid:

- tests that sleep
- tests that depend on global Gin mode unless required

---

## Common anti-patterns checklist

- Passing `*gin.Context` outside transport
- Using MustBind and then writing custom headers/body afterwards
- Handlers doing orchestration + business logic + DB calls
- Error handling is inconsistent across endpoints
- Middleware that performs domain operations
- Global mutable state for dependencies

---

## Output

Guidance only (no files written).
