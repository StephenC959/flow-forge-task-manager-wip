# Project Foundation

## Purpose

This document sets a small, professional foundation for building the platform incrementally. It is intentionally biased toward a clean learning process over premature completeness.

## Recommended Repository Structure

Use a monorepo with separate frontend and backend applications:

```text
.
|-- backend/
|   |-- app/
|   |   |-- api/
|   |   |-- core/
|   |   |-- domain/
|   |   |-- models/
|   |   `-- services/
|   `-- tests/
|-- frontend/
|   |-- src/
|   |   |-- app/
|   |   |-- features/
|   |   |-- components/
|   |   `-- lib/
|   `-- public/
|-- e2e/
|-- docs/
|   `-- sprints/
|-- infra/
`-- scripts/
```

Why this shape:

- `backend/` and `frontend/` stay independently runnable and testable.
- `e2e/` lives at the top level because Playwright validates the whole product, not only the frontend.
- `docs/` keeps architecture, sprint plans, and future decision records out of application folders.
- `infra/` is reserved for Docker and deployment concerns so app code does not absorb environment noise.

## Development Environment Strategy

### Recommendation

Use a hybrid local setup early:

- run PostgreSQL in Docker
- run FastAPI locally
- run the React app locally

Why:

- it keeps local feedback loops fast
- it still gives you a consistent database environment
- it avoids turning every small frontend/backend change into container work

Use full Docker orchestration later for integration parity and deployment rehearsals, not as the first local-development requirement.

### Suggested Early Setup

- `backend/` has its own Python environment and dependency manifest
- `frontend/` has its own Node package manifest
- a future `docker-compose.yml` should start PostgreSQL only at first
- secrets stay in uncommitted `.env` files with committed `.env.example` files once implementation begins

## Recorded Decisions

The initial repo-wide decisions recorded on August 19, 2026 are:

- Python workflow: `uv`
- frontend package manager: `npm`
- Sprint 1 auth transport: HTTP-only cookie managed by the backend
- default branch target: `main`

See [docs/decisions/2026-08-19-initial-decisions.md](decisions/2026-08-19-initial-decisions.md) for the rationale and remaining open items.

## Backend and Frontend Boundaries

### Backend owns

- authentication and authorization rules
- persistence and database migrations
- workflow business logic
- automation rule evaluation
- audit-friendly server behavior

### Frontend owns

- routing and page composition
- form state and user interaction
- authenticated UI state
- calling backend APIs through a thin client layer

### Shared rule

The frontend should never contain business rules that must be trusted by the system. Validation may exist in both places for UX, but the backend remains authoritative.

## Initial Development Conventions

### Repository workflow

- use GitHub issues before starting feature work
- keep branches short-lived and tied to one issue where practical
- open pull requests early and keep them small
- merge only when tests pass and scope matches the issue

### Branch naming

Recommended format:

- `feature/<issue-number>-short-description`
- `fix/<issue-number>-short-description`
- `chore/<issue-number>-short-description`

### Commit style

Keep commit messages simple and searchable:

- `feat: add registration endpoint contract`
- `test: cover login failure cases`
- `docs: define sprint 1 scope`

You do not need to adopt the entire Conventional Commits spec unless you want automated release tooling later.

### Testing conventions

- backend behavior is covered with `pytest`
- end-to-end auth flow is covered with Playwright
- avoid adding extra test frameworks until they solve a real problem

This keeps the first sprint aligned with the stack you already chose.

### CI conventions

The first CI workflow should eventually do only a few things:

- backend tests
- frontend type check and build
- Playwright end-to-end test for the auth happy path

Do not try to build a complex pipeline before there is enough code to justify it.

## Important Architectural Choices

### 1. Monorepo over split repositories

Recommendation: use one repository for the portfolio project.

Why:

- auth and workflow changes will often touch both apps
- one PR can represent one vertical slice
- CI and documentation stay simpler while the product is still small

### 2. Modular monolith over microservices

Recommendation: keep one FastAPI backend application for now.

Why:

- your learning goal is product development process, not distributed systems overhead
- automation logic can live in a dedicated backend module without being a separate service
- PostgreSQL plus a clean domain/service structure will take you far before extraction is needed

### 3. Top-level end-to-end tests

Recommendation: put Playwright tests in `e2e/`.

Why:

- they verify browser plus API plus database behavior together
- they reflect user-visible workflows, not just frontend rendering

### 4. Delay workflow-engine complexity

Recommendation: do not choose queues, background workers, or rule engines in Sprint 1.

Why:

- none of that is required to register, log in, and reach an empty dashboard
- deferring complexity is part of a professional process, not a shortcut

## Decisions You Should Make Explicitly

These are worth deciding before implementation starts, because they influence many downstream choices.

### Auth model

Choose one:

- server-side session stored in the database
- JWT-based auth issued by the backend and stored in an HTTP-only cookie

Status: chosen.

Recommendation applied: use an HTTP-only cookie approach instead of browser storage.

### Frontend package manager

Choose one:

- `npm` for familiarity and zero extra tooling
- `pnpm` for speed and disk efficiency

Status: chosen `npm`.

### Python dependency workflow

Choose one:

- `venv` + `pip` for simplicity
- `uv` for fast modern workflows
- Poetry for a more opinionated dependency manager

Status: chosen `uv`.

### API error shape

Decide early whether your API will return a standard error envelope. You do not need a large spec now, but agreeing on a consistent shape avoids frontend drift later.

### Default branch naming

Status: rename to `main` before first push.

## What Not To Do Yet

- do not add task management features in Sprint 1
- do not add automation rules in Sprint 1
- do not add notifications beyond a stubbed future concept
- do not add RBAC, teams, invitations, or multi-tenancy yet
- do not adopt extra infrastructure just because it may be useful later

Small scope is a feature here.
