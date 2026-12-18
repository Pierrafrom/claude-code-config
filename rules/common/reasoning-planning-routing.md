# Reasoning & planning tool routing — avoiding overlap

Three built-in mechanisms all respond to roughly the same trigger ("this
needs real thinking before acting" / "help me plan this"), but they solve
different problems and aren't interchangeable. Nothing prevented picking
one inconsistently task to task without an explicit routing rule — this
file is that rule, mirroring `rules/frontend/design-skill-routing.md`'s
role for the frontend design skills.

## The three mechanisms

| Mechanism | What it actually is | Requires user approval? | Context cost |
|---|---|---|---|
| **Inline (adaptive) thinking** | The model's own reasoning, deeper when the effort level is raised or the user asks to think a step through; replaces the former sequential-thinking MCP | No | Cheap — stays in the current turn, no mode switch |
| **Plan mode** (`EnterPlanMode`/`ExitPlanMode`) | A native mode change: explore the codebase, design an approach, present it for explicit sign-off before writing any code | Yes — the whole point of the mode | Free — uses the current conversation's context, nothing re-derived |
| **`Plan` subagent** (via `Agent` tool) | Delegates the planning work itself to a fresh, isolated agent that returns a finished plan | No (but its output is typically then reviewed with the user) | Expensive — cold start, re-derives context, per the `Agent` tool's own "don't spawn unless asked" guidance |

## Routing rule — pick by what's actually needed

- **Default for any non-trivial implementation task** ("add a feature",
  "refactor X", "multiple valid approaches exist"): use **plan mode**.
  It's the built-in default precisely for this — see its own trigger
  list (new feature, multiple valid approaches, multi-file change,
  unclear requirements, architectural decision). Don't reach for the
  `Plan` subagent as a substitute for this — plan mode is free (same
  conversation context) where the subagent is not.
- **Inline thinking is used *inside* whichever workflow is already
  running**, not a competing workflow of its own. Spend it deliberately
  on the actual hard reasoning step — comparing architecture options,
  tracing a bug across multiple files, weighing a non-trivial trade-off — whether that
  reasoning happens during plan mode's exploration phase, mid-debugging,
  or in a normal turn with no mode change at all. It never requires user
  sign-off and never replaces presenting a plan for approval.
- **The `Plan` subagent is reserved for when delegation itself is the
  point** — same bar as any other subagent per the `Agent` tool's
  standing guidance ("don't spawn unless the user asks, or names the
  agent type"): the user explicitly wants an isolated/parallel planning
  pass, a second opinion produced without the main conversation's
  framing biasing it, or a plan produced in the background while work
  continues elsewhere. It is not the default path for "help me plan
  this feature" — plan mode is.

## Decision tree

```
Need to think before acting or building...
│
├── One hard question mid-task (bug across files, comparing 2-3 options,
│   a trade-off to weigh) — no need for user sign-off on a full plan
│   → think it through inline, no mode change
│
├── New project, or a large / ambiguous / hard-to-reverse feature whose
│   requirements aren't settled yet
│   → spec-new first (interview, writes docs/specs/…/spec.md), then plan
│     mode per piece of implementation — see
│     rules/common/spec-driven-development.md for the size tiers
│
├── Non-trivial implementation ahead: new feature, refactor, multiple
│   valid approaches, unclear scope, architectural choice
│   → EnterPlanMode (default) — explore, design, present for approval;
│     think the hard reasoning steps through inside it
│
└── User explicitly asks for a subagent / independent planning pass /
    a plan produced in parallel or background
    → Agent tool with subagent_type: "Plan"
```

## Why this matters

Without this split, the natural failure mode is defaulting to whichever
mechanism was used last, or reaching for the heaviest tool (the `Plan`
subagent) out of habit when the free, in-context plan mode already
covers the need — burning a cold-start context re-derivation for no
benefit. Same failure class as the frontend design-skill overlap in
`rules/frontend/design-skill-routing.md`, different domain.
