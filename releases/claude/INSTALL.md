# Installation Guide — Claude Code Release

This guide walks you through installing the Idea Forger skill pack for Claude Code.

---

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed and configured
- A working terminal
- Git

---

## Installation

### Step 1: Clone the repository

```bash
git clone https://github.com/huzaifaa-dev-vibe/IDEA-FORGER-AI-SKILL.git
cd IDEA-FORGER-AI-SKILL
```

### Step 2: Copy the Claude-formatted skills

**Option A — User-level** (recommended, available across all projects):

```bash
mkdir -p ~/.claude/skills
cp -r releases/claude/skills/idea-forger ~/.claude/skills/
```

**Option B — Project-level** (only available in this project):

```bash
mkdir -p .claude/skills
cp -r releases/claude/skills/idea-forger .claude/skills/
```

### Step 3: Verify installation

```bash
ls ~/.claude/skills/idea-forger/
# (or .claude/skills/idea-forger/ for project-level)
```

You should see 17 `.md` files:

```
Architecture-Planner.md
Branding.md
Checklist.md
Color-Palette.md
Confirmation.md
Copywriting.md
Feature-Discovery.md
Idea-Architect.md       ← This is the entry point
Naming.md
Output-Formatter.md
Product-Brainstorm.md
Prompt-Refiner.md
Startup-Validator.md
Subagent-Orchestrator.md
Task-Decomposer.md
Tech-Stack.md
UI-Planning.md
```

### Step 4: Test the pipeline

Open Claude Code in any project and type:

```
Build a habit tracker
```

Claude Code should auto-discover the `idea-forger` skill and begin the 12-phase pipeline. You'll see output like:

```
I'll run the Idea Forger pipeline. This takes 10–60 minutes depending on
complexity. No code will be written until you confirm a direction in Phase 12.

[Phase 1: Understanding the idea...]
```

If auto-trigger doesn't fire, invoke explicitly:

```
Use the idea-forger skill from ~/.claude/skills/idea-forger/Idea-Architect.md
to plan the following idea:

"Build a habit tracker"
```

---

## Configuration (Optional)

### Enable parallel subagents in Phase 10

Phase 10 (Subagent Debate) simulates 15 expert personas. By default, this runs sequentially. To enable parallel execution using Claude Code's `Task` tool, add this to your project's `.claude/settings.json`:

```json
{
  "permissions": {
    "allow": ["Task"]
  }
}
```

Then prompt Claude Code during Phase 10:

```
For Phase 10, use the Task tool to dispatch each of the 15 expert personas
as parallel subagents.
```

### Enable TodoWrite for progress tracking

```
Use TodoWrite to track the 12 phases as a todo list. Update each todo's
status as it completes.
```

---

## Upgrading

To upgrade to a newer version:

```bash
cd IDEA-FORGER-AI-SKILL
git pull origin main
cp -rf releases/claude/skills/idea-forger/ ~/.claude/skills/idea-forger/
```

Check [`CHANGELOG.md`](../../CHANGELOG.md) for breaking changes before upgrading across major versions.

---

## Uninstalling

```bash
# User-level
rm -rf ~/.claude/skills/idea-forger

# Project-level
rm -rf .claude/skills/idea-forger
```

The pipeline's output artifacts in `.idea-architect/output/` will remain in any projects where you ran the pipeline. Delete them manually if no longer needed:

```bash
rm -rf .idea-architect/
```

---

## Troubleshooting

See [`docs/troubleshooting.md`](../../docs/troubleshooting.md) → "Agent-Specific Issues" → "Claude Code".

---

## Next Steps

- Read the [AI Agent Guide](../../README.md#-ai-agent-guide--how-to-use-this-repo-for-maximum-results) in the main README
- Browse the [examples](../../examples/) to see the pipeline in action
- Read [`docs/workflow.md`](../../docs/workflow.md) for the full 12-phase specification
