---
skill_name: Copywriting
phase: 4
parent_skill: Branding
depends_on:
  - Branding
  - Naming
produces:
  - .idea-architect/output/copywriting.md
consumes:
  - .idea-architect/output/brief.md
  - .idea-architect/output/brand.md
  - .idea-architect/output/naming.md
invocation: "Invoke after Naming.md completes. Produces the voice guide applied to all in-product copy patterns: onboarding, empty states, errors, success states, and notification copy."
agent_compatibility: [universal]
version: 1.0.0
---

# Copywriting

> Apply the brand voice to concrete in-product copy patterns: onboarding, empty states, errors, success states, and notifications.

This skill owns the **copy sub-phase** of Phase 4. Where `Branding.md` defines the voice, this skill puts the voice to work in real UI contexts.

---

## Purpose

Brand voice without concrete copy patterns is just adjectives. When the engineering team builds a feature at 11pm and needs an error message, they will reach for the closest reference. If `Copywriting.md` has not pre-written that reference, the error will read "Error: operation failed" — and the brand voice is dead on arrival.

This skill pre-writes the copy patterns that the UI will use most often, in the brand voice, with explicit variations for different contexts.

---

## When to Invoke

- After `Branding.md` and `Naming.md` complete.
- Before or alongside `UI-Planning.md` (which references copy patterns for empty/loading/error states).

---

## Inputs

| Input | Source | Required? | Format |
|-------|--------|-----------|--------|
| `brief.md` | Prompt-Refiner | yes | Markdown |
| `brand.md` | Branding | yes | Markdown |
| `naming.md` | Naming | yes | Markdown |

---

## Outputs

| Output | Format | Consumed by |
|--------|--------|-------------|
| `copywriting.md` | Markdown | UI-Planning, Feature-Discovery |

---

## Workflow

### Step 1 — Vocabulary list

Compile the brand's vocabulary. Three columns:

| Use | Avoid | Why |
|-----|-------|-----|
| "Workspace" | "Organization" | "Workspace" feels craft-scale; "Organization" feels corporate |
| "Invite" | "Add member" | "Invite" implies the recipient's agency |
| "Sync" | "Synchronize" | Tighter, modern |
| ... | ... | ... |

Aim for 15–25 entries. Include:

- Preferred verbs (save, sync, send, ship)
- Preferred nouns (workspace, project, channel)
- Banned words (overused SaaS clichés like "leverage", "synergy", "empower")
- Domain-specific terms (and their plain-English translations)

### Step 2 — Copy patterns

Pre-write copy for every common UI state. Use the format below for each.

#### Pattern template

```markdown
### <Context>
**When it appears**: <trigger>
**User's emotional state**: <frustrated / confused / delighted / etc.>
**Copy**:
> "<exact copy>"
**Variations** (if applicable):
- Short (mobile): "<shorter copy>"
- Long (desktop): "<longer copy>"
**Rationale**: <why this copy fits the brand voice>
```

#### Required patterns

1. **First-run welcome** (when the user first opens the product)
2. **Empty state — no data yet** (e.g., empty task list)
3. **Empty state — no collaborators yet**
4. **Loading state — short wait** (≤2s)
5. **Loading state — long wait** (>2s, with progress indicator)
6. **Success — minor action** (e.g., saved)
7. **Success — major action** (e.g., published, sent)
8. **Error — user error** (e.g., wrong password)
9. **Error — system error** (e.g., 500)
10. **Error — network error** (offline, timeout)
11. **Error — permission denied**
12. **Confirmation — destructive action** (e.g., delete)
13. **Confirmation — irreversible action** (e.g., delete account)
14. **Onboarding step 1 — first value moment**
15. **Onboarding step N — final step / activation**
16. **Upgrade prompt — soft** (in free tier)
17. **Upgrade prompt — hard** (at paywall)
18. **Notification — email subject + body** (for: weekly digest, new collaborator, billing failure)
19. **Notification — push notification** (for: mention, assignment, deadline)
20. **Notification — in-app toast** (for: save, error, info)

For each, fill the pattern template. Aim for 3–5 variations per pattern where appropriate.

### Step 3 — Microcopy rules

Document the rules that govern microcopy decisions. Examples:

- **CTA buttons**: verb + object, never just verb ("Save changes", not "Save")
- **Destructive actions**: always include the object name ("Delete workspace Acme?", not "Delete?")
- **Loading copy**: describe what's happening, not what the user is doing ("Loading your projects…", not "Please wait")
- **Errors**: name the cause, suggest a fix ("That password doesn't match. Try again or reset it.")
- **Pronouns**: prefer second person ("You can…") over third person ("Users can…")
- **Tense**: present progressive for ongoing ("Saving…"), past for completed ("Saved")
- **Punctuation**: oxford comma yes/no. Period at end of buttons: no. Period at end of body copy: yes.
- **Capitalization**: sentence case for buttons and headings (preferred over Title Case)

### Step 4 — Onboarding flow copy

Write the full onboarding flow copy for the first 3–5 screens. For each screen:

- Screen title
- Body copy (1–3 sentences)
- Primary CTA
- Secondary CTA (if any)
- Helper text (under inputs)
- Skip option (if any)

### Step 5 — Email templates

Draft 3 essential email templates in the brand voice:

1. **Welcome email** (sent immediately after sign-up)
2. **Activation email** (sent if user hasn't returned in 3 days)
3. **Billing failure email** (sent when a payment fails)

For each, include subject line, preview text, body (200–400 words), and CTA.

### Step 6 — Write `copywriting.md`

Compile Steps 1–5 into the canonical format.

---

## Decision Points

### DP-1: Is the copy too clever?
- **Yes** → Rewrite. Cleverness should never come at the cost of clarity. Test: if a user skims this in 2 seconds, do they understand what to do?
- **No** → Proceed.

### DP-2: Does the copy match the brand voice sliders from `brand.md`?
- **Yes** → Proceed.
- **No** → Adjust. If the brand voice is "Warm" and the error copy reads "Invalid input.", rewrite to "That doesn't look right. Mind trying again?"

### DP-3: Is the copy too long?
- For toasts: ≤ 60 characters.
- For empty state body: ≤ 1 sentence (mobile), ≤ 2 sentences (desktop).
- For onboarding screens: ≤ 3 sentences.
- For emails: as long as needed, but front-load the value.

---

## Output Format

`copywriting.md` MUST follow this structure:

```markdown
# Copywriting

## Vocabulary
| Use | Avoid | Why |
|-----|-------|-----|
| ... | ... | ... |

## Copy Patterns

### First-Run Welcome
**When it appears**: ...
**User's emotional state**: ...
**Copy**:
> "..."
**Variations**:
- Short (mobile): "..."
- Long (desktop): "..."
**Rationale**: ...

### Empty State — No Data Yet
...

(continue for all 20 required patterns)

## Microcopy Rules
- **CTA buttons**: ...
- **Destructive actions**: ...
- ...

## Onboarding Flow Copy

### Screen 1: <name>
- **Title**: ...
- **Body**: ...
- **Primary CTA**: ...
- **Secondary CTA**: ...
- **Helper text**: ...
- **Skip option**: ...

### Screen 2: ...
...

## Email Templates

### Welcome Email
- **Subject**: ...
- **Preview text**: ...
- **Body**: ...
- **CTA**: ...

### Activation Email
...

### Billing Failure Email
...
```

---

## Quality Checklist

- [ ] Vocabulary has 15–25 entries.
- [ ] All 20 copy patterns are filled in.
- [ ] Each pattern has a rationale tied to brand voice.
- [ ] Microcopy rules cover CTA, errors, loading, capitalization, punctuation.
- [ ] Onboarding flow has 3–5 screens with full copy.
- [ ] 3 email templates are drafted.
- [ ] No copy is generic ("Operation failed"). Every line is brand-voice-specific.
- [ ] Mobile variations are provided where copy length matters.

---

## Integration Notes

- `UI-Planning.md` references this skill's copy patterns directly when describing empty/loading/error states.
- `Feature-Discovery.md` references the email templates for notification features.
- The Subagent-Orchestrator (Phase 10) Brand Strategist persona re-examines the copywriting for voice consistency.

---

## Changelog

- **1.0.0** — Initial release.
