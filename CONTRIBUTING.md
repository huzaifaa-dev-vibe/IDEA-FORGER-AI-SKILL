# Contributing to Idea Architect

First off — **thank you** for taking the time to contribute. This project only works because people like you care about raising the bar for AI-assisted software planning.

This document describes how to propose changes, add new skills, fix issues, and improve documentation.

---

## Table of Contents

1. [Code of Conduct](#code-of-conduct)
2. [Project Philosophy](#project-philosophy)
3. [Repository Conventions](#repository-conventions)
4. [How to Propose a Change](#how-to-propose-a-change)
5. [Adding a New Skill](#adding-a-new-skill)
6. [Skill File Template](#skill-file-template)
7. [Modifying an Existing Skill](#modifying-an-existing-skill)
8. [Improving Documentation](#improving-documentation)
9. [Adding an Example](#adding-an-example)
10. [Pull Request Process](#pull-request-process)
11. [Versioning & Release](#versioning--release)
12. [Recognition](#recognition)

---

## Code of Conduct

Be kind. Be specific. Be helpful. Assume good intent. Disagree about ideas, not people.

Discriminatory, harassing, or otherwise exclusionary behavior will not be tolerated. Report incidents to the maintainers via a private GitHub issue marked *confidential*.

---

## Project Philosophy

Three principles guide every contribution:

### 1. Discovery before code
This skill pack exists to **prevent premature implementation**. Any change that short-circuits discovery — for example, jumping to code before Phase 12 confirmation — is out of scope and will be rejected.

### 2. One responsibility per skill
Each skill file owns exactly one phase or sub-phase. If a new feature touches multiple phases, split it into multiple skills and reference them through the orchestrator. Avoid duplicating logic across files.

### 3. Agent-agnostic by default
The skill pack must remain usable by any Markdown-capable AI agent. Do not introduce dependencies on agent-specific features (e.g., Claude Code's `TodoWrite` tool, Cursor's `@file` mentions). If you need state, encode it in the output contract instead.

---

## Repository Conventions

- **File names**: `kebab-case.md` for skills and docs. `kebab-case-example.md` for examples.
- **Headings**: ATX style (`#`, `##`, `###`). One H1 per file.
- **Code blocks**: Always specify language (` ```bash `, ` ```json `, etc.).
- **Cross-references**: Use relative paths (`[workflow](docs/workflow.md)`).
- **Front-matter**: Every skill file MUST start with a YAML front-matter block (see [Skill File Template](#skill-file-template)).
- **Line length**: Wrap prose at ~120 characters. Code blocks may exceed this.
- **Trailing newline**: Always include a final newline character in every file.

---

## How to Propose a Change

1. **Open an issue first** for any non-trivial change. Describe the problem, your proposed solution, and any alternatives you considered. This avoids wasted work.
2. Wait for maintainer feedback. We typically respond within 3 business days.
3. Fork the repository and create a feature branch: `feat/short-description`.
4. Make your changes. Add or update tests/examples as appropriate.
5. Open a pull request referencing the original issue.
6. Ensure CI (markdown lint + front-matter validation) passes.

For trivial fixes (typos, broken links), skip step 1 and open a PR directly.

---

## Adding a New Skill

Before writing a new skill, ask:

- Does this skill have a **single, clear responsibility**?
- Can it be expressed as a **phase** or **sub-phase** in the pipeline?
- Does it have well-defined **inputs and outputs**?
- Is there an existing skill that already covers this? If yes, extend it instead.

If the answer to all four is yes, proceed.

### Steps

1. Create `skills/Your-Skill-Name.md` using the [Skill File Template](#skill-file-template) below.
2. Register the skill in `skills/Idea-Architect.md` (the orchestrator) under the appropriate phase.
3. Add an entry in `README.md` under [Skill Catalog](README.md#skill-catalog).
4. Add an example usage in `examples/complex-example.md` (or a new example file if the skill warrants it).
5. Update `docs/architecture.md` if the skill changes the dependency graph.
6. Update `docs/decision-tree.md` if the skill introduces branching logic.
7. Add a `CHANGELOG.md` entry under `[Unreleased] → Added`.

---

## Skill File Template

Every skill file MUST start with this front-matter and follow this skeleton:

```markdown
---
skill_name: Your-Skill-Name
phase: 3
parent_skill: Idea-Architect
depends_on:
  - Prompt-Refiner
produces:
  - your-skill-output.md
consumes:
  - brief.md
invocation: "Use this skill when <trigger condition>"
agent_compatibility:
  - claude-code
  - codex
  - cursor
  - universal
version: 1.0.0
---

# Your Skill Name

> One-sentence description of what this skill does.

## Purpose

Explain *why* this skill exists. What problem does it solve? What phase of the pipeline does it own?

## When to Invoke

List the explicit conditions that should trigger this skill. Be concrete.

## Inputs

Describe every input the skill expects. Reference upstream skills by name.

| Input | Source | Required? | Format |
|-------|--------|-----------|--------|
| ...   | ...    | yes/no    | ...    |

## Outputs

Describe every artifact this skill produces. Reference downstream skills by name.

| Output | Format | Consumed by |
|--------|--------|-------------|
| ...    | ...    | ...         |

## Workflow

Numbered, step-by-step instructions the AI agent must follow.

1. ...
2. ...
3. ...

## Decision Points

List every branch point and the condition that triggers each branch.

## Quality Checklist

- [ ] Every output artifact is produced.
- [ ] All inputs are validated.
- [ ] No assumptions are silently made — uncertain inputs trigger clarification.

## Examples

A short, concrete example of inputs and expected outputs.

## Integration Notes

How this skill cooperates with upstream and downstream skills. Edge cases. Failure modes.

## Changelog

- **1.0.0** — Initial release.
```

---

## Modifying an Existing Skill

1. Read the existing skill file completely.
2. Read every skill that depends on it (consult `docs/architecture.md` for the dependency graph).
3. Make the smallest possible change that achieves the goal.
4. If the change is **backward-incompatible** (different inputs or outputs), bump the skill's `version` field and add a migration note in the skill's `## Changelog` section.
5. Update every dependent skill to reflect the new contract.
6. Update `CHANGELOG.md` under `[Unreleased] → Changed` (or `Breaking` for major changes).

---

## Improving Documentation

Documentation lives in `docs/` and the root `README.md`. Improvements that are always welcome:

- Clarifying ambiguous wording.
- Adding diagrams (Mermaid or ASCII).
- Adding real-world examples to `docs/best-practices.md`.
- Expanding `docs/faq.md` with questions you had while learning the skill.
- Improving `docs/troubleshooting.md` with issues you encountered.

For new documentation pages, add them to `docs/` and link them from `README.md`.

---

## Adding an Example

Examples are the fastest way for new users to understand the skill pack.

1. Create `examples/your-example-name.md`.
2. Use the structure of the existing examples: idea → phase-by-phase summary → final output snippet.
3. Examples should be **realistic** — avoid toy scenarios that don't surface the value of the skill.
4. Link the new example from `README.md` under [Examples](README.md#examples).

---

## Pull Request Process

1. **Branch naming**: `feat/...`, `fix/...`, `docs/...`, or `chore/...`.
2. **Commit messages**: Use [Conventional Commits](https://www.conventionalcommits.org/).
   - `feat(skill): add Naming skill`
   - `fix(checklist): correct GDPR section`
   - `docs(readme): add installation for Cursor`
3. **PR title**: Same format as commit messages.
4. **PR description** must include:
   - Summary of changes.
   - Link to the related issue (if any).
   - Checklist of items completed (skill added, README updated, CHANGELOG updated, example added).
   - Notes on backward compatibility.
5. **Reviewers**: Request review from at least one maintainer.
6. **CI must pass**: markdown lint, front-matter validation, link checking.
7. **Squash and merge** on approval. The commit message becomes the canonical changelog entry.

---

## Versioning & Release

This project follows [Semantic Versioning](https://semver.org/):

- **Major** — Breaking changes to the output contract or phase structure.
- **Minor** — New skills, new phases, or backward-compatible enhancements.
- **Patch** — Bug fixes, clarification improvements, documentation updates.

Releases are tagged on the `main` branch. The release process:

1. Update `CHANGELOG.md`: move `[Unreleased]` entries to a new versioned section.
2. Bump version in any version fields if applicable.
3. Tag: `git tag -a v1.X.0 -m "Release v1.X.0"`.
4. Push tags: `git push origin v1.X.0`.
5. Create a GitHub Release with the changelog excerpt.

---

## Recognition

All contributors are listed in the README under a Contributors section (added at v1.1). Significant contributions may be highlighted in release notes.

If you contribute regularly and want to be a maintainer, open an issue with your track record and we'll discuss.

---

Thank you for helping make AI-assisted software planning more rigorous, more thoughtful, and more useful for everyone.
