---
name: rust-idioms
description: "Use when writing, reviewing, or refactoring Rust — ownership/borrowing, lifetimes, error handling (Result, ?, thiserror, anyhow), iterator chains, traits and generics, newtypes, clippy fixes, and unnecessary clone/unwrap removal."
license: MIT
---

# Rust Idioms

## When to Use This Skill
- Writing new Rust modules or crates
- Borrow-checker errors that tempt you to sprinkle `.clone()`
- Designing public APIs and error types
- Addressing `cargo clippy` warnings

## Ownership
- Take `&str` / `&[T]` / `&Path` in parameters; return owned `String`/`Vec<T>`.
- Accept `impl AsRef<Path>` or `impl Into<String>` when callers have varied types.
- Clone only when you truly need two owners; for shared ownership use `Rc`/`Arc`.
- Restructure instead of fighting: split borrows by field, compute values before mutable borrows, or use indices.
- `Option::take`, `std::mem::take/replace` move out of `&mut` places.

## Errors
```rust
#[derive(Debug, thiserror::Error)]
pub enum ConfigError {
    #[error("config file not found: {0}")]
    NotFound(PathBuf),
    #[error("invalid config")]
    Parse(#[from] toml::de::Error),
}

pub fn load(path: &Path) -> Result<Config, ConfigError> {
    let text = std::fs::read_to_string(path)
        .map_err(|_| ConfigError::NotFound(path.to_owned()))?;
    Ok(toml::from_str(&text)?)
}
```
- Libraries: typed errors with `thiserror`. Applications: `anyhow::Result` with `.context("...")`.
- `unwrap()`/`expect()` only for true invariants; write `expect` messages that say why it can't fail.

## Iterators
```rust
let total: u64 = orders.iter()
    .filter(|o| o.paid)
    .map(|o| o.cents)
    .sum();
let by_id: HashMap<_, _> = users.into_iter().map(|u| (u.id, u)).collect();
let parsed: Result<Vec<i32>, _> = lines.iter().map(|l| l.parse()).collect();
```
Prefer iterator chains over index loops; collect into `Result` to stop at the first error.

## Types and traits
- Newtypes (`struct UserId(u64)`) prevent mixing up primitives.
- Enums over boolean flags and stringly-typed states; match exhaustively.
- Derive `Debug, Clone, PartialEq, Eq, Hash, Default` where meaningful.
- Implement `From`/`TryFrom`, `Display`, `FromStr` instead of ad-hoc conversion functions.
- Generics (`fn f<T: Trait>`) for static dispatch; `dyn Trait` when you need heterogeneous collections.

## Tooling
- `cargo fmt`, `cargo clippy -- -D warnings`, `cargo test`, `cargo doc --open`.
- Use `#[must_use]` on functions whose results shouldn't be ignored.

## Rules
- No `unsafe` without a `// SAFETY:` comment explaining the invariant.
- Avoid `Rc<RefCell<_>>` webs; they usually signal a design that wants ownership in one place.
- Prefer `&mut self` methods over interior mutability.
- Keep `pub` surface minimal; use `pub(crate)`.
