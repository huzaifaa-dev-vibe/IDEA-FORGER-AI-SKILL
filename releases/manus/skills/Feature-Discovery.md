---
skill_name: Feature-Discovery
phase: 7
parent_skill: Idea-Architect
depends_on:
  - Prompt-Refiner
  - Checklist
  - UI-Planning
produces:
  - .idea-architect/output/features.md
consumes:
  - .idea-architect/output/brief.md
  - .idea-architect/output/audit.md
  - .idea-architect/output/ux-plan.md
invocation: "Invoke after UI-Planning completes. Produces a tiered feature inventory: core, secondary, stretch, future, premium, AI, automation, admin, analytics."
agent_compatibility: [universal]
version: 1.0.0
---

# Feature Discovery

> Produce a tiered feature inventory: core, secondary, stretch, future, premium, AI, automation, admin, and analytics features. Each feature has a description, MVP priority, and complexity estimate.

This skill owns **Phase 7**. It is the canonical list of what the product does, consumed by `Architecture-Planner.md` (which sizes the architecture for them) and `Task-Decomposer.md` (which turns them into work items).

---

## Purpose

"Feature creep" is the number-one killer of MVP timelines. Without a disciplined tiering system, every feature feels equally important, the team builds everything, and the launch slides by 6 months.

This skill forces every feature into a tier with an explicit MVP priority. Features marked P0 must ship in MVP. Features marked P3 may never ship — and that's fine.

---

## When to Invoke

- After `UI-Planning.md` completes (which implies the UX flows are known).
- Before `Architecture-Planner.md` (which needs the feature list to size the system).

---

## Inputs

| Input | Source | Required? | Format |
|-------|--------|-----------|--------|
| `brief.md` | Prompt-Refiner | yes | Markdown |
| `audit.md` | Checklist | yes | Markdown |
| `ux-plan.md` | UI-Planning | yes | Markdown |

---

## Outputs

| Output | Format | Consumed by |
|--------|--------|-------------|
| `features.md` | Markdown | Architecture-Planner, Task-Decomposer, Confirmation |

---

## Workflow

### Step 1 — Generate features by tier

Produce features in each of the following tiers. Each feature is a single-line entry with metadata (see Step 2).

#### Tier 1: Core features (MVP-blocking)
The minimum set of features that solves the central problem. If any of these are missing, the product is not viable. Aim for 5–10 features. Fewer is better — every additional core feature adds MVP risk.

#### Tier 2: Secondary features (post-MVP)
Features that materially improve the product but are not MVP-blocking. Ship in v1.1–v1.3. Aim for 8–15 features.

#### Tier 3: Stretch goals (might ship in v1, might not)
Features that would delight users if shipped but are not promised. Aim for 5–10 features.

#### Tier 4: Future features (v2+)
Features that are intentionally deferred. Documenting them prevents the team from building half-implementations now that constrain future expansion. Aim for 5–10 features.

#### Tier 5: Premium features (paid tier differentiators)
Features that justify the paid tier. Without these, users have no reason to upgrade. Aim for 3–6 features.

#### Tier 6: AI features
Features that use AI/ML. For each, specify the model (hosted vs. self-hosted), the prompt engineering approach, the fallback when AI is unavailable, and the cost-per-use. Aim for 2–5 features. Zero is acceptable.

#### Tier 7: Automation features
Workflow automation, integrations, webhooks, scheduled actions. Aim for 3–8 features.

#### Tier 8: Admin features
Internal admin tools: impersonation, bulk operations, audit log, role management, feature flags. Aim for 4–8 features.

#### Tier 9: Analytics features
Product analytics surfaced to the user: dashboards, reports, exports. Aim for 3–6 features.

### Step 2 — Format each feature

```markdown
### [Tier N] <Feature name>

**Description**: <one sentence>
**User story**: As a <persona>, I want <action>, so I can <outcome>.
**MVP priority**: P0 / P1 / P2 / P3
  - P0 — must ship in MVP
  - P1 — should ship in MVP if time allows; otherwise v1.1
  - P2 — planned for v1.x but not MVP
  - P3 — backlog; may never ship
**Complexity**: S / M / L / XL
  - S — <1 week, single component
  - M — 1–2 weeks, multiple components
  - L — 2–4 weeks, multiple systems
  - XL — >4 weeks, requires architectural work
**Dependencies**: <list of features or external systems>
**Risks**: <key risks, if any>
**Success metric**: <how we know this feature works>
```

### Step 3 — Cross-check against the audit

Open `audit.md`. For every Risk or Gap item, verify that a corresponding feature exists in this inventory. If not, either:

- Add a feature to address it, OR
- Document why it's being deferred (with explicit Phase 11 question for the user).

### Step 4 — Cross-check against UX flows

Open `ux-plan.md`. For every screen and every flow, verify that the features needed to support that screen/flow are in the inventory. If a screen implies a feature that is missing, add it.

### Step 5 — Cut aggressively

Review the full list. For every P0 feature, ask: "If we shipped MVP without this, would the product be unusable?" If the honest answer is "no", demote it to P1.

The goal is the smallest viable P0 set. A tight P0 set ships faster, gathers feedback sooner, and avoids wasted work.

### Step 6 — Estimate total MVP effort

Sum the complexity of all P0 features:

- S = 0.5 weeks
- M = 1.5 weeks
- L = 3 weeks
- XL = 6 weeks

Divide by the team size (assume 2 engineers unless `brief.md` says otherwise). Compare to the dev-time estimate from `brainstorm.md`. If the MVP estimate is >2× the brainstorm estimate, flag it — either the brainstorm was optimistic or the P0 set is too large.

### Step 7 — Write `features.md`

Compile Steps 1–6 into the canonical format.

---

## Decision Points

### DP-1: Is a feature actually multiple features?
- **Yes** → Split. A feature named "User management" is actually 5 features: invite, remove, role assignment, permission management, audit log. Split it.
- **No** → Proceed.

### DP-2: Is a feature too vague to estimate?
- **Yes** → Define it more sharply. "Analytics" is not a feature; "Weekly email digest of task completion rate" is.
- **No** → Proceed.

### DP-3: Does a feature require infrastructure not yet in the architecture?
- **Yes** → Flag it. `Architecture-Planner.md` will need to add the infrastructure.
- **No** → Proceed.

### DP-4: Should a feature be cut entirely (not just demoted)?
- **Yes** → Cut features that:
  - Don't serve any persona.
  - Duplicate another feature's purpose.
  - Are technologically infeasible in the next 18 months.
  - Serve an audience that is not the primary audience.
- Document cuts in a "Cut features" section so future contributors know they were considered.

---

## Output Format

`features.md` MUST follow this structure:

```markdown
# Feature Inventory

## Summary

| Tier | Count | Estimated effort (weeks) |
|------|-------|---------------------------|
| Core (P0) | X | Y |
| Secondary | X | Y |
| Stretch | X | Y |
| Future | X | Y |
| Premium | X | Y |
| AI | X | Y |
| Automation | X | Y |
| Admin | X | Y |
| Analytics | X | Y |
| **Total MVP (P0)** | **X** | **Y** |

**MVP feasibility check**: <pass / flag — with rationale>

---

## Core Features (Tier 1, MVP-blocking)

### [Core] User authentication
**Description**: ...
**User story**: As a ..., I want ..., so I can ...
**MVP priority**: P0
**Complexity**: M
**Dependencies**: —
**Risks**: ...
**Success metric**: ...

### [Core] ...
...

## Secondary Features (Tier 2)
...

## Stretch Goals (Tier 3)
...

## Future Features (Tier 4)
...

## Premium Features (Tier 5)
...

## AI Features (Tier 6)
...

## Automation Features (Tier 7)
...

## Admin Features (Tier 8)
...

## Analytics Features (Tier 9)
...

## Cut Features
- <feature name> — <reason for cutting>

## Audit Cross-Check
| Audit item | Addressed by feature | Status |
|------------|----------------------|--------|
| ...        | ...                  | ✓ / Deferred (see Phase 11) |
```

---

## Quality Checklist

- [ ] All 9 tiers are populated (or zero-item tiers are explicitly noted with rationale).
- [ ] Every feature has description, user story, MVP priority, complexity, dependencies, risks, success metric.
- [ ] MVP priority is set for every feature (P0–P3).
- [ ] Complexity is set for every feature (S/M/L/XL).
- [ ] P0 set is the smallest viable set (Step 5 cut was performed).
- [ ] Total MVP effort is computed and compared to brainstorm estimate.
- [ ] Audit cross-check is complete.
- [ ] Cut features are documented.

---

## Integration Notes

- `Architecture-Planner.md` reads this inventory to size the architecture (e.g., if AI features exist, the architecture must include AI infrastructure).
- `Task-Decomposer.md` turns each P0/P1 feature into epics and tasks.
- `Confirmation.md` surfaces the P0 set for user approval.
- The Subagent-Orchestrator (Phase 10) Product Manager persona re-examines the inventory for missing features and over-scoping.

---

## Changelog

- **1.0.0** — Initial release.
