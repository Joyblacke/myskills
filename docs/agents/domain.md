# Domain docs

Single-context layout. One `CONTEXT.md` at the repo root describes the current state of the project; ADRs (Architecture Decision Records) live alongside it under `docs/adr/`.

## Layout

```
.
├── AGENTS.md              # Cursor reads this
├── CLAUDE.md              # Claude Code reads this
├── CONTEXT.md             # current state of the project — read first
└── docs/
    ├── agents/            # agent-skill configuration (issue tracker, labels, domain)
    └── adr/               # Architecture Decision Records, one file per decision
```

## Consumer rules

When you start work on a ticket or task in this repo:

1. Read `CONTEXT.md` first to understand the current state of the project — what is in flight, what is decided, what is parked.
2. If you are about to make a non-trivial design or architectural decision, read `docs/adr/` to see what has already been decided. **Do not contradict an existing ADR.** If you must, write a new ADR that supersedes the old one and link them.
3. If you make a new architectural decision during the task, append a new file under `docs/adr/` using the next available number (e.g. `0007-use-stripe.md`). Use the format below.

## ADR format

```markdown
# 0007 — Use Stripe for payments

- Status: proposed | accepted | superseded
- Date: 2026-07-15
- Supersedes: 0004 (if applicable)

## Context

What forced the decision. What constraints, what alternatives were visible.

## Decision

What we chose, in one or two sentences.

## Consequences

What becomes easier. What becomes harder. What we lose.

## Why not the alternatives

Brief — one line per alternative and the reason it lost.
```

Keep ADRs short. Five sections, never more.

## When to write a new ADR

- Choosing a library, framework, or service
- Picking a state-management approach
- Deciding an API contract shape (request schema, response envelope, error format)
- Anything where a future contributor would reasonably ask "why is it this way?"
