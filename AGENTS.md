# AGENTS.md

## Project Context

This repository is a portfolio project for a workflow automation platform. The primary learning goal is to practice professional software development process while building the product incrementally.

Current product direction:

- React + TypeScript frontend
- Python + FastAPI backend
- PostgreSQL
- SQLAlchemy
- `pytest` and Playwright
- Docker
- GitHub Actions

## Development Philosophy

- Build in small slices, not large generated drops.
- Prefer GitHub issue -> branch -> PR -> review -> merge.
- Keep pull requests small enough to review comfortably.
- Add tests with the behavior, not as a cleanup phase later.
- Avoid speculative abstractions and "future-proof" features that are not needed yet.

## Scope Guardrails

For Sprint 1, the only product outcome is:

- a user can register
- a user can log in
- a user can access an authenticated empty dashboard
- a user can log out

Do not add any of the following unless explicitly asked:

- project management features
- task workflows
- automation rules
- notifications
- email verification
- password reset
- teams, invitations, or RBAC
- background job infrastructure

## Architecture Guardrails

- Treat the backend as a modular monolith unless the user explicitly wants a different direction.
- Keep frontend and backend boundaries clear.
- Put trusted business rules in the backend, not only in the frontend.
- Prefer browser-safe auth patterns and call out auth tradeoffs explicitly before locking them in.
- Avoid introducing new frameworks or services unless they solve an immediate problem.

## Repository Guidance

Planned repository shape:

```text
backend/
frontend/
e2e/
docs/
infra/
scripts/
```

Use `docs/` for sprint plans, architecture notes, and future decision records.

## Working Conventions For Agents

- Inspect the repo before proposing major changes.
- Explain important architectural choices instead of making them silently.
- When a decision has meaningful tradeoffs, recommend a default and surface the choice to the user.
- Keep implementation aligned with the active sprint scope.
- Update docs when a decision or convention changes.

## Testing Expectations

- backend behavior: `pytest`
- end-to-end user flow: Playwright
- avoid adding extra testing tools unless requested or clearly justified

## Change Management

- prefer one issue per PR where practical
- keep branch names tied to issue numbers
- note assumptions when local context is missing
- do not expand scope just because a related feature seems useful

## When Unsure

Choose the smaller, more teachable, easier-to-review option and document the tradeoff.
