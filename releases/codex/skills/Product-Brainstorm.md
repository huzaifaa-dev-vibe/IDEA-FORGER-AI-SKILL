---
skill_name: Product-Brainstorm
phase: 3
parent_skill: Idea-Architect
depends_on:
  - Prompt-Refiner
  - Checklist
produces:
  - .idea-architect/output/brainstorm.md
consumes:
  - .idea-architect/output/brief.md
  - .idea-architect/output/audit.md
invocation: "Invoke after Checklist completes. Generates 3+ distinct product directions, each scored on 10 dimensions."
agent_compatibility: [universal]
version: 1.0.0
---

# Product Brainstorm

> Generate multiple distinct product directions from the brief, each scored on 10 dimensions, with a recommended winner.

This skill owns the creative half of **Phase 3**. It is paired with `Startup-Validator.md`, which stress-tests each direction for business viability.

---

## Purpose

The brief is a starting point, not a destination. Even with a clear idea ("build a productivity app"), there are dozens of product directions: a note-taking app, a task manager, a focus timer, a habit tracker, an AI-powered writing assistant, a meeting notes tool, a time-blocking calendar.

Brainstorm's job is to surface a **diverse** set of directions — not three variations of the same idea. Diversity is enforced through the "orthogonal axes" rule (see [Step 2](#step-2--generate-orthogonal-directions)).

---

## When to Invoke

- After `Checklist.md` completes.
- Before `Startup-Validator.md`.

---

## Inputs

| Input | Source | Required? | Format |
|-------|--------|-----------|--------|
| `brief.md` | Prompt-Refiner | yes | Markdown |
| `audit.md` | Checklist | yes | Markdown |

---

## Outputs

| Output | Format | Consumed by |
|--------|--------|-------------|
| `brainstorm.md` | Markdown | Startup-Validator, Branding, Architecture-Planner |

---

## Workflow

### Step 1 — Identify the central problem

Restate the problem the user is trying to solve, not the solution they proposed. A user saying "build a social media app" is proposing a solution; the problem might be "help niche hobbyist communities connect online."

Write the central problem as a single sentence: *"How might we [problem] for [audience] in [context]?"*

### Step 2 — Generate orthogonal directions

Generate **at least three** directions. They MUST be meaningfully different — not three flavors of the same idea. Use the orthogonal axes technique:

Pick 3+ axes from this list (or invent your own):

- **Audience axis**: B2C consumer vs. prosumer vs. B2B SMB vs. enterprise
- **Platform axis**: mobile-first vs. web-first vs. desktop-first vs. API-only
- **Vertical axis**: general-purpose vs. vertical-specific (legal, medical, education)
- **Workflow axis**: creation tool vs. consumption tool vs. coordination tool
- **Pricing axis**: free vs. freemium vs. paid vs. enterprise
- **AI axis**: AI-native vs. AI-assisted vs. AI-optional vs. no AI
- **Distribution axis**: direct-to-user vs. embed-in-existing-tools vs. marketplace
- **Data axis**: user-generated content vs. curated content vs. system-generated content
- **Network axis**: single-player vs. small-group vs. large-network
- **Time axis**: real-time vs. async vs. batch

Each direction picks a unique combination of axes. Two directions are NOT orthogonal if they differ on only one axis.

#### Direction template

For each direction, write:

```markdown
## Direction N: <name>

**One-liner**: <single sentence>

**Orthogonal axes chosen**:
- Audience: ...
- Platform: ...
- Workflow: ...
- (etc.)

**What it is**: <3–5 sentence description>

**Who it's for**: <primary persona>

**Why now**: <timing argument>

**What it is NOT**: <explicitly scope out adjacent ideas to avoid drift>
```

### Step 3 — Score each direction

Score each direction on **all 10 dimensions**:

| Dimension | Scale | Notes |
|-----------|-------|-------|
| Pros | narrative | 3–5 bullet points |
| Cons | narrative | 3–5 bullet points |
| Difficulty | 1–5 | 1 = trivial, 5 = research-grade |
| Estimated Development Time | weeks | for a 2-person team to MVP |
| Business Value | 1–5 | 1 = nice-to-have, 5 = must-have |
| Innovation Score | 1–5 | 1 = me-too, 5 = category-defining |
| Technical Risk | 1–5 | 1 = proven tech, 5 = R&D required |
| Scalability | 1–5 | 1 = single-tenant, 5 = global multi-tenant |
| Future Expansion | 1–5 | 1 = dead-end, 5 = platform play |
| Monetization Potential | 1–5 | 1 = no path, 5 = proven model |

Compute a weighted total (weights below) and rank directions.

#### Default weights

| Dimension | Weight |
|-----------|--------|
| Business Value | 0.20 |
| Monetization Potential | 0.15 |
| Innovation Score | 0.10 |
| Future Expansion | 0.10 |
| Scalability | 0.10 |
| (1 / Difficulty) | 0.10 |
| (1 / Technical Risk) | 0.10 |
| (1 / Estimated Development Time, normalized) | 0.10 |
| (Pros − Cons length penalty) | 0.05 |

Weights are defaults. Override them only with explicit justification in `brainstorm.md`.

### Step 4 — Recommend the strongest

Identify the highest-scoring direction. Write a 1-paragraph justification that:

1. Cites the score breakdown.
2. Acknowledges the strongest counterargument.
3. Names the one risk that, if it materializes, would invalidate the recommendation.

The recommendation is **advisory** — the user makes the final call in Phase 12.

### Step 5 — Hand off to Startup-Validator

After producing `brainstorm.md`, the orchestrator invokes `Startup-Validator.md` to stress-test each direction. Do NOT skip the validator.

---

## Decision Points

### DP-1: Are the directions truly orthogonal?
- **Yes** → Proceed.
- **No** → Discard and regenerate. Two directions that differ only in pricing are NOT orthogonal.

### DP-2: Should the agent propose more than 3 directions?
- Default: 3 directions.
- 4–5 directions: only if the brief is unusually broad (e.g., "build something in the AI space").
- 6+ directions: forbidden — decision fatigue degrades quality.

### DP-3: Should a direction be discarded mid-scoring?
- **Yes** → only if scoring reveals the direction is identical to another already scored. Otherwise, score it honestly even if it scores low.

---

## Output Format

`brainstorm.md` MUST follow this structure:

```markdown
# Product Brainstorm

## Central Problem
<single sentence>

## Orthogonal Axes Used
- <axis 1>
- <axis 2>
- <axis 3>

---

## Direction 1: <name>
<full direction template from Step 2>

### Scoring

| Dimension | Score | Notes |
|-----------|-------|-------|
| Pros | — | <bullets> |
| Cons | — | <bullets> |
| Difficulty | 3/5 | <notes> |
| Dev Time | 12 weeks | <notes> |
| Business Value | 4/5 | <notes> |
| Innovation | 3/5 | <notes> |
| Technical Risk | 2/5 | <notes> |
| Scalability | 4/5 | <notes> |
| Future Expansion | 4/5 | <notes> |
| Monetization | 4/5 | <notes> |

**Weighted total**: X.X / 5.0

---

## Direction 2: <name>
...

## Direction 3: <name>
...

---

## Recommendation

Recommend **Direction N** because <reasons>.

**Strongest counterargument**: <one paragraph>.

**Make-or-break risk**: <one risk that, if it materializes, invalidates this recommendation>.

## Hand-off
Awaiting `Startup-Validator.md` to stress-test each direction.
```

---

## Quality Checklist

- [ ] At least 3 directions are produced.
- [ ] Directions are genuinely orthogonal (differ on 2+ axes).
- [ ] Each direction has all 10 scoring dimensions filled in.
- [ ] Weighted totals are computed and directions are ranked.
- [ ] Recommendation cites the score, the counterargument, and the make-or-break risk.
- [ ] Each direction explicitly states what it is NOT (scope discipline).

---

## Integration Notes

- Brainstorm output is consumed by `Startup-Validator.md` (next), `Branding.md` (uses the recommended direction to inform brand identity), and `Architecture-Planner.md` (uses the direction's axes to inform stack choices).
- If the user revises the brief after brainstorming, re-run brainstorm. Do not edit `brainstorm.md` in place.
- The Subagent-Orchestrator (Phase 10) Product Manager persona re-examines the brainstorm. Disagreements are surfaced in the consensus document.

---

## Changelog

- **1.0.0** — Initial release.
