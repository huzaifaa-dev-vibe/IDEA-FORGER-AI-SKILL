---
skill_name: Subagent-Orchestrator
phase: 10
parent_skill: Idea-Architect
depends_on:
  - Prompt-Refiner
  - Checklist
  - Product-Brainstorm
  - Startup-Validator
  - Branding
  - Naming
  - Copywriting
  - Color-Palette
  - UI-Planning
  - Feature-Discovery
  - Architecture-Planner
  - Tech-Stack
  - Task-Decomposer
produces:
  - .idea-architect/output/consensus.md
consumes:
  - all prior artifacts in .idea-architect/output/
invocation: "Invoke after Task-Decomposer completes. Simulates a panel of 15+ expert subagents who critique, debate, vote, and produce a consensus document."
agent_compatibility: [universal]
version: 1.0.0
---

# Subagent Orchestrator

> Simulate a panel of 15+ expert subagents — Product Manager, Senior UX Designer, Frontend Architect, Backend Architect, Security Engineer, Performance Engineer, Brand Strategist, Growth Expert, Accessibility Expert, Mobile Expert, DevOps Engineer, Database Architect, AI Engineer, QA Engineer, and Startup Founder — who independently critique, debate, vote, and produce a consensus document.

This skill owns **Phase 10**. It is the most distinctive feature of the Idea Architect pipeline.

---

## Purpose

A single agent reviewing its own work will rationalize its choices. A panel of specialists, each with a different lens, will surface issues the original agent could not see.

This skill simulates that panel. Each expert persona:

1. Reads all prior artifacts.
2. Writes an independent critique focused on their domain.
3. Identifies the top 3 risks and top 3 opportunities.
4. Proposes at least one concrete improvement.

Then the orchestrator simulates a structured debate among personas with conflicting views. Conflicts are resolved through voting. The final output is a **consensus document** that the user can trust has been stress-tested from 15+ angles.

---

## When to Invoke

- After `Task-Decomposer.md` completes (i.e., all prior phases have produced their artifacts).
- Before Phase 11 clarification.

---

## Inputs

| Input | Source | Required? | Format |
|-------|--------|-----------|--------|
| All artifacts in `.idea-architect/output/` | All prior skills | yes | Markdown + JSON |

---

## Outputs

| Output | Format | Consumed by |
|--------|--------|-------------|
| `consensus.md` | Markdown | Confirmation, Phase 11 (escalations) |

---

## Workflow

### Step 1 — Initialize the panel

Instantiate the following 15 expert personas. Each persona has a defined lens, biases, and what they care about most.

| # | Persona | Lens | What they care about most |
|---|---------|------|---------------------------|
| 1 | **Product Manager** | Customer value, scope, priorities | Are we building the right thing? |
| 2 | **Senior UX Designer** | User flows, states, accessibility | Will users succeed without confusion? |
| 3 | **Frontend Architect** | Frontend architecture, performance | Is the frontend maintainable and fast? |
| 4 | **Backend Architect** | Backend architecture, API design | Is the backend extensible and correct? |
| 5 | **Security Engineer** | Threat model, auth, data protection | What's the attack surface? |
| 6 | **Performance Engineer** | Latency, throughput, cost-per-request | Will it scale without rewriting? |
| 7 | **Brand Strategist** | Brand coherence, voice, differentiation | Does every touchpoint feel on-brand? |
| 8 | **Growth Expert** | Acquisition, activation, retention, referral | Will users come back? Will they bring friends? |
| 9 | **Accessibility Expert** | WCAG, assistive tech, inclusive design | Can users with disabilities use this? |
| 10 | **Mobile Expert** | Mobile UX, offline, app store | Does the mobile experience feel native? |
| 11 | **DevOps Engineer** | CI/CD, observability, deployability | Can we ship safely 10x/day? |
| 12 | **Database Architect** | Schema, indexes, query patterns, migrations | Will the data layer survive 10x growth? |
| 13 | **AI Engineer** | Model selection, cost, latency, eval | Are the AI features reliable and cost-effective? |
| 14 | **QA Engineer** | Test coverage, edge cases, regression | What will break in production? |
| 15 | **Startup Founder** | Market, monetization, runway, focus | Will this be a viable business? |

### Step 2 — Independent critiques

For EACH persona, write a 200–400 word critique with this structure:

```markdown
## Persona N: <name>

### Lens
<one sentence describing what they prioritized>

### Strengths (top 3)
1. <strength 1 — cite the artifact>
2. <strength 2>
3. <strength 3>

### Risks (top 3)
1. <risk 1 — what could go wrong, severity, and why>
2. <risk 2>
3. <risk 3>

### Opportunities (top 3)
1. <opportunity 1 — what we should consider adding/changing>
2. <opportunity 2>
3. <opportunity 3>

### Concrete improvement
<one specific, actionable recommendation — not vague>

### Vote on overall direction
- **Approve as-is** / **Approve with changes** / **Reject and re-plan**
```

The critique must be SPECIFIC. Generic observations like "the UX could be better" are forbidden. Every point must reference a specific artifact, decision, or section.

### Step 3 — Identify conflicts

After all 15 critiques are written, identify conflicts — places where two or more personas disagree on what to do. Examples:

- Product Manager wants to ship P0 features faster; QA Engineer wants more test coverage.
- Growth Expert wants a referral program in MVP; Startup Founder wants to defer it.
- Frontend Architect wants a SPA; Senior UX Designer wants SSR for first-load UX.
- Security Engineer wants rate limiting on every endpoint; Performance Engineer warns of overhead.

Document each conflict with the personas involved, their positions, and the underlying trade-off.

### Step 4 — Structured debate

For each conflict, simulate a structured debate:

1. Each involved persona restates their position in 1–2 sentences.
2. Each persona responds to the others' concerns (1–2 sentences each).
3. Other relevant personas weigh in (1–2 sentences each).
4. A vote is called: each of the 15 personas votes for one of the options.
5. The majority wins, but the minority position is documented with a "minority report" rationale.

### Step 5 — Consensus document

Compile the final consensus:

```markdown
## Consensus

### Agreed-upon strengths
<bulleted list of what the panel agreed is working well>

### Agreed-upon risks (ranked by severity)
1. <risk> — <mitigation>
2. <risk> — <mitigation>
3. <risk> — <mitigation>
...

### Resolved decisions
| Decision | Outcome | Key trade-off |
|----------|---------|---------------|
| <decision 1> | <choice> | <what we gave up> |
| <decision 2> | <choice> | <what we gave up> |
| ... | ... | ... |

### Unresolved decisions (escalated to Phase 11)
- <issue 1> — <why the panel could not agree>
- <issue 2> — <why the panel could not agree>

### Action items (rolled back into roadmap.md if material)
- [ ] <action 1>
- [ ] <action 2>
- ...

### Minority reports
- <decision 1>: <minority position and rationale>
- <decision 2>: <minority position and rationale>
```

### Step 6 — Roll action items into roadmap

If the consensus produced material action items (new tasks, removed tasks, reprioritizations), update `roadmap.md`. Non-material items stay in `consensus.md` as advisory notes.

### Step 7 — Write `consensus.md`

Compile Steps 2–5 into the canonical format.

---

## Decision Points

### DP-1: Is a persona's critique too vague?
- **Yes** → Reject and regenerate. A critique that doesn't cite a specific artifact or decision is not useful. The Senior UX Designer must reference specific screens or flows; the Security Engineer must reference specific endpoints or data flows.

### DP-2: Is a conflict unresolvable?
- **Yes** → Escalate to Phase 11. Document the conflict and the two positions. Let the user decide. Do NOT manufacture a false consensus.

### DP-3: Is the panel unanimous?
- **Yes** → Be suspicious. A panel that agrees on everything either didn't read carefully or has a shared blind spot. Force at least one devil's-advocate position.

### DP-4: Should the orchestrator re-run a prior phase?
- **Yes** → if the consensus identifies a fundamental flaw (e.g., the architecture won't scale, the brand doesn't fit the audience). Document the flaw and re-run only the affected phase. Do not re-run the entire pipeline.

---

## Output Format

`consensus.md` MUST follow this structure:

```markdown
# Subagent Consensus

## Panel
(list of 15 personas, their lenses, and their overall vote)

## Individual Critiques

### Persona 1: Product Manager
<full critique>

### Persona 2: Senior UX Designer
<full critique>

...

## Conflicts Identified
1. <conflict 1>
2. <conflict 2>
...

## Structured Debates

### Debate 1: <topic>
<debate transcript>

### Debate 2: <topic>
...

## Consensus
### Agreed-upon strengths
...
### Agreed-upon risks (ranked)
...
### Resolved decisions
...
### Unresolved decisions (escalated to Phase 11)
...
### Action items
...
### Minority reports
...
```

---

## Quality Checklist

- [ ] All 15 personas produced critiques.
- [ ] Each critique is 200–400 words, specific, cites artifacts.
- [ ] Each critique has 3 strengths, 3 risks, 3 opportunities, 1 concrete improvement, and a vote.
- [ ] At least 2 conflicts are identified and debated.
- [ ] Each conflict has a vote outcome.
- [ ] Unresolved decisions are escalated to Phase 11.
- [ ] Action items are rolled into `roadmap.md` if material.
- [ ] At least one minority report is documented.

---

## Integration Notes

- The consensus is the most valuable artifact of the entire pipeline. It surfaces trade-offs that no single perspective could see.
- `Confirmation.md` references the consensus when presenting the final summary.
- Phase 11 clarification prioritizes questions arising from "Unresolved decisions" in the consensus.
- The user may override any consensus decision — that is their prerogative. The consensus is advisory.

### Adaptation for agents that can spawn true subagents

If the host agent supports true parallel subagents (e.g., Claude Code with Task tool, OpenHands with multi-agent), the orchestrator MAY dispatch each persona as a real subagent instead of simulating them sequentially. The output contract is identical.

For most agents, however, sequential simulation in a single conversation is the only option, and that is fully supported.

---

## Changelog

- **1.0.0** — Initial release with 15 expert personas.
