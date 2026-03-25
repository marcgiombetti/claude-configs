# [Project Name]

[One or two sentences: what this project does and its primary tech stack.]

## Commands

```bash
# Install dependencies
[e.g. npm install / pip install -e ".[dev]" / go mod download]

# Run dev server
[e.g. npm run dev]

# Run tests
[e.g. npm test / pytest / go test ./...]

# Run a single test
[e.g. npm test -- path/to/test / pytest path/to/test.py::test_name]

# Lint
[e.g. npm run lint / ruff check . / golangci-lint run]

# Format
[e.g. npm run format / ruff format . / gofmt -w .]

# Build
[e.g. npm run build / go build ./...]
```

Always run lint + tests before considering a task done.

## Architecture

[Brief description: key directories, how the app is structured, important abstractions.]

```
src/
  [describe key subdirs]
tests/
```

## Code Style

- [Language-specific convention, e.g. "snake_case for Python, camelCase for JS"]
- Prefer explicit over clever.
- Keep functions small and single-purpose.
- [Any project-specific conventions, e.g. "All API responses use the Result<T> wrapper"]

## Workflow

- Branch from `main`. Name branches `<type>/<short-description>` (e.g. `fix/auth-token-expiry`).
- PRs must pass lint and tests before merge.
- Don't merge your own PRs.
- Commits follow Conventional Commits: `feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, `test:`.

## Do Not

- Don't modify `[config file / migration / generated file]` by hand.
- Don't commit directly to `main`.
- Don't introduce new dependencies without discussion.
- Don't break [any existing public API / the DB schema / auth flow] without a migration plan.
