# AI Skills

Custom skills for Claude Code.

## Skills

### create-plan

Structure a discussed plan into milestones optimized for parallel execution. Turns brainstormed concepts, feature discussions, or user stories into structured implementation plans with milestones, dependency DAGs, and parallelization.

**Triggers:** "create a plan", "plan this", "structure this into milestones", "cut this into work packages", "make a DAG", "write the implementation plan"

**Key principles:**
- Single source of truth (`docs/plan.md`)
- Abstract before concrete (types -> contracts -> domain -> adapters -> API -> UI)
- TDD (Red -> Green -> Refactor)
- Contract testing as gate
- Usable increments per milestone
- Maximize parallelization via DAG

## Installation

Copy the skill folder into `~/.claude/skills/`:

```bash
cp -r create-plan ~/.claude/skills/create-plan
```
