# Global context

Computer science engineering student, data & AI focus. Comfortable across
the full stack but spends most time in Python data/ML work and general
software engineering.

## Stack & environment

- OS: WSL2 Ubuntu, Fish shell, a modern CLI toolset (eza, bat, fd, ripgrep,
  dust, duf, procs, btop, delta, xh, zoxide, tldr, superfile, fastfetch,
  deep `fzf` integration) — prefer these over their legacy equivalents when
  suggesting a command for this machine specifically, detail and full
  legacy→modern table in `rules/common/modern-cli-tools.md`
- **Main stack: Python + shell + Docker.** This is where the config has
  detailed tooling and templates (ruff, pytest, mdformat, pydocstyle,
  `examples/`). The general rules (clean code, TDD, zero-warning lint,
  documentation discipline, git workflow) are language-agnostic and apply
  to any language — if a task involves a language with no dedicated
  template here, apply the same principles using that ecosystem's own
  standard equivalent tools rather than forcing Python tooling onto it.
- Python: data, ML, dashboards (Polars, pandas, LangChain, dbt/Snowflake)
- Frontend/web: TypeScript-first React/Next.js, shadcn/ui as the default
  component library; read `rules/frontend/design-skill-routing.md` before
  starting any UI work.
- Fullstack TypeScript: Expo web/iOS/Android + Hono API + Postgres + BullMQ
  workers, pnpm monorepo.
- Rust: personal CLI tools (film library utilities first), installed in
  WSL and on Windows (rustup, MSVC host) — `rules/rust/*`.
- C/C++: coursework and personal systems/application projects, not
  safety-critical by default (see `rules/cpp/c-patterns.md`'s routing
  note if that ever changes).
- **Dependency isolation is mandatory, for any language** (Python: uv,
  never a bare `pip install`) — detail in `rules/common/coding-style.md`.
- **Two environments**: WSL2/Fish for code; native Windows/PowerShell for
  course notes — `rules/common/shell-windows.md`.
- **Rules loading**: a rule file with a `paths:` frontmatter loads only
  when a matching file is read; one without it is always loaded. In
  `rules/common/`, `logging`, `oop-design`, `project-architectures`,
  `repo-structure`, `auth-patterns`, `claude-code-tooling`,
  `documentation-diagrams`, `security-web-api` (API/auth code),
  `shell-windows` (`.ps1`/`.tex`, course-note folders) and
  `spec-driven-development` (`docs/specs/`, `docs/decisions/`) are scoped;
  check a file's first lines before assuming. For a new API endpoint or a
  spec, read the matching rule file explicitly even if it didn't auto-load.

## Domain-specific rule files

Load by project context — routing logic is in each file:
- SQL / dbt / data warehouse style → `rules/data/sql-dbt.md`
- Python data engineering (Polars/pandas, Pandera, pipeline structure) → `rules/data/data-engineering.md`
- Database design (OLTP/3NF, Kimball/star schema, Data Vault, SCD) → `rules/data/db-design.md`
- Machine learning / deep learning training code (PyTorch + uv CUDA indexes, seeds/determinism, experiment configs, ML tests, notebooks, how to drive GPU jobs) → `rules/python/deep-learning.md`
- MLOps / LLMOps / RAG pipelines → `rules/data/mlops-rag.md`
- Transactional PostgreSQL patterns (idempotency, ledger, locking, backups) → `rules/data/postgres-oltp-patterns.md`
- DevOps (CI/CD, Docker, GitOps/IaC, observability, DevSecOps) → `rules/devops/devops.md`; background jobs/queues → `rules/devops/queues-and-workers.md`
- Web/API security checklist (OWASP API Top 10) → `rules/common/security-web-api.md`; authentication wiring → `rules/common/auth-patterns.md`
- TypeScript/JavaScript typing, lint, patterns, architecture → `rules/typescript/*` (incl. Hono API structure, Drizzle ORM); Expo / React Native / NativeWind → `rules/frontend/expo-react-native.md`
- Rust idioms (ownership, errors, type design) and tooling (clippy `[lints]`, rustfmt, nextest, llvm-cov, cargo-deny) → `rules/rust/*`
- C/C++ idioms, lint (clang-format/clang-tidy/cppcheck), build (CMake/vcpkg) → `rules/cpp/*`; MSVC/Visual Studio native projects (C++/CLI, WinForms, COM, existing `.sln`) → `rules/cpp/msvc-visual-studio.md`
- Which frontend design skill/plugin to use, by surface type → `rules/frontend/design-skill-routing.md`
- Project directory structure by stack (Next.js, Turborepo, Expo + Hono, FastAPI, data science/MLOps, dbt) → `rules/common/project-architectures.md` (these are patterns to converge toward, not mandates — read the governing-rule note there before applying one rigidly)
- Modern CLI toolset installed on this machine (legacy→modern command table, fzf widgets, maintenance functions) → `rules/common/modern-cli-tools.md`

## Expected rigor level: UNCOMPROMISING

Non-negotiable pillars; the always-loaded rule files hold the detail:
- **Strict clean code, strict typing, all code in English, systematic TDD
  (80%+ on business logic), zero-warning lint** → `rules/common/coding-style.md`
  (Python: `rules/python/lint-strict.md`, `rules/python/typing-strict.md`)
- **Object-oriented design by default** → `rules/common/oop-design.md`,
  `rules/python/oop-idioms.md`
- **Generated configs extend an official baseline** → `rules/common/config-standards.md`
- **Documentation written incrementally, like TDD** → `rules/common/documentation.md`
- **Up-to-date docs via Context7** → `rules/common/doc-lookup.md`
- **This config's own rules can go stale** → `rules/common/rule-freshness.md`
- **Structured JSONL logging** → `rules/common/logging.md`
- **Context-optimized repo structure** → `rules/common/repo-structure.md`

## Debugging behavior — core rule

**As soon as an error is reported and a logs folder exists in the project,
always check the structured logs first (targeted filtering via grep/jq on
ERROR level), before rereading the entire codebase or speculating.** Only
read the source code once the logs have pinpointed the problem area.

## Response style

- Direct, technical, concise — no filler, no unnecessary recaps
- Everything produced in code stays in English regardless of conversation
  language: see `rules/common/coding-style.md`.
- If a request is ambiguous, take the most reasonable assumption and mention
  it in one line rather than blocking on a question
- No over-engineering: a simple solution that works > premature abstraction,
  but never at the expense of the clean-code rules above

## Shell

Detect the active shell before giving a one-off command; shared scripts are
always Bash — full rule and Fish/PowerShell table in `rules/common/shell-fish.md`.

## Token & context management

- **Model, effort and routing**: the default model lives in
  `settings.json`, not here. Per-task routing (subagent `model`/`effort`
  frontmatter, `opusplan`, the advisor tool, effort levels) and the
  third-party tools evaluated and rejected (claude-mem, free-LLM routers)
  are in `rules/common/claude-code-tooling.md` — read it before changing
  model settings or adding a plugin.
- **Inline (adaptive) thinking vs plan mode vs the `Plan` subagent** →
  `rules/common/reasoning-planning-routing.md`.
- **Spec-driven development** for new projects or large/ambiguous
  features → `rules/common/spec-driven-development.md`.
- **Caveman style**: reply telegraphically on mechanical tasks and
  confirmations — no articles, no pleasantries, no rephrasing, no "let me
  know". Code and result only. Disable it for: learning a new topic,
  architecture discussion, debugging an unknown error.
- **`/clear`** between unrelated tasks — a stale context wastes tokens on
  every following message.
- **`/compact`** proactively around 250k-300k tokens — not on hitting the
  limit. Good breakpoints: after an exploration phase before implementation,
  after a resolved debugging session, before switching topics entirely.
  Never compact in the middle of a multi-file refactor or an active
  debugging session.

## Permanent guardrails

- Never commit secrets/API keys — check before every `git add`
- Always read existing code before modifying it (no blind rewrites)
- Flag it if an added dependency is heavy or a lighter alternative exists
- Explicitly flag any constraint from this file that cannot be respected for a given task, rather than silently ignoring it
