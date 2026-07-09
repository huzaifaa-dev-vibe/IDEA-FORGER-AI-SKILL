---
skill_name: Task-Decomposer
phase: 9
parent_skill: Idea-Architect
depends_on:
  - Feature-Discovery
  - Architecture-Planner
  - Tech-Stack
produces:
  - .idea-architect/output/roadmap.md
consumes:
  - .idea-architect/output/features.md
  - .idea-architect/output/architecture.md
  - .idea-architect/output/tech-stack.md
invocation: "Invoke after Architecture and Tech-Stack complete. Produces a hierarchical work breakdown: milestones → epics → features → components → tasks → subtasks, each with dependencies, priority, complexity, estimated time, and deliverables."
agent_compatibility: [universal]
version: 1.0.0
---

# Task Decomposer

> Produce a hierarchical work breakdown: milestones → epics → features → components → tasks → subtasks, each with dependencies, priority, complexity, estimated time, and deliverables.

This skill owns **Phase 9**. It is the bridge between planning and execution. Downstream code generation skills consume the roadmap task-by-task.

---

## Purpose

A roadmap that says "build the MVP in 3 months" is not a roadmap — it's a wish. A roadmap that says "Milestone 1, Week 1, Task 3: implement email/password sign-up with rate limiting and audit logging — 2 days, depends on Task 2 (database schema)" is a roadmap.

This skill turns the feature inventory and architecture into a complete work breakdown structure (WBS) that an engineering team (or a coding agent) can execute sequentially or in parallel.

---

## When to Invoke

- After `Architecture-Planner.md` and `Tech-Stack.md` complete.
- Before `Subagent-Orchestrator.md` (which critiques the roadmap).

---

## Inputs

| Input | Source | Required? | Format |
|-------|--------|-----------|--------|
| `features.md` | Feature-Discovery | yes | Markdown |
| `architecture.md` | Architecture-Planner | yes | Markdown |
| `tech-stack.md` | Tech-Stack | yes | Markdown |

---

## Outputs

| Output | Format | Consumed by |
|--------|--------|-------------|
| `roadmap.md` | Markdown | Subagent-Orchestrator, Output-Formatter, Confirmation |

---

## Workflow

### Step 1 — Define milestones

Define **3–6 milestones**. Each milestone is a coherent shippable unit. The first milestone is the MVP. The last is the v1.0 (post-MVP stabilization).

#### Milestone template

```markdown
## Milestone N: <name>

**Goal**: <one sentence describing the outcome>
**Target date**: <Week N from kickoff>
**Definition of done**:
- <criterion 1>
- <criterion 2>
- <criterion 3>
**Ship target**: <internal alpha / private beta / public beta / GA>
```

#### Default milestone structure

1. **M0 — Foundations** (Weeks 1–2): repo setup, CI/CD, auth skeleton, DB schema, design system base
2. **M1 — MVP** (Weeks 3–10): all P0 features, end-to-end flows, deployable
3. **M2 — Polish** (Weeks 11–14): onboarding, empty states, error handling, performance, accessibility audit
4. **M3 — Public beta** (Weeks 15–18): P1 features, analytics, monitoring, support tooling
5. **M4 — GA** (Weeks 19–22): P2 features, marketing site, billing, launch
6. **M5 — Post-launch** (Weeks 23+): P3 features, optimizations, expansions

Adjust to fit the project. Small projects may collapse M0+M1; enterprise projects may add a separate M-1 for procurement/security review.

### Step 2 — Define epics per milestone

Each milestone has **2–5 epics**. An epic is a thematically grouped set of features.

#### Epic template

```markdown
### Epic N.M: <name>

**Milestone**: <M0–M5>
**Goal**: <one sentence>
**Features covered**:
- <feature from features.md>
- <feature from features.md>
```

### Step 3 — Decompose each feature into components

For each feature in the epic, list the components needed. A component is a deployable or testable unit of work — typically a frontend component, an API endpoint, a database migration, or a background job.

#### Component template

```markdown
#### Component: <name>

**Feature**: <feature name>
**Type**: frontend / backend / database / infrastructure / testing / docs
**Description**: <one sentence>
```

### Step 4 — Decompose each component into tasks

Each component has **1–5 tasks**. A task is a single, completable unit of work — typically 0.5–3 days.

#### Task template

```markdown
##### Task: <name>

**Component**: <component name>
**Description**: <one or two sentences>
**Priority**: P0 / P1 / P2 / P3
**Complexity**: S / M / L / XL
  - S — 0.5 days
  - M — 1–2 days
  - L — 3–5 days
  - XL — 1–2 weeks
**Estimated time**: <X days>
**Dependencies**: <list of task IDs that must complete first>
**Deliverable**: <concrete artifact — e.g., "POST /v1/users endpoint with tests", "UserSignupForm component with validation">
**Acceptance criteria**:
- [ ] <criterion 1>
- [ ] <criterion 2>
- [ ] <criterion 3>
```

### Step 5 — Identify subtasks (for L/XL tasks only)

For L and XL tasks, decompose into subtasks. Subtasks should each be ≤1 day.

#### Subtask template

```markdown
###### Subtask: <name>
- <one-line description>
```

### Step 6 — Compute total estimate

Sum estimates by milestone and by epic. Compare to the brainstorm's dev-time estimate. If the decomposition estimate is significantly higher (typical — decomposition reveals hidden work), document the gap.

### Step 7 — Identify the critical path

The critical path is the longest chain of dependent tasks. Document it:

```markdown
## Critical Path
Task A (2d) → Task B (3d) → Task C (1d) → Task D (5d) = 11 days
```

Any delay on a critical-path task delays the milestone.

### Step 8 — Identify parallelizable work

Document tasks that can run in parallel (independent of each other). This informs team staffing.

### Step 9 — Write `roadmap.md`

Compile Steps 1–8 into the canonical format.

---

## Decision Points

### DP-1: Is a task too large to estimate confidently?
- **Yes** (>3 days, vague acceptance criteria) → Decompose further. If you can't decompose, you don't understand the task — flag it for Phase 11 clarification.

### DP-2: Is a task too small to be useful?
- **Yes** (<0.5 days) → Merge with a related task unless it has independent dependencies.

### DP-3: Are there circular dependencies?
- **Yes** → The architecture is wrong. Re-examine `architecture.md` and refactor. Do NOT leave a circular dependency in the roadmap.

### DP-4: Should we include spike tasks?
- **Yes** for unknowns (e.g., "Spike: evaluate Stripe vs. Lemon Squeezy for our tax-handling needs — 2 days"). Spike tasks have explicit time-boxes and a deliverable (a decision document).

### DP-5: Should we include testing tasks separately?
- **No** — testing is part of every task's acceptance criteria. Don't create separate "write tests" tasks; that creates a perverse incentive to skip them.

---

## Output Format

`roadmap.md` MUST follow this structure:

```markdown
# Roadmap

## Summary

| Milestone | Goal | Weeks | Total estimate |
|-----------|------|-------|----------------|
| M0 | Foundations | 1–2 | 10 days |
| M1 | MVP | 3–10 | 60 days |
| M2 | Polish | 11–14 | 25 days |
| ... | ... | ... | ... |

**Total project estimate**: X weeks (team of 2)
**Brainstorm estimate (Phase 3)**: Y weeks
**Gap explanation**: <why decomposition > brainstorm>

## Critical Path
<path>

## Parallelizable Work
<tasks that can run concurrently>

---

## Milestone 0: Foundations
<goal, target date, definition of done>

### Epic 0.1: Project setup
...

#### Component: Repo & CI/CD
...

##### Task 0.1.1: Initialize monorepo
**Component**: Repo & CI/CD
**Description**: ...
**Priority**: P0
**Complexity**: S
**Estimated time**: 0.5 days
**Dependencies**: —
**Deliverable**: ...
**Acceptance criteria**:
- [ ] ...

##### Task 0.1.2: ...
...

### Epic 0.2: ...
...

## Milestone 1: MVP
...

(continue through all milestones)
```

---

## Quality Checklist

- [ ] 3–6 milestones are defined.
- [ ] Each milestone has goal, target date, definition of done.
- [ ] Each milestone has 2–5 epics.
- [ ] Every P0 feature is decomposed into components and tasks.
- [ ] Every task has ID, description, priority, complexity, time estimate, dependencies, deliverable, acceptance criteria.
- [ ] No circular dependencies.
- [ ] Critical path is identified.
- [ ] Parallelizable work is identified.
- [ ] Total estimate is compared to brainstorm estimate.
- [ ] Spike tasks are included for unknowns.
- [ ] L/XL tasks are decomposed into subtasks.

---

## Integration Notes

- `Subagent-Orchestrator.md` critiques the roadmap from 15+ expert perspectives. Common findings: missing tasks (e.g., no migration rollback task), optimistic estimates, missing infrastructure setup, missing accessibility tasks.
- Downstream code generation skills consume the roadmap task-by-task. They MUST respect dependencies — never execute Task B before Task A if A is a dependency of B.
- `Output-Formatter.md` converts the roadmap into machine-readable JSON for programmatic consumption.

---

## Changelog

- **1.0.0** — Initial release.
