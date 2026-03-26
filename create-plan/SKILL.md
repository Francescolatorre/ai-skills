---
name: create-plan
description: >
  Structure a discussed plan into milestones optimized for parallel execution.
  Use this skill whenever the user wants to turn a brainstormed concept, feature discussion,
  or set of user stories into a structured implementation plan with milestones, dependency DAGs,
  and parallelization. Triggers on: "create a plan", "plan this", "structure this into milestones",
  "cut this into work packages", "make a DAG", "write the implementation plan",
  or after a planning discussion when the user says "let's document this".
---

# Create Plan

Turn a discussed plan into a structured, optimized milestone document.

## Key Concept: DAG (Directed Acyclic Graph)

A DAG is a dependency graph where arrows point from prerequisite to dependent task, and there are no circular dependencies. It answers: "What must be done before what?" and reveals which tasks can run in parallel (those without arrows between them).

```
A ──→ C
B ──→ C    ← A and B are parallel; C waits for both
```

The plan's milestone structure IS a DAG. Every milestone points to its prerequisites. The ASCII diagram at the top of the plan makes this visible at a glance.

## Core Principles

These are non-negotiable and define the quality of the output:

### 0. Single Source of Truth

There is exactly **one active plan file**: `docs/plan.md`. All open work lives in one DAG so cross-cutting dependencies are visible. When a milestone is fully completed, its detail section is archived to a theme-based file under `docs/plans/completed/` and a one-liner remains in the `Completed` table in `docs/plan.md`.

**File structure:**
```
docs/
  plan.md                        # Single active plan (all open milestones, one DAG)
  plans/
    completed/
      <theme-name>.md            # Archived milestone details, grouped by theme
```

### 1. Abstract before Concrete

Always order work from foundational to specific. Concrete implementations built on unstable abstractions create rework cascades. Stable types and contracts let multiple people build in parallel with confidence.

Order within each milestone:
1. **Enums, Value Objects, Types** — the vocabulary
2. **Interfaces / Ports / Contracts** — the agreements
3. **Contract Tests** — verification that agreements hold
4. **Domain Logic** — pure business rules, no framework dependencies
5. **Adapters / Infrastructure** — implementations of interfaces
6. **API Layer** — expose domain through endpoints
7. **UI Components** — consume the API

### 2. Test First (TDD)

Every task follows Red→Green→Refactor. The plan must reflect this: test files appear **before** implementation files in the task order. This applies at every level — unit tests for domain logic, architecture tests for layer boundaries, contract tests for API agreements. A task without a corresponding test task is incomplete.

### 3. Contract Testing as Gate

Whenever two systems communicate (backend↔frontend, service↔service, domain↔adapter), define a **shared contract fixture** first and write contract tests on both sides before implementing. Without this gate, APIs silently diverge and bugs surface late.

### 4. Usable Increments

Every milestone must deliver something **testable or visible**. Ask for each milestone: "What can the user or developer do after this that they couldn't before?" If there's no answer, merge it with the next milestone or make it observable.

### 5. Maximize Parallelization

Identify **disjoint work packages** — tasks that touch different files, layers, or systems. Mark them explicitly.

Disjoint (can parallelize):
- Backend domain logic vs. Frontend components (only types connect them)
- Different adapter implementations
- Independent UI components sharing only type definitions

Coupled (cannot parallelize):
- One task produces types another consumes
- One task's output is another's input

### 6. Prioritize within Parallel Tracks

Even within parallelizable tracks, order abstract→concrete. Models before logic, logic before UI.

## Plan Lifecycle

The plan tracks **future work only**. The codebase and git history are the source of truth for what IS and what WAS. The plan goes through this lifecycle:

```
Plan (future) → Implement → User validates → Clean up plan
       ↑                                          │
       └──────────── next milestone ──────────────┘
```

### Phase: Plan
Create or update `docs/plan.md` with milestones, DAG, TDD steps, gates.

### Phase: Implement
Work through milestones. The plan is read-only during implementation — don't update status markers while coding. The code IS the status.

### Phase: Validate
**Only the user can trigger this.** After implementation, the user tests the feature manually or reviews the result. Until the user says "validated", "tested", "works", "confirmed", or "done" — the milestone stays in the plan.

### Phase: Clean up
**Only after user validation.** This is a separate, explicit step:
1. Remove the completed milestone's detail section from `docs/plan.md`
2. Archive the full detail section to `docs/plans/completed/<theme>.md` (create file if it doesn't exist, append if it does)
3. Add a one-liner to the `Completed` table in `docs/plan.md` (milestone ID, date, summary, theme file reference)
4. Update the DAG (remove completed nodes, simplify arrows)
5. Re-verify prerequisites of dependent milestones (update Verified dates)

**Theme files** group related milestones (e.g. `auth-system.md`, `reporting-dashboard.md`). Choose a descriptive, kebab-case name. Each theme file has a simple structure: a heading per milestone with the original detail section and completion date.

**Never auto-clean.** Never assume a milestone is done because `make check` passes. The user decides when something is done.

## Process

1. **Extract** — Read the conversation for: features, user stories, architecture decisions, scope (v1/v2/v3), dependencies, components
2. **Decompose into layers** — Types → Contracts → Domain → Adapters → API → UI
3. **Map dependencies** — What's sequential, what's parallel, what's the critical path
4. **Cut milestones** — Each = usable increment, abstract before concrete, with explicit gates
5. **Write the plan** — Using the template

## Output

Read `references/plan-template.md` for the exact output structure. Follow it closely — the format is deliberate and optimized for readability and tracking.

Read `references/completed-theme-example.md` for the archive file format. Each completed milestone keeps its full detail section with completion date, grouped by theme.

## Quality Checks

Before presenting the plan, verify:

- [ ] Single active file: all open work is in `docs/plan.md`
- [ ] Every milestone answers "what's usable after this?"
- [ ] Types and contracts come before implementations
- [ ] Every implementation task has a preceding test task (TDD)
- [ ] Architecture tests guard layer boundaries where applicable
- [ ] Contract tests exist wherever two systems communicate
- [ ] Parallel tracks are genuinely disjoint
- [ ] No milestone is pure refactoring without observable outcome
- [ ] Gates are defined for every milestone
- [ ] DAG diagram matches actual dependencies
- [ ] Abstract→concrete ordering holds within each milestone
- [ ] Scope boundaries (v1/v2/v3) are explicit
- [ ] Prerequisites have a Verified date (not just ✅)
- [ ] Completed milestones are archived to `docs/plans/completed/<theme>.md` and logged in Completed table
- [ ] No stale ✅ claims — verify against code before marking done
