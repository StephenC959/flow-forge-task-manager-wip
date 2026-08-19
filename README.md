# Workflow Automation Platform

Portfolio project for building a professional full-stack workflow automation product incrementally.

The goal is not to generate the whole application at once. The goal is to practice a real development process:

- define scope in GitHub issues
- work on short-lived feature branches
- open small pull requests
- write tests with the feature
- keep CI green
- document decisions as the project evolves

## Current Foundation

This repository currently contains project-planning and workflow guidance only. Application code should be added in small slices, starting with Sprint 1 auth.

- Project foundation: [docs/foundation.md](docs/foundation.md)
- Initial technical decisions: [docs/decisions/2026-08-19-initial-decisions.md](docs/decisions/2026-08-19-initial-decisions.md)
- First sprint plan: [docs/sprints/sprint-01-auth-shell.md](docs/sprints/sprint-01-auth-shell.md)
- Contributor and AI-agent guide: [AGENTS.md](AGENTS.md)

## Recommended Repository Shape

```text
.
|-- .github/
|   |-- ISSUE_TEMPLATE/
|   `-- pull_request_template.md
|-- backend/
|   `-- README.md
|-- frontend/
|   `-- README.md
|-- e2e/                  # Playwright end-to-end tests
|-- docs/
|   |-- decisions/
|   `-- sprints/
|-- infra/                # Docker, deployment, or environment files when needed
|-- scripts/
|-- AGENTS.md
`-- README.md
```

This is a monorepo with clear frontend and backend boundaries, plus shared project docs at the top level.

## Working Principles

- Keep the backend as a modular monolith until complexity proves otherwise.
- Keep Sprint 1 limited to registration, login, logout, and an authenticated empty dashboard.
- Do not add workflow stages, automations, notifications, or team features in Sprint 1.
- Prefer explicit decisions over silent architectural drift.

## Early Decisions To Make

- Repository slug for GitHub, since spaces and parentheses are not valid in repo names
- Default branch naming before first push: keep `master` or rename to `main`

Current decisions and remaining choices are described in [docs/foundation.md](docs/foundation.md) and [docs/decisions/2026-08-19-initial-decisions.md](docs/decisions/2026-08-19-initial-decisions.md).
