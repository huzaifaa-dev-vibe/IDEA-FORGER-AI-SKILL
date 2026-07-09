---
skill_name: Prompt-Refiner
phase: 1
parent_skill: Idea-Architect
depends_on: []
produces:
  - .idea-architect/output/brief.md
consumes:
  - user idea (free text)
invocation: "Invoke at the start of every Idea Architect run, or whenever a raw idea needs to be turned into a structured brief."
agent_compatibility: [universal]
version: 1.0.0
---

# Prompt Refiner

> Transform a vague one-line idea into a structured product brief.

This skill owns **Phase 1** of the Idea Architect pipeline. It is the first skill invoked after the orchestrator bootstraps.

---

## Purpose

A user saying *"build a social media app"* has given you almost nothing to work with. Are they targeting consumers or professionals? Is it photo-sharing, microblogging, professional networking, niche community? Free, ad-supported, paid? Local-first or cloud-first? Mobile, web, or both?

Prompt-Refiner extracts the structured information that every downstream phase needs. Where information is missing, it surfaces `[NEEDS CLARIFICATION]` markers rather than guessing silently.

---

## When to Invoke

- At the start of every Idea Architect run.
- Whenever the user revises their idea mid-pipeline.
- Whenever a downstream phase reports that the brief is incomplete in a way that requires re-refinement.

---

## Inputs

| Input | Source | Required? | Format |
|-------|--------|-----------|--------|
| User idea | Free text from user | yes | 1–5 sentences |
| Prior brief (if revising) | `.idea-architect/output/brief.md` | no | Markdown |

---

## Outputs

| Output | Format | Consumed by |
|--------|--------|-------------|
| `brief.md` | Markdown | Checklist, Product-Brainstorm, Startup-Validator, Branding, all downstream skills |

---

## Workflow

### Step 1 — Restate the idea

Paraphrase the user's idea in your own words. This proves you understood it and surfaces any immediate misreadings.

> Example: User says "Build a social media app." You restate: "A social media application — likely consumer-facing, with content sharing and social graph features. Platform and exact niche are unclear."

### Step 2 — Extract structured fields

Fill in every field below. For any field you cannot fill from the user's input, mark it `[NEEDS CLARIFICATION]` and add a one-sentence hypothesis in parentheses.

#### 2.1 Business type

What kind of product is this? Examples: B2C SaaS, B2B SaaS, marketplace, e-commerce, social network, media platform, developer tool, internal tool, hardware companion, education platform, fintech, healthtech, etc.

#### 2.2 Primary audience

Who is the primary user? Be specific: "remote engineering teams at 50–500 person startups", not "developers". Identify secondary audiences too.

#### 2.3 Competitor landscape

Name 3–5 real competitors if known. If unknown, name analogous products the user would likely be benchmarking against. Note: this is the agent's hypothesis, not a market research claim.

#### 2.4 Target market

Geographic market (global, US, EU, Asia, specific country) and segment (consumer, prosumer, SMB, enterprise, education, government).

#### 2.5 Platform

Where does this live? Options: web app, iOS, Android, desktop (Mac/Windows/Linux), CLI, API-only, browser extension, smartwatch, voice. Multi-platform? Specify the priority order.

#### 2.6 Scale

Single user, small team (2–20), large team (20–500), enterprise (500+), consumer mass market (10k+), viral consumer (1M+). This drives every architectural decision later.

#### 2.7 Business goals

What does success look like in 12 months? Examples: "10k paying users", "validated MVP with 100 beta users", "internal tool adopted by 5 teams", "open-source project with 1k GitHub stars". If unknown, propose 2–3 candidate goals.

#### 2.8 Monetization model

How does this make money? Options: free, freemium, subscription, one-time purchase, usage-based, ad-supported, transaction fee, marketplace take rate, enterprise license, open-source with paid hosting, etc. If unknown, propose 2–3 candidates with pros and cons.

#### 2.9 Unique value proposition

In one sentence, why does this product exist instead of an existing alternative? If you cannot articulate this, the product is not yet ready — say so explicitly.

#### 2.10 Possible risks

List the top 3–5 risks. Categories to consider: market risk (does anyone want this?), technical risk (can we build it?), competitive risk (will incumbents crush us?), regulatory risk (GDPR, HIPAA, PCI), financial risk (cost to build/run), team risk (do we have the skills?), timing risk (is the market ready?).

#### 2.11 Assumptions

List every assumption you are making about the user's intent. Each assumption should be explicit so the user can correct it. Examples: "Assumption: this is a consumer app, not B2B." "Assumption: the user wants a cloud-first product, not local-first."

### Step 3 — Confidence scoring

For each field, assign a confidence score:

- **High** — directly stated by the user.
- **Medium** — strongly implied by context or industry norms.
- **Low** — the agent's hypothesis; user should verify.

### Step 4 — Write `brief.md`

Produce the brief in the canonical format (see [Output Format](#output-format) below). Save it to `.idea-architect/output/brief.md`.

### Step 5 — Hand off

Return control to the orchestrator. Do not invoke any other skill yourself.

---

## Decision Points

### DP-1: Is the idea genuinely too vague to extract any structured fields?
- **Yes** → Ask **one** clarifying question and wait. Do not produce a brief until the user responds.
- **No** → Proceed. Mark unknowns as `[NEEDS CLARIFICATION]`.

### DP-2: Did the user provide a competing idea mid-extraction?
- **Yes** → Stop, summarize both ideas, ask which to pursue. Do not merge without consent.
- **No** → Proceed.

### DP-3: Is the user's idea actually multiple products?
- **Yes** → Flag this explicitly. Ask the user to pick one as the primary scope; treat the others as future expansion.
- **No** → Proceed.

---

## Output Format

`brief.md` MUST follow this structure exactly:

```markdown
# Product Brief

## Original Idea
<verbatim user input>

## Restated
<paraphrased version>

## Structured Fields

### Business Type
<value or [NEEDS CLARIFICATION] + hypothesis>

### Primary Audience
<value or [NEEDS CLARIFICATION] + hypothesis>

### Competitor Landscape
<bullet list>

### Target Market
<value>

### Platform
<value>

### Scale
<value>

### Business Goals
<value or candidates>

### Monetization Model
<value or candidates with pros/cons>

### Unique Value Proposition
<value or "Not yet articulable — needs Phase 3 brainstorming">

### Possible Risks
- <risk 1>
- <risk 2>
- <risk 3>

### Assumptions
- <assumption 1>
- <assumption 2>
- ...

## Confidence Scores

| Field | Confidence |
|-------|------------|
| Business Type | High / Medium / Low |
| ...   | ...        |

## Open Questions for Phase 11
- <question 1>
- <question 2>
```

---

## Quality Checklist

- [ ] Every structured field is present (even if marked `[NEEDS CLARIFICATION]`).
- [ ] Every `[NEEDS CLARIFICATION]` field has a hypothesis in parentheses.
- [ ] At least 3 risks are listed.
- [ ] At least 3 assumptions are listed.
- [ ] Confidence scores are filled in for every field.
- [ ] Open questions are captured for Phase 11 batching.
- [ ] The brief is written in third person, not first.

---

## Examples

### Input
> "Build a productivity app"

### Output (excerpt)

```markdown
# Product Brief

## Original Idea
Build a productivity app

## Restated
A productivity application — likely task or note-oriented, targeting individuals or small teams. Exact scope, platform, and monetization are unclear.

## Structured Fields

### Business Type
[NEEDS CLARIFICATION] (Hypothesis: B2C freemium SaaS, given "productivity app" framing)

### Primary Audience
[NEEDS CLARIFICATION] (Hypothesis: knowledge workers aged 25–45)

### Competitor Landscape
- Todoist
- Notion
- Things 3
- TickTick
- Obsidian

### Target Market
[NEEDS CLARIFICATION] (Hypothesis: global, English-speaking first)

### Platform
[NEEDS CLARIFICATION] (Hypothesis: web + iOS + Android, web first)

### Scale
Consumer mass market

### Business Goals
[NEEDS CLARIFICATION] (Candidate: 5k paying users in 12 months)

### Monetization Model
Candidates:
- Freemium subscription ($5–10/mo) — proven model in this space
- One-time purchase — harder to sustain
- Ad-supported — damages UX in productivity tools

### Unique Value Proposition
Not yet articulable — needs Phase 3 brainstorming.

### Possible Risks
- Market risk: productivity space is hyper-saturated
- Differentiation risk: hard to stand out without a sharp niche
- Retention risk: productivity apps suffer from drop-off after 2 weeks
- Monetization risk: users expect free tiers

### Assumptions
- This is a consumer app, not B2B
- Cloud-first, not local-first
- Mobile is a priority, not an afterthought
- The user is the eventual founder, not a developer building for a client

## Confidence Scores

| Field | Confidence |
|-------|------------|
| Business Type | Low |
| Primary Audience | Low |
| Competitor Landscape | High |
| Target Market | Low |
| Platform | Low |
| Scale | Medium |
| Business Goals | Low |
| Monetization Model | Medium |
| Unique Value Proposition | Low |
| Risks | High |
| Assumptions | Low |

## Open Questions for Phase 11
1. What specific productivity problem are you solving (tasks, notes, time, focus, habits)?
2. Who is the ideal first user?
3. Web-first, mobile-first, or both?
4. Free, freemium, or paid upfront?
```

---

## Integration Notes

- Downstream skills treat `brief.md` as the source of truth. They MUST NOT re-derive business facts from the original user input.
- The brief is intentionally a snapshot. If the user updates their idea mid-pipeline, re-run Prompt-Refiner and overwrite `brief.md`. Downstream phases that have already executed must be re-run too.
- `[NEEDS CLARIFICATION]` fields are NOT failures — they are deliberate signals. The orchestrator collects them across phases and batches them into Phase 11.

---

## Changelog

- **1.0.0** — Initial release.
