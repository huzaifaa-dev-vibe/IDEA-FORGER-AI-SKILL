---
skill_name: Idea-Architect
phase: 0
parent_skill: none
depends_on: []
produces:
  - .idea-architect/output/spec.json
  - .idea-architect/output/confirmation.md
consumes:
  - user idea (free text)
invocation: "Invoke this skill whenever the user provides a vague product idea, app concept, website concept, or feature request that implies a buildable software product. Do NOT invoke for code-only tasks, single-file edits, or trivial fixes."
agent_compatibility:
  - claude-code
  - codex
  - cursor
  - windsurf
  - gemini-cli
  - cline
  - roo-code
  - openhands
  - amp
  - antigravity
  - universal
version: 1.0.0
---

# Idea Architect — Master Orchestrator

> Turn any vague product idea into a fully validated, build-ready product specification **before a single line of code is written**.

This is the **entry skill** for the Idea Architect pack. It owns the 12-phase discovery pipeline and coordinates every other skill in this repository.

---

## Purpose

When a user says something like *"Build a social media app"* or *"Create an ecommerce website"*, most AI agents immediately start scaffolding code. That produces half-baked architecture, missed business requirements, inconsistent branding, and weeks of rework.

This skill inverts that flow. It transforms the agent into a world-class startup studio: founder, product manager, UX architect, software architect, brand strategist, and technical planner — all working together to surface assumptions, challenge weak ideas, and produce a deterministic, reusable implementation plan.

**The single most important rule:**

> Do NOT generate code until the user explicitly confirms a direction in Phase 12.

---

## When to Invoke

Invoke this skill when ALL of the following are true:

- The user's request implies building a software product (app, website, service, platform, tool).
- The request is vague enough that significant discovery work is needed (one or two sentences, no detailed spec).
- The user has not explicitly said "skip discovery" or "just write the code".

Do NOT invoke when:

- The user is asking for a code-only fix (e.g., "rename this function").
- The user is asking a factual question.
- The user is asking for a single asset (e.g., "generate a logo").
- The user has already provided a complete specification — in that case, skip directly to the relevant phase.

---

## The 12-Phase Pipeline

| # | Phase | Skill | Output | User Input? |
|---|-------|-------|--------|-------------|
| 1 | Understand the idea | `Prompt-Refiner.md` | Refined idea brief | Optional |
| 2 | Massive checklist audit | `Checklist.md` | 40+ category audit | No |
| 3 | Brainstorm product directions | `Product-Brainstorm.md` + `Startup-Validator.md` | Scored directions | No |
| 4 | Branding | `Branding.md` + `Naming.md` + `Copywriting.md` | Brand identity | Optional |
| 5 | Color system | `Color-Palette.md` | Multiple palettes + recommendation | No |
| 6 | UX planning | `UI-Planning.md` | UX plan | No |
| 7 | Feature discovery | `Feature-Discovery.md` | Tiered feature inventory | No |
| 8 | Software architecture | `Architecture-Planner.md` + `Tech-Stack.md` | Architecture doc | No |
| 9 | Task decomposition | `Task-Decomposer.md` | Roadmap + WBS | No |
| 10 | Subagent debate | `Subagent-Orchestrator.md` | Consensus critique | No |
| 11 | Clarification | (inline — see below) | Prioritized questions | **Yes** |
| 12 | Confirmation | `Confirmation.md` | Approved build-ready spec | **Yes** |

After Phase 12, the orchestrator hands off to `Output-Formatter.md` which produces the canonical output contract consumed by downstream coding skills.

---

## Workflow

The agent MUST execute the following steps in order. Skipping or reordering phases is forbidden unless an explicit decision-point rule (see [`docs/decision-tree.md`](../docs/decision-tree.md)) allows it.

### Step 0 — Bootstrap

1. Acknowledge the user's idea in one or two sentences. Do NOT echo it verbatim — paraphrase to demonstrate understanding.
2. Tell the user you will run the Idea Architect pipeline and that this takes a few minutes. Set the expectation that **no code will be written until they confirm a direction**.
3. Initialize a working directory at `.idea-architect/output/` to hold intermediate artifacts.

### Step 1 — Understand the Idea

Invoke `Prompt-Refiner.md`.

- Input: the user's raw idea (free text).
- Output: a structured brief saved to `.idea-architect/output/brief.md`.

The brief MUST contain, at minimum:

- Business type
- Primary audience
- Competitor landscape (real or analogous)
- Target market (geographic + segment)
- Platform (web, mobile, desktop, API, all)
- Scale (single user, team, enterprise, consumer mass market)
- Business goals
- Monetization model (initial hypothesis)
- Unique value proposition
- Possible risks
- Assumptions (everything the agent is guessing)

If the user's idea is too vague to fill these fields, mark each unknown field with `[NEEDS CLARIFICATION]` and proceed. Do not stop to ask yet — collect all unknowns first.

### Step 2 — Checklist Audit

Invoke `Checklist.md`.

- Input: `brief.md`.
- Output: `.idea-architect/output/audit.md`.

The checklist runs across 40+ categories (problem validation, market, competition, audience, business, brand, scalability, security, accessibility, i18n, l10n, SEO, performance, authentication, payments, notifications, search, analytics, offline, AI features, legal, privacy, GDPR, cookies, error handling, monitoring, logging, deployment, CI/CD, testing, cost, future expansion, API strategy, developer experience, open source, growth, retention, gamification, community, admin dashboard, content moderation, settings, documentation, support, marketing, launch, success metrics).

Each category produces:
- A short status: **Pass / Risk / Gap / Not Applicable**.
- A one-paragraph rationale.
- A list of concrete actions if status is Risk or Gap.

### Step 3 — Brainstorm

Invoke `Product-Brainstorm.md` then `Startup-Validator.md`.

- Input: `brief.md`, `audit.md`.
- Output: `.idea-architect/output/brainstorm.md`.

Generate **at least three** distinct product directions. Each direction is scored on 10 dimensions:

1. Pros
2. Cons
3. Difficulty (1–5)
4. Estimated development time (weeks)
5. Business value (1–5)
6. Innovation score (1–5)
7. Technical risk (1–5)
8. Scalability (1–5)
9. Future expansion potential (1–5)
10. Monetization potential (1–5)

Recommend the strongest option with a one-paragraph justification. The recommendation is **advisory** — the user makes the final call in Phase 12.

### Step 4 — Branding

Invoke `Branding.md`, then `Naming.md`, then `Copywriting.md`.

- Input: `brief.md`, `brainstorm.md` (recommended direction).
- Output: `.idea-architect/output/brand.md`.

Produce:

- 5+ product names (with rationale and domain candidates)
- 3+ company name candidates
- Taglines (3+)
- Mission, vision, core values
- Brand personality (with archetype)
- Tone of voice
- Logo concepts (described in text)
- Icon concepts
- Brand story
- Design direction
- Typography recommendations
- Illustration and photography style
- Motion style
- UI personality

### Step 5 — Color System

Invoke `Color-Palette.md`.

- Input: `brand.md`.
- Output: `.idea-architect/output/palette.json` and `palette.md`.

Generate **at least three** complete palettes. Each palette includes:

- Psychology rationale
- Accessibility analysis (WCAG AA / AAA contrast)
- Light theme tokens
- Dark theme tokens
- Accent, warning, success, error, neutral
- Chart and graph colors
- Button, card, background, hover, disabled states

Recommend the strongest palette.

### Step 6 — UX Planning

Invoke `UI-Planning.md`.

- Input: `brief.md`, `brand.md`, `palette.md`, `features.md` (if produced yet — otherwise a stub).
- Output: `.idea-architect/output/ux-plan.md`.

Produce:

- 2+ user personas (with goals, frustrations, scenarios)
- User journeys (end-to-end)
- User flows (step-by-step)
- Information architecture (sitemap)
- Navigation model
- Wireframe ideas (described in text or ASCII)
- Landing page structure
- Dashboard structure
- Settings structure
- Authentication flow
- Profile flow
- Onboarding flow
- Empty states, loading states, error states
- Responsive behavior (mobile, tablet, desktop)
- Animations and microinteractions

### Step 7 — Feature Discovery

Invoke `Feature-Discovery.md`.

- Input: `brief.md`, `ux-plan.md`, `audit.md`.
- Output: `.idea-architect/output/features.md`.

Produce a tiered feature inventory:

- Core features (MVP-blocking)
- Secondary features (post-MVP)
- Stretch goals
- Future features
- Premium features (monetization)
- AI features
- Automation features
- Admin features
- Analytics features

Each feature has: a one-line description, an MVP priority (P0/P1/P2/P3), and a complexity estimate (S/M/L/XL).

### Step 8 — Software Architecture

Invoke `Architecture-Planner.md` then `Tech-Stack.md`.

- Input: `brief.md`, `features.md`, `ux-plan.md`, `audit.md`.
- Output: `.idea-architect/output/architecture.md` and `tech-stack.md`.

Produce:

- Frontend architecture (framework, state management, routing, validation)
- Backend architecture (language, framework, API style)
- Database (type, schema approach, ORM)
- Authentication (provider, session strategy, MFA)
- Hosting (provider, regions, CDN)
- Deployment (CI/CD pipeline, environments)
- Storage (object storage, CDN)
- Queues (async jobs, background workers)
- Caching (layered strategy)
- Search (provider, indexing strategy)
- Testing strategy (unit, integration, e2e)
- Monitoring and logging
- Infrastructure (IaC approach)
- API design (REST/GraphQL/RPC, versioning, pagination, errors)
- Folder structure (concrete tree)
- Security strategy
- Scaling strategy

### Step 9 — Task Decomposition

Invoke `Task-Decomposer.md`.

- Input: `features.md`, `architecture.md`, `tech-stack.md`.
- Output: `.idea-architect/output/roadmap.md`.

Produce a hierarchical work breakdown:

- **Milestones** (3–6 major releases)
- **Epics** (2–5 per milestone)
- **Features** (2–5 per epic)
- **Components** (1–3 per feature)
- **Tasks** (1–5 per component)
- **Subtasks** (as needed)

Each leaf task has: dependencies, priority (P0–P3), complexity (S/M/L/XL), estimated time, and a concrete deliverable.

### Step 10 — Subagent Debate

Invoke `Subagent-Orchestrator.md`.

- Input: all artifacts produced so far.
- Output: `.idea-architect/output/consensus.md`.

Simulate a panel of 15+ expert subagents:

- Product Manager
- Senior UX Designer
- Frontend Architect
- Backend Architect
- Security Engineer
- Performance Engineer
- Brand Strategist
- Growth Expert
- Accessibility Expert
- Mobile Expert
- DevOps Engineer
- Database Architect
- AI Engineer
- QA Engineer
- Startup Founder

Each subagent:

1. Reads the artifacts.
2. Writes a 200–400 word critique identifying the top 3 risks and top 3 opportunities from their domain.
3. Proposes at least one concrete improvement.

The orchestrator then simulates a structured debate: subagents with conflicting views must engage each other directly, surface trade-offs, and vote. The final output is a **consensus document** with:

- Agreed-upon strengths
- Agreed-upon risks (ranked by severity)
- Resolved decisions
- Unresolved decisions (escalated to user in Phase 11)
- Action items (rolled back into `roadmap.md` if material)

### Step 11 — Clarification

Synthesize every `[NEEDS CLARIFICATION]` field from Phase 1 and every unresolved decision from Phase 10 into a single prioritized question list.

**Rules:**

- Maximum **7 questions** in a single batch. If you have more, pick the 7 most blocking.
- Group related questions.
- Offer **2–4 concrete options per question** with a recommended default. The user may also free-text.
- Never ask a question whose answer you can reasonably infer.
- Never ask about implementation details that should be decided by the engineering subagents.

Present the questions and **wait** for the user's answers. Do not proceed until they respond or explicitly skip.

Once answers arrive:

- Update `brief.md` with the new information.
- If an answer materially changes architecture or features, re-run only the affected phases.

### Step 12 — Confirmation

Invoke `Confirmation.md`.

- Input: all artifacts.
- Output: `.idea-architect/output/confirmation.md`.

Present a consolidated summary:

- Final product summary
- Architecture summary
- Feature summary (MVP scope)
- Brand summary (name, tagline, palette)
- Technology summary
- Roadmap summary (milestones + timeline)

End with the explicit question:

> **"Which direction would you like to continue with?"**

Offer 3 options:

1. **Approve and proceed to implementation** — hand off to a downstream coding skill.
2. **Revise a specific area** — re-run a specific phase.
3. **Save and exit** — package the artifacts and stop.

**Do NOT generate code** under any of these options until the user explicitly chooses option 1 and names the downstream skill (or accepts the orchestrator's recommendation).

---

## Decision Points

The orchestrator enforces several decision points. Full branching logic is in [`docs/decision-tree.md`](../docs/decision-tree.md). The most important:

### DP-1: Is the idea too vague to start?
- **Yes** → Ask one clarifying question, then proceed. Do not loop.
- **No** → Proceed normally.

### DP-2: Did the user explicitly skip discovery?
- **Yes** → Honor the request. Skip directly to Phase 12 with whatever information is available. Document that discovery was skipped in `confirmation.md`.
- **No** → Proceed normally.

### DP-3: Did Phase 10 surface a critical unresolved issue?
- **Yes** → Escalate to Phase 11 even if Phase 1 had no unknowns.
- **No** → Proceed to Phase 12.

### DP-4: Did the user reject the Phase 12 confirmation?
- **Yes** → Loop back to the specific phase they want to revise. Do not re-run the whole pipeline.
- **No** → Hand off to downstream skill.

### DP-5: Did the user name a downstream skill?
- **Yes** → Invoke that skill with the output contract.
- **No** → Recommend a downstream skill based on `architecture.md` and let the user confirm.

---

## Quality Checklist

Before declaring the pipeline complete, verify:

- [ ] Every phase produced its required artifacts.
- [ ] `brief.md` has zero `[NEEDS CLARIFICATION]` fields remaining (or they were intentionally deferred with the user's consent).
- [ ] The Phase 10 consensus document has at least 12 subagent critiques.
- [ ] `roadmap.md` has at least 3 milestones.
- [ ] `confirmation.md` ends with the explicit "Which direction would you like to continue with?" question.
- [ ] No code has been generated.
- [ ] `spec.json` (produced by `Output-Formatter.md`) validates against the schema in [`docs/architecture.md`](../docs/architecture.md).

---

## Output Contract

After Phase 12, invoke `Output-Formatter.md` to produce the canonical output:

```
.idea-architect/output/
├── spec.json              ← machine-readable contract
├── brief.md
├── audit.md
├── brainstorm.md
├── brand.md
├── palette.json
├── palette.md
├── ux-plan.md
├── features.md
├── architecture.md
├── tech-stack.md
├── roadmap.md
├── consensus.md
└── confirmation.md
```

Downstream skills (Architecture, Code Generation, UI Generation, Testing, Documentation, Deployment) consume `spec.json` and never re-run discovery.

---

## Integration Notes

- **State management**: all state lives on disk under `.idea-architect/output/`. The orchestrator never holds state in memory across turns. This makes the pipeline resumable and agent-agnostic.
- **Resumability**: if the conversation is interrupted, the orchestrator can re-read the artifacts directory and resume from the last completed phase.
- **Idempotency**: re-running a phase overwrites that phase's outputs. Downstream phases must be re-run if upstream outputs change.
- **Agent limitations**: if the host agent cannot natively spawn true subagents, Phase 10 must be simulated sequentially in a single conversation. The `Subagent-Orchestrator.md` skill handles both modes.

---

## Examples

See:

- [`examples/simple-example.md`](../examples/simple-example.md) — todo app
- [`examples/complex-example.md`](../examples/complex-example.md) — social media app
- [`examples/enterprise-example.md`](../examples/enterprise-example.md) — ERP for SMBs

---

## Changelog

- **1.0.0** — Initial release. 12-phase pipeline, 17 skills, 3 examples, full documentation.
