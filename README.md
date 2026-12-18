# claude-code-config

My personal [Claude Code](https://claude.com/claude-code) configuration: global
instructions, coding-style rule files, subagents, skills, and hooks — shared
across every machine and environment I use Claude Code from (WSL2, native
Windows, etc.).

This is a **living, opinionated config**, not a generic template. It encodes a
fairly strict, uncompromising engineering baseline (strict typing, TDD,
zero-warning lint, incremental documentation, structured logging). Take what's
useful, fork it, or use it as inspiration for your own.

## What's in here

| Path | Purpose |
|---|---|
| `CLAUDE.md` | Global context loaded into every session: stack, response style, shell-detection rules, token/context management, permanent guardrails |
| `rules/common/` | Language-agnostic rules: clean code, OOP design, documentation discipline, logging format, repo structure, shell detection (Fish/PowerShell), the modern CLI toolset installed on the WSL2 machine (legacy→modern command table, fzf widgets, maintenance functions), config-generation standards (always extend an official baseline), project-architecture directory trees by stack, rule-freshness check (flag and offer to update this config's own time-sensitive rules), reasoning/planning tool routing (inline thinking vs plan mode vs the `Plan` subagent), doc-lookup (Context7 first, web search as fallback, before using a lib/API), web/API security checklist (`security-web-api.md`, OWASP API Top 10), authentication wiring (`auth-patterns.md`), spec-driven development doctrine (`spec-driven-development.md`: size tiers, spec quality bar, interview-first workflow) |
| `rules/python/` | Python-specific: lint (ruff strict), typing (`mypy --strict` baseline), OOP idioms, FastAPI project structure (3 complexity levels), ML/DL training rules (`deep-learning.md`: PyTorch + uv, determinism, experiment configs, ML tests, driving GPU jobs) |
| `rules/typescript/` | TypeScript/JS-specific: lint (Biome/ESLint), typing (`tsc --strict` baseline + advanced typing), modern JS idioms, architecture/error-handling patterns, Hono API architecture (`hono-api-architecture.md`), Drizzle ORM conventions (`orm-drizzle.md`) |
| `rules/rust/` | Rust-specific: idioms (`rust-patterns.md`: ownership, `thiserror`/`anyhow` errors, newtypes/enums, traits as the OOP mapping, `tracing` JSONL logs) and tooling (`lint-strict.md`: Cargo `[lints]` with clippy pedantic, rustfmt defaults, nextest, llvm-cov, cargo-deny) |
| `rules/cpp/` | C/C++-specific: separate C and C++ idiom files (RAII/smart pointers/error handling for C++, memory discipline/C-specific patterns for C), shared lint (clang-format/clang-tidy/cppcheck) and build (CMake/vcpkg/sanitizers) tooling, advanced/architectural C++ patterns (PIMPL, Type Erasure, CRTP, concurrency), and a separate MSVC/Visual Studio native profile (`msvc-visual-studio.md`: C++/CLI, WinForms, COM, existing `.sln`/`.vcxproj`) |
| `rules/frontend/` | Routing logic between the installed frontend design skills/plugins, plus Next.js App Router, Turborepo/pnpm monorepo project structures and Expo / React Native / NativeWind (`expo-react-native.md`) |
| `rules/data/` | Data/ML domain rules: SQL & dbt style (incl. project structure), database design (OLTP/Kimball/Data Vault), transactional PostgreSQL patterns (`postgres-oltp-patterns.md`: idempotency, ledger, locking), data engineering pipelines, MLOps/LLMOps/RAG, data science/MLOps project structure |
| `rules/devops/` | CI/CD, Docker, GitOps/IaC, observability, DevSecOps, background jobs and queues (`queues-and-workers.md`: BullMQ/Valkey) |
| `agents/` | Subagent definitions (build-error-resolver, code-reviewer, python-reviewer, typescript-reviewer, rust-reviewer, cpp-reviewer, tdd-guide, spec-reviewer) |
| `skills/` | Custom slash-command skills (workflow: audit-docs, audit-quality, audit-security, copilot-instructions, explore-project, init-project, lint-zero, pr-create, repo-clean, split-commit, sync-recap, write-docs; spec-driven development: spec-new, spec-review, spec-plan, spec-tasks; LaTeX: cours-latex; frontend/design: design-system, design-taste-frontend, emil-design-eng, review-animations, shadcn, theme-factory, migrate-radix-to-base, vercel-composition-patterns, vercel-react-best-practices, web-design-guidelines) |
| `hooks/` | Hook scripts (`check-em-dash.sh`). The hooks themselves are wired in `settings.example.json` (`hooks` key): Claude Code reads user hooks only from `settings.json`, a standalone `~/.claude/hooks/hooks.json` is ignored (that path is for plugins) |
| `docker/latex/` | Dockerfile for the `cours-latex` skill's LaTeX toolchain (`texlive/texlive:latest-full` + Pygments/minted + poppler-utils + Fira Code) — no local TeX Live install needed on WSL2 or Windows |
| `examples/` | Reference templates: `.pre-commit-config.yaml`, `pyproject.toml` (ruff + mypy strict config), `tsconfig.json`, `biome.json`, `eslint.config.js`, `Dockerfile`, `docker-compose.yml`, `docker-compose.postgres-valkey.yml`, `ci-ts-pnpm.yml`, `.env.example.ts-api`, `pnpm-workspace.yaml`, `.gitattributes`, `.gitignore`, `logging_config.py`, a GitHub Actions CI workflow, `.clang-format`, `.clang-tidy`, `CMakeLists.txt`, `CMakePresets.json`, `vcpkg.json`, `latex-preamble.sty`/`latex-main.tex`/`latex-chapter.tex`/`latex.gitignore`/`latex.latexmkrc`/`compile.sh`/`compile.ps1`/`latex-vscode-settings.json`/`latex-vscode.code-snippets` (LaTeX course-notes templates, see `docker/latex/`) |
| `settings.example.json` | Sanitized example of `~/.claude/settings.json` (generic permissions only — see below) |

## What's deliberately excluded

- `settings.json` / `settings.local.json` — contain machine- and
  project-specific permission entries (local paths, project directories).
  Copy `settings.example.json` to `~/.claude/settings.json` and adapt it
  instead of using it verbatim.
- Any credentials, session history, MCP auth tokens, or `~/.claude.json`
  backups — none of that belongs in a public repo, and none of it is tracked
  here.

## Philosophy

The short version of the rigor level this config enforces:

- **Strict clean code** — short, single-responsibility functions; zero dead
  code/duplication; explicit naming over comments.
- **Strict typing everywhere it's supported** — `mypy --strict` baseline for
  Python, no legacy typing syntax, typed public signatures mandatory.
- **TDD by default** — test before code, 80%+ coverage on business logic.
- **Zero-warning lint** — a clean `ruff check .` is a commit gate, not a
  suggestion.
- **Documentation written incrementally**, exactly like TDD — docs are part of
  "done", not a follow-up pass.
- **Structured JSONL logging** — designed so AI-assisted debugging can grep/jq
  straight to the relevant `ERROR` lines instead of rereading a whole
  codebase.
- **Favor OOP by default** — real SOLID, composition over inheritance, real
  encapsulation — see `rules/common/oop-design.md`.

Full detail lives in the rule files themselves — `CLAUDE.md` is the entry
point and links out to each one by topic.

## Usage

### Option A — clone + symlink (recommended)

This keeps your live `~/.claude/` config and this Git repo in sync
automatically: edit either one, the change shows up in both.

```bash
git clone https://github.com/Pierrafrom/claude-code-config.git ~/Code/claude-code-config

# back up whatever's already in ~/.claude (optional but safer)
mv ~/.claude/CLAUDE.md ~/.claude/CLAUDE.md.bak 2>/dev/null
mv ~/.claude/rules ~/.claude/rules.bak 2>/dev/null
mv ~/.claude/agents ~/.claude/agents.bak 2>/dev/null
mv ~/.claude/skills ~/.claude/skills.bak 2>/dev/null
mv ~/.claude/hooks ~/.claude/hooks.bak 2>/dev/null

ln -s ~/Code/claude-code-config/CLAUDE.md ~/.claude/CLAUDE.md
ln -s ~/Code/claude-code-config/rules     ~/.claude/rules
ln -s ~/Code/claude-code-config/agents    ~/.claude/agents
ln -s ~/Code/claude-code-config/skills    ~/.claude/skills
ln -s ~/Code/claude-code-config/hooks     ~/.claude/hooks

cp ~/Code/claude-code-config/settings.example.json ~/.claude/settings.json
# then edit ~/.claude/settings.json to add your own project-specific permissions
```

On Windows (native Claude Code install, PowerShell as Administrator —
`mklink` requires elevated privileges or Developer Mode enabled):

```powershell
git clone https://github.com/Pierrafrom/claude-code-config.git $Env:USERPROFILE\claude-code-config
mklink $Env:USERPROFILE\.claude\CLAUDE.md $Env:USERPROFILE\claude-code-config\CLAUDE.md
mklink /D $Env:USERPROFILE\.claude\rules  $Env:USERPROFILE\claude-code-config\rules
mklink /D $Env:USERPROFILE\.claude\agents $Env:USERPROFILE\claude-code-config\agents
mklink /D $Env:USERPROFILE\.claude\skills $Env:USERPROFILE\claude-code-config\skills
mklink /D $Env:USERPROFILE\.claude\hooks  $Env:USERPROFILE\claude-code-config\hooks
```

### Option B — plain copy

If you don't want live sync, just copy the files once:

```bash
git clone https://github.com/Pierrafrom/claude-code-config.git /tmp/ccc
cp -r /tmp/ccc/CLAUDE.md /tmp/ccc/rules /tmp/ccc/agents /tmp/ccc/skills /tmp/ccc/hooks ~/.claude/
cp /tmp/ccc/settings.example.json ~/.claude/settings.json
```

### Note on Claude.ai (web/desktop app)

Claude Code and Claude.ai (the chat web/desktop app) are separate products
with separate storage — there's no config crossover. Claude.ai has its own
account-level, cloud-synced "Custom instructions" under Settings → Profile,
which is the equivalent surface there but is configured independently of
this repo.

## License

[Unlicense](https://unlicense.org) — public domain dedication, no
conditions, no attribution required. See [LICENSE](LICENSE).
