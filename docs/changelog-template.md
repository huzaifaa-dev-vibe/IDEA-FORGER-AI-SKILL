# Changelog Template

Use this template when adding entries to [`CHANGELOG.md`](../CHANGELOG.md). The template follows the [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format.

---

## How to Use

1. Add new entries under the `[Unreleased]` section in `CHANGELOG.md`.
2. Use the appropriate category: `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, `Security`, or `Breaking`.
3. At release time, rename `[Unreleased]` to the new version number and date.
4. Add a new empty `[Unreleased]` section above it.

---

## Template

```markdown
## [Unreleased]

### Added
- **`<skill-name>.md`** — <one-sentence description of the new skill>
- **Phase N — <phase name>** — <one-sentence description of the new phase>
- <feature or capability>

### Changed
- **`<skill-name>.md`** — <what changed, including any contract changes>
- <other change>

### Deprecated
- **`<skill-name>.md`** — <what is deprecated, and the replacement>
- <other deprecation>

### Removed
- **`<skill-name>.md`** — <what was removed, and why>
- <other removal>

### Fixed
- **`<skill-name>.md`** — <what was fixed, with issue reference if applicable>
- <other fix>

### Security
- <security-related fix or improvement>

### Breaking
- **`<skill-name>.md`** — <what breaks, the migration path, and the new version>
- <other breaking change>
```

---

## Category Definitions

### Added
New features, new skills, new phases, new capabilities. Anything that adds functionality without breaking existing contracts.

### Changed
Modifications to existing skills, documentation, or behavior. Backward-compatible.

### Deprecated
Features that are still working but will be removed in a future major version. Includes the recommended replacement.

### Removed
Features that have been removed in this version. Should reference the version in which they were deprecated.

### Fixed
Bug fixes, prompt improvements that fix incorrect behavior, documentation corrections.

### Security
Security-related fixes or improvements. Even if the pack itself doesn't run code, security considerations apply to the output (e.g., security audit categories in the Checklist skill).

### Breaking
Breaking changes to a skill's output contract, the pipeline structure, or `spec.json` schema. Breaking changes require a major version bump of the entire pack (e.g., v1.x.x → v2.0.0).

---

## Entry Format

Each entry should be:

- **Specific**: name the skill, phase, or file that changed.
- **Concise**: one sentence per entry. If more context is needed, link to a GitHub issue or PR.
- **Action-oriented**: start with a verb ("Added", "Changed", "Fixed").

### Good entry

```markdown
### Added
- **`Naming.md`** — Added 5 new naming patterns (Lexical, Founder, Acronym, Suffixed, Misspelled) to the pattern library.
```

### Bad entry

```markdown
### Added
- Made Naming better.
```

---

## Examples

### Minor version (1.1.0)

```markdown
## [1.1.0] — 2026-08-15

### Added
- **`Mobile-Planning.md`** — New skill for planning mobile-specific UX (gestures, offline, app store).
- **Phase 6.5 — Mobile Planning** — Sub-phase between UX Planning and Feature Discovery, invoked when brief specifies mobile platform.
- Mobile compatibility section to `Architecture-Planner.md`.
- 3 new categories to `Checklist.md`: App Store Optimization, Push Notifications, Background Tasks.

### Changed
- **`UI-Planning.md`** — Wireframe section now requires mobile wireframes in addition to desktop when the brief specifies mobile.
- **`README.md`** — Updated Skill Catalog to include Mobile-Planning.

### Fixed
- **`Color-Palette.md`** — Fixed accessibility matrix calculation for dark mode (was using light mode contrast ratios by mistake). Issue #42.
```

### Patch version (1.0.1)

```markdown
## [1.0.1] — 2026-07-20

### Fixed
- **`Prompt-Refiner.md`** — Fixed `[NEEDS CLARIFICATION]` field parsing when the brief contains special characters. Issue #38.
- **`Checklist.md`** — Corrected typo in GDPR category description.
- **`docs/installation.md`** — Fixed broken link to Cursor setup guide.
```

### Major version (2.0.0)

```markdown
## [2.0.0] — 2026-12-01

### Breaking
- **`Output-Formatter.md`** — `spec.json` schema restructured. `features` array now uses `tier` instead of `category`. Migration: see `docs/migration/1-to-2.md`.
- **`Idea-Architect.md`** — Phase 13 (Prototyping) added between Phase 12 (Confirmation) and Post-Pipeline. Orchestrators written for v1.x will need to be updated to include the new phase.
- Minimum agent context length increased from 32k to 64k tokens, due to the new Phase 13.

### Added
- **Phase 13 — Prototyping** — Generates low-fidelity HTML wireframes from the UX plan.
- **`Prototype-Generator.md`** — New skill for Phase 13.
- **Phase 14 — Risk Register** — Formal risk matrix with probability × impact scoring.
- **`Risk-Register.md`** — New skill for Phase 14.

### Changed
- **`Subagent-Orchestrator.md`** — Added 3 new personas: Data Privacy Officer, Sustainability Lead, AI Ethics Researcher.
- **`Checklist.md`** — Added 8 new categories: Sustainability, AI Ethics, Carbon Footprint, Supply Chain, Business Continuity, Disaster Recovery, Vendor Risk, Insurance.

### Deprecated
- **`Color-Palette.md`** — The `palette.json` `neutralRamp` field is deprecated in favor of `neutral.scale`. Will be removed in v3.0.0.

### Fixed
- **`Confirmation.md`** — Fixed issue where the confirmation question was sometimes skipped. Issue #89.
```

---

## Link Conventions

- **Issues**: `Issue #N`
- **PRs**: `PR #N`
- **Comparisons**: `https://github.com/huzaifaa-dev-vibe/IDEA-FORGER-AI-SKILL/compare/v1.0.0...v1.1.0`
- **Migration guides**: `docs/migration/X-to-Y.md`

---

## Versioning Reminder

This project follows [Semantic Versioning](https://semver.org/):

- **Major** (X.0.0) — Breaking changes to the output contract, phase structure, or `spec.json` schema.
- **Minor** (1.X.0) — New skills, new phases, or backward-compatible enhancements.
- **Patch** (1.0.X) — Bug fixes, clarification improvements, documentation updates.

When in doubt, bump minor. Breaking changes are costly for downstream consumers.

---

## See Also

- [`../CHANGELOG.md`](../CHANGELOG.md) — The actual changelog.
- [`../CONTRIBUTING.md`](../CONTRIBUTING.md) — How to contribute, including the changelog update process.
