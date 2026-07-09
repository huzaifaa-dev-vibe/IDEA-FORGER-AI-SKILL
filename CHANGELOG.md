# Changelog

All notable changes to the **Idea Architect Skill** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

For the template used when adding new entries, see [`docs/changelog-template.md`](docs/changelog-template.md).

---

## [Unreleased]

### Planned
- **Phase 13 — Prototyping**: low-fidelity HTML wireframe generation skill.
- **Phase 14 — Risk Register**: formal risk matrix with probability × impact scoring.
- **Phase 15 — Cost Modeling**: cloud cost projections per milestone.
- Multi-language skill variants (Spanish, French, Chinese, Arabic).

---

## [1.0.0] — 2026-07-09

### Added
- **Initial public release** of the Idea Architect Skill pack.
- **`Idea-Architect.md`** master orchestrator implementing the 12-phase pipeline.
- **Discovery skills**: `Prompt-Refiner.md` (Phase 1), `Checklist.md` (Phase 2 — 40+ category audit).
- **Strategy skills**: `Product-Brainstorm.md` (Phase 3), `Startup-Validator.md` (Phase 3.5).
- **Brand skills**: `Branding.md`, `Naming.md`, `Copywriting.md` (Phase 4).
- **Design skills**: `Color-Palette.md` (Phase 5), `UI-Planning.md` (Phase 6), `Feature-Discovery.md` (Phase 7).
- **Engineering skills**: `Architecture-Planner.md`, `Tech-Stack.md` (Phase 8), `Task-Decomposer.md` (Phase 9).
- **Debate skill**: `Subagent-Orchestrator.md` (Phase 10) simulating 15+ expert personas.
- **Output skills**: `Confirmation.md` (Phase 12), `Output-Formatter.md` (canonical output contract).
- **Examples**: simple (todo app), complex (social media app), enterprise (ERP for SMBs).
- **Documentation**: workflow, decision-tree, architecture, prompt-design, best-practices, FAQ, troubleshooting, changelog-template.
- **Root files**: `README.md`, `LICENSE` (MIT), `CONTRIBUTING.md`.
- Universal agent compatibility: tested with Claude Code, Codex, Cursor, Windsurf, Gemini CLI, Cline, Roo Code, OpenHands, Amp, and Antigravity.

### Design Decisions
- Chose Markdown-only format for maximum agent portability.
- Adopted a strict "no code before confirmation" rule enforced at the orchestrator level.
- Each skill is self-contained but references others through explicit input/output contracts.
- The `Output-Formatter` produces both human-readable Markdown and machine-readable JSON to support downstream automation.

### Known Limitations
- Phase 10 (subagent debate) is simulated in a single conversation; true multi-agent execution depends on the host agent's capabilities.
- Domain availability checks in `Naming.md` are heuristic — final availability must be confirmed by the user.
- Color contrast checks in `Color-Palette.md` are computed mathematically; real accessibility testing still requires browser verification.

---

## Versioning Policy

- **Major** (X.0.0) — Breaking changes to the output contract or phase structure.
- **Minor** (1.X.0) — New skills, new phases, or backward-compatible enhancements.
- **Patch** (1.0.X) — Bug fixes, clarification improvements, documentation updates.

---

## Link Conventions

- `[Unreleased]` — work merged but not yet released.
- `[1.0.0]` — first tagged release.
- Compare links should follow the pattern:
  `https://github.com/huzaifaa-dev-vibe/IDEA-FORGER-AI-SKILL/compare/v1.0.0...v1.1.0`
