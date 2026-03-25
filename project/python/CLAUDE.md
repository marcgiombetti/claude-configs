# Python Project Additions

Use this alongside the root `project/CLAUDE.md`.

## Environment

```bash
# Create and activate virtualenv (or use uv)
uv venv && source .venv/bin/activate

# Install with dev extras
uv pip install -e ".[dev]"
# or: pip install -e ".[dev]"
```

- Always run inside the virtualenv. Never install packages globally.
- Use `uv` if available; fall back to `pip`.

## Testing

```bash
pytest                          # run all tests
pytest -x                       # stop on first failure
pytest -k "test_name"           # run matching tests
pytest --tb=short               # short tracebacks
```

- Tests live in `tests/`. Mirror the `src/` structure.
- Use `pytest` fixtures, not `unittest.TestCase`.
- Don't use `assert` in non-test code for control flow — raise proper exceptions.

## Linting & Formatting

```bash
ruff check .          # lint
ruff format .         # format
mypy .                # type check (if configured)
```

- Formatter: `ruff format` (not `black` unless project uses it).
- Line length: 88 (ruff/black default).
- Always fix lint errors before committing.

## Code Conventions

- Type hints on all public functions and methods.
- Use `pathlib.Path` over `os.path`.
- Use `dataclasses` or `pydantic` models for structured data — not raw dicts.
- Prefer `logging` over `print` for anything beyond scripts.
- Use f-strings. Not `.format()`, not `%`.
- Exceptions: be specific. Raise `ValueError`, `TypeError`, etc. — not bare `Exception`.

## Do Not

- Don't use `*` imports.
- Don't use mutable default arguments (`def f(x=[])` is a bug).
- Don't catch bare `except:` — always specify exception type.
- Don't silently swallow exceptions with an empty `except` block.
