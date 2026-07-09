# FAQ

Frequently asked questions about the Idea Architect skill pack.

---

## Table of Contents

1. [General](#general)
2. [Usage](#usage)
3. [Compatibility](#compatibility)
4. [Customization](#customization)
5. [Output & Integration](#output--integration)
6. [Contributing](#contributing)

---

## General

### What is the Idea Architect skill pack?

A collection of 17 Markdown-based AI skills that, together, transform a vague product idea ("build a social media app") into a fully validated, build-ready product specification. The output is a `spec.json` file that downstream coding skills consume.

### Who is it for?

- Founders who want to validate an idea before building.
- Engineering teams who want a structured plan before coding.
- AI agent users (Claude Code, Cursor, Codex, etc.) who want their agent to think before coding.
- Product managers who want a defensible spec.
- Open-source maintainers who want a reference for AI-powered planning.

### Why Markdown skills instead of code?

Markdown skills are agent-agnostic. Any AI agent that can read a Markdown file and follow instructions can run them. Code-based skills would lock the pack into one agent's runtime.

### Does this replace a human product manager?

No. It augments them. A human PM brings customer relationships, market intuition, and organizational context that no agent can replicate. The skill pack handles the systematic "did we consider everything?" work that humans are bad at and agents are good at.

### Is this free?

Yes. The pack is released under the [MIT License](../LICENSE).

### How is this different from just prompting an AI agent well?

Two differences:

1. **Discipline**. The skill pack enforces structure (52 categories, 15 personas, 12 phases) that even a well-prompted agent will skip under time pressure.
2. **Reusability**. The output contract (`spec.json`) means downstream skills can consume the spec without re-doing discovery. Ad-hoc prompting produces ad-hoc output that's hard to reuse.

---

## Usage

### How do I invoke the pipeline?

Just give your AI agent a vague product idea ("build a todo app"). If you've installed the skill pack correctly, the agent will automatically invoke `Idea-Architect.md` and start the pipeline.

If your agent doesn't auto-trigger, explicitly point it at the entry skill:

```
Use the Idea-Architect skill from .idea-architect/skills/Idea-Architect.md
to plan the following idea:

"Build a productivity app for remote engineering teams"
```

### How long does a full pipeline run take?

It depends on the complexity of the idea and the speed of your agent. Typical runs:

- Simple idea (todo app): 10–20 minutes
- Complex idea (social media app): 30–60 minutes
- Enterprise idea (ERP): 60–120 minutes

The pipeline is resumable, so you can pause and resume across sessions.

### Can I skip phases?

Yes, via `DP-0b` in the [decision tree](decision-tree.md#dp-0b-did-the-user-explicitly-skip-discovery). But the value is in the friction — skipping phases reduces the quality of the output. Only skip if you have a clear reason.

### What if I disagree with a phase's output?

You have three options:

1. **Re-run the phase** with additional input. The orchestrator will overwrite the previous output.
2. **Note the disagreement** in the Phase 12 confirmation. The orchestrator will record your override.
3. **Edit the artifact directly** (not recommended, but possible). This breaks the contract with downstream skills.

Option 1 is preferred. Option 2 is acceptable. Option 3 is a last resort.

### Can I run the pipeline multiple times for the same idea?

Yes. Each run produces a fresh set of artifacts in `.idea-architect/output/`. Previous runs can be archived to `.idea-architect/output.archive/<timestamp>/`.

### What if I want to revise the idea mid-pipeline?

Re-run `Prompt-Refiner.md` with the revised idea. The orchestrator will then re-run any downstream phases that depend on the brief. You do not need to re-run the entire pipeline.

### Can I use only some of the skills?

Yes — each skill is self-contained. But the pipeline's value comes from composition. If you must use a subset, at minimum use: `Prompt-Refiner.md` → `Checklist.md` → the skill you actually want.

---

## Compatibility

### Which AI agents does this work with?

Tested with:

- Anthropic Claude Code
- OpenAI Codex
- Google Gemini CLI
- Cursor
- Windsurf
- Cline / Roo Code
- OpenHands
- Amp
- Antigravity

In principle, it works with any agent that can read Markdown files and follow instructions.

### Does it work offline?

Yes. The skill pack is pure Markdown — no network calls are required. The agent itself may need network access (e.g., to call LLM APIs), but the skill pack does not.

### Does it work with local LLMs?

Yes, in principle. The skills are Markdown prompts; any LLM that can follow multi-step instructions can run them. In practice, smaller local LLMs (under 13B parameters) may struggle with the longer skills (Checklist, Architecture-Planner, Subagent-Orchestrator). 70B+ models work well.

### Does it require any specific agent features?

No. The skill pack degrades gracefully to "read Markdown, follow instructions, write Markdown" on any agent. Some agent features (parallel subagents, todo tracking) are used opportunistically when available.

### Can I use it with ChatGPT (the web UI)?

Yes, with caveats. ChatGPT can read the Markdown files (if you paste them in or upload them) and follow the instructions. However, ChatGPT cannot write files to disk, so the pipeline's resumability doesn't work. For serious use, use an agent with file system access (Claude Code, Cursor, etc.).

### Can I use it with GitHub Copilot?

GitHub Copilot in IDE mode can use the skills as context, but cannot drive the full pipeline (it doesn't have agentic control). For full pipeline runs, use an agent designed for agentic workflows.

---

## Customization

### Can I extend the pack with my own skills?

Yes. See [`CONTRIBUTING.md`](../CONTRIBUTING.md) for the full guide. Quick version:

1. Create `skills/Your-Skill.md` using the [skill file template](../CONTRIBUTING.md#skill-file-template).
2. Register it in `Idea-Architect.md` under the appropriate phase.
3. Add an entry in `README.md` under Skill Catalog.
4. Update `docs/architecture.md` (dependency graph).
5. Update `docs/decision-tree.md` if your skill introduces branching.
6. Add a `CHANGELOG.md` entry.

### Can I modify the existing skills?

Yes, but:

- If the change is backward-incompatible, bump the skill's `version` field.
- Update every dependent skill to reflect the new contract.
- Add a `CHANGELOG.md` entry.

### Can I translate the skills to another language?

Yes. We recommend creating a fork (e.g., `IDEA-ARCHITECT-zh`) rather than merging translations into the main pack. This keeps the main pack maintainable.

### Can I change the 12-phase structure?

You can, but you'd be forking the pack. The 12-phase structure is the canonical pipeline. If you believe a phase should be added, removed, or reordered, open an issue first to discuss.

### Can I change the 15 personas in Phase 10?

Yes, in your own fork. The 15 personas are the default; you can add, remove, or replace them. If you do, document the change in your fork's README.

### Can I change the 52 categories in Phase 2?

Yes. The 52 categories are the default. You can add categories (e.g., "Sustainability", "AI Ethics") or remove ones that don't apply to your domain. Document the change in your fork.

---

## Output & Integration

### What does `spec.json` contain?

A complete, machine-readable summary of every planning decision made during the pipeline. See [`Output-Formatter.md`](../skills/Output-Formatter.md) for the full schema. Key sections:

- `brief` — the structured product brief
- `audit_summary` — top risks from the 52-category audit
- `product_direction` — recommended direction + alternatives
- `brand` — mission, vision, values, archetype, voice
- `naming` — recommended product name, tagline, domain candidates
- `palette` — recommended color palette (mirrors `palette.json`)
- `ux` — personas, journeys, flows, screens, motion
- `features` — tiered feature inventory (9 tiers)
- `architecture` — 19-section architecture doc
- `tech_stack` — 30+ concrete technology choices
- `roadmap` — milestones, epics, tasks, critical path
- `consensus` — strengths, risks, resolved/unresolved decisions
- `confirmation` — user's Phase 12 choice

### How do downstream skills consume `spec.json`?

They read it as their primary input. They may also read individual Markdown artifacts for additional detail, but the JSON is the source of truth. Downstream skills should:

1. Parse `spec.json`.
2. Identify which section(s) they need.
3. Begin work, respecting dependencies in `roadmap`.
4. Surface unresolved decisions to the user if they become blocking.

### Can I commit `.idea-architect/output/` to my repo?

Yes — recommended. Committing the output makes the planning decisions visible to all contributors and lets downstream agents re-use the spec without re-running discovery.

If you prefer not to commit, add `.idea-architect/` to `.gitignore`.

### Can I share `spec.json` with collaborators?

Yes. `spec.json` is JSON — anyone with the file can read it. If your collaborators use a different AI agent, they can hand the file to their agent and have it continue from where you left off.

### What if `spec.json` doesn't have what my downstream skill needs?

Two options:

1. **Re-run the relevant phase** with additional input to fill the gap.
2. **Open an issue** against the Idea Architect pack requesting the missing field. If the gap is broadly useful, we'll add it to the schema.

Do NOT hand-edit `spec.json`. Hand-edits break the contract with downstream skills.

### Can I use `spec.json` with non-AI tools?

Yes. The JSON is structured data — any tool that can parse JSON can consume it. For example, you could write a script that reads `spec.json` and generates a Notion database from the roadmap.

---

## Contributing

### How do I contribute?

See [`CONTRIBUTING.md`](../CONTRIBUTING.md). The short version:

1. Open an issue first for non-trivial changes.
2. Fork and create a feature branch.
3. Make your change, add tests/examples as appropriate.
4. Open a PR with a clear description.

### What's the bar for accepting a new skill?

A new skill is accepted if:

1. It has a single, clear responsibility.
2. It fits into the pipeline (a phase or sub-phase).
3. It has well-defined inputs and outputs.
4. No existing skill covers the same ground.
5. It includes an example.
6. The orchestrator, README, dependency graph, and decision tree are updated.

### What's the bar for modifying an existing skill?

A modification is accepted if:

1. It's the smallest possible change that achieves the goal.
2. It doesn't break the skill's output contract (or bumps the version if it does).
3. Dependent skills are updated.
4. The CHANGELOG is updated.

### How are breaking changes handled?

Breaking changes to a skill's output contract require a major version bump of the entire pack (e.g., v1.x.x → v2.0.0). This is intentional — breaking changes are costly for downstream consumers.

If you need to break the contract, open an issue first to discuss the migration path.

### Can I be a maintainer?

If you contribute regularly and want to be a maintainer, open an issue with your track record and we'll discuss.

---

## See Also

- [`README.md`](../README.md) — Project overview.
- [`workflow.md`](workflow.md) — Pipeline specification.
- [`decision-tree.md`](decision-tree.md) — Branching logic.
- [`best-practices.md`](best-practices.md) — How to use, what to avoid.
- [`troubleshooting.md`](troubleshooting.md) — Known issues + fixes.
- [`CONTRIBUTING.md`](../CONTRIBUTING.md) — How to contribute.
