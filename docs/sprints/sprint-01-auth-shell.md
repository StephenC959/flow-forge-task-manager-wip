# Sprint 1: Auth Shell

## Sprint Goal

A new user can:

- register
- log in
- stay authenticated across page navigation
- reach an authenticated empty dashboard
- log out

## Explicitly Out Of Scope

- projects
- tasks
- workflow stages
- automation rules
- notifications
- password reset
- email verification
- teams
- roles beyond basic authenticated access

Keeping these out of Sprint 1 is a strength, not a missing feature.

## Suggested Issue Breakdown

Create these as separate GitHub issues and work them in order.

### 1. Repository bootstrap and local workflow

Outcome:

- decide package manager and Python environment approach
- scaffold empty `frontend/` and `backend/`
- establish local Postgres strategy
- add initial CI skeleton only if it supports the sprint immediately

Acceptance criteria:

- repo can install frontend and backend dependencies
- local development setup is documented
- no product features are implemented yet

### 2. Backend auth data model

Outcome:

- define the user model
- define password hashing strategy
- create initial migration plan

Acceptance criteria:

- backend can persist users in PostgreSQL
- tests cover user creation constraints
- auth approach is documented

### 3. Backend auth API

Outcome:

- registration endpoint
- login endpoint
- logout endpoint
- current-user or session-check endpoint

Acceptance criteria:

- valid credentials establish an authenticated session
- invalid credentials return consistent errors
- pytest covers happy path and common failures

### 4. Frontend auth pages

Outcome:

- registration page
- login page
- basic form validation
- API integration for auth

Acceptance criteria:

- user can register and log in from the browser
- auth errors are shown clearly
- no dashboard features beyond shell access

### 5. Protected app shell and empty dashboard

Outcome:

- authenticated route protection
- simple authenticated layout
- empty dashboard landing page

Acceptance criteria:

- unauthenticated users are redirected to login
- authenticated users reach the dashboard
- logout returns the user to a public auth screen

### 6. End-to-end auth verification

Outcome:

- Playwright test for register -> login -> dashboard
- CI runs the minimum test set for the sprint

Acceptance criteria:

- a green pipeline proves the auth happy path
- the test is reliable enough to support future feature work

## Pull Request Strategy

Try to keep one issue per PR when practical. If an issue is too large, split it before coding instead of letting the PR grow.

Good PR examples:

- `docs: define repo foundation and sprint 1`
- `feat: add backend user model and migration`
- `feat: add login and registration pages`
- `test: cover auth flow with Playwright`

## Definition Of Done For Sprint 1

- auth model decision is documented
- the user can register, log in, and log out
- the user can reach an authenticated empty dashboard
- backend auth behavior has pytest coverage
- the auth happy path has Playwright coverage
- CI runs the tests that matter for this sprint
- no extra product features slipped in

## Suggested Review Checklist

- does this PR stay within the issue scope
- is there a test proving the intended behavior
- is there any hidden architecture decision that should be documented
- is any "future-proofing" adding unnecessary complexity

## Likely Follow-Up Sprint

After Sprint 1, the next small sprint should probably introduce:

- project creation
- basic project listing
- a first authenticated domain page beyond the empty dashboard

That is a better next step than jumping straight into workflow automation rules.
