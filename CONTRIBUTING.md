# Contributing to `futminna-campus-transit-oss`

Thank you for contributing to the open-source campus shuttle tracking API and mobile client.

## Branch Naming
Use lowercase, hyphen-separated branches prefixed by scope:
- `feat/<short-description>` (e.g., `feat/shuttle-eta-endpoint`)
- `fix/<short-description>` (e.g., `fix/gps-heartbeat-timeout`)
- `docs/<short-description>` (e.g., `docs/api-auth-guide`)
- `chore/<short-description>` (e.g., `chore/ci-lint-setup`)

## Commit Messages (Conventional Commits)
Format commits as `<type>(<optional-scope>): <summary>` in imperative mood:
- `feat`: new user-facing or API functionality
- `fix`: bug fixes
- `docs`: documentation changes
- `refactor`: code changes that neither fix bugs nor add features
- `test`: adding or updating tests
- `chore`: tooling, build, or dependency updates

Example: `feat(api): add route polling endpoint for Bosso campus`

## Pull Request Criteria
1. Branch from an up-to-date `main` branch and keep changes focused.
2. Link the related issue using `Closes #<issue-number>`.
3. Ensure unit/integration tests and linters pass locally.
4. Include API contract updates or UI screenshots when behavior changes.
5. Obtain at least one maintainer review and resolve all review threads before merging.
