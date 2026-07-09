# Workflow — The 12-Phase Pipeline

This document is the canonical specification of the Idea Architect pipeline. Every skill file references back to this document for the precise definition of each phase.

If you're reading this to understand *what* the pipeline does, start with [Phase 1](#phase-1-understand-the-idea). If you're reading this to understand *when to branch*, see [`decision-tree.md`](decision-tree.md).

---

## Table of Contents

1. [Pipeline Overview](#pipeline-overview)
2. [Phase 1 — Understand the Idea](#phase-1-understand-the-idea)
3. [Phase 2 — Checklist Audit](#phase-2-checklist-audit)
4. [Phase 3 — Brainstorm](#phase-3-brainstorm)
5. [Phase 4 — Branding](#phase-4-branding)
6. [Phase 5 — Color System](#phase-5-color-system)
7. [Phase 6 — UX Planning](#phase-6-ux-planning)
8. [Phase 7 — Feature Discovery](#phase-7-feature-discovery)
9. [Phase 8 — Software Architecture](#phase-8-software-architecture)
10. [Phase 9 — Task Decomposition](#phase-9-task-decomposition)
11. [Phase 10 — Subagent Debate](#phase-10-subagent-debate)
12. [Phase 11 — Clarification](#phase-11-clarification)
13. [Phase 12 — Confirmation](#phase-12-confirmation)
14. [Post-Pipeline — Output Formatting](#post-pipeline-output-formatting)
15. [State and Resumability](#state-and-resumability)

---

## Pipeline Overview

The pipeline is **sequential** by default. Each phase consumes the outputs of prior phases and produces new artifacts. Phases can be re-run individually if upstream outputs change.

```
[User idea]
     │
     ▼
[Phase 1: Understand]  → brief.md
     │
     ▼
[Phase 2: Checklist]   → audit.md
     │
     ▼
[Phase 3: Brainstorm]  → brainstorm.md + validation.md
     │
     ▼
[Phase 4: Branding]    → brand.md + naming.md + copywriting.md
     │
     ▼
[Phase 5: Color]       → palette.md + palette.json
     │
     ▼
[Phase 6: UX]          → ux-plan.md
     │
     ▼
[Phase 7: Features]    → features.md
     │
     ▼
[Phase 8: Architecture] → architecture.md + tech-stack.md
     │
     ▼
[Phase 9: Roadmap]     → roadmap.md
     │
     ▼
[Phase 10: Debate]     → consensus.md
     │
     ▼
[Phase 11: Clarify]    → (user answers fed back into brief.md)
     │
     ▼
[Phase 12: Confirm]    → confirmation.md
     │
     ▼ (user approves)
[Post: Format]         → spec.json
     │
     ▼
[Hand-off to downstream skill]
```

### Invariants

The pipeline enforces these invariants:

1. **No code before Phase 12 confirmation.** The orchestrator MUST NOT generate code under any circumstances until the user explicitly approves a direction.
2. **All artifacts live on disk.** No state is held in conversation memory. This makes the pipeline resumable across sessions.
3. **Each phase is idempotent.** Re-running a phase overwrites that phase's outputs.
4. **Downstream phases depend on upstream outputs.** If upstream changes, downstream must be re-run.

---

## Phase 1 — Understand the Idea

**Skill**: [`Prompt-Refiner.md`](../skills/Prompt-Refiner.md)  
**Duration**: 1–3 minutes  
**User input required**: Optional (only if the idea is too vague to extract any structure)

### What happens

1. The orchestrator acknowledges the user's idea in a paraphrased form.
2. `Prompt-Refiner.md` extracts 11 structured fields (business type, audience, competitors, market, platform, scale, business goals, monetization, UVP, risks, assumptions).
3. Fields that cannot be extracted are marked `[NEEDS CLARIFICATION]` with a hypothesis.
4. Confidence scores (High/Medium/Low) are assigned to each field.
5. The brief is written to `.idea-architect/output/brief.md`.

### Output

- `.idea-architect/output/brief.md` — the structured product brief.

### Failure modes

- **Idea is too vague** → Ask ONE clarifying question, then proceed.
- **Idea is multiple products** → Ask the user to pick one as primary scope.

---

## Phase 2 — Checklist Audit

**Skill**: [`Checklist.md`](../skills/Checklist.md)  
**Duration**: 3–5 minutes  
**User input required**: None

### What happens

1. The Checklist skill evaluates 52 categories spanning problem validation, market, security, GDPR, accessibility, AI features, gamification, community, admin, and more.
2. Each category is assigned a status: **Pass / Risk / Gap / N/A**.
3. Each category has a 2–4 sentence rationale.
4. Risk and Gap categories have concrete actions.
5. A summary table is produced at the top of `audit.md`.

### Output

- `.idea-architect/output/audit.md` — the audit report.

### Failure modes

- **All categories marked N/A** → The checklist is being applied lazily. Re-run with stricter prompts.
- **All categories marked Pass** → Be suspicious. The audit should surface at least some Risks or Gaps for any non-trivial product.

---

## Phase 3 — Brainstorm

**Skills**: [`Product-Brainstorm.md`](../skills/Product-Brainstorm.md) + [`Startup-Validator.md`](../skills/Startup-Validator.md)  
**Duration**: 5–10 minutes  
**User input required**: None

### What happens

1. `Product-Brainstorm.md` generates 3+ orthogonal product directions (differing on 2+ axes).
2. Each direction is scored on 10 dimensions.
3. A weighted total is computed and directions are ranked.
4. The strongest direction is recommended with a counterargument and make-or-break risk.
5. `Startup-Validator.md` stress-tests each direction against market size, willingness to pay, competitive moat, regulatory risk, and unit economics.
6. Each direction receives a verdict: Pursue / Pursue with caution / Pivot / Do not pursue.

### Output

- `.idea-architect/output/brainstorm.md` — the brainstorm with scoring.
- `.idea-architect/output/validation.md` — the startup validation report.

### Failure modes

- **Directions are not orthogonal** → Discard and regenerate. Three flavors of the same idea is not brainstorming.
- **All directions fail validation** → Surface this explicitly. Recommend either re-running Phase 3 with sharper constraints or abandoning the idea.

---

## Phase 4 — Branding

**Skills**: [`Branding.md`](../skills/Branding.md) + [`Naming.md`](../skills/Naming.md) + [`Copywriting.md`](../skills/Copywriting.md)  
**Duration**: 10–15 minutes  
**User input required**: None (but user may revise after Phase 12)

### What happens

1. `Branding.md` produces mission, vision, values, archetype, personality, voice, design direction, logo concepts, brand story, and visual identity summary.
2. `Naming.md` generates 10+ product name candidates, scores them on 8 dimensions, recommends the top 3, and produces domain candidates and taglines.
3. `Copywriting.md` produces a vocabulary list, 20 copy patterns (empty states, errors, etc.), microcopy rules, onboarding flow copy, and 3 email templates.

### Output

- `.idea-architect/output/brand.md`
- `.idea-architect/output/naming.md`
- `.idea-architect/output/copywriting.md`

### Failure modes

- **Voice attributes are contradictory** → Resolve or pick which dominates in which context.
- **All name candidates have trademark risk** → Flag this explicitly and recommend consulting a trademark attorney before any of them are used publicly.

---

## Phase 5 — Color System

**Skill**: [`Color-Palette.md`](../skills/Color-Palette.md)  
**Duration**: 5–10 minutes  
**User input required**: None

### What happens

1. `Color-Palette.md` generates 3+ complete palettes, each with:
   - Psychology rationale
   - Light theme tokens (background, text, border, accent, semantic)
   - Dark theme tokens
   - 10-step neutral ramp
   - Detailed semantic colors (success/warning/error/info)
   - Chart colors (categorical, sequential, diverging)
   - Accessibility analysis (WCAG AA/AAA contrast for every combination)
2. Each palette is scored on 8 dimensions.
3. The strongest palette is recommended.

### Output

- `.idea-architect/output/palette.md` — human-readable palette document.
- `.idea-architect/output/palette.json` — machine-readable palette tokens.

### Failure modes

- **A key combination fails WCAG AA** → Adjust the palette. AA is non-negotiable.
- **Categorical chart colors are not colorblind-safe** → Use Okabe-Ito as a starting point.

---

## Phase 6 — UX Planning

**Skill**: [`UI-Planning.md`](../skills/UI-Planning.md)  
**Duration**: 10–20 minutes  
**User input required**: None

### What happens

1. `UI-Planning.md` produces:
   - 2–4 user personas (with goals, frustrations, scenarios, JTBD)
   - 2–3 user journeys (with pain points, moments of truth)
   - 6 required user flows (sign-up, onboarding, core action, settings, billing, offboarding)
   - Information architecture (sitemap)
   - Navigation model (with justification)
   - 10+ wireframe descriptions
   - Screen states (empty, loading, error, populated, success) for every major screen
   - Responsive behavior at 3 breakpoints for every major screen
   - Motion language (durations, easing, microinteractions, reduced-motion fallback)

### Output

- `.idea-architect/output/ux-plan.md`

### Failure modes

- **Too many personas** → Consolidate to ≤4. Each persona should represent a meaningfully different set of needs.
- **Wireframe descriptions are too pixel-precise** → Loosen up. Specification, not paint-by-numbers.

---

## Phase 7 — Feature Discovery

**Skill**: [`Feature-Discovery.md`](../skills/Feature-Discovery.md)  
**Duration**: 5–10 minutes  
**User input required**: None

### What happens

1. `Feature-Discovery.md` produces a tiered feature inventory across 9 tiers:
   - Core (P0), Secondary, Stretch, Future, Premium, AI, Automation, Admin, Analytics
2. Each feature has: description, user story, MVP priority, complexity, dependencies, risks, success metric.
3. The inventory is cross-checked against the audit (every Risk/Gap item must be addressed or deferred).
4. The P0 set is aggressively cut to the smallest viable scope.
5. Total MVP effort is estimated and compared to the brainstorm's dev-time estimate.

### Output

- `.idea-architect/output/features.md`

### Failure modes

- **P0 set is too large** → Cut more. Every additional P0 feature adds MVP risk.
- **A feature is actually 5 features** → Split it.

---

## Phase 8 — Software Architecture

**Skills**: [`Architecture-Planner.md`](../skills/Architecture-Planner.md) + [`Tech-Stack.md`](../skills/Tech-Stack.md)  
**Duration**: 15–30 minutes  
**User input required**: None

### What happens

1. `Architecture-Planner.md` produces 19 sections covering:
   - Architecture style (with justification)
   - High-level ASCII diagram
   - Frontend, backend, database, auth, hosting, storage, queues, caching, search
   - Testing, monitoring, logging, IaC
   - API design (with OpenAPI snippet)
   - Folder structure (concrete tree)
   - Validation, security (OWASP Top 10 coverage), scaling (with cost projections)
2. `Tech-Stack.md` translates the architecture into 30+ concrete technology choices, each with rationale, alternatives, cost at scale, learning curve, hiring market, ecosystem maturity, lock-in risk, and specific version.

### Output

- `.idea-architect/output/architecture.md`
- `.idea-architect/output/tech-stack.md`

### Failure modes

- **Architecture doc is a tech-stack list** → Re-run. Architecture is relationships, not shopping.
- **No cost projections** → Add them. Scaling without cost awareness leads to cliff-edge surprises.

---

## Phase 9 — Task Decomposition

**Skill**: [`Task-Decomposer.md`](../skills/Task-Decomposer.md)  
**Duration**: 10–20 minutes  
**User input required**: None

### What happens

1. `Task-Decomposer.md` produces:
   - 3–6 milestones, each with goal, target date, definition of done
   - 2–5 epics per milestone
   - Components per feature
   - Tasks per component (each with ID, priority, complexity, estimate, dependencies, deliverable, acceptance criteria)
   - Subtasks for L/XL tasks
2. The critical path is identified.
3. Parallelizable work is identified.
4. Total estimate is compared to the brainstorm's dev-time estimate.

### Output

- `.idea-architect/output/roadmap.md`

### Failure modes

- **Circular dependencies** → The architecture is wrong. Re-examine Phase 8.
- **Tasks are too large to estimate** → Decompose further. If you can't decompose, you don't understand the task.

---

## Phase 10 — Subagent Debate

**Skill**: [`Subagent-Orchestrator.md`](../skills/Subagent-Orchestrator.md)  
**Duration**: 15–30 minutes  
**User input required**: None

### What happens

1. 15 expert personas are instantiated (PM, Senior UX, Frontend Architect, Backend Architect, Security Engineer, Performance Engineer, Brand Strategist, Growth Expert, Accessibility Expert, Mobile Expert, DevOps Engineer, Database Architect, AI Engineer, QA Engineer, Startup Founder).
2. Each persona writes a 200–400 word critique of all prior artifacts, citing specific sections.
3. Conflicts between personas are identified.
4. Structured debates are simulated for each conflict.
5. Votes are called; majority wins, minority reports are documented.
6. The consensus document captures: strengths, risks, resolved decisions, unresolved decisions (escalated to Phase 11), action items.

### Output

- `.idea-architect/output/consensus.md`
- (Material action items are rolled back into `roadmap.md`)

### Failure modes

- **Panel is unanimous** → Be suspicious. Force at least one devil's-advocate position.
- **Critiques are vague** → Reject and regenerate. Every critique must cite a specific artifact.

---

## Phase 11 — Clarification

**Owner**: Orchestrator (inline)  
**Duration**: User-dependent  
**User input required**: YES

### What happens

1. The orchestrator synthesizes `[NEEDS CLARIFICATION]` fields from Phase 1 and unresolved decisions from Phase 10.
2. A maximum of 7 questions are batched.
3. Each question has 2–4 concrete options with a recommended default.
4. The orchestrator WAITS for the user's response.
5. Once responses arrive, `brief.md` is updated.
6. If an answer materially changes architecture or features, only the affected phases are re-run.

### Output

- Updated `brief.md`
- (Possibly re-run of specific phases)

### Failure modes

- **Asking more than 7 questions** → Decision fatigue. Batch and prioritize.
- **Asking questions whose answers can be reasonably inferred** → Skip them.

---

## Phase 12 — Confirmation

**Skill**: [`Confirmation.md`](../skills/Confirmation.md)  
**Duration**: User-dependent  
**User input required**: YES

### What happens

1. `Confirmation.md` produces a single-page summary covering: product, architecture, features, brand, palette, technology, roadmap, consensus highlights.
2. The summary ends with the explicit question: *"Which direction would you like to continue with?"*
3. Three options are offered: Approve, Revise, Save & Exit.
4. The orchestrator WAITS for the user's response.
5. **No code is generated** until the user explicitly chooses Approve AND names a downstream skill.

### Output

- `.idea-architect/output/confirmation.md`

### Failure modes

- **Code is generated before confirmation** → Critical violation. Re-run Phase 12 from scratch.

---

## Post-Pipeline — Output Formatting

**Skill**: [`Output-Formatter.md`](../skills/Output-Formatter.md)  
**Duration**: 1–3 minutes  
**User input required**: None (only runs after user approves Phase 12)

### What happens

1. `Output-Formatter.md` reads all artifacts in `.idea-architect/output/`.
2. Produces `.idea-architect/output/spec.json` — a single machine-readable contract.
3. Validates `spec.json` against the schema.
4. Hands off to the downstream skill named by the user.

### Output

- `.idea-architect/output/spec.json`

---

## State and Resumability

The pipeline is **fully resumable**. Because all state lives on disk:

- If the conversation is interrupted, the orchestrator can re-read `.idea-architect/output/` and resume from the last completed phase.
- If the user revises the idea, only the affected phases need re-running.
- If the user wants to start over, archive the existing outputs to `.idea-architect/output.archive/<timestamp>/` and start fresh.

### Resume protocol

When re-invoking the orchestrator after an interruption:

1. Read `.idea-architect/output/`.
2. Identify the last completed phase (the one whose output artifact exists and is non-empty).
3. Confirm with the user: "I found a previous run. Last completed phase: Phase N. Resume from Phase N+1?"
4. On confirmation, resume.
5. On rejection, archive and start fresh.

---

## See Also

- [`decision-tree.md`](decision-tree.md) — Branching logic for non-standard paths.
- [`architecture.md`](architecture.md) — How skills cooperate.
- [`prompt-design.md`](prompt-design.md) — Why the prompts are shaped this way.
- [`best-practices.md`](best-practices.md) — How to use, what to avoid.
