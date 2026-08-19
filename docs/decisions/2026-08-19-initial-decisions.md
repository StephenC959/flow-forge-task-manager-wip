# Initial Decisions

Date: August 19, 2026

## Chosen Decisions

These decisions are now fixed for the initial project setup:

- Python workflow: `uv`
- frontend package manager: `npm`
- browser auth approach: HTTP-only cookie issued and managed by the backend
- default branch name: `main`

## Why These Choices Fit

### `uv`

This keeps Python dependency and virtual environment management fast while still staying close to standard Python workflows.

### `npm`

This keeps the frontend baseline simple and familiar while the project is still small.

### HTTP-only cookie auth

This fits a browser-based app well and avoids storing auth tokens in client-side browser storage. It also keeps the frontend/backend auth boundary easier to explain.

### `main`

Using `main` before the first push avoids branch-name cleanup later when the remote repository is created.

## Remaining Setup Choice

GitHub repository names cannot contain spaces or parentheses, so the requested repository title still needs a slug when the remote is created.

Recommended slug:

- `flow-forge-task-manager-wip`
