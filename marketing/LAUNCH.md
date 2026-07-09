# 🚀 Launch Announcement — Idea Forger AI Skill v1.0.0

**Date**: July 9, 2026
**Tagline**: *Turn any vague idea into a build-ready product spec — before a single line of code is written.*

---

## The Problem

Every developer, founder, and PM has experienced this: you give an AI coding agent a vague prompt like *"build a social media app"* — and it immediately starts scaffolding code. Thirty minutes later you have:

- ❌ A generic CRUD app with no differentiation
- ❌ No monetization plan
- ❌ No content moderation infrastructure
- ❌ No brand identity
- ❌ No accessibility audit
- ❌ No regulatory compliance plan (GDPR, DSA, COPPA)
- ❌ No roadmap beyond "MVP in 3 months"
- ❌ Weeks of rework ahead

**The most expensive line of code is the one you shouldn't have written.**

---

## The Solution

**Idea Forger** is a 12-phase discovery pipeline that transforms a vague idea into a fully validated, build-ready product specification **before any code is written**.

It's a **universal Markdown skill pack** that works with any AI coding agent — Claude Code, OpenAI Codex, Manus AI, Cursor, Windsurf, Gemini CLI, Cline, Roo Code, OpenHands, Amp, and Antigravity.

### What it does

When a user says *"build a social media app"*, Idea Forger becomes a **world-class startup studio** — founder, product manager, UX architect, software architect, brand strategist, and technical planner all at once.

It runs **12 phases** of deep discovery:

1. **Understand** — Extracts 11 structured fields from the vague idea
2. **Checklist** — Runs a 52-category audit (GDPR, accessibility, AI features, gamification, etc.)
3. **Brainstorm** — Generates 3+ orthogonal product directions, scored on 10 dimensions
4. **Branding** — Produces mission, vision, archetype, voice, names, taglines, copy patterns
5. **Color** — Generates 3+ WCAG-verified palettes with light/dark themes
6. **UX** — Personas, journeys, flows, wireframes, motion language
7. **Features** — 9-tier feature inventory with aggressive P0 cutting
8. **Architecture** — 19-section software architecture document
9. **Roadmap** — Milestones → epics → tasks → subtasks with dependencies
10. **Debate** — 15 expert AI personas critique, debate, vote, produce consensus
11. **Clarify** — ≤7 prioritized questions for the user
12. **Confirm** — Single-page summary, explicit "no code until approved" gate

The output is a **`spec.json`** contract that downstream coding agents consume without re-doing discovery.

### Why it's different

| Dimension | Ad-Hoc Prompting | Idea Forger |
|-----------|------------------|-------------|
| Discovery depth | Whatever the agent thinks of | 52-category systematic audit |
| Multiple perspectives | Single agent view | 15 expert personas debate |
| Brand identity | Usually skipped | Full archetype + voice + palette |
| Architecture | Tech-stack list | 19-section structured doc |
| Roadmap | "MVP in 3 months" | Hierarchical WBS with dependencies |
| Output contract | Ad-hoc prose | Machine-readable `spec.json` |
| Resumability | No | Yes (state on disk) |
| Agent-agnostic | No | Yes (100% Markdown) |

---

## Key Features

### 🎯 17 Modular Skills
Each skill owns exactly one phase. Self-contained but coordinated through explicit input/output contracts declared in YAML front-matter.

### 🔄 12-Phase Pipeline
Sequential by default, with explicit branching logic for non-standard paths (see `docs/decision-tree.md`).

### 🧠 15 Expert AI Personas (Phase 10)
Product Manager, Senior UX Designer, Frontend Architect, Backend Architect, Security Engineer, Performance Engineer, Brand Strategist, Growth Expert, Accessibility Expert, Mobile Expert, DevOps Engineer, Database Architect, AI Engineer, QA Engineer, Startup Founder. They critique, debate, vote, and produce a consensus document.

### ✅ 52-Category Audit (Phase 2)
Problem validation, market, GDPR, accessibility, AI features, gamification, community, admin, content moderation, payments, notifications, search, analytics, offline mode, internationalization, SEO, performance, authentication, security, legal, deployment, CI/CD, testing, cost, growth, retention, and 25 more.

### 📦 3 Format-Specific Releases
- **Claude Code** — `releases/claude/` with skill pack format
- **OpenAI Codex** — `releases/codex/` with `AGENTS.md` discovery
- **Manus AI** — `releases/manus/` with `manus-agent.toml` config

### 🎬 3 Worked Examples
- Simple: "Build a todo app" → AI-prioritized multi-list
- Complex: "Build a social media app" → moderation infra, DSA, cold-start
- Enterprise: "Build an ERP for SMBs" → multi-tenancy, GAAP, SOC 2

### 📊 Beautiful Visualizations
Mermaid charts throughout: pipeline flowchart, skill distribution pie, effort allocation bar chart, agent compatibility matrix, output contract class diagram, Gantt roadmap.

### 🤖 Built-in AI Agent Guide
The README includes a dedicated section written **for AI agents** — telling them exactly how to use the repo for maximum results, including a step-by-step protocol, non-negotiable rules, and decision tree.

---

## Get Started in 60 Seconds

```bash
git clone https://github.com/huzaifaa-dev-vibe/IDEA-FORGER-AI-SKILL.git
cd IDEA-FORGER-AI-SKILL

# Pick your agent's release:
cp -r releases/claude/skills/idea-forger ~/.claude/skills/    # Claude Code
# OR
cp releases/codex/AGENTS.md /your/project/                    # OpenAI Codex
# OR
cp releases/manus/manus-agent.toml /your/project/             # Manus AI

# Then give your agent a vague idea:
# "Build a habit tracker"
```

That's it. Your agent will run the 12-phase pipeline and produce a build-ready `spec.json` — without writing a single line of code until you confirm.

---

## Who Is It For?

- **Founders** who want to validate an idea before spending months building
- **Engineering teams** who want a structured plan before coding
- **AI agent users** (Claude Code, Cursor, Codex, Manus) who want their agent to think before coding
- **Product managers** who want a defensible spec
- **Open-source maintainers** who want a reference for AI-powered planning

---

## Stats

- 🎯 17 modular skills
- 🔄 12-phase pipeline
- 🧠 15 expert AI personas
- ✅ 52 audit categories
- 📦 3 release formats (Claude / Codex / Manus)
- 📁 40+ files
- 📝 8 documentation pages
- 🎬 3 worked examples
- 🌐 11+ agent compatibility
- 💯 100% Markdown purity
- 📄 ~54,000 words of senior-engineer-grade documentation

---

## Links

- 📦 **Repository**: https://github.com/huzaifaa-dev-vibe/IDEA-FORGER-AI-SKILL
- 📖 **Documentation**: https://github.com/huzaifaa-dev-vibe/IDEA-FORGER-AI-SKILL/tree/main/docs
- 🎬 **Examples**: https://github.com/huzaifaa-dev-vibe/IDEA-FORGER-AI-SKILL/tree/main/examples
- 🚀 **Releases**: https://github.com/huzaifaa-dev-vibe/IDEA-FORGER-AI-SKILL/releases
- 🐛 **Issues**: https://github.com/huzaifaa-dev-vibe/IDEA-FORGER-AI-SKILL/issues
- 💬 **Discussions**: https://github.com/huzaifaa-dev-vibe/IDEA-FORGER-AI-SKILL/discussions
- 📝 **Changelog**: https://github.com/huzaifaa-dev-vibe/IDEA-FORGER-AI-SKILL/blob/main/CHANGELOG.md

---

## License

MIT — free for personal and commercial use.

---

## Call to Action

⭐ **Star the repo** if it saved you a week of rework.

🐦 **Share** with a friend who's about to build something without planning.

💬 **Join the discussion** — what would you add to v1.1?

🤝 **Contribute** — see `CONTRIBUTING.md`. We welcome new skills, new personas, new examples, and translations.

---

*Idea Forger: Because the most expensive line of code is the one you shouldn't have written.*
