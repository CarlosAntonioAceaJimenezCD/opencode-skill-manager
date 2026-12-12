---
name: uv-python
description: "Use when setting up or maintaining Python projects with Astral's uv — uv init, uv add and uv remove, pyproject.toml and uv.lock, uv sync with --locked or --frozen in CI, uv run, Python version management (uv python install, .python-version), uvx and uv tool install, PEP 723 inline script metadata, dev dependency groups, workspaces, migrating from pip, requirements.txt or Poetry, the uv pip interface, Docker images with cache mounts, and GitHub Actions with astral-sh/setup-uv."
license: MIT
---

# uv for Python

Makes the agent manage Python projects end to end with uv: one `pyproject.toml`, a committed
cross-platform `uv.lock`, reproducible installs in CI and Docker, and pinned Python versions,
replacing pip, pip-tools, virtualenv, pyenv, pipx and Poetry with one tool.

## When to Use This Skill
- Starting a Python app, library or script and choosing how to manage dependencies
- Moving a project off `requirements.txt`, pip-tools or Poetry
- Making CI and Docker installs reproducible and fast
- Running one-off tools (`ruff`, `httpie`) or single-file scripts with their own dependencies
- Splitting a repo into several Python packages that share one lockfile

Python language and project layout: `modern-python`; type checkers: `python-type-checking`;
container hardening: `docker-best-practices`; workflow files: `github-workflows`, `ci-cd-pipelines`.

## Workflow
1. `uv init` (or migrate, below); set `requires-python` and run `uv python pin <version>`.
2. Add runtime deps with `uv add`, dev tools with `uv add --dev`; never edit `uv.lock` by hand.
3. Commit `pyproject.toml`, `uv.lock` and `.python-version`; add `.venv/` to `.gitignore`.
4. Run everything through `uv run` so the environment is synced before each command.
5. In CI and Docker use `uv sync --locked`, so a stale lockfile fails the build instead of being rewritten.
6. Upgrade deliberately: `uv lock --upgrade-package <name>` (or `--upgrade`), review the lock diff, test.

## Projects and Dependencies
```bash
uv init myapp                    # application (add --package for a src/ layout with a build backend)
uv init --lib mylib              # library: src/ layout, build backend, py.typed
cd myapp
uv add fastapi 'httpx>=0.27'     # writes [project.dependencies] and updates uv.lock + .venv
uv add --dev pytest ruff         # goes to [dependency-groups] dev
uv add --group docs mkdocs       # any named group
uv add --optional postgres psycopg   # extra: pip install myapp[postgres]
uv remove httpx
uv lock --upgrade-package fastapi    # bump one package within its constraints
uv tree                          # dependency tree; uv tree --outdated to spot upgrades
uv run pytest -q                 # syncs .venv, then runs the command inside it
uv run --with ipython ipython    # temporary extra package for one command
```
```toml
[project]
name = "myapp"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = ["fastapi>=0.115", "httpx>=0.27"]

[dependency-groups]
dev = ["pytest>=8", "ruff"]

[tool.uv.sources]
shared-utils = { path = "../shared-utils", editable = true }
```
- `uv sync` installs the project, all default groups (`dev` is default) and removes anything extraneous.
- `uv sync --no-dev` for production; `--group docs`, `--only-group lint`, `--all-extras` as needed.
- `uv.lock` is universal: one file resolves for every platform and Python version in `requires-python`.

## Python Versions
```bash
uv python install 3.12 3.13      # managed CPython builds, no system Python needed
uv python pin 3.12               # writes .python-version; uv run/sync use it
uv python list                   # installed and downloadable versions
uv run --python 3.13 pytest      # one-off run against another version
```
The pinned version must satisfy `requires-python`. Set `UV_PYTHON_DOWNLOADS=never` where uv must
use the system interpreter only (for example in a `python:` base image).

## Tools and Scripts
```bash
uvx ruff check .                 # = uv tool run; runs in a cached, throwaway environment
uvx --from httpie http GET example.com   # package name differs from the command
uv tool install ruff             # persistent CLI on PATH (replaces pipx)
uv tool upgrade --all
```
Single-file scripts declare their own dependencies with PEP 723 inline metadata:
```python
#!/usr/bin/env -S uv run --script
# /// script
# requires-python = ">=3.12"
# dependencies = ["httpx", "rich"]
# ///
import httpx
from rich import print

print(httpx.get("https://api.github.com/repos/astral-sh/uv").json()["stargazers_count"])
```
Create or edit the block with `uv init --script fetch.py` and `uv add --script fetch.py httpx`; run
with `uv run fetch.py`. `uv lock --script fetch.py` writes a lockfile next to the script.

## Workspaces
```toml
# root pyproject.toml
[tool.uv.workspace]
members = ["packages/*"]

[tool.uv.sources]
core = { workspace = true }       # members depend on each other by name
```
One `uv.lock` covers all members. Use `uv run --package api pytest` or `uv sync --package api` to
target one member, `uv sync --all-packages` to install every member.

## Migrating
| From | Do this |
|---|---|
| `requirements.txt` | `uv init --bare` (only pyproject), then `uv add -r requirements.txt` and `uv add --dev -r requirements-dev.txt` |
| pip-tools | Keep `uv pip compile requirements.in -o requirements.txt` and `uv pip sync requirements.txt` short term, then move to `uv add` |
| Poetry | Move `[tool.poetry.dependencies]` to PEP 621 `[project]` and dev groups to `[dependency-groups]`, delete `poetry.lock`, run `uv lock`; the community tool `uvx migrate-to-uv` automates this |
| virtualenv + pip | `uv venv` then `uv pip install ...`: same commands, much faster |
| Something still needs requirements.txt | `uv export --format requirements.txt --no-dev -o requirements.txt` |

The `uv pip` interface works on the active or `.venv` environment and does not touch `uv.lock`;
use it for legacy flows, not as the project workflow. `--system` targets the system Python.

## Docker
```dockerfile
FROM python:3.12-slim
COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/   # pin a version tag or digest in production
ENV UV_COMPILE_BYTECODE=1 UV_LINK_MODE=copy UV_PYTHON_DOWNLOADS=never
WORKDIR /app

# Dependencies first: this layer is reused until uv.lock or pyproject.toml changes
RUN --mount=type=cache,target=/root/.cache/uv \
    --mount=type=bind,source=uv.lock,target=uv.lock \
    --mount=type=bind,source=pyproject.toml,target=pyproject.toml \
    uv sync --locked --no-install-project --no-dev

COPY . /app
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --locked --no-dev

ENV PATH="/app/.venv/bin:$PATH"
CMD ["python", "-m", "myapp"]
```
- `UV_LINK_MODE=copy` avoids hard-link warnings because the cache mount is a different filesystem.
- `UV_COMPILE_BYTECODE=1` precompiles `.pyc` for faster container start.
- Add `.venv` to `.dockerignore`. For a slimmer image, sync in a builder stage and copy `/app/.venv` into the runtime stage (same Python path in both).

## GitHub Actions
```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: astral-sh/setup-uv@v7
        with:
          enable-cache: true               # cache keyed on uv.lock (default "auto" on GitHub-hosted runners)
      - run: uv python install             # reads .python-version
      - run: uv sync --locked --all-extras
      - run: uv run pytest
```
For a version matrix pass `python-version: ${{ matrix.python }}` to `setup-uv`. Outside setup-uv,
run `uv cache prune --ci` before saving a cache.

## Common Mistakes
- **Not committing `uv.lock`**: every install re-resolves. Commit it for apps and libraries alike.
- **`uv sync` without `--locked` in CI**: silently updates the lock. `--locked` fails if it is stale; `--frozen` skips the check entirely (use only when the lock was validated earlier).
- **Mixing `uv pip install` into a uv project**: the package is not in `pyproject.toml` and the next `uv sync` removes it. Use `uv add`.
- **Activating `.venv` and calling `pip`**: uv venvs have no pip by default; use `uv add` or `uv pip`.
- **Copying the whole source before syncing in Docker**: busts the dependency layer on every code change.
- **`uvx` for a project's own dev tools**: unpinned; put them in the `dev` group and use `uv run`.

## Verify
- `uv lock --check` (or `uv sync --locked`) passes on a clean checkout.
- `rm -rf .venv && uv sync && uv run pytest` succeeds.
- `uv run python -c "import sys; print(sys.version)"` matches `.python-version`.
- Docker rebuild after a code-only change reuses the dependency layer.
