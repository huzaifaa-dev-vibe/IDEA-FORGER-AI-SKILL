# Idea Forger — OpenAI Codex Release v1.0.0

[![Codex](https://img.shields.io/badge/OpenAI_Codex-compatible-412991?style=for-the-badge&logo=openai&logoColor=white)](https://github.com/openai/codex)
[![Version](https://img.shields.io/badge/version-1.0.0-00C897?style=flat-square)](https://github.com/huzaifaa-dev-vibe/IDEA-FORGER-AI-SKILL/releases/tag/v1.0.0)
[![Skills](https://img.shields.io/badge/skills-17-6C5CE7?style=flat-square)](./skills/)

This is the **OpenAI Codex** release of the Idea Forger AI Skill pack. It uses Codex's native `AGENTS.md` discovery system.

---

## What's Inside

```
releases/codex/
├── README.md              ← You are here
├── AGENTS.md              ← Codex's operating manual (auto-discovered)
└── skills/                ← 17 skill files
    ├── Idea-Architect.md       ← Entry point
    ├── Prompt-Refiner.md
    ├── Checklist.md
    ├── Product-Brainstorm.md
    ├── Startup-Validator.md
    ├── Branding.md
    ├── Naming.md
    ├── Copywriting.md
    ├── Color-Palette.md
    ├── UI-Planning.md
    ├── Feature-Discovery.md
    ├── Architecture-Planner.md
    ├── Tech-Stack.md
    ├── Task-Decomposer.md
    ├── Subagent-Orchestrator.md
    ├── Confirmation.md
    └── Output-Formatter.md
```

---

## Quick Install

### Step 1: Clone the repo

```bash
git clone https://github.com/huzaifaa-dev-vibe/IDEA-FORGER-AI-SKILL.git
cd IDEA-FORGER-AI-SKILL
```

### Step 2: Copy AGENTS.md to your project root

```bash
cp releases/codex/AGENTS.md /path/to/your/project/AGENTS.md
```

### Step 3: Copy skills

**Option A — Inside `.codex/` (recommended):**

```bash
mkdir -p /path/to/your/project/.codex/skills
cp -r releases/codex/skills/* /path/to/your/project/.codex/skills/
```

**Option B — At project root (simpler):**

```bash
cp -r releases/codex/skills /path/to/your/project/skills
```

### Step 4: Verify

```bash
ls /path/to/your/project/AGENTS.md
ls /path/to/your/project/.codex/skills/   # or /skills/
```

You should see `AGENTS.md` and 17 `.md` skill files.

---

## Usage

Open Codex in your project and give it a vague product idea:

```
Build a habit tracker
```

Codex will auto-discover `AGENTS.md`, follow its instructions, load `skills/Idea-Architect.md`, and run the 12-phase pipeline. No code will be generated until you confirm a direction in Phase 12.

### Explicit invocation

If auto-trigger doesn't fire:

```
Read AGENTS.md and use the Idea Forger pipeline to plan this idea:

"Build a habit tracker for remote engineering teams"
```

---

## How Codex Discovers AGENTS.md

Codex looks for `AGENTS.md` at:
1. The current project root
2. The user's home directory (`~/AGENTS.md`)

When found, Codex uses it as the agent's operating manual. The `AGENTS.md` file in this release contains complete instructions for running the 12-phase pipeline.

---

## Codex-Specific Features

### Full file system access

Codex can read skill files and write artifacts to `.idea-architect/output/` natively. No special configuration needed.

### Resumability

Because all state lives on disk, the pipeline is fully resumable. If a conversation is interrupted, Codex can re-read `.idea-architect/output/` and resume from the last completed phase.

### Parallel subagents (where supported)

Some Codex configurations support parallel subagent dispatch. If available, use it for Phase 10 (Subagent Debate) to dispatch the 15 expert personas in parallel — 5× faster than sequential simulation.

If your Codex configuration does not support parallel subagents, `Subagent-Orchestrator.md` falls back to sequential simulation automatically.

---

## Troubleshooting

See [`docs/troubleshooting.md`](../../docs/troubleshooting.md) → "OpenAI Codex" section.

Common issues:
- **Codex doesn't read AGENTS.md**: Ensure `AGENTS.md` is at the project root, not in a subdirectory.
- **Skills not found**: Verify the path in `AGENTS.md` matches where you copied the `skills/` folder.
- **Codex starts coding immediately**: Re-read `AGENTS.md` and remind it of the "no code before Phase 12" rule.

---

## Support

- 🐛 [Report issues](https://github.com/huzaifaa-dev-vibe/IDEA-FORGER-AI-SKILL/issues)
- 💬 [Discussions](https://github.com/huzaifaa-dev-vibe/IDEA-FORGER-AI-SKILL/discussions)
- 📖 [Full docs](https://github.com/huzaifaa-dev-vibe/IDEA-FORGER-AI-SKILL/tree/main/docs)

---

*Released under the MIT License. Built for OpenAI Codex.*
