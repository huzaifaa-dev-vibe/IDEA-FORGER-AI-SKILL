# Idea Forger — Claude Code Release v1.0.0

[![Claude Code](https://img.shields.io/badge/Claude_Code-compatible-D97757?style=for-the-badge&logo=anthropic&logoColor=white)](https://docs.anthropic.com/en/docs/claude-code)
[![Version](https://img.shields.io/badge/version-1.0.0-00C897?style=flat-square)](https://github.com/huzaifaa-dev-vibe/IDEA-FORGER-AI-SKILL/releases/tag/v1.0.0)
[![Skills](https://img.shields.io/badge/skills-17-6C5CE7?style=flat-square)](./skills/idea-forger/)

This is the **Claude Code** release of the Idea Forger AI Skill pack. It is pre-formatted for Claude Code's skill discovery system.

---

## What's Inside

```
releases/claude/
├── README.md              ← You are here
├── INSTALL.md             ← Installation guide
└── skills/
    └── idea-forger/       ← Copy this entire folder to ~/.claude/skills/
        ├── Idea-Architect.md      ← Entry point (master orchestrator)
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

### Option A: User-level install (recommended — available everywhere)

```bash
# Clone the repo
git clone https://github.com/huzaifaa-dev-vibe/IDEA-FORGER-AI-SKILL.git

# Copy the Claude-formatted skills
mkdir -p ~/.claude/skills
cp -r IDEA-FORGER-AI-SKILL/releases/claude/skills/idea-forger ~/.claude/skills/

# Verify
ls ~/.claude/skills/idea-forger/
```

### Option B: Project-level install

```bash
git clone https://github.com/huzaifaa-dev-vibe/IDEA-FORGER-AI-SKILL.git

mkdir -p .claude/skills
cp -r IDEA-FORGER-AI-SKILL/releases/claude/skills/idea-forger .claude/skills/
```

### Option C: Submodule

```bash
git submodule add https://github.com/huzaifaa-dev-vibe/IDEA-FORGER-AI-SKILL.git
ln -s IDEA-FORGER-AI-SKILL/releases/claude/skills/idea-forger .claude/skills/idea-forger
```

---

## Usage

After installation, just give Claude Code a vague product idea:

```
Build a habit tracker
```

Claude Code will auto-discover the `idea-forger` skill, invoke `Idea-Architect.md` (the master orchestrator), and run the 12-phase pipeline. No code will be generated until you confirm a direction in Phase 12.

### Explicit invocation (if auto-trigger doesn't fire)

```
Use the idea-forger skill to plan the following idea:

"Build a habit tracker for remote engineering teams"
```

---

## Claude Code-Specific Features

This release is tuned to leverage Claude Code's native capabilities:

### 1. Parallel subagents in Phase 10

`Subagent-Orchestrator.md` (Phase 10) simulates 15 expert personas. With Claude Code's `Task` tool, you can dispatch each persona as a **true parallel subagent** for ~5× speedup:

```
For Phase 10, use the Task tool to dispatch each of the 15 expert personas
as parallel subagents. Each subagent should:
1. Read all artifacts in .idea-architect/output/
2. Write its critique to .idea-architect/output/critiques/<persona-name>.md
3. Return a summary
```

### 2. TodoWrite for progress tracking

The orchestrator can use Claude Code's `TodoWrite` tool to track pipeline progress:

```
Use TodoWrite to track the 12 phases. Update each todo as it completes.
```

### 3. File operations

The pipeline writes all state to `.idea-architect/output/`. Claude Code's native file I/O makes this seamless — no special configuration needed.

---

## How Claude Code Discovers Skills

Claude Code looks for skills in:
1. `~/.claude/skills/` (user-level)
2. `.claude/skills/` (project-level)

Each subdirectory is treated as a skill pack. The `idea-forger/` folder contains 17 `.md` files, each representing one skill in the pipeline. Claude Code auto-loads the relevant skill when the orchestrator (`Idea-Architect.md`) references it.

---

## Verification

After install, verify Claude Code recognizes the skill:

```
List the skills available in .claude/skills/idea-forger/
```

You should see 17 `.md` files listed.

---

## Troubleshooting

See [`docs/troubleshooting.md`](../../docs/troubleshooting.md) → "Agent-Specific Issues" → "Claude Code" section.

Common issues:
- **Skill doesn't auto-trigger**: Verify `~/.claude/skills/idea-forger/Idea-Architect.md` exists.
- **TodoWrite isn't used**: Explicitly prompt "Use TodoWrite to track pipeline progress."
- **Phase 10 runs sequentially**: Prompt "Use the Task tool to dispatch each persona as a parallel subagent."

---

## Support

- 🐛 [Report issues](https://github.com/huzaifaa-dev-vibe/IDEA-FORGER-AI-SKILL/issues)
- 💬 [Discussions](https://github.com/huzaifaa-dev-vibe/IDEA-FORGER-AI-SKILL/discussions)
- 📖 [Full docs](https://github.com/huzaifaa-dev-vibe/IDEA-FORGER-AI-SKILL/tree/main/docs)

---

*Released under the MIT License. Built for Claude Code v1.0+.*
