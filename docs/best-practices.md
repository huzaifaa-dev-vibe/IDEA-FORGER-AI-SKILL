# Best Practices

This document covers how to use the Idea Architect skill pack effectively, and what to avoid. It is the practical companion to [`workflow.md`](workflow.md) (the spec) and [`decision-tree.md`](decision-tree.md) (the branching logic).

---

## Table of Contents

1. [For End Users](#for-end-users)
2. [For Skill Authors](#for-skill-authors)
3. [For Downstream Skill Consumers](#for-downstream-skill-consumers)
4. [Anti-Patterns](#anti-patterns)
5. [Performance Tips](#performance-tips)

---

## For End Users

### Do: Let the agent do discovery

The pipeline's value is in the friction. Don't try to skip phases. The 52-category audit will surface things you hadn't thought of. The 15-persona debate will surface trade-offs you would have missed. The confirmation gate will save you from building the wrong thing.

### Do: Answer clarification questions honestly

Phase 11 will ask you up to 7 questions. Vague answers produce vague specs. If you don't know, say "I don't know" — the agent will mark it as an assumption and proceed.

### Do: Read the consensus document

`consensus.md` (Phase 10 output) is the most valuable artifact in the pipeline. It surfaces trade-offs no single perspective could see. Spend 5 minutes reading it before approving Phase 12.

### Do: Version the output

Commit `.idea-architect/output/` to your repo. Downstream agents can re-use it. Future contributors can see what was decided and why. If you ever revisit the project, you can resume from where you left off.

### Do: Use the right downstream skill

After Phase 12, you have a `spec.json`. Don't hand it to a generic coding agent and say "build this". Hand it to a skill that knows how to consume the spec. Common pairings:

| Spec implies | Recommended downstream skill |
|--------------|-----------------------------|
| Web app (Next.js, React) | Claude Code / Cursor / Codex with `spec.json` as input |
| Mobile app (React Native) | Same as above; ensure agent understands RN conventions |
| UI mockups | v0 / Lovable / similar UI-generation tool, fed `palette.json` + `ux-plan.md` |
| Documentation | Mintlify / GitBook skill, fed `architecture.md` + `features.md` |
| Deployment | IaC skill (Terraform / Pulumi), fed `architecture.md` + `tech-stack.md` |

### Don't: Edit `spec.json` by hand

`spec.json` is a generated artifact. If you need to change something, re-run the relevant phase and let `Output-Formatter.md` regenerate `spec.json`. Hand-edits break the contract with downstream skills.

### Don't: Skip the confirmation gate

If you find yourself saying "just start coding", stop. The confirmation gate exists because building the wrong thing is more expensive than 5 more minutes of planning. If you must skip discovery, do so explicitly via the `DP-0b` decision path — don't bypass it implicitly.

### Don't: Treat the pipeline as a one-shot

The pipeline is resumable. If the user changes their mind mid-pipeline, re-run only the affected phase. If you start over, archive the old outputs. Don't treat each run as disposable.

---

## For Skill Authors

### Do: One responsibility per skill

If your skill does two things, split it into two skills. `Branding.md` does brand identity. `Naming.md` does name generation. `Copywriting.md` does voice + microcopy. They could have been one skill — but splitting them makes them individually reusable and easier to maintain.

### Do: Declare your contract in front-matter

```yaml
depends_on: [...]
produces: [...]
consumes: [...]
invocation: ...
```

This is non-negotiable. The orchestrator uses front-matter to determine execution order and validate dependencies.

### Do: Use the skill file template

See [`CONTRIBUTING.md` → Skill File Template](../CONTRIBUTING.md#skill-file-template). Every skill should have: Purpose, When to Invoke, Inputs, Outputs, Workflow, Decision Points, Quality Checklist, Output Format, Integration Notes, Examples, Changelog.

### Do: Specify output format with a literal template

Don't say "produce a brief". Provide a literal Markdown template the agent must fill in. Templates enforce determinism.

### Do: Use decision points

Every branch in your skill's logic should be an explicit `DP-N` with trigger conditions and actions. See [`decision-tree.md`](decision-tree.md) for the format.

### Do: Include a quality checklist

End every skill with a `[ ]` checklist of items the agent must verify. This is the single most effective way to prevent common defects.

### Don't: Duplicate logic across skills

If two skills need the same logic, extract it to a third skill (or to a section in an existing skill) and reference it. Duplication leads to drift.

### Don't: Make your skill agent-specific

The skill pack is agent-agnostic. Don't use agent-specific features (Claude Code's TodoWrite tool, Cursor's `@file` mentions) as required dependencies. If you want to use them opportunistically, do so in an `## Agent-Specific Adaptations` section that documents the fallback.

### Don't: Use vague constraints

Bad: "Generate a few name candidates."
Good: "Generate at least 10 name candidates, maximum 15."

Bad: "Be thorough."
Good: "Each critique must be 200–400 words and cite 3 specific artifacts."

### Don't: Allow the agent to improvise structure

The output format is a template, not a suggestion. If the agent produces something that doesn't match the template, the skill is broken — fix the prompt.

---

## For Downstream Skill Consumers

### Do: Read `spec.json` as your primary input

`spec.json` is the canonical contract. It contains everything you need to start work. Read individual Markdown artifacts only when you need more detail than the JSON provides.

### Do: Respect roadmap dependencies

`spec.json` includes a `roadmap` section with task dependencies. Never execute Task B before Task A if A is a dependency of B. This is non-negotiable.

### Do: Surface unresolved decisions to the user

`spec.json → consensus → unresolved_decisions` lists issues the panel could not resolve. If one of these becomes blocking during your work, surface it to the user. Do not silently decide.

### Do: Preserve the artifacts

The `.idea-architect/output/` directory is the project's source of truth for planning decisions. Do not modify or delete artifacts during your work. If you discover an issue with a planning decision, flag it — don't silently work around it.

### Don't: Re-derive facts from the original user input

The pipeline has already refined the user's idea into a structured brief. Do not go back to the raw user input and re-interpret it. `spec.json` is the source of truth.

### Don't: Re-run discovery work

If `spec.json` lacks something you need, the pipeline should have produced it. Open an issue against the Idea Architect pack rather than re-doing discovery in your downstream skill.

---

## Anti-Patterns

### Anti-pattern: "Skip to Phase 8"

If you only want architecture, you might be tempted to skip to Phase 8. Don't. Architecture without brief, audit, brainstorm, branding, and features produces generic architecture. The earlier phases are what make Phase 8 specific.

If you really need to skip phases, use `DP-0b` (explicit skip discovery) and document the gap.

### Anti-pattern: "Use only some of the skills"

Each skill is self-contained, so you can technically use only some of them. But the pipeline's value comes from the composition. Using only `Architecture-Planner.md` produces architecture without context. Using only `Branding.md` produces brand without product.

If you must use a subset, at minimum use: `Prompt-Refiner.md` → `Checklist.md` → the skill you actually want.

### Anti-pattern: "Run the pipeline, then ignore the output"

The pipeline produces `spec.json` for a reason. If you're going to ignore it and re-derive everything in your downstream skill, you've wasted the pipeline's time. Either trust the output or don't run the pipeline.

### Anti-pattern: "Edit the skill files mid-pipeline"

If you discover a bug in a skill file mid-pipeline, fix the file, then re-run the affected phase. Do not edit the skill file mid-execution — the agent has already loaded the prompt into context.

### Anti-pattern: "Treat the consensus as gospel"

The consensus document is advisory. The user can override any decision. Treat it as the most-informed input to the user's decision, not as the decision itself.

### Anti-pattern: "Generate code during the pipeline"

The orchestrator MUST NOT generate code during Phases 1–12. If you find the agent generating code, abort and re-run from the beginning. Code generation happens only after Phase 12 confirmation, and only by a downstream skill (or the orchestrator if the user explicitly asks).

---

## Performance Tips

### Tip: Use parallel subagents for Phase 10 if your agent supports it

`Subagent-Orchestrator.md` can simulate 15 personas sequentially (default) or dispatch them as true parallel subagents (if your agent supports it). The parallel version is ~5× faster and produces slightly higher-quality critiques (each persona has full context).

### Tip: Skip Phase 5 (Color Palette) if your project already has a palette

If the user provides an existing design system, skip Phase 5 and use the provided palette. Document this in `brief.md`.

### Tip: Compress Phase 6 (UX Planning) for backend-only products

If the product is an API or CLI with no user-facing UI, Phase 6 can be reduced to: API client personas (developers), API client journeys, and CLI flows. Skip the wireframe section.

### Tip: Use shorter checklists for internal tools

The 52-category checklist is designed for consumer and B2B products. For internal tools, you can reduce it to ~25 categories by skipping: SEO, marketing, growth, gamification, community, content moderation, internationalization (if local-only), and GDPR (if no EU users).

To do this safely, mark the skipped categories as N/A with rationale, rather than deleting them. The audit trail matters.

### Tip: Re-run only the affected phases when the user revises

If the user changes their mind about the platform (e.g., "actually, mobile-first, not web-first"), you do not need to re-run the entire pipeline. Re-run:

1. `Prompt-Refiner.md` (to update the brief)
2. `Architecture-Planner.md` (platform affects architecture)
3. `Tech-Stack.md` (platform affects stack)
4. `Task-Decomposer.md` (platform affects roadmap)

Skip Phases 2, 3, 4, 5, 6, 7, 10 unless the change cascades.

### Tip: Commit `.idea-architect/output/` after each phase

Treat the pipeline like a long-running migration. Commit after each phase so you can roll back if a later phase produces garbage. The commit message format:

```
phase(n): <skill name> — <one-line summary>

Phase N of the Idea Architect pipeline.

- Updated .idea-architect/output/<artifact>.md
- Key decision: <decision>
```

This gives you a clean audit trail of planning decisions.

---

## See Also

- [`workflow.md`](workflow.md) — Pipeline specification.
- [`decision-tree.md`](decision-tree.md) — Branching logic.
- [`architecture.md`](architecture.md) — How skills cooperate.
- [`prompt-design.md`](prompt-design.md) — Why prompts are shaped this way.
- [`faq.md`](faq.md) — Common questions.
- [`troubleshooting.md`](troubleshooting.md) — Known issues + fixes.
