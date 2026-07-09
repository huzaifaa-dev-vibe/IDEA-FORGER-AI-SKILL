# Prompt Design Rationale

This document explains *why* the prompts in the Idea Architect skill pack are shaped the way they are. If you're contributing a new skill or modifying an existing one, read this first to understand the design constraints.

---

## Table of Contents

1. [Design Goals](#design-goals)
2. [Structural Patterns](#structural-patterns)
3. [Tone and Voice](#tone-and-voice)
4. [Constraint Patterns](#constraint-patterns)
5. [Anti-Patterns](#anti-patterns)
6. [Per-Skill Design Notes](#per-skill-design-notes)

---

## Design Goals

The prompts in this pack pursue four goals, in priority order:

### 1. Determinism over creativity

The pipeline must produce the same structure of output for the same input, every time. Creativity is welcome *within* a section (e.g., generating 10 name candidates), but the section structure is fixed.

**Why**: Downstream skills parse the artifacts. If `brief.md` has a different structure each run, `spec.json` cannot be reliably produced.

**How**: Every skill specifies its output format with a template. The template is mandatory, not advisory.

### 2. Friction over speed

The pipeline deliberately adds friction. It would be faster to skip the 52-category audit, faster to skip the 15-persona debate, faster to skip the confirmation gate. We don't, because friction is the value.

**Why**: AI agents optimize for "be helpful and produce output fast". Without deliberate friction, they will skip discovery and jump to code. The pipeline's friction forces depth.

**How**: Numbered workflows, mandatory fields, quality checklists, decision points that halt the pipeline.

### 3. Specificity over abstraction

Every prompt asks for concrete outputs (specific names, specific hex codes, specific endpoints, specific folder paths). Generic abstractions are forbidden.

**Why**: "We use a relational database" is useless. "Postgres 16 on Neon, with row-level security for multi-tenancy, Drizzle ORM for migrations, and pgbouncer for connection pooling" is useful.

**How**: Every section requires specifics. Quality checklists reject vague answers.

### 4. Honesty over confidence

The pipeline is designed to surface unknowns, not paper over them. `[NEEDS CLARIFICATION]` is a first-class output. "I don't know yet" is a valid answer.

**Why**: An agent that guesses silently produces a spec that looks complete but isn't. The user trusts the spec, builds from it, and discovers the gaps in production.

**How**: Confidence scores, explicit assumption lists, escalation paths to Phase 11.

---

## Structural Patterns

### Pattern 1: Front-matter contract

Every skill file starts with YAML front-matter declaring the skill's contract:

```yaml
---
skill_name: ...
phase: ...
parent_skill: ...
depends_on: [...]
produces: [...]
consumes: [...]
invocation: ...
agent_compatibility: [...]
version: ...
---
```

**Why**: The contract is machine-readable. The orchestrator (and validation tools) can verify dependencies and outputs without parsing the skill body. This also forces skill authors to think about contracts before writing prompts.

### Pattern 2: Numbered workflows

Every skill has a `## Workflow` section with numbered steps. The numbers are mandatory — not "suggested order".

**Why**: Numbered steps are unambiguous. The agent executes step 1, then step 2, etc. Without numbers, agents tend to skip steps or execute them out of order.

### Pattern 3: Output templates

Every skill has an `## Output Format` section with a literal template the agent must follow.

**Why**: Templates enforce determinism. The agent fills in the template rather than improvising structure. This makes downstream parsing reliable.

### Pattern 4: Decision points

Every skill has a `## Decision Points` section with `DP-N` IDs and explicit branch conditions.

**Why**: Decision points force the agent to think about edge cases. Without them, agents default to the happy path and miss important branches (e.g., "what if all brainstorm directions fail validation?").

### Pattern 5: Quality checklists

Every skill ends with a `## Quality Checklist` — a list of `[ ]` items the agent must verify before declaring the skill complete.

**Why**: Checklists are the most effective way to prevent common defects. They force the agent to self-review before handing off. (This is borrowed from aviation and surgery — checklists work.)

### Pattern 6: Integration notes

Every skill has `## Integration Notes` explaining how it cooperates with upstream and downstream skills.

**Why**: Skills don't exist in isolation. Authors need to know how their changes will affect other skills. This section makes the dependencies explicit.

### Pattern 7: Examples

Every skill has `## Examples` with concrete inputs and expected outputs.

**Why**: Examples are the most efficient way to communicate intent. One example is worth a thousand words of prose.

---

## Tone and Voice

The prompts use a specific tone:

### Direct imperative

> "Produce the brief in the canonical format."
> "Do NOT generate code until the user explicitly confirms."

Not: "You might want to produce the brief in the canonical format." Or: "It would be good if you didn't generate code."

**Why**: Direct imperatives are unambiguous. Agents follow them more reliably than hedged suggestions.

### Explicit negation

> "Do NOT silently pick the least-bad option."
> "Never mark uncertain as 'Does not apply'."

**Why**: Agents often do the wrong thing unless explicitly told not to. "Don't do X" is more effective than hoping the agent won't do X.

### Constraint statements

> "Maximum 7 questions in a single batch."
> "Aim for 5–10 features. Fewer is better."

**Why**: Numeric constraints are unambiguous. "A few" means different things to different agents (and different runs of the same agent).

---

## Constraint Patterns

### Pattern: "Aim for X, fewer is better"

Used when the pipeline benefits from aggressive minimization. Example: P0 features.

**Why**: Agents tend to over-produce. "Aim for 5–10, fewer is better" biases toward the lower end. Combined with "cut aggressively" later in the workflow, this produces tight scopes.

### Pattern: "At least N, maximum M"

Used when the pipeline needs a range. Example: "Generate at least 3 directions, maximum 5."

**Why**: Hard floors prevent under-production (3 is the minimum for meaningful comparison). Hard ceilings prevent over-production (6+ causes decision fatigue).

### Pattern: "Cite the artifact"

Used in the Subagent-Orchestrator. Every critique must reference a specific artifact or decision.

**Why**: Without this constraint, critiques devolve into generic advice ("the UX could be better"). With this constraint, critiques are actionable ("the empty state on the dashboard screen lacks a CTA — see ux-plan.md, screen 4").

### Pattern: "If yes → X, if no → Y"

Used in decision points. Every branch has an explicit action.

**Why**: Without explicit branches, agents take the happy path. Explicit branches force consideration of edge cases.

---

## Anti-Patterns

The prompts explicitly avoid these anti-patterns:

### Anti-pattern: "Be creative"

**Forbidden because**: Creativity without constraints produces inconsistent output. The pipeline needs structure first, creativity within structure.

**Instead**: "Generate 10 product name candidates using a mix of these naming patterns: [list]. Each candidate must include name, pattern, rationale, and 8-dimension score."

### Anti-pattern: "Think step by step"

**Forbidden because**: This is too vague. Agents interpret "step by step" differently.

**Instead**: Numbered workflow with explicit steps, each with a clear deliverable.

### Anti-pattern: "You are an expert in X"

**Forbidden because**: Role-playing without specific expertise produces generic output.

**Instead**: Define the persona's lens, what they care about most, and require them to cite specific artifacts. (See Subagent-Orchestrator.)

### Anti-pattern: "Take your time"

**Forbidden because**: Agents don't have a concept of time. This phrase does nothing.

**Instead**: Specify depth directly: "Each critique must be 200–400 words and cite 3 specific artifacts."

### Anti-pattern: "Try to be helpful"

**Forbidden because**: Agents are already trying to be helpful. This phrase adds nothing.

**Instead**: Specify exactly what helpful means in this context: "Surface unknowns explicitly. Do not guess silently."

### Anti-pattern: "Use your best judgment"

**Forbidden because**: Agents' "best judgment" is inconsistent. The pipeline needs determinism.

**Instead**: Provide explicit decision criteria. "Mark as Risk if partially addressed, Gap if completely unaddressed, N/A if not relevant."

---

## Per-Skill Design Notes

### `Idea-Architect.md` (orchestrator)

**Design choice**: The orchestrator is the only skill that knows the full pipeline. Domain skills know only their direct dependencies.

**Why**: Composability. You can swap the orchestrator for a custom one (e.g., a Chinese-language variant) without touching domain skills.

### `Prompt-Refiner.md`

**Design choice**: `[NEEDS CLARIFICATION]` is a first-class output, not a failure.

**Why**: Surfacing unknowns early is more valuable than guessing silently. The Phase 11 batched clarification step turns many small unknowns into a single, manageable user interaction.

### `Checklist.md`

**Design choice**: 52 categories, each mandatory to evaluate (even if the answer is N/A).

**Why**: The value is in the consideration, not the answer. "We considered GDPR and decided it's N/A for now" is more valuable than never considering GDPR. Documenting N/A decisions prevents future contributors from re-debating them.

### `Product-Brainstorm.md`

**Design choice**: 3 directions, not 5 or 10. Orthogonality required (differ on 2+ axes).

**Why**: 3 is the minimum for meaningful comparison. 6+ causes decision fatigue. Orthogonality ensures the directions are genuinely different, not three flavors of the same idea.

### `Startup-Validator.md`

**Design choice**: Verdicts include "Do not pursue" as a valid outcome.

**Why**: Many ideas are not viable businesses. The validator's job is to surface that honestly, not to rubber-stamp every direction. The user can override, but the trade-off must be explicit.

### `Branding.md`

**Design choice**: Brand archetype is required (Mark & Pearson's 12).

**Why**: Archetypes are a compact way to specify brand personality. Without an archetype, brand identity drifts toward "friendly and modern" — the SaaS default that means nothing.

### `Naming.md`

**Design choice**: 10+ candidates with explicit pattern labels.

**Why**: Naming is high-stakes and irreversible (hard to rebrand). Generating many candidates with explicit patterns lets the user see the design space and pick deliberately.

### `Copywriting.md`

**Design choice**: 20 copy patterns pre-written, not guidelines.

**Why**: Engineering teams reach for the closest reference at 11pm. If the reference is "Error: operation failed", the brand voice is dead. Pre-writing patterns ensures the brand voice shows up in the actual product.

### `Color-Palette.md`

**Design choice**: WCAG AA is non-negotiable; AAA is preferred.

**Why**: Accessibility is a legal requirement in many jurisdictions and a moral requirement everywhere. A palette that fails AA is not a palette — it's a defect.

### `UI-Planning.md`

**Design choice**: Wireframes are described in text + ASCII, not generated as images.

**Why**: Image generation is unreliable and agent-specific. Text descriptions work in any agent and are parseable by downstream code generation skills.

### `Feature-Discovery.md`

**Design choice**: P0 set is aggressively cut. "Cut features" section is mandatory.

**Why**: Feature creep kills MVPs. Documenting cuts prevents future contributors from re-proposing them.

### `Architecture-Planner.md`

**Design choice**: 19 mandatory sections, each with concrete specifics.

**Why**: "We use Postgres" is not architecture. The 19 sections force the agent to think through every layer of the system. Skipping any section produces an incomplete architecture.

### `Tech-Stack.md`

**Design choice**: 30+ layers, each with rationale, alternatives, cost, learning curve, hiring market, ecosystem, lock-in, version.

**Why**: Tech choices are multi-year commitments. Documenting alternatives and trade-offs prevents regret. Cost projections prevent cliff-edge surprises.

### `Task-Decomposer.md`

**Design choice**: Tasks have hard complexity limits. L/XL tasks must be decomposed.

**Why**: Large tasks are estimates disguised as tasks. Decomposing them reveals the actual work and surfaces hidden dependencies.

### `Subagent-Orchestrator.md`

**Design choice**: 15 personas, each with a defined lens. Critiques must cite artifacts. Conflicts are debated and voted.

**Why**: A single agent reviewing its own work rationalizes. A panel of specialists with conflicting priorities surfaces trade-offs. The debate format forces engagement rather than agreement.

### `Confirmation.md`

**Design choice**: Single-page summary, explicit "no code until approved" rule.

**Why**: After 11 phases, the user is overwhelmed. The summary compresses everything into a scannable page. The "no code" rule prevents the agent from jumping ahead.

### `Output-Formatter.md`

**Design choice**: Machine-readable `spec.json` is the canonical handoff artifact.

**Why**: Downstream skills need structured data, not Markdown prose. `spec.json` is the API of the pipeline. Breaking changes to it require a major version bump.

---

## See Also

- [`workflow.md`](workflow.md) — Pipeline specification.
- [`decision-tree.md`](decision-tree.md) — Branching logic.
- [`architecture.md`](architecture.md) — How skills cooperate.
- [`best-practices.md`](best-practices.md) — How to use, what to avoid.
