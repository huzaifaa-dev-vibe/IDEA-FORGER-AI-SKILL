# Idea Forger — Manus AI Release v1.0.0

[![Manus AI](https://img.shields.io/badge/Manus_AI-compatible-FF8C00?style=for-the-badge&logoColor=white)](https://manus.ai)
[![Version](https://img.shields.io/badge/version-1.0.0-00C897?style=flat-square)](https://github.com/huzaifaa-dev-vibe/IDEA-FORGER-AI-SKILL/releases/tag/v1.0.0)
[![Skills](https://img.shields.io/badge/skills-17-6C5CE7?style=flat-square)](./skills/)

This is the **Manus AI** release of the Idea Forger AI Skill pack. It uses Manus's `manus-agent.toml` configuration format and skill discovery system.

---

## What's Inside

```
releases/manus/
├── README.md              ← You are here
├── manus-agent.toml       ← Manus agent configuration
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

### Step 2: Copy the Manus configuration

```bash
cp releases/manus/manus-agent.toml /path/to/your/project/manus-agent.toml
```

### Step 3: Copy skills

```bash
mkdir -p /path/to/your/project/manus-skills
cp -r releases/manus/skills/* /path/to/your/project/manus-skills/
```

### Step 4: Verify

```bash
ls /path/to/your/project/manus-agent.toml
ls /path/to/your/project/manus-skills/
```

You should see `manus-agent.toml` and 17 `.md` skill files.

---

## Usage

Open Manus AI in your project and give it a vague product idea:

```
Build a habit tracker
```

Manus will read `manus-agent.toml`, discover the `idea-forger` skill pack, load `skills/Idea-Architect.md`, and run the 12-phase pipeline. No code will be generated until you confirm a direction in Phase 12.

### Explicit invocation

If auto-trigger doesn't fire:

```
Use the idea-forger skill pack (configured in manus-agent.toml) to plan
the following idea:

"Build a habit tracker for remote engineering teams"
```

---

## How Manus AI Discovers Skills

Manus AI looks for:
1. `manus-agent.toml` at the project root — agent configuration
2. Skill directories referenced in the TOML config

The `manus-agent.toml` in this release points to `manus-skills/` as the skill directory and registers the `idea-forger` skill pack with the entry point `Idea-Architect.md`.

---

## Manus AI-Specific Features

This release leverages Manus AI's strengths:

### 1. Multi-agent orchestration

Manus AI natively supports multi-agent workflows. Phase 10 (Subagent Debate) can dispatch each of the 15 expert personas as true parallel agents:

```toml
[skills.idea-forger.phase-10]
mode = "parallel-agents"
agent-count = 15
```

This produces ~5× speedup over sequential simulation.

### 2. Long-running task support

Manus AI excels at long-running, multi-step tasks. The 12-phase pipeline (10–120 minutes) fits naturally within Manus's task model.

### 3. File system operations

Manus has full file system access. The pipeline writes all state to `.idea-architect/output/`, which Manus handles natively.

### 4. Tool use

Manus can use external tools (web search, code execution) during the pipeline. For example:
- Phase 3 (Brainstorm) can use web search to research competitor landscape
- Phase 8 (Architecture) can use web search to verify latest framework versions
- Phase 10 (Debate) personas can use tools to fact-check their critiques

Enable tool use in `manus-agent.toml`:

```toml
[skills.idea-forger.tools]
web-search = true
code-execution = false  # enable for downstream code generation only
```

---

## Configuration

The `manus-agent.toml` file is the canonical configuration. Key sections:

### Skill registration

```toml
[skills.idea-forger]
name = "Idea Forger"
version = "1.0.0"
entry-point = "Idea-Architect.md"
skills-dir = "manus-skills"
description = "12-phase product discovery pipeline"
```

### Pipeline behavior

```toml
[skills.idea-forger.pipeline]
auto-trigger = true
skip-discovery-allowed = false  # user must explicitly request
max-clarification-questions = 7
require-confirmation-before-code = true
```

### Phase 10 (parallel agents)

```toml
[skills.idea-forger.phase-10]
mode = "parallel-agents"  # or "sequential-simulation"
persona-count = 15
```

### Output contract

```toml
[skills.idea-forger.output]
format = "json+markdown"
spec-file = ".idea-architect/output/spec.json"
artifacts-dir = ".idea-architect/output/"
```

---

## Troubleshooting

See [`docs/troubleshooting.md`](../../docs/troubleshooting.md) → "Manus AI" section.

Common issues:
- **Skills not discovered**: Verify `manus-agent.toml` is at project root and `skills-dir` path is correct.
- **Pipeline doesn't auto-trigger**: Set `auto-trigger = true` in the TOML config.
- **Phase 10 runs sequentially**: Set `mode = "parallel-agents"` in the `[phase-10]` section.

---

## Support

- 🐛 [Report issues](https://github.com/huzaifaa-dev-vibe/IDEA-FORGER-AI-SKILL/issues)
- 💬 [Discussions](https://github.com/huzaifaa-dev-vibe/IDEA-FORGER-AI-SKILL/discussions)
- 📖 [Full docs](https://github.com/huzaifaa-dev-vibe/IDEA-FORGER-AI-SKILL/tree/main/docs)

---

*Released under the MIT License. Built for Manus AI.*
