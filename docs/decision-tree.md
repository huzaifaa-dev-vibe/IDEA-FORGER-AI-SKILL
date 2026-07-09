# Decision Tree

This document specifies the branching logic for the Idea Architect pipeline. The base case is sequential execution of Phases 1–12. This document covers every non-standard path.

Each decision point has an ID (`DP-N`), a trigger condition, and the actions for each branch.

---

## Table of Contents

1. [Pre-Pipeline Decisions](#pre-pipeline-decisions)
2. [Phase-Level Decisions](#phase-level-decisions)
3. [Cross-Phase Decisions](#cross-phase-decisions)
4. [Post-Pipeline Decisions](#post-pipeline-decisions)
5. [Failure Recovery](#failure-recovery)

---

## Pre-Pipeline Decisions

### DP-0a: Should the pipeline run at all?

**Trigger**: User provides a request.

| Condition | Action |
|-----------|--------|
| Request is a vague product idea (app, website, service, platform, tool) | Invoke `Idea-Architect.md`. |
| Request is a code-only fix ("rename this function") | Do NOT invoke. Use a code-editing skill directly. |
| Request is a factual question ("how does X work?") | Do NOT invoke. Answer directly. |
| Request is a single asset ("generate a logo") | Do NOT invoke. Use a single-purpose skill. |
| Request is a complete specification | Skip to the relevant phase (e.g., Phase 8 if spec includes architecture). |

### DP-0b: Did the user explicitly skip discovery?

**Trigger**: User says "skip discovery" / "just build it" / "don't ask questions".

| Condition | Action |
|-----------|--------|
| User explicitly requested skip | Honor the request. Skip directly to Phase 12 with whatever information is available. Document that discovery was skipped in `confirmation.md`. |
| User did not request skip | Proceed with the full pipeline. |

### DP-0c: Is there an existing `.idea-architect/output/` directory?

**Trigger**: Orchestrator bootstraps.

| Condition | Action |
|-----------|--------|
| No existing directory | Initialize fresh. |
| Existing directory, complete pipeline | Ask user: "Resume from last phase, or start fresh?" |
| Existing directory, partial pipeline | Ask user: "Resume from Phase N, or start fresh?" |

---

## Phase-Level Decisions

### Phase 1 — Prompt-Refiner

#### DP-1a: Is the idea too vague to extract any structured fields?

| Condition | Action |
|-----------|--------|
| Yes — cannot fill ANY field | Ask ONE clarifying question. Wait. Then proceed. |
| No — can fill some fields | Mark unknowns as `[NEEDS CLARIFICATION]`. Proceed. |

#### DP-1b: Is the idea actually multiple products?

| Condition | Action |
|-----------|--------|
| Yes | Ask user to pick one as primary scope. Treat others as future expansion. |
| No | Proceed. |

#### DP-1c: Did the user revise the idea mid-extraction?

| Condition | Action |
|-----------|--------|
| Competing idea | Stop. Ask which to pursue. Do not merge without consent. |
| Refinement of same idea | Update the brief and continue. |

---

### Phase 2 — Checklist

#### DP-2a: Should a category be marked N/A?

| Condition | Action |
|-----------|--------|
| Clear, defensible reason (e.g., "GDPR: N/A — internal tool, US-only team") | Mark N/A with rationale. |
| Vague justification ("we'll worry about it later") | Mark as Gap, NOT N/A. |

#### DP-2b: When is a category Risk vs. Gap?

| Condition | Action |
|-----------|--------|
| Category is relevant and partially addressed, but with concerns | Risk |
| Category is relevant and completely unaddressed | Gap |
| Category is not relevant to this product | N/A (with rationale) |
| Category is fully addressed | Pass |

#### DP-2c: Should the audit stop the pipeline?

| Condition | Action |
|-----------|--------|
| Always | No. The audit informs Phase 3; it does not block it. Critical gaps surface again in Phase 11. |

---

### Phase 3 — Brainstorm + Validation

#### DP-3a: Are the brainstormed directions orthogonal?

| Condition | Action |
|-----------|--------|
| Directions differ on 2+ axes | Proceed. |
| Directions differ on only 1 axis | Discard and regenerate. |

#### DP-3b: How many directions should be generated?

| Condition | Action |
|-----------|--------|
| Brief is narrow | 3 directions (default). |
| Brief is unusually broad ("build something in the AI space") | 4–5 directions. |
| Never | 6+ directions causes decision fatigue. |

#### DP-3c: Are all candidate directions failing validation?

| Condition | Action |
|-----------|--------|
| Yes | Do NOT silently pick the least-bad option. Surface the failure explicitly. Recommend either re-running Phase 3 with sharper constraints or abandoning the idea. |
| No | Proceed normally. |

#### DP-3d: Is the market sizing wildly uncertain?

| Condition | Action |
|-----------|--------|
| Yes | Provide low / mid / high estimates. Flag for real market research. |
| No | Provide single point estimate. |

#### DP-3e: Is a regulation uncertain?

| Condition | Action |
|-----------|--------|
| Yes | Err on the side of "Applies". Recommend legal review. Never mark uncertain as "Does not apply". |
| No | Document with rationale. |

---

### Phase 4 — Branding + Naming + Copywriting

#### DP-4a: Is the brand archetype fighting the product?

| Condition | Action |
|-----------|--------|
| Yes (e.g., Jester for medical app) | Flag conflict. Recommend alternative archetype. Document trade-off. |
| No | Proceed. |

#### DP-4b: Are voice attributes internally contradictory?

| Condition | Action |
|-----------|--------|
| Yes (e.g., "Warm" + "Terse") | Resolve or pick which dominates in which context. |
| No | Proceed. |

#### DP-4c: Should there be a sub-brand?

| Condition | Action |
|-----------|--------|
| Product has multiple distinct audiences (consumer + enterprise) | Consider primary brand + sub-brand. Document relationship. |
| Single audience | Single brand. |

#### DP-4d: Is a candidate name potentially offensive in another language?

| Condition | Action |
|-----------|--------|
| Yes | Discard. Always check: Spanish, French, German, Italian, Portuguese, Japanese (romaji), Mandarin (pinyin), Arabic, Hindi, Russian, plus any language relevant to the target market. |
| No | Proceed. |

#### DP-4e: Is the .com domain likely taken?

| Condition | Action |
|-----------|--------|
| Yes | Do not discard. Provide fallback domains. Let user decide. |
| No | Highlight as positive. |

---

### Phase 5 — Color Palette

#### DP-5a: Does a key combination fail WCAG AA?

| Condition | Action |
|-----------|--------|
| Yes | Adjust the palette. AA is non-negotiable. |
| No | Proceed. |

#### DP-5b: Does the dark theme feel like a different palette?

| Condition | Action |
|-----------|--------|
| Yes | Iterate. Dark mode is not just inverted colors. |
| No | Proceed. |

#### DP-5c: Are categorical chart colors colorblind-safe?

| Condition | Action |
|-----------|--------|
| No | Use Okabe-Ito as a starting point. Adjust hues while maintaining distinguishability. |
| Yes | Proceed. |

#### DP-5d: Does a color have negative cultural associations in the target market?

| Condition | Action |
|-----------|--------|
| Yes | Discard and replace. Examples: white in parts of Asia (mourning); red in financial contexts in East Asia (loss). |
| No | Proceed. |

---

### Phase 6 — UX Planning

#### DP-6a: Are there too many personas?

| Condition | Action |
|-----------|--------|
| >5 personas | Consolidate. Each persona should represent meaningfully different needs. |
| ≤4 personas | Proceed. |

#### DP-6b: Is a flow branching too much?

| Condition | Action |
|-----------|--------|
| >5 branches per flow | Simplify or split into sub-flows. Excessive branching usually means muddled IA. |
| ≤5 branches | Proceed. |

#### DP-6c: Are wireframe descriptions too prescriptive?

| Condition | Action |
|-----------|--------|
| Pixel-position descriptions | Loosen. Specification, not paint-by-numbers. Designers need creative latitude. |
| Region-level descriptions | Proceed. |

---

### Phase 7 — Feature Discovery

#### DP-7a: Is a feature actually multiple features?

| Condition | Action |
|-----------|--------|
| Yes (e.g., "User management" = invite + remove + roles + permissions + audit) | Split. |
| No | Proceed. |

#### DP-7b: Is a feature too vague to estimate?

| Condition | Action |
|-----------|--------|
| Yes ("Analytics") | Define more sharply ("Weekly email digest of task completion rate"). |
| No | Proceed. |

#### DP-7c: Does a feature require infrastructure not yet in the architecture?

| Condition | Action |
|-----------|--------|
| Yes | Flag for Phase 8. `Architecture-Planner.md` will add the infrastructure. |
| No | Proceed. |

#### DP-7d: Should a feature be cut entirely (not just demoted)?

| Condition | Action |
|-----------|--------|
| Doesn't serve any persona, OR duplicates another feature, OR infeasible in 18 months, OR serves non-primary audience | Cut. Document in "Cut features" section. |
| Otherwise | Keep, possibly demote. |

---

### Phase 8 — Architecture + Tech Stack

#### DP-8a: Monolith or microservices?

| Condition | Action |
|-----------|--------|
| Default | Monolith (or modular monolith). |
| Team >10 engineers AND multiple bounded contexts with independent scaling AND org can absorb ops overhead | Microservices. |
| Unsure | Default to monolith. |

#### DP-8b: Serverless or containerized?

| Condition | Action |
|-----------|--------|
| Sporadic workloads (cron, webhooks, AI inference) | Serverless. |
| Bursty traffic | Serverless. |
| Long-lived connections (WebSockets) | Containerized. |
| Steady high traffic | Containerized (cost cliff for serverless). |
| Cold-start-sensitive paths | Containerized. |

#### DP-8c: Self-hosted or managed services?

| Condition | Action |
|-----------|--------|
| Default | Managed. Operational overhead of self-hosting rarely pays off for teams <50. |
| Regulatory constraints require self-hosting | Self-host. |
| Specific feature needs not met by managed | Self-host. |

#### DP-8d: Multi-tenant or single-tenant?

| Condition | Action |
|-----------|--------|
| Default | Multi-tenant with `tenant_id`. |
| Enterprise contracts with strict isolation requirements | Single-tenant for those customers. |
| Strict regulatory isolation required | Single-tenant. |

#### DP-8e: Should we adopt AI/LLM features?

| Condition | Action |
|-----------|--------|
| AI is core to the value proposition (per `brief.md`) | Yes. |
| AI is bolted-on | No. AI as a feature rarely justifies its complexity. |

---

### Phase 9 — Task Decomposition

#### DP-9a: Is a task too large to estimate confidently?

| Condition | Action |
|-----------|--------|
| >3 days, vague acceptance criteria | Decompose further. If you can't decompose, you don't understand the task — flag for Phase 11. |

#### DP-9b: Is a task too small to be useful?

| Condition | Action |
|-----------|--------|
| <0.5 days | Merge with a related task unless it has independent dependencies. |

#### DP-9c: Are there circular dependencies?

| Condition | Action |
|-----------|--------|
| Yes | The architecture is wrong. Re-examine Phase 8 and refactor. Do NOT leave circular dependencies in the roadmap. |

#### DP-9d: Should we include spike tasks?

| Condition | Action |
|-----------|--------|
| Unknowns exist (e.g., "evaluate Stripe vs. Lemon Squeezy") | Yes. Spike tasks have explicit time-boxes and a deliverable (decision document). |

#### DP-9e: Should we include testing tasks separately?

| Condition | Action |
|-----------|--------|
| Never | No. Testing is part of every task's acceptance criteria. Separate "write tests" tasks create a perverse incentive to skip them. |

---

### Phase 10 — Subagent Debate

#### DP-10a: Is a persona's critique too vague?

| Condition | Action |
|-----------|--------|
| Yes (doesn't cite specific artifact) | Reject and regenerate. |

#### DP-10b: Is a conflict unresolvable?

| Condition | Action |
|-----------|--------|
| Yes | Escalate to Phase 11. Document the conflict and the two positions. Let the user decide. Do NOT manufacture false consensus. |

#### DP-10c: Is the panel unanimous?

| Condition | Action |
|-----------|--------|
| Yes | Be suspicious. Force at least one devil's-advocate position. |

#### DP-10d: Should the orchestrator re-run a prior phase?

| Condition | Action |
|-----------|--------|
| Consensus identifies fundamental flaw (e.g., architecture won't scale, brand doesn't fit audience) | Document the flaw. Re-run only the affected phase. Do NOT re-run the entire pipeline. |

---

### Phase 11 — Clarification

#### DP-11a: How many questions to ask?

| Condition | Action |
|-----------|--------|
| Up to 7 questions | Batch in a single message. |
| More than 7 | Pick the 7 most blocking. Defer the rest. |

#### DP-11b: Should a question be skipped because the answer can be inferred?

| Condition | Action |
|-----------|--------|
| Yes | Skip. Never ask a question whose answer you can reasonably derive. |

#### DP-11c: Did the user's answer materially change architecture or features?

| Condition | Action |
|-----------|--------|
| Yes | Re-run only the affected phases. |
| No | Proceed to Phase 12. |

---

### Phase 12 — Confirmation

#### DP-12a: Did the user provide an ambiguous response?

| Condition | Action |
|-----------|--------|
| Yes | Ask for clarification. Do not guess between options 1, 2, and 3. |

#### DP-12b: Did the user ask for code directly without choosing option 1?

| Condition | Action |
|-----------|--------|
| Yes | Treat as option 1, but confirm: "I'll proceed to implementation. Which downstream skill should I hand off to?" Wait for confirmation. |

#### DP-12c: Did the user reject everything and want to start over?

| Condition | Action |
|-----------|--------|
| Yes | Move existing artifacts to `.idea-architect/output.archive/<timestamp>/`. Start fresh. Do NOT overwrite. |

#### DP-12d: Did the user modify a single field?

| Condition | Action |
|-----------|--------|
| Yes | Update only affected artifacts. Re-run downstream phases that depend on the change. Do NOT re-run the whole pipeline. |

---

## Cross-Phase Decisions

### DP-X1: Should a phase be re-run after upstream changes?

| Condition | Action |
|-----------|--------|
| Upstream artifact changed AND downstream phase depends on it | Re-run downstream phase. |
| Upstream artifact changed AND downstream phase does not depend on it | Skip. |

### DP-X2: Should the pipeline halt for user input mid-phase?

| Condition | Action |
|-----------|--------|
| Phase 1 (idea too vague) | Halt, ask 1 question. |
| Phase 11 (clarification batch) | Halt, ask up to 7 questions. |
| Phase 12 (confirmation) | Halt, ask for direction. |
| All other phases | Do NOT halt. Complete the phase and surface questions in Phase 11. |

### DP-X3: Should artifacts be archived or deleted?

| Condition | Action |
|-----------|--------|
| User starts over | Archive to `.idea-architect/output.archive/<timestamp>/`. |
| User re-runs a phase | Overwrite the affected artifact. Do NOT archive. |
| User asks to delete | Delete. (No recovery.) |

---

## Post-Pipeline Decisions

### DP-P1: Which downstream skill should receive the spec?

| Condition | Action |
|-----------|--------|
| User named a specific skill | Invoke that skill with `.idea-architect/output/spec.json`. |
| User did not name a skill | Recommend based on `architecture.md`. Common pairings: code generation skill (Cursor, Claude Code, Codex), UI generation skill (v0, Lovable), scaffolding skill (create-next-app). Let user confirm. |

### DP-P2: Should the orchestrator generate code itself?

| Condition | Action |
|-----------|--------|
| User explicitly asks the orchestrator to generate code | Yes, but only after Phase 12 confirmation. |
| User wants hand-off to a different skill | No. Hand off and step back. |

### DP-P3: Should `spec.json` be committed to the project repo?

| Condition | Action |
|-----------|--------|
| Default | Yes. Commit `.idea-architect/output/` so downstream skills and future contributors can re-use it. |
| User prefers not to | Honor the request. Add `.idea-architect/` to `.gitignore`. |

---

## Failure Recovery

### DP-F1: A skill produced an empty or malformed artifact

| Condition | Action |
|-----------|--------|
| Empty artifact | Re-invoke the skill with stricter prompts. If still empty, flag the failure and ask the user how to proceed. |
| Malformed artifact | Re-invoke the skill. Do not attempt to patch by hand. |

### DP-F2: The agent runs out of context mid-phase

| Condition | Action |
|-----------|--------|
| Context exhausted | Save current state to `.idea-architect/output/`. Tell the user to start a new conversation and re-invoke the orchestrator, which will resume from the saved state. |

### DP-F3: The user disputes an artifact's content

| Condition | Action |
|-----------|--------|
| User disputes | Re-run the phase that produced the artifact with the user's correction as additional input. Do NOT edit the artifact by hand. |

### DP-F4: Two skills produced contradictory outputs

| Condition | Action |
|-----------|--------|
| Contradiction | The later skill wins (it had more recent information). Document the contradiction in `consensus.md`. |

### DP-F5: The user wants to extend the pipeline with a custom phase

| Condition | Action |
|-----------|--------|
| User adds a custom skill | Register it in `Idea-Architect.md` under the appropriate phase. Update `docs/architecture.md` and `docs/decision-tree.md`. Bump minor version. |

---

## See Also

- [`workflow.md`](workflow.md) — Base case pipeline specification.
- [`architecture.md`](architecture.md) — How skills cooperate.
- [`best-practices.md`](best-practices.md) — How to use, what to avoid.
