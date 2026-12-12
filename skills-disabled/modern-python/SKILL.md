---
name: modern-python
description: "Use when starting or modernising a Python 3.12+ project — one pyproject.toml holding project metadata, [dependency-groups], [tool.ruff], [tool.ty] and [tool.pytest.ini_options]; uv for environments, lockfile and uv run; Ruff as linter and formatter; ty (or mypy/pyright) for type checking; pytest with strict markers and warnings-as-errors; src layout and packaging with a modern build backend; pre-commit and GitHub Actions wiring; and the language features worth adopting: PEP 695 type parameter syntax, type aliases, @override, TypeIs, ReadOnly TypedDict, itertools.batched, f-string grammar, pathlib, dataclasses with slots and kw_only, StrEnum, match statements, tomllib, zoneinfo, and asyncio.TaskGroup."
license: MIT
---

# Modern Python

Makes the agent set up and maintain Python projects on the current toolchain: `pyproject.toml` as
the single source of truth, `uv` for everything that used to need pip, virtualenv, pyenv and pipx,
Ruff replacing Black, isort and flake8, a type checker that runs in CI, pytest configured strictly,
and code written with the 3.12+ features that make older idioms obsolete.

## When to Use This Skill
- Creating a new Python package, service or CLI
- Replacing requirements.txt, setup.py, Poetry, Black, isort, flake8 or pylint with current tools
- Deciding which Python 3.12, 3.13 or 3.14 features to adopt and which legacy idioms to drop
- Wiring lint, format, type check and tests into pre-commit and CI
- Reviewing a Python codebase for outdated typing, packaging or test configuration

Depth on each tool lives in its own skill: `uv-python` (lockfiles, workspaces, Docker, scripts),
`ruff-linter` (rule families, migration), `python-type-checking` (gradual typing strategy),
`pytest-patterns` (fixtures, parametrisation); `fastapi-patterns` and `django-patterns` for frameworks.

## Workflow
1. `uv init --package <name>` (or `--app`), set `requires-python = ">=3.12"` and pin the interpreter with `uv python pin 3.13`.
2. Add runtime deps with `uv add`, dev tools with `uv add --dev ruff ty pytest pytest-cov`; commit `uv.lock`.
3. Configure Ruff, ty and pytest in `pyproject.toml` (below); delete `setup.cfg`, `.flake8`, `mypy.ini`, `pytest.ini`.
4. Adopt the `src/` layout so tests import the installed package, never the working directory.
5. Add pre-commit hooks and a CI job that runs `uv sync --locked`, `ruff check`, `ruff format --check`, `ty check`, `pytest`.
6. Modernise code incrementally: run `ruff check --select UP --fix`, then adopt PEP 695 generics and the stdlib replacements listed below.

## pyproject.toml
```toml
[project]
name = "acme-billing"
version = "0.1.0"
description = "Invoice generation service"
requires-python = ">=3.12"
dependencies = ["httpx>=0.28", "pydantic>=2.11"]

[project.scripts]
acme-billing = "acme_billing.cli:main"

[dependency-groups]            # PEP 735; uv installs `dev` by default
dev = ["ruff", "ty", "pytest>=8", "pytest-cov", "pre-commit"]

[build-system]
requires = ["uv_build"]
build-backend = "uv_build"     # hatchling is the common alternative

[tool.ruff]
target-version = "py312"
line-length = 100
src = ["src", "tests"]

[tool.ruff.lint]
select = ["E", "W", "F", "I", "B", "UP", "SIM", "C4", "PT", "RUF", "ASYNC", "S"]
ignore = ["E501"]              # formatter owns line length
[tool.ruff.lint.per-file-ignores]
"tests/**" = ["S101"]          # assert is fine in tests

[tool.ty.environment]
python-version = "3.12"
[tool.ty.rules]
possibly-unresolved-reference = "error"

[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "-ra --strict-markers --strict-config"
xfail_strict = true
filterwarnings = ["error", "ignore::DeprecationWarning:botocore.*"]
```
Layout: `src/acme_billing/__init__.py`, `tests/test_*.py`, `README.md`, `uv.lock`, `.python-version`.
No `setup.py`, no `requirements*.txt` (export one only for tools that need it: `uv export --format requirements-txt`).

## Daily Commands
| Task | Command |
|---|---|
| Install everything from the lockfile | `uv sync --locked` |
| Run anything in the env | `uv run pytest`, `uv run python -m acme_billing` |
| Add or remove a dependency | `uv add httpx` / `uv remove httpx` / `uv add --dev ruff` |
| Upgrade within constraints | `uv lock --upgrade-package httpx` or `uv lock --upgrade` |
| One-off tool without installing | `uvx ruff check .`, `uvx pyupgrade --py312-plus` |
| Lint, fix, format | `uv run ruff check --fix . && uv run ruff format .` |
| Type check | `uv run ty check` (or `uv run mypy src`, `uv run pyright`) |
| Build wheel and sdist | `uv build` |

Never `pip install` into the project env and never activate the venv in scripts; `uv run` resolves and
syncs before executing, so a stale environment cannot silently differ from the lockfile.

## Type Checking
`ty` is Astral's fast checker and fits a Ruff/uv project; `mypy --strict` and `pyright` remain valid
choices with larger plugin ecosystems. Whichever you choose, run it in CI from day one on a small
codebase, or adopt gradually on a large one (see `python-type-checking`). Typing idioms to use now:
```python
from typing import Protocol, TypeIs, override, ReadOnly, TypedDict, Self

type UserId = int                         # PEP 695 alias, lazily evaluated
type Pair[T] = tuple[T, T]

class Repo[T]:                            # PEP 695 generic class; no TypeVar boilerplate
    def get(self, id: UserId) -> T | None: ...
    def with_cache(self) -> Self: ...

def first[T](xs: list[T]) -> T:           # generic function
    return xs[0]

def is_str(x: object) -> TypeIs[str]:     # narrows in both branches, unlike TypeGuard
    return isinstance(x, str)

class Config(TypedDict):
    name: ReadOnly[str]                   # 3.13: cannot be reassigned

class JsonRepo(Repo[dict]):
    @override                             # 3.12: checker errors if the base method is renamed
    def get(self, id: UserId) -> dict | None: ...
```
Drop `from typing import List, Dict, Optional, Union` (use `list[int]`, `int | None`) and `TypeVar`
in new code. On 3.14, annotations are evaluated lazily (PEP 649/749), so `from __future__ import annotations`
is no longer needed for forward references in new projects targeting it.

## Language Features Worth Adopting
| Instead of | Use | Since |
|---|---|---|
| `for i in range(0, len(xs), n): xs[i:i+n]` | `itertools.batched(xs, n)` | 3.12 |
| nested quotes gymnastics in f-strings | `f"{', '.join(names)}"`, multi-line expressions, comments | 3.12 (PEP 701) |
| `class Color(str, Enum)` | `class Color(StrEnum)` | 3.11 |
| `tomli` / `toml` | `tomllib.loads` (read-only) | 3.11 |
| `pytz` | `zoneinfo.ZoneInfo("Europe/Berlin")` | 3.9 |
| `asyncio.gather` with manual cancellation | `async with asyncio.TaskGroup() as tg: tg.create_task(...)` | 3.11 |
| `dataclass` with `__slots__` by hand | `@dataclass(slots=True, frozen=True, kw_only=True)` | 3.10 |
| `os.path.join`, `open(...).read()` | `Path(...) / "x"`, `Path.read_text()`, `Path.walk()` | 3.12 for `walk` |
| `if isinstance(x, A) and x.kind == ...` chains | `match x: case A(kind="b"): ...` | 3.10 |
| `@deprecated` docstring note | `warnings.deprecated("use foo()")` decorator | 3.13 |
| `copy.copy(obj); obj.x = 1` | `copy.replace(obj, x=1)` for dataclasses and namedtuples | 3.13 |
| `except (A, B):` | `except A, B:` without parentheses when no `as` | 3.14 (PEP 758) |

3.13 also ships an improved REPL with multi-line editing and colour, and experimental free-threaded
(`python3.13t`) and JIT builds: do not target them in production libraries yet, but test C-extension
code against the free-threaded build if you publish wheels. 3.14 adds template strings (PEP 750,
`t"..."`), which libraries can use for safe SQL and HTML interpolation.

## Testing Setup
```python
# tests/conftest.py
import pytest
from acme_billing.db import Database

@pytest.fixture
def db(tmp_path):
    database = Database(tmp_path / "test.sqlite")
    database.migrate()
    yield database
    database.close()

# tests/test_invoice.py
import pytest
from acme_billing.invoice import total

@pytest.mark.parametrize(("lines", "expected"), [([], 0), ([(2, 300)], 600)])
def test_total(lines, expected):
    assert total(lines) == expected
```
`--strict-markers` rejects typos in `@pytest.mark.slow`; `filterwarnings = ["error"]` turns every
deprecation into a failure so upgrades surface early; `xfail_strict` makes a passing xfail a failure.
Use `pytest-cov` with `--cov=acme_billing --cov-report=term-missing` in CI; `pytest-asyncio` or
`anyio` for coroutine tests; `uv run pytest -x -q --lf` locally to rerun only last failures.

## Pre-commit and CI
```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.14.0          # pin to the Ruff version in uv.lock
    hooks:
      - id: ruff-check
        args: [--fix]
      - id: ruff-format
  - repo: https://github.com/astral-sh/uv-pre-commit
    rev: 0.9.0
    hooks:
      - id: uv-lock       # fails if pyproject changed without relocking
```
```yaml
# .github/workflows/ci.yml
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix: { python: ["3.12", "3.13", "3.14"] }
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v6
        with: { enable-cache: true, python-version: "${{ matrix.python }}" }
      - run: uv sync --locked
      - run: uv run ruff check . && uv run ruff format --check .
      - run: uv run ty check
      - run: uv run pytest --cov=acme_billing
```
The `uv-lock` hook and `--locked` in CI together guarantee the lockfile is never stale.

## Common Mistakes
- **Mixing tools**: Poetry sections, a `requirements.txt`, and `uv.lock` in one repo; pick uv and delete the rest.
- **Flat layout with tests importing the working tree**: tests pass locally and the published wheel is missing a module. Use `src/`.
- **Running Black and isort beside Ruff**: duplicate formatting with conflicting opinions; Ruff replaces both.
- **`target-version` and `requires-python` disagreeing**: Ruff suggests syntax your interpreter rejects, or misses upgrades.
- **Unpinned Python in CI**: a matrix of one version hides 3.13/3.14 deprecations until release day.
- **`Optional[X]`, `List[X]`, `TypeVar` in new code**: valid but noisy; `UP` rules rewrite most of it.
- **Catching `DeprecationWarning` by silencing all warnings**: use targeted `filterwarnings` entries per module.
- **Activating the venv in Dockerfiles or CI scripts**: use `uv run` or `uv sync` plus `.venv/bin/python` explicitly.

## Verify
- `uv sync --locked` succeeds on a clean checkout and `uv lock --check` reports no changes.
- `uv run ruff check . && uv run ruff format --check .` pass with the `select` list above.
- `uv run ty check` (or the chosen checker) passes on `src/` and `tests/`.
- `uv run pytest` passes with `filterwarnings = ["error"]` enabled.
- `uv build` produces a wheel that installs in a fresh env and `python -c "import acme_billing"` works.
- No `setup.py`, `requirements.txt`, `.flake8`, `mypy.ini` or `pytest.ini` remains; all config is in `pyproject.toml`.
- CI matrix covers every minor version in `requires-python` that you support.
