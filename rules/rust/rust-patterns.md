---
paths: ["**/*.rs", "**/Cargo.toml", "**/Cargo.lock", "**/rustfmt.toml", "**/deny.toml"]
---

# Rust idioms — UNCOMPROMISING level

Rust instantiation of `rules/common/coding-style.md` and
`rules/common/oop-design.md`. Tooling (clippy, rustfmt, cargo-deny,
nextest, coverage) lives in `rules/rust/lint-strict.md`. Many principles
of this config are enforced by the compiler here: typing is strict by
construction, immutability is the default, and there is no `null`.

## Ownership and borrowing

- Borrow by default: take `&str`, `&[T]`, `&Path`, `impl AsRef<Path>` in
  parameters, never `&String`/`&Vec<T>`/`&PathBuf` (clippy `ptr_arg`).
- Take ownership (`String`, `Vec<T>`) only when the function stores or
  consumes the value; let the caller decide when to clone.
- `.clone()` to silence the borrow checker is a design smell: restructure
  (shorter borrows, split structs, return values instead of mutating)
  before cloning. A justified clone of a cheap value is fine.
- `Rc`/`RefCell`/`Arc<Mutex<_>>` are last resorts for genuinely shared
  mutable state, never a way around a design problem.

## Errors — `Result`, never panic on recoverable failures

- Library code returns `Result<T, E>` with a domain error type built with
  **`thiserror`** (one enum per module or crate, variants named after
  what went wrong, source errors attached with `#[from]`/`#[source]`).
- Binaries (`main.rs`, CLI glue) may use **`anyhow`** with `.context(...)`
  on every `?` crossing a boundary, so the error chain says what was being
  done, not just what failed.
- `unwrap()`/`expect()` are forbidden in library code (clippy
  `unwrap_used`, `expect_used`); allowed in tests, and in `main` only for
  a documented invariant that truly cannot fail.
- `panic!` is for bugs (broken invariants), never for bad input, I/O or
  network failures.
- Every public function returning `Result` documents an `# Errors`
  section; one that can panic documents `# Panics` (clippy pedantic).

## Types as design — make illegal states unrepresentable

- **Newtypes** for domain values (`struct FileId(u64)`,
  `struct Language(String)` validated in its constructor): the type system
  then stops mixing a file id with a byte count.
- **Enums** (sum types) instead of boolean flags or stringly-typed
  states; `match` must stay exhaustive (avoid `_ =>` on your own enums,
  so adding a variant forces every call site to be revisited).
- No boolean "flag" parameter (`fn process(data, fast: bool)`): two
  functions or an enum argument (`rules/common/coding-style.md`; clippy
  `fn_params_excessive_bools`).
- `Option<T>` for absence — never sentinel values (`-1`, `""`).
- Builder pattern for a struct with many optional fields; `Default` when a
  sensible default exists.
- Value objects derive `Debug, Clone, PartialEq, Eq, Hash` as relevant;
  entities keep their identity field private with methods exposing
  behavior (Tell, Don't Ask).

## Traits and composition (the OOP mapping)

- Rust has no implementation inheritance: composition plus traits is the
  only path, which matches `rules/common/oop-design.md`'s default.
- Small, focused traits (Interface Segregation); generic parameters
  (`impl Trait`, `<T: Trait>`) for static dispatch by default, `dyn Trait`
  when heterogeneous collections or plugin-style boundaries need it.
- Dependency inversion: depend on a trait at module boundaries (file
  system, process runner, HTTP client) so tests inject a fake — the same
  pattern as the Python projects' `Protocol` fakes.
- Implement standard traits instead of ad hoc methods: `Display` for
  user-facing text, `FromStr`/`TryFrom` for parsing, `From` for lossless
  conversions, `Iterator` for sequences.

## Modules, visibility, API surface

- Private by default; `pub(crate)` for crate-internal sharing; `pub` only
  for the real API. Re-export the public API from `lib.rs`.
- One concept per module file; `mod.rs`-free layout (`foo.rs` + `foo/`).
- Split a binary into `lib.rs` (all logic, tested) and a thin `main.rs`
  (argument parsing with `clap` derive, wiring, exit codes).
- Every public item has a rustdoc comment (`missing_docs` lint):
  one-line summary in imperative mood, then `# Errors`, `# Panics`,
  `# Examples` as relevant — the rustdoc equivalent of the Google-style
  docstrings required in `rules/common/documentation.md`. Doc examples are
  compiled and run as tests.

## Functions and control flow

- Same size and responsibility limits as `rules/common/coding-style.md`.
- Early return with `?` and `let ... else` instead of nested `match`/`if
  let` pyramids.
- Iterators and adapters over index loops when they read better; a plain
  `for` loop when the chain would need comments to follow.
- No magic numbers: `const` with a meaningful name.

## Concurrency and async

- CPU-bound parallelism: `rayon` (`par_iter`) before hand-rolled threads.
- Async only when the work is I/O-bound and concurrent (network, many
  processes, file watching): `tokio`. Never block inside an async task
  (use `spawn_blocking`).
- Shared state through message passing (channels) first, `Arc<Mutex<_>>`
  second.

## Logging

- `tracing` (with `tracing-subscriber`'s JSON formatter) for the JSONL log
  format of `rules/common/logging.md`: fields `ts`, `level`, `module`
  (the target), `msg`, structured fields as `ctx`. One subscriber set up
  in `main`, never in library code.

## Tests

- TDD as everywhere: unit tests in a `#[cfg(test)] mod tests` at the
  bottom of the file, integration tests in `tests/` against the public
  API only.
- Test names describe behavior: `fn rejects_cue_with_negative_duration()`.
- Property-based tests (`proptest`) for parsers and pure transforms;
  snapshot tests (`insta`) for large text outputs.
- 80%+ line coverage on business logic (`cargo llvm-cov`).

## Dependencies

- Add with `cargo add` (never hand-edit versions without updating
  `Cargo.lock`); commit `Cargo.lock` for binaries and workspaces.
- Prefer well-maintained crates with a large user base; check new ones
  with `cargo deny check` (advisories, licenses) before adopting.
- Enable only the features you use (`default-features = false` when the
  defaults pull heavy dependencies).

## Sources to watch (as of 2026-12-18)

| Domain | Canonical source | Change signal |
|---|---|---|
| API design | rust-lang.github.io/api-guidelines | Guideline updates |
| Idioms, editions | doc.rust-lang.org/edition-guide | New edition (2024 is current) |
| Large-team guidelines | microsoft.github.io/rust-guidelines | Guideline updates |
| Error handling crates | docs.rs/thiserror, docs.rs/anyhow | Major versions |
