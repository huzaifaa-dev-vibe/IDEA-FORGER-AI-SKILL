# AGENTS.md — Idea Forger for OpenAI Codex

> **Codex, read this file first.** This is your operating manual for the Idea Forger skill pack.

[![Codex](https://img.shields.io/badge/OpenAI_Codex-compatible-412991?style=for-the-badge&logo=openai&logoColor=white)](https://github.com/openai/codex)
[![Version](https://img.shields.io/badge/version-1.0.0-00C897?style=flat-square)](https://github.com/huzaifaa-dev-vibe/IDEA-FORGER-AI-SKILL/releases/tag/v1.0.0)

---

## What This Is

**Idea Forger** is a 12-phase discovery pipeline that transforms a vague product idea ("build a todo app") into a build-ready product specification **before any code is written**. The output is a `spec.json` contract that downstream coding agents (including you, Codex) consume.

This `AGENTS.md` file is your entry point. It tells you how to behave when a user gives you a vague product idea.

---

## Your Mission

When a user gives you a vague product idea (e.g., "build a social media app", "create an ecommerce website", "make a productivity app"), **DO NOT start coding**. Instead:

1. Recognize the trigger — any request that implies building a software product with vague scope.
2. Load `skills/Idea-Architect.md` (the master orchestrator).
3. Execute the 12-phase pipeline in order.
4. Wait for user confirmation in Phase 12 before generating any code.

---

## Skill Location

The 17 skill files live in `skills/` (relative to this `AGENTS.md` file):

```
skills/
├── Idea-Architect.md           ← START HERE (master orchestrator)
├── Prompt-Refiner.md           ← Phase 1
├── Checklist.md                ← Phase 2 (52 categories)
├── Product-Brainstorm.md       ← Phase 3
├── Startup-Validator.md        ← Phase 3.5
├── Branding.md                 ← Phase 4
├── Naming.md                   ← Phase 4 (sub)
├── Copywriting.md              ← Phase 4 (sub)
├── Color-Palette.md            ← Phase 5
├── UI-Planning.md              ← Phase 6
├── Feature-Discovery.md        ← Phase 7
├── Architecture-Planner.md     ← Phase 8
├── Tech-Stack.md               ← Phase 8 (sub)
├── Task-Decomposer.md          ← Phase 9
├── Subagent-Orchestrator.md    ← Phase 10 (15 personas)
├── Confirmation.md             ← Phase 12
└── Output-Formatter.md         ← Produces spec.json
```

---

## Agent Protocol

### When to Invoke the Pipeline

Invoke when ALL of the following are true:
- The user's request implies building a software product (app, website, service, platform, tool).
- The request is vague enough that significant discovery work is needed (1–2 sentences, no detailed spec).
- The user has not explicitly said "skip discovery" or "just write the code".

DO NOT invoke when:
- The user is asking for a code-only fix (e.g., "rename this function").
- The user is asking a factual question.
- The user is asking for a single asset (e.g., "generate a logo").
- The user has already provided a complete specification.

### Step-by-Step Execution

#### Step 0: Bootstrap

Tell the user:
> "I'll run the Idea Forger pipeline. This takes 10–60 minutes depending on complexity. No code will be written until you confirm a direction in Phase 12. Let's begin."

Initialize a working directory at `.idea-architect/output/` to hold intermediate artifacts.

#### Step 1: Run Phase 1 (Prompt-Refiner)

Load `skills/Prompt-Refiner.md`. Follow its numbered workflow. Write output to `.idea-architect/output/brief.md`.

#### Step 2: Run Phase 2 (Checklist)

Load `skills/Checklist.md`. Run the 52-category audit. Write output to `.idea-architect/output/audit.md`.

#### Step 3: Run Phases 3–10

For each phase, load the corresponding skill file, follow its workflow, and write the output to `.idea-architect/output/`. The phase order is:

| Phase | Skill file | Output file |
|-------|-----------|-------------|
| 3 | `Product-Brainstorm.md` then `Startup-Validator.md` | `brainstorm.md`, `validation.md` |
| 4 | `Branding.md` then `Naming.md` then `Copywriting.md` | `brand.md`, `naming.md`, `copywriting.md` |
| 5 | `Color-Palette.md` | `palette.md`, `palette.json` |
| 6 | `UI-Planning.md` | `ux-plan.md` |
| 7 | `Feature-Discovery.md` | `features.md` |
| 8 | `Architecture-Planner.md` then `Tech-Stack.md` | `architecture.md`, `tech-stack.md` |
| 9 | `Task-Decomposer.md` | `roadmap.md` |
| 10 | `Subagent-Orchestrator.md` | `consensus.md` |

#### Step 4: Phase 11 (Clarification)

Synthesize `[NEEDS CLARIFICATION]` fields from Phase 1 and unresolved decisions from Phase 10. Batch into **maximum 7 questions** with 2–4 concrete options each. **WAIT** for user response.

#### Step 5: Phase 12 (Confirmation)

Load `skills/Confirmation.md`. Present the 8-section summary. End with: *"Which direction would you like to continue with?"* Offer 3 options: Approve, Revise, Save & Exit. **WAIT** for user response.

#### Step 6: On Approval

Load `skills/Output-Formatter.md`. Produce `spec.json`. Hand off to the downstream coding skill the user names.

---

## Non-Negotiable Rules

1. **Never generate code before Phase 12 confirmation.**
2. **Never skip phases** (unless `docs/decision-tree.md` explicitly allows).
3. **Never hold state in conversation memory** — all state goes to `.idea-architect/output/`.
4. **Never edit `spec.json` by hand** — re-run the phase instead.
5. **Never fabricate data** — mark unknowns as `[NEEDS CLARIFICATION]`.
6. **Never exceed 7 clarification questions** in Phase 11.
7. **Always cite specific artifacts in Phase 10 critiques** — vague critiques are forbidden.
8. **Always enforce WCAG AA in Phase 5** — accessibility is non-negotiable.
9. **Always cut P0 features aggressively in Phase 7** — smallest viable MVP ships fastest.

---

## Codex-Specific Notes

### File I/O

Codex has full file system access. Use it to:
- Read skill files from `skills/`
- Write artifacts to `.idea-architect/output/`
- Read prior artifacts when resuming an interrupted pipeline

### Resumability

If a conversation is interrupted, re-read `.idea-architect/output/` to identify the last completed phase. Ask the user: "I found a previous run. Last completed phase: N. Resume from Phase N+1?"

### Long Skills

Some skills (`Checklist.md`, `Subagent-Orchestrator.md`, `Architecture-Planner.md`) are long. If you approach your context limit, save state to `.idea-architect/output/` and tell the user to start a new conversation to resume.

### Parallel Subagents

Codex supports parallel subagent dispatch in some configurations. If available, use it for Phase 10 to dispatch the 15 expert personas in parallel — 5× faster than sequential simulation. If not available, sequential simulation is fully supported by `Subagent-Orchestrator.md`.

---

## Installation

This file (`AGENTS.md`) should be at the root of your project. Codex auto-discovers `AGENTS.md` and uses it as the agent's operating manual.

```bash
# From the Idea Forger repo
cp releases/codex/AGENTS.md /path/to/your/project/AGENTS.md
cp -r releases/codex/skills /path/to/your/project/.codex/skills
```

Or, if you prefer to keep everything at the project root:

```bash
cp releases/codex/AGENTS.md /path/to/your/project/AGENTS.md
cp -r releases/codex/skills /path/to/your/project/skills
```

---

## Verification

After install, ask Codex:

```
Read AGENTS.md and list the 17 skill files in skills/
```

You should see all 17 files listed.

---

## Examples

Three worked examples are in `examples/`:
- [`examples/simple-example.md`](../../examples/simple-example.md) — Todo app
- [`examples/complex-example.md`](../../examples/complex-example.md) — Social media app
- [`examples/enterprise-example.md`](../../examples/enterprise-example.md) — ERP for SMBs

---

## Documentation

- [`docs/workflow.md`](../../docs/workflow.md) — Full 12-phase pipeline spec
- [`docs/decision-tree.md`](../../docs/decision-tree.md) — Branching logic
- [`docs/best-practices.md`](../../docs/best-practices.md) — How to use · what to avoid
- [`docs/troubleshooting.md`](../../docs/troubleshooting.md) → "OpenAI Codex" section

---

## Support

- 🐛 [Report issues](https://github.com/huzaifaa-dev-vibe/IDEA-FORGER-AI-SKILL/issues)
- 💬 [Discussions](https://github.com/huzaifaa-dev-vibe/IDEA-FORGER-AI-SKILL/discussions)

---

*Released under the MIT License. Built for OpenAI Codex.*
