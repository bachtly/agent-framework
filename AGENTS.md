# AGENTS.md

Instructions for coding agents. Project goal and context: see README.md.

## Layout and naming

uv workspace. Prefix is `baf_`. Ordinary packages (not namespace), src layout.

| Folder                  | Distribution         | Import                |
|-------------------------|----------------------|-----------------------|
| `core/`                 | `baf-core`           | `baf_core`            |
| `adapters/tau2/`        | `baf-tau2`           | `baf_tau2`            |
| `agents/retail-support/`| `baf-retail-support` | `baf_retail_support`  |

Each member: `pyproject.toml`, `src/<pkg>/` (with `py.typed`), `tests/`, `README.md`.
Root `pyproject.toml` holds workspace, dev tools, pytest, ruff, mypy and import-linter config.

## Commands

- Setup: `uv sync`
- Test: `uv run pytest`
- Lint: `uv run ruff check .` and `uv run ruff format --check .`
- Types: `uv run mypy`
- Boundaries: `uv run lint-imports`
- Unused/missing deps, per member: `cd <member> && uv run --project <root> deptry .`
- Core in isolation: `uv sync --package baf-core --no-dev`

## Test markers

- `eval`: paid or non-deterministic LLM evals.
- `live`: calls real external APIs.

Both are deselected by default. Never run them unless asked: they cost money.

## Boundary rules (enforced by import-linter)

- `baf_core` must not import `baf_tau2` or `baf_retail_support`.
- Adapters must not import agents.
- Dependencies point toward core only.

## Do not

- Commit secrets, credentials or large data files. Use public or synthetic data only.
- Add a shared agent template before a second agent exists (rule of three).
- Add dependencies without a reason; keep `core/` small.
