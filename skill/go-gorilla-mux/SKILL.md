---
name: go-gorilla-mux
description: Best practices, patterns, and anti-patterns for github.com/gorilla/mux routing in Go services.
compatibility: opencode
metadata:
  role: go-engineer
  domain: http
  framework: gorilla-mux
---

## Goal

Help implement HTTP routing with gorilla/mux in a clear, idiomatic, maintainable way.

This skill does NOT impose architecture. It focuses on good routing hygiene and handler patterns.

---

## Use when

- Adding/changing HTTP routes, middleware, versioning, or handler wiring using mux.

---

## Recommended patterns

### 1) Keep routing declarative and centralized

- Register routes in one place (main wiring or a router/setup package).
- Keep route registration separate from handler logic.

Prefer:

- one function to build router
- subrouters per API group (e.g., /api/v1)

Avoid:

- routes registered across random packages
- handlers that self-register routes

---

### 2) Use subrouters for grouping + shared middleware

Use subrouters to:

- apply PathPrefix + shared middleware
- group versioned endpoints
- separate public vs admin routes

Guideline:

- shallow nesting (1–2 levels) is usually enough
- keep matchers readable (regex matchers only when necessary)

Avoid:

- deeply nested subrouters
- heavy regex matchers for everything

---

### 3) Be explicit with HTTP methods

Always specify methods for handlers.

Prefer:

- `.Methods(http.MethodGet, http.MethodPost, ...)`

Avoid:

- implicit “matches all methods” unless truly intended

---

### 4) Route variables and validation

- Use route vars for identity (`/users/{id}`).
- Validate extracted vars early.
- Convert to typed IDs at the edge (transport).

Avoid:

- passing raw strings deep into core logic (unless that’s the domain type)

---

### 5) Middleware discipline

Use middleware for cross-cutting concerns:

- request IDs, logging, authn/authz, metrics, panic recovery

Rules:

- middleware should be deterministic and side-effect-minimal
- middleware should not contain business logic

Avoid:

- middleware that performs database operations
- middleware that hides control flow or swallows errors silently

---

### 6) Testing approach

Test routing + handlers with `net/http/httptest`:

- build router
- send requests
- assert status/body/headers

Avoid:

- tests that require live sockets
- tests that depend on timing/sleeps

---

## Common anti-patterns checklist

- Giant router file with 200+ routes and no grouping
- Overusing regex matchers
- Handlers doing business logic or direct DB calls
- Middleware doing domain work
- No method constraints on routes
- “Helper” packages hiding routing logic

---

## Output

Guidance only (no files written).
