# Skill Architecture

This document describes how the 17 skills in the Idea Architect pack cooperate. It is the canonical reference for the dependency graph, the data flow, and the contracts between skills.

If you're contributing a new skill, read this document first.

---

## Table of Contents

1. [Design Principles](#design-principles)
2. [Skill Inventory](#skill-inventory)
3. [Dependency Graph](#dependency-graph)
4. [Data Flow](#data-flow)
5. [Skill Contracts](#skill-contracts)
6. [State Management](#state-management)
7. [Agent Compatibility](#agent-compatibility)
8. [Extending the Pack](#extending-the-pack)

---

## Design Principles

### 1. One responsibility per skill

Each skill owns exactly one phase (or sub-phase) of the pipeline. `Branding.md` owns brand identity. `Naming.md` owns name generation. They never overlap.

Why: a skill with one responsibility is testable, replaceable, and reusable. A skill with multiple responsibilities becomes a tangled mess that no one wants to touch.

### 2. Skills communicate through files, not function calls

Skills do not invoke each other directly. They produce files on disk, and the orchestrator (or downstream skill) reads those files.

Why: this makes the pipeline agent-agnostic. Any agent that can read a Markdown file can run a skill. No RPC, no IPC, no shared memory.

### 3. Every skill declares its contract

Every skill file starts with YAML front-matter that declares:
- `depends_on` — skills whose outputs this skill consumes.
- `produces` — the artifacts this skill writes.
- `consumes` — the artifacts this skill reads.
- `invocation` — when this skill should be triggered.

Why: the dependency graph and data flow can be derived from the front-matter without reading the skill body. This enables automated validation (e.g., "does every consumed artifact exist?").

### 4. The orchestrator is the only skill that knows about all other skills

The 16 domain skills (Prompt-Refiner, Checklist, etc.) know only about their direct dependencies. Only `Idea-Architect.md` (the orchestrator) has the full pipeline map.

Why: this keeps domain skills composable. You can swap the orchestrator for a custom one without touching domain skills.

### 5. State lives on disk, not in conversation memory

No skill holds state in conversation memory across turns. Every artifact is written to `.idea-architect/output/` and read back when needed.

Why: this makes the pipeline resumable across sessions, agent-agnostic, and debuggable (you can inspect the artifacts at any time).

---

## Skill Inventory

| # | Skill | Phase | Responsibility |
|---|-------|-------|----------------|
| 1 | `Idea-Architect.md` | 0 (orchestrator) | Coordinates the 12-phase pipeline |
| 2 | `Prompt-Refiner.md` | 1 | Transforms vague idea into structured brief |
| 3 | `Checklist.md` | 2 | 52-category audit |
| 4 | `Product-Brainstorm.md` | 3 | Generates 3+ orthogonal product directions |
| 5 | `Startup-Validator.md` | 3.5 | Stress-tests directions for business viability |
| 6 | `Branding.md` | 4 | Brand identity (mission, vision, voice, design direction) |
| 7 | `Naming.md` | 4 (sub) | Product names, company names, domains, taglines |
| 8 | `Copywriting.md` | 4 (sub) | Voice applied to copy patterns and email templates |
| 9 | `Color-Palette.md` | 5 | 3+ complete color palettes with accessibility analysis |
| 10 | `UI-Planning.md` | 6 | Personas, journeys, flows, IA, wireframes, states, motion |
| 11 | `Feature-Discovery.md` | 7 | Tiered feature inventory (9 tiers) |
| 12 | `Architecture-Planner.md` | 8 | 19-section software architecture doc |
| 13 | `Tech-Stack.md` | 8 (sub) | 30+ concrete technology choices with rationale |
| 14 | `Task-Decomposer.md` | 9 | Milestones → epics → tasks → subtasks |
| 15 | `Subagent-Orchestrator.md` | 10 | 15 expert personas critique, debate, vote |
| 16 | `Confirmation.md` | 12 | Single-page summary + confirmation question |
| 17 | `Output-Formatter.md` | 12.5 | Produces canonical `spec.json` for downstream skills |

---

## Dependency Graph

```
                    [Idea-Architect]
                          │
                          ▼
                    [Prompt-Refiner]
                          │
                          ▼
                      [Checklist]
                          │
                ┌─────────┴─────────┐
                ▼                   ▼
        [Product-Brainstorm]   (uses audit)
                │
                ▼
        [Startup-Validator]
                │
        ┌───────┼────────┐
        ▼       ▼        ▼
  [Branding]  (uses    (uses
        │     brief)   brainstorm)
        │
   ┌────┼────┐
   ▼    ▼    ▼
[Naming][Copy-   (uses brand)
        writing]
   │    │
   │    │
   ▼    ▼
[Color-Palette]
   │
   ▼
[UI-Planning]  (also uses copywriting, palette)
   │
   ▼
[Feature-Discovery]  (uses brief, audit, ux-plan)
   │
   ▼
[Architecture-Planner]  (uses brief, audit, features, ux-plan)
   │
   ▼
[Tech-Stack]  (uses brief, architecture, features)
   │
   ▼
[Task-Decomposer]  (uses features, architecture, tech-stack)
   │
   ▼
[Subagent-Orchestrator]  (uses ALL prior artifacts)
   │
   ▼
(Phase 11: clarification — inline in orchestrator)
   │
   ▼
[Confirmation]  (uses ALL artifacts)
   │
   ▼ (user approves)
[Output-Formatter]  (uses ALL artifacts)
   │
   ▼
spec.json  →  downstream skills
```

### Reading the graph

- Arrows point from upstream to downstream.
- A skill can only run after all its upstream skills have completed.
- The orchestrator (`Idea-Architect.md`) coordinates the sequence; domain skills do not invoke each other.

---

## Data Flow

### Artifacts produced

| Phase | Artifact(s) | Format |
|-------|-------------|--------|
| 1 | `brief.md` | Markdown |
| 2 | `audit.md` | Markdown |
| 3 | `brainstorm.md`, `validation.md` | Markdown |
| 4 | `brand.md`, `naming.md`, `copywriting.md` | Markdown |
| 5 | `palette.md`, `palette.json` | Markdown + JSON |
| 6 | `ux-plan.md` | Markdown |
| 7 | `features.md` | Markdown |
| 8 | `architecture.md`, `tech-stack.md` | Markdown |
| 9 | `roadmap.md` | Markdown |
| 10 | `consensus.md` | Markdown |
| 12 | `confirmation.md` | Markdown |
| 12.5 | `spec.json` | JSON |

### Artifact directory layout

All artifacts live under `.idea-architect/output/`:

```
.idea-architect/output/
├── brief.md
├── audit.md
├── brainstorm.md
├── validation.md
├── brand.md
├── naming.md
├── copywriting.md
├── palette.md
├── palette.json
├── ux-plan.md
├── features.md
├── architecture.md
├── tech-stack.md
├── roadmap.md
├── consensus.md
├── confirmation.md
└── spec.json
```

### Downstream consumption

Downstream skills (Code Generation, UI Generation, Testing, Documentation, Deployment) consume `spec.json` as their primary input. They MAY read individual Markdown artifacts for additional detail, but the JSON is the source of truth.

---

## Skill Contracts

Every skill declares its contract in YAML front-matter. The contract specifies:

### `depends_on`

List of skill names whose outputs this skill consumes. The orchestrator uses this to determine execution order.

```yaml
depends_on:
  - Prompt-Refiner
  - Checklist
```

### `produces`

List of artifact paths (relative to `.idea-architect/output/`) this skill writes.

```yaml
produces:
  - .idea-architect/output/brief.md
```

### `consumes`

List of artifact paths this skill reads.

```yaml
consumes:
  - .idea-architect/output/brief.md
  - .idea-architect/output/audit.md
```

### `invocation`

A natural-language description of when this skill should be invoked. Used by the orchestrator to decide whether to call the skill.

```yaml
invocation: "Invoke after Checklist completes. Generates 3+ distinct product directions, each scored on 10 dimensions."
```

### `agent_compatibility`

List of agents this skill is compatible with. `universal` means it works with any Markdown-capable agent.

```yaml
agent_compatibility:
  - claude-code
  - codex
  - cursor
  - universal
```

### `version`

Semantic version of this skill. Bumped when the skill's contract changes.

```yaml
version: 1.0.0
```

### Contract validation

The orchestrator validates contracts before running:

1. Every `consumes` artifact must exist (or be produced by an earlier phase).
2. Every `produces` artifact must be written by the end of the skill.
3. No two skills may produce the same artifact.
4. The dependency graph must be acyclic.

If any check fails, the pipeline halts with a clear error.

---

## State Management

### On-disk state

All state lives under `.idea-architect/output/`. The orchestrator treats this directory as the pipeline's database.

### Resumability

Because state is on disk, the pipeline is fully resumable:

1. If the conversation is interrupted, the orchestrator can re-read `.idea-architect/output/` on the next invocation.
2. It identifies the last completed phase (the one whose output artifact exists and is non-empty).
3. It asks the user whether to resume from the next phase or start fresh.

### Idempotency

Re-running a phase overwrites that phase's outputs. The orchestrator does NOT merge or diff. If you re-run Phase 4 (Branding), `brand.md` is replaced entirely.

### Versioning

The `.idea-architect/output/` directory includes a `.meta.json` file:

```json
{
  "schema_version": "1.0.0",
  "pipeline_started_at": "2026-07-09T10:00:00Z",
  "last_completed_phase": 10,
  "artifacts": {
    "brief.md": { "phase": 1, "generated_at": "..." },
    "audit.md": { "phase": 2, "generated_at": "..." },
    ...
  }
}
```

This file is the orchestrator's checkpoint. It enables fast resume and auditability.

---

## Agent Compatibility

The skill pack is designed to work with any agent that can:

1. Read a Markdown file.
2. Follow numbered instructions.
3. Write to disk.
4. Wait for user input.

This includes:

- Claude Code
- OpenAI Codex
- Google Gemini CLI
- Cursor
- Windsurf
- Cline / Roo Code
- OpenHands
- Amp
- Antigravity
- Any future Markdown-capable agent

### Agent-specific adaptations

Some agents have features the skill pack can use opportunistically:

| Agent feature | How the skill pack uses it |
|---------------|---------------------------|
| True parallel subagents (Claude Code Task, OpenHands multi-agent) | `Subagent-Orchestrator.md` can dispatch each persona as a real subagent. Sequential simulation is the fallback. |
| TodoWrite / progress tracking (Claude Code) | The orchestrator can update a todo list as it progresses. |
| File references (`@file`) | Skills reference files via relative paths, which most agents resolve automatically. |
| Multi-file edits (Cursor, Windsurf) | Downstream code generation skills can edit multiple files atomically. |

None of these features are required. The skill pack degrades gracefully to "read Markdown, follow instructions, write Markdown" on any agent.

---

## Extending the Pack

### Adding a new skill

1. Read [`CONTRIBUTING.md`](../CONTRIBUTING.md).
2. Create `skills/Your-Skill.md` using the [Skill File Template](../CONTRIBUTING.md#skill-file-template).
3. Register the skill in `Idea-Architect.md` under the appropriate phase.
4. Add an entry in `README.md` under [Skill Catalog](../README.md#skill-catalog).
5. Update the dependency graph in this document.
6. Add an example usage in `examples/complex-example.md` (or a new example file).
7. Update `docs/decision-tree.md` if the skill introduces branching logic.
8. Add a `CHANGELOG.md` entry under `[Unreleased] → Added`.

### Modifying an existing skill

1. Read the existing skill file completely.
2. Read every skill that depends on it (consult the dependency graph above).
3. Make the smallest possible change.
4. If the change is backward-incompatible, bump the skill's `version` field.
5. Update every dependent skill to reflect the new contract.
6. Update `CHANGELOG.md`.

### Removing a skill

Removing a skill is a major version bump. Before removing:

1. Verify no other skill depends on it.
2. Verify no example or doc references it.
3. Move the skill file to `archive/` (don't delete — future contributors may want to revive it).
4. Update the orchestrator, README, dependency graph, and CHANGELOG.

---

## See Also

- [`workflow.md`](workflow.md) — Base case pipeline specification.
- [`decision-tree.md`](decision-tree.md) — Branching logic.
- [`prompt-design.md`](prompt-design.md) — Why prompts are shaped this way.
- [`../CONTRIBUTING.md`](../CONTRIBUTING.md) — How to contribute.
