---
name: python-type-checking
description: "Use when adding or enforcing Python type hints with mypy or pyright — configuration and gradual strictness, Protocol/TypeVar/generics, TypedDict, dataclasses, overloads, Any containment, stubs for untyped libraries, and CI gates."
license: MIT
---

# Python Type Checking

## When to Use This Skill
- Introducing types to an untyped codebase
- Tightening a checker to strict mode
- Confusing errors around Optional, generics, or callbacks

## Configuration
```toml
[tool.mypy]
python_version = "3.12"
strict = true
warn_unreachable = true
[[tool.mypy.overrides]]
module = ["legacy.*"]
ignore_errors = true            # ratchet: remove modules from here over time
[[tool.mypy.overrides]]
module = ["untyped_lib.*"]
ignore_missing_imports = true
```
Pyright: `[tool.pyright] typeCheckingMode = "strict"` (or `basedpyright`).

## Gradual adoption
1. Run the checker in basic mode on the whole repo; fix or ignore existing errors.
2. Type new code strictly; annotate module boundaries (public functions) first.
3. Move modules from the ignore list to strict one by one.
4. Fail CI on new errors.

## Modern syntax
```python
from typing import Protocol, TypedDict, Self, overload
from collections.abc import Callable, Iterable

def first[T](items: Iterable[T]) -> T | None:   # PEP 695 (3.12+)
    return next(iter(items), None)

class Closer(Protocol):
    def close(self) -> None: ...

class UserRow(TypedDict):
    id: int
    email: str
    nickname: str | None

Handler = Callable[[str, int], bool]
```
- `X | None` instead of `Optional[X]`; built-in generics (`list[int]`).
- `Protocol` for duck typing instead of ABCs when you don't own the classes.
- `@dataclass(frozen=True, slots=True)` for value objects.
- `@overload` when the return type depends on argument types.
- `Literal["asc", "desc"]` for fixed string options; `Final` for constants.

## Containing Any
- Parse external data (JSON, env, requests) at the edge into typed models (pydantic, msgspec, attrs).
- `cast()` is an assertion you're making — use sparingly; prefer `isinstance` narrowing.
- `# type: ignore[code]` with the specific error code and a reason.

## Rules
- Type public APIs fully; let inference handle locals.
- Don't annotate `self`/return of `__init__` beyond `-> None`.
- Install `types-*` stub packages for popular untyped libs.
- Run the checker in CI and pre-commit with the same version as developers.
