# Troubleshooting

Known issues, common mistakes, and their fixes. If your issue isn't listed here, open a GitHub issue.

---

## Table of Contents

1. [Installation Issues](#installation-issues)
2. [Invocation Issues](#invocation-issues)
3. [Pipeline Issues](#pipeline-issues)
4. [Output Issues](#output-issues)
5. [Agent-Specific Issues](#agent-specific-issues)
6. [Performance Issues](#performance-issues)

---

## Installation Issues

### Issue: Agent doesn't auto-trigger the pipeline

**Symptoms**: I gave my agent a vague product idea, but it just started coding instead of invoking the Idea Architect pipeline.

**Causes & fixes**:

1. **Skills not installed in the right location.**
   - Claude Code: skills must be in `~/.claude/skills/` or `.claude/skills/` in your project.
   - Cursor: skills must be in `.cursor/skills/` or referenced in `.cursorrules`.
   - Codex: skills must be in `.codex/skills/` or referenced in `AGENTS.md`.
   - For other agents, see [Installation in README](../README.md#installation).

2. **Skill file front-matter is malformed.**
   - Open the skill file and verify the YAML front-matter parses correctly.
   - Common mistakes: tabs instead of spaces, missing colons, unquoted special characters.

3. **Agent doesn't support auto-trigger.**
   - Explicitly invoke: "Use the Idea-Architect skill from `<path>/skills/Idea-Architect.md` to plan the following idea: ..."

### Issue: "Skill file not found" error

**Symptoms**: The agent reports it cannot find one of the skill files.

**Causes & fixes**:

1. **Wrong path.** Verify the path you passed to the agent. Use absolute paths if possible.

2. **File was renamed.** Check `git log` for renames. Skill file names are stable across versions.

3. **Submodule not initialized.** If you installed via git submodule, run `git submodule update --init`.

### Issue: Front-matter doesn't parse

**Symptoms**: The agent reads the skill file but doesn't extract the front-matter correctly.

**Causes & fixes**:

- Tabs in YAML. YAML requires spaces, not tabs. Replace tabs with 2-space indentation.
- Special characters in strings. Quote any string containing `:`, `#`, or `{}`.
- Use a YAML linter to validate.

---

## Invocation Issues

### Issue: Pipeline starts but immediately asks to skip discovery

**Symptoms**: The orchestrator says "I cannot proceed without more information. Would you like to skip discovery?"

**Causes & fixes**:

- The idea is too vague for even Phase 1 (Prompt-Refiner). Add 1–2 sentences of context to your idea.
- Example: instead of "build an app", say "build an app for tracking personal reading habits, web-first, freemium".

### Issue: Pipeline runs Phase 1 in a loop

**Symptoms**: The agent keeps asking clarifying questions and never moves to Phase 2.

**Causes & fixes**:

1. **You're answering too vaguely.** `Prompt-Refiner.md` is designed to fill gaps with hypotheses, not to keep asking until everything is known. If you keep getting questions, give a concrete answer.

2. **Bug in the agent's interpretation of `DP-1a`.** The decision point says "ask ONE clarifying question, then proceed". If the agent is asking multiple, paste the relevant section of `Prompt-Refiner.md` into the conversation to remind it.

### Issue: Pipeline skips phases without asking

**Symptoms**: The agent skips Phase 2 (Checklist) or Phase 10 (Subagent Debate) and goes straight to confirmation.

**Causes & fixes**:

1. **The agent is being "helpful" by saving time.** Remind it: "Run all 12 phases. Do not skip any."

2. **Context exhaustion.** If the conversation is very long, the agent may forget to run a phase. Start a new conversation and resume from `.idea-architect/output/`.

3. **Bug in the skill.** If the agent consistently skips a phase, open an issue with the conversation log.

---

## Pipeline Issues

### Issue: Phase 2 (Checklist) marks everything N/A

**Symptoms**: The audit shows 40+ categories marked N/A with no real analysis.

**Causes & fixes**:

- The agent is being lazy. Re-run with the instruction: "Mark a category as N/A only with a clear, defensible justification. Vague justifications like 'we'll worry about it later' must be marked as Gap, not N/A."

- If the agent persists, paste the relevant section of `Checklist.md` (`DP-1`) into the conversation.

### Issue: Phase 3 (Brainstorm) produces 3 identical directions

**Symptoms**: The 3 directions differ only in pricing or naming, not in fundamental approach.

**Causes & fixes**:

- The agent didn't enforce orthogonality. Re-run with the instruction: "The 3 directions must differ on at least 2 orthogonal axes (audience, platform, workflow, AI axis, distribution axis, etc.). Two directions that differ only in pricing are NOT orthogonal."

### Issue: Phase 4 (Branding) produces generic brand identity

**Symptoms**: Mission statement reads like "We help people achieve their goals." Voice is described as "modern and friendly."

**Causes & fixes**:

- The agent is defaulting to SaaS platitude mode. Re-run with the instruction: "Brand identity must be specific enough that two designers working independently would converge on a similar look. 'Modern and friendly' is forbidden. Use Aaker's 5 personality dimensions and Mark & Pearson's 12 archetypes."

### Issue: Phase 5 (Color Palette) fails accessibility

**Symptoms**: The recommended palette's accessibility matrix shows combinations failing WCAG AA.

**Causes & fixes**:

- The agent didn't enforce WCAG AA. Re-run with the instruction: "All key text/background combinations must pass WCAG AA (4.5:1 for normal text, 3:1 for large text). Adjust the palette until this is true. AA is non-negotiable."

### Issue: Phase 6 (UX) has too many personas

**Symptoms**: The UX plan has 7+ personas.

**Causes & fixes**:

- The agent is over-generating. Re-run with the instruction: "Maximum 4 personas. Each persona must represent a meaningfully different set of needs. If two personas have similar goals and frustrations, merge them."

### Issue: Phase 7 (Features) has 30+ P0 features

**Symptoms**: The MVP scope is unrealistic — 30+ features marked P0.

**Causes & fixes**:

- The agent didn't cut aggressively. Re-run with the instruction: "For every P0 feature, ask: 'If we shipped MVP without this, would the product be unusable?' If the honest answer is 'no', demote it to P1. Target 5–10 P0 features."

### Issue: Phase 8 (Architecture) is just a tech-stack list

**Symptoms**: The architecture document says "We use Next.js and Postgres" without explaining relationships, data flow, or scaling.

**Causes & fixes**:

- The agent confused architecture with tech stack. Re-run with the instruction: "Architecture is the relationships between components: who calls whom, who owns what data, how failures cascade, how the system scales, where state lives. Tech-stack choices belong in the Tech-Stack skill, not here."

### Issue: Phase 9 (Roadmap) has circular dependencies

**Symptoms**: Task A depends on Task B which depends on Task A.

**Causes & fixes**:

- The architecture is wrong. Re-examine Phase 8 and refactor.

- As a temporary fix, mark the circular dependency explicitly in `roadmap.md` and flag it for resolution before implementation begins.

### Issue: Phase 10 (Subagent Debate) produces unanimous approval

**Symptoms**: All 15 personas approved the plan with no conflicts.

**Causes & fixes**:

- The panel didn't engage critically. Re-run with the instruction: "Be suspicious of unanimous approval. Force at least one devil's-advocate position. Each persona must identify at least 3 risks specific to their domain. Generic critiques like 'the UX could be better' are forbidden — cite specific artifacts."

### Issue: Phase 11 (Clarification) asks too many questions

**Symptoms**: The agent asks 15+ questions in a single batch.

**Causes & fixes**:

- The agent didn't prioritize. Re-run with the instruction: "Maximum 7 questions per batch. If you have more, pick the 7 most blocking. Group related questions. Offer 2–4 concrete options per question with a recommended default."

### Issue: Phase 12 (Confirmation) generates code without asking

**Symptoms**: The agent starts writing code instead of asking for confirmation.

**Causes & fixes**:

- **Critical violation.** Abort immediately. Re-run Phase 12 from scratch with the instruction: "Do NOT generate code under any circumstances until the user explicitly chooses 'Approve and proceed' AND names a downstream skill. Present the summary, ask 'Which direction would you like to continue with?', and wait."

---

## Output Issues

### Issue: `spec.json` is missing fields

**Symptoms**: `Output-Formatter.md` produced a `spec.json` that's missing required fields.

**Causes & fixes**:

1. **Upstream artifact is incomplete.** Re-run the phase that owns the missing field. `Output-Formatter.md` should not fabricate data to fill gaps.

2. **Schema version mismatch.** If you're using an older version of the pack, the schema may have evolved. Update to the latest version.

### Issue: `spec.json` doesn't validate against the schema

**Symptoms**: A JSON schema validator reports errors against `spec.json`.

**Causes & fixes**:

1. **Malformed JSON.** Run `jq . spec.json` to check for syntax errors.

2. **Wrong types.** Check that arrays are arrays, objects are objects, numbers are numbers.

3. **Missing required fields.** Check the schema in [`Output-Formatter.md`](../skills/Output-Formatter.md) and ensure every `required` field is present.

### Issue: Downstream skill can't parse `spec.json`

**Symptoms**: A downstream skill reports it cannot read `spec.json`.

**Causes & fixes**:

1. **Schema version mismatch.** The downstream skill may expect an older schema version. Check the skill's documentation.

2. **File path issue.** Ensure the downstream skill is reading from `.idea-architect/output/spec.json`.

3. **File permissions.** Ensure the downstream skill has read access to the file.

### Issue: Artifacts directory is empty after a pipeline run

**Symptoms**: `.idea-architect/output/` exists but is empty.

**Causes & fixes**:

1. **Agent doesn't have file write access.** Use an agent with file system access (Claude Code, Cursor, etc.) rather than a chat-only agent.

2. **Wrong working directory.** Verify the agent is writing to the project root, not to a temp directory.

3. **Pipeline was interrupted.** Check if any phase produced partial output. Resume from the last completed phase.

---

## Agent-Specific Issues

### Claude Code

**Issue**: TodoWrite tool isn't being used for progress tracking.
**Fix**: Claude Code auto-discovers the TodoWrite tool. If it's not being used, explicitly mention it in your invocation: "Use TodoWrite to track pipeline progress."

**Issue**: Subagent dispatch in Phase 10 is sequential, not parallel.
**Fix**: Claude Code's Task tool can dispatch parallel subagents. If Phase 10 is sequential, prompt: "Use the Task tool to dispatch each Phase 10 persona as a parallel subagent."

### Cursor

**Issue**: `@file` references don't resolve.
**Fix**: Use full relative paths instead of `@file` references. Cursor resolves relative paths from the workspace root.

**Issue**: Agent generates code during planning.
**Fix**: Cursor's "Composer" mode tends to be code-first. Use "Chat" mode for the planning pipeline.

### Codex (OpenAI)

**Issue**: Agent doesn't follow the numbered workflow.
**Fix**: Paste the workflow steps as a numbered list in the conversation. Codex follows explicit numbering more reliably than prose.

### Windsurf

**Issue**: Cascade mode jumps to code.
**Fix**: Use "Chat" mode for planning, not "Write" mode.

### Gemini CLI

**Issue**: Long skills (Checklist, Subagent-Orchestrator) get truncated.
**Fix**: Split the skill invocation across multiple turns. Run the first half of the workflow, save state, then run the second half.

### OpenHands

**Issue**: Multi-agent dispatch is not happening.
**Fix**: OpenHands supports multi-agent, but the configuration is non-trivial. See OpenHands docs for setting up subagent dispatch.

### Cline / Roo Code

**Issue**: Agent gets stuck in a loop on Phase 10.
**Fix**: Cline has a token budget per turn. Phase 10's 15-persona simulation may exceed it. Configure Cline to allow more tokens per turn, or split Phase 10 across turns.

---

## Performance Issues

### Issue: Pipeline takes too long

**Symptoms**: A full pipeline run takes >2 hours.

**Causes & fixes**:

1. **Agent is slow.** Use a faster model (e.g., Claude Sonnet instead of Opus) for routine phases.

2. **Phase 10 is the bottleneck.** If your agent supports parallel subagents, enable them for Phase 10. Otherwise, reduce the number of personas (with documentation).

3. **Phase 2 (Checklist) is too thorough.** For internal tools, you can reduce the checklist to ~25 categories. See [`best-practices.md`](best-practices.md#tip-use-shorter-checklists-for-internal-tools).

### Issue: Pipeline runs out of context

**Symptoms**: The agent reports it cannot continue due to context length.

**Causes & fixes**:

1. **Start a new conversation.** The pipeline is resumable. Start a new conversation and re-invoke the orchestrator, which will resume from `.idea-architect/output/`.

2. **Use an agent with larger context.** Claude Code with Claude Sonnet 3.5+ has 200k context. Gemini 1.5 Pro has 2M context.

3. **Skip non-essential phases.** If you're tight on context, skip Phase 5 (Color Palette) and Phase 6 (UX Planning) for backend-only products.

### Issue: Pipeline produces verbose output

**Symptoms**: Each artifact is 10,000+ words.

**Causes & fixes**:

- The agent is over-producing. Add the instruction: "Be specific but concise. Aim for the minimum length that fully answers the prompt. Do not pad with restatements or generic advice."

- For specific skills, set length limits in your invocation (e.g., "Phase 10 critiques: 200–400 words each, not longer").

### Issue: Pipeline produces inconsistent output across runs

**Symptoms**: Running the pipeline twice on the same idea produces very different artifacts.

**Causes & fixes**:

1. **Temperature too high.** If your agent exposes temperature, set it to 0.3–0.5 for planning tasks.

2. **Agent version drift.** If you're using an agent that auto-updates, the model may have changed between runs. Pin the model version if possible.

3. **Skill version drift.** Ensure you're using the same version of the skill pack across runs. Pin the version in your `git submodule` or copy.

---

## Getting Help

If your issue isn't listed here:

1. Search existing GitHub issues.
2. Check the [FAQ](faq.md).
3. Open a new issue with:
   - The agent you're using (and version).
   - The version of the Idea Architect pack.
   - The phase where the issue occurred.
   - The relevant artifact (or the error message).
   - Steps to reproduce.

We respond to issues within 3 business days.

---

## See Also

- [`faq.md`](faq.md) — Common questions.
- [`best-practices.md`](best-practices.md) — How to use, what to avoid.
- [`decision-tree.md`](decision-tree.md) — Branching logic.
- [`workflow.md`](workflow.md) — Pipeline specification.
