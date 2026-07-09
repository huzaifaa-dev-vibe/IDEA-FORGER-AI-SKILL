---
skill_name: Confirmation
phase: 12
parent_skill: Idea-Architect
depends_on:
  - all prior skills
produces:
  - .idea-architect/output/confirmation.md
consumes:
  - all artifacts in .idea-architect/output/
invocation: "Invoke after Subagent-Orchestrator completes and Phase 11 clarification is answered. Presents a consolidated summary and asks the user to confirm a direction before any code is generated."
agent_compatibility: [universal]
version: 1.0.0
---

# Confirmation

> Present a consolidated summary of the entire Idea Architect pipeline — product, architecture, features, brand, palette, technology, roadmap — and ask the user to confirm a direction before any code is generated.

This skill owns **Phase 12**. It is the final gate before handoff to a downstream coding skill.

---

## Purpose

After 11 phases of deep discovery, the user is overwhelmed with information. The Confirmation skill compresses everything into a single, scannable summary the user can approve or revise in minutes.

The single most important rule:

> **Do NOT generate code until the user explicitly approves a direction in this phase.**

---

## When to Invoke

- After `Subagent-Orchestrator.md` completes.
- After Phase 11 clarification questions are answered (or explicitly skipped).

---

## Inputs

| Input | Source | Required? | Format |
|-------|--------|-----------|--------|
| All artifacts in `.idea-architect/output/` | All prior skills | yes | Markdown + JSON |

---

## Outputs

| Output | Format | Consumed by |
|--------|--------|-------------|
| `confirmation.md` | Markdown | User (for approval), Output-Formatter, downstream skills |

---

## Workflow

### Step 1 — Compile the summary

Produce a single-page summary with these sections. Each section should be scannable in 10 seconds.

#### 1.1 Product summary

```markdown
## Product Summary
- **Product name**: <from naming.md>
- **Tagline**: <from naming.md>
- **One-sentence pitch**: <from brief.md>
- **Primary audience**: <from brief.md>
- **Primary platform**: <from brief.md>
- **MVP scope**: <X features (P0)>
- **Monetization**: <from brief.md / validation.md>
- **Unique value proposition**: <from brief.md>
```

#### 1.2 Architecture summary

```markdown
## Architecture Summary
- **Style**: <from architecture.md>
- **Frontend**: <framework>
- **Backend**: <framework>
- **Database**: <db>
- **Auth**: <provider>
- **Hosting**: <provider>
- **Key trade-off**: <the most important architectural trade-off made>
```

#### 1.3 Feature summary

```markdown
## Feature Summary (MVP)
| # | Feature | Complexity | Dependencies |
|---|---------|-----------|--------------|
| 1 | <P0 feature 1> | M | — |
| 2 | <P0 feature 2> | L | 1 |
| ... | ... | ... | ... |

**Total MVP effort estimate**: X weeks (team of 2)
```

#### 1.4 Brand summary

```markdown
## Brand Summary
- **Name**: <name>
- **Tagline**: <tagline>
- **Archetype**: <archetype>
- **Personality**: <synthesis from brand.md>
- **Voice**: <3 attributes>
- **Primary color**: <hex> — <name>
- **Accent color**: <hex> — <name>
- **Typography**: <heading> / <body> / <numeric>
```

#### 1.5 Color palette

```markdown
## Color Palette (recommended)
- **Primary**: <swatch hex> — <name>
- **Accent**: <swatch hex> — <name>
- **Success**: <hex>
- **Warning**: <hex>
- **Error**: <hex>

(Dark mode available — see palette.md for full token list)
```

#### 1.6 Technology summary

```markdown
## Technology Stack
- **Frontend**: <framework + version>
- **Backend**: <framework + version>
- **Database**: <db + version>
- **Auth**: <provider>
- **Hosting**: <providers>
- **Monitoring**: <providers>

**Monthly cost @ 1k users**: $X
**Monthly cost @ 10k users**: $Y
```

#### 1.7 Roadmap summary

```markdown
## Roadmap
| Milestone | Goal | Weeks | Effort |
|-----------|------|-------|--------|
| M0 | Foundations | 1–2 | 10 days |
| M1 | MVP | 3–10 | 60 days |
| M2 | Polish | 11–14 | 25 days |
| M3 | Public beta | 15–18 | 20 days |
| M4 | GA | 19–22 | 25 days |

**Critical path**: <from roadmap.md>
```

#### 1.8 Consensus highlights

```markdown
## Consensus Highlights
**Top 3 risks identified by the panel**:
1. <risk 1> — <mitigation>
2. <risk 2> — <mitigation>
3. <risk 3> — <mitigation>

**Top 3 opportunities**:
1. <opportunity 1>
2. <opportunity 2>
3. <opportunity 3>

**Unresolved decisions** (from Phase 11):
- <decision 1> — <user's answer>
- <decision 2> — <user's answer>
```

### Step 2 — Ask the confirmation question

End the summary with this exact question:

```markdown
---

## Which direction would you like to continue with?

Pick one:

1. ✅ **Approve and proceed to implementation**
   → I'll hand off the spec to a downstream coding skill. Which would you like to use?
     - Code generation skill (e.g., Cursor, Claude Code, Codex)
     - UI generation skill (e.g., v0, Lovable)
     - Architecture scaffolding skill (e.g., create-next-app + setup)
     - Custom (name it)

2. ✏️ **Revise a specific area**
   → Which phase would you like to revisit?
     - Phase 1 (Idea refinement)
     - Phase 3 (Product direction)
     - Phase 4 (Branding)
     - Phase 5 (Color palette)
     - Phase 6 (UX planning)
     - Phase 7 (Features)
     - Phase 8 (Architecture)
     - Phase 9 (Roadmap)

3. 💾 **Save and exit**
   → I'll package the artifacts in `.idea-architect/output/` and stop here.
   You can resume later by re-invoking the Idea Architect skill.

**No code will be generated until you explicitly choose option 1 and name a downstream skill.**
```

### Step 3 — Wait for user response

STOP. Do not proceed until the user responds.

### Step 4 — Handle the response

#### If the user chooses option 1 (Approve and proceed)

1. Confirm the downstream skill name.
2. Invoke `Output-Formatter.md` to produce `spec.json` (the canonical machine-readable contract).
3. Hand off to the downstream skill with a clear pointer to `.idea-architect/output/`.
4. The downstream skill is now responsible. Do NOT generate code yourself unless the user explicitly asks you to.

#### If the user chooses option 2 (Revise)

1. Confirm which phase to revisit.
2. Re-run only that phase (do NOT re-run the entire pipeline).
3. After the phase completes, return to Step 1 and present the updated summary.

#### If the user chooses option 3 (Save and exit)

1. Confirm the artifacts are saved in `.idea-architect/output/`.
2. Provide a one-line summary of what was saved.
3. Tell the user how to resume later (re-invoke `Idea-Architect.md` — it will detect existing artifacts and offer to resume).

---

## Decision Points

### DP-1: Did the user provide an ambiguous response?
- **Yes** → Ask for clarification. Do not guess between options 1, 2, and 3.

### DP-2: Did the user ask for code directly without choosing option 1?
- **Yes** → Treat as option 1, but confirm: "I'll proceed to implementation. Which downstream skill should I hand off to?" Wait for confirmation before generating code.

### DP-3: Did the user reject everything and want to start over?
- **Yes** → Move the existing artifacts to `.idea-architect/output.archive/<timestamp>/` and start a fresh pipeline. Do NOT overwrite — the prior work may be useful for reference.

### DP-4: Did the user modify a single field (e.g., "actually, use Stripe instead of Lemon Squeezy")?
- **Yes** → Update only the affected artifacts. Re-run downstream phases that depend on the change. Do NOT re-run the whole pipeline.

---

## Output Format

`confirmation.md` MUST follow this structure:

```markdown
# Confirmation

<Step 1 — all 8 summary sections>

---

<Step 2 — the confirmation question>

---

## User Response
<filled in after the user responds>

## Next Steps
<filled in based on the user's choice>
```

---

## Quality Checklist

- [ ] All 8 summary sections are present.
- [ ] Each section is scannable in 10 seconds (no walls of text).
- [ ] The confirmation question is presented verbatim.
- [ ] No code has been generated.
- [ ] The user's response is documented.
- [ ] Next steps are documented based on the response.

---

## Integration Notes

- `Output-Formatter.md` is invoked only after the user chooses option 1.
- Downstream skills receive a pointer to `.idea-architect/output/spec.json` as their input contract.
- If the user chooses to revise, the orchestrator (not this skill) handles re-running the affected phase.
- The Confirmation artifact is the most user-facing document in the pipeline. It must be clear, concise, and trustworthy.

---

## Changelog

- **1.0.0** — Initial release.
