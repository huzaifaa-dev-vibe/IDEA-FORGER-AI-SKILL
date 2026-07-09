---
skill_name: UI-Planning
phase: 6
parent_skill: Idea-Architect
depends_on:
  - Branding
  - Color-Palette
  - Copywriting
produces:
  - .idea-architect/output/ux-plan.md
consumes:
  - .idea-architect/output/brief.md
  - .idea-architect/output/brand.md
  - .idea-architect/output/palette.md
  - .idea-architect/output/copywriting.md
invocation: "Invoke after Branding, Color-Palette, and Copywriting complete. Produces personas, journeys, flows, IA, navigation, wireframes, and state designs."
agent_compatibility: [universal]
version: 1.0.0
---

# UI Planning

> Produce user personas, journeys, flows, information architecture, navigation, wireframe sketches, screen structures, states, responsive behavior, and motion design.

This skill owns **Phase 6**. It is the bridge between brand identity and engineering. The output is consumed by `Feature-Discovery.md` and `Architecture-Planner.md`.

---

## Purpose

Most products fail not because they are technically broken, but because their UX is muddled: confusing navigation, unclear empty states, broken flows, no error recovery path. This skill forces the agent to think through the entire UX before any screen is built.

The output is text-based (described wireframes, ASCII flows where helpful) so it works in any agent without image generation. Downstream UI generation skills can convert these descriptions into actual mockups.

---

## When to Invoke

- After `Branding.md`, `Color-Palette.md`, and `Copywriting.md` complete.
- Before `Feature-Discovery.md` (which references UX flows) and `Architecture-Planner.md` (which references screens and state).

---

## Inputs

| Input | Source | Required? | Format |
|-------|--------|-----------|--------|
| `brief.md` | Prompt-Refiner | yes | Markdown |
| `brand.md` | Branding | yes | Markdown |
| `palette.md` | Color-Palette | yes | Markdown |
| `copywriting.md` | Copywriting | yes | Markdown |

---

## Outputs

| Output | Format | Consumed by |
|--------|--------|-------------|
| `ux-plan.md` | Markdown | Feature-Discovery, Architecture-Planner, Confirmation |

---

## Workflow

### Step 1 — User personas

Create **2–4 personas**. Each persona is a fictional but specific user, not a demographic average.

#### Persona template

```markdown
### Persona N: <name>, <role>

**Photo suggestion**: <one-line description for a designer to use as brief>
**Age**: <number>
**Location**: <city, country>
**Occupation**: <job title>
**Tech literacy**: Low / Medium / High
**Devices**: <primary phone, laptop, etc.>
**Goals**:
- <goal 1>
- <goal 2>
- <goal 3>
**Frustrations**:
- <frustration 1>
- <frustration 2>
**Current tools / workarounds**:
- <tool 1> — <why insufficient>
**Scenario**: <2–3 sentences describing a typical day with the product>
**Quote**: "<a representative quote in their voice>"
**Jobs to be done**:
- When <situation>, I want to <motivation>, so I can <expected outcome>.
```

Aim for diverse personas across the primary audience. Do NOT create a "super-user" persona that represents the team's idealized customer.

### Step 2 — User journeys

Map 2–3 end-to-end journeys. Each journey describes a persona achieving a meaningful outcome across multiple sessions.

#### Journey template

```markdown
### Journey N: <persona> accomplishes <outcome>

**Trigger**: <what starts the journey>
**Steps**:
1. **<step name>** — <persona> does <action>, expects <result>, feels <emotion>.
2. **<step name>** — ...
3. ...

**Pain points**:
- At step X: <pain>
- At step Y: <pain>

**Moments of truth**:
- <step where the user forms their lasting impression of the product>
```

### Step 3 — User flows

For each major task (sign-up, onboarding, core action, billing, offboarding), produce a step-by-step flow. Use ASCII diagrams or numbered lists.

#### Flow template

```markdown
### Flow: <task name>

```
[Start: user clicks X]
   ↓
[Screen: Y]
   ├── User enters Z → [Validate]
   │     ├── Valid → [Next screen]
   │     └── Invalid → [Show error, stay on screen]
   ↓
[Screen: W]
   ↓
[End: success state]
```

**Branches**:
- If <condition>: <alternate path>
- If <condition>: <alternate path>

**Error paths**:
- <error 1>: <recovery>
- <error 2>: <recovery>
```

Required flows:
1. Sign-up (email + OAuth variants)
2. Onboarding (first 3–5 steps to value)
3. Core action (the primary thing the product does)
4. Settings change (a representative settings flow)
5. Billing (subscribe, upgrade, downgrade, cancel)
6. Offboarding (account deletion with data export)

### Step 4 — Information architecture

Produce a sitemap. Use a hierarchical list:

```markdown
## Information Architecture

- Home / Dashboard
  - Recent items
  - Quick actions
  - Notifications
- Projects
  - Active
  - Archived
  - Templates
- Team
  - Members
  - Invitations
  - Roles & permissions
- Settings
  - Account
  - Workspace
  - Notifications
  - Integrations
  - Billing
  - Security
- Help
  - Docs
  - Contact support
  - Changelog
```

### Step 5 — Navigation model

Decide on the navigation pattern(s):

- Top nav, side nav, bottom tab, hamburger, command palette, hybrid?
- Mobile vs. desktop differences
- Deep linking strategy
- Breadcrumbs (when, where)
- Search placement

Justify each decision with reference to the personas and journeys.

### Step 6 — Wireframe sketches (described)

For each major screen, produce a **text-based wireframe description**. Use ASCII boxes where helpful, but primarily rely on structured prose. Each wireframe includes:

```markdown
### Screen: <name>

**Purpose**: <one sentence>
**Persona**: <which persona(s) this is for>
**Layout**: <desktop/mobile/both>

**Regions** (top to bottom, left to right):
1. **<region name>** — <what's here>
2. **<region name>** — <what's here>

**ASCII sketch** (desktop):
```
+----------------------------------------+
| [Logo]   Nav links        [Search] [Avatar] |
+----------------------------------------+
| [Sidebar]  | [Main content area]      |
| - Item 1   |  Page title              |
| - Item 2   |  +--------+ +--------+   |
| - Item 3   |  | Card 1 | | Card 2 |   |
|            |  +--------+ +--------+   |
+----------------------------------------+
```

**Key interactions**:
- Click <element> → <action>
- Hover <element> → <action>

**States to design**: empty, loading, error, populated, success (see Step 8).
```

Required screens:
1. Landing page (public marketing)
2. Sign-up / login
3. Onboarding (3–5 steps)
4. Dashboard (home)
5. Core entity list (e.g., projects, tasks, posts)
6. Core entity detail (single item view)
7. Settings (account + workspace)
8. Billing (plans + payment)
9. Profile (user's own profile)
10. Admin (if applicable)

### Step 7 — Screen states

For each major screen, document every state. Reference the copy from `copywriting.md`.

```markdown
### Screen States: <screen name>

| State | Trigger | Visual treatment | Copy |
|-------|---------|------------------|------|
| Empty (first run) | No data, user just signed up | Centered illustration + CTA | "Welcome. Let's create your first <entity>." |
| Empty (after deletion) | All items deleted | Centered illustration + CTA | "No <entities> yet. Create one?" |
| Loading (short) | Data fetching, <2s | Skeleton screen | (no copy) |
| Loading (long) | Data fetching, >2s | Skeleton + progress bar | "Loading your <entities>…" |
| Error | Fetch failed | Error illustration + retry | "Couldn't load <entities>. Try again?" |
| Populated | Data loaded | Normal layout | — |
| Success (after action) | User completed action | Toast notification | "Saved." |
```

### Step 8 — Responsive behavior

For each major screen, document behavior at 3 breakpoints:

```markdown
### Responsive: <screen name>

| Breakpoint | Width | Layout | Notes |
|------------|-------|--------|-------|
| Mobile | <640px | Single column, bottom tab nav, collapsible filters | Primary CTA becomes sticky bottom |
| Tablet | 640–1024px | Two column, top nav, expandable sidebar | Sidebar overlays rather than pushes content |
| Desktop | >1024px | Three column, persistent sidebar, command palette | Hover states active |
```

### Step 9 — Animations and microinteractions

Document the motion language. Include:

- **Duration tokens**: instant (0ms), quick (150ms), standard (250ms), slow (400ms)
- **Easing curves**: e.g., `ease-out` for entrances, `ease-in` for exits, `cubic-bezier(0.4, 0, 0.2, 1)` for general
- **Per-element motion**: buttons, modals, drawers, toasts, page transitions
- **Reduced-motion fallback**: how does each animation degrade when `prefers-reduced-motion: reduce`?

Required microinteractions:
- Button hover, focus, active, disabled
- Modal open/close
- Toast in/out
- Drawer/sheet open/close
- Page transitions (route changes)
- Form validation feedback
- Loading states (skeleton, spinner, progress)
- Empty → populated transition
- Drag-and-drop (if applicable)

### Step 10 — Write `ux-plan.md`

Compile Steps 1–9 into the canonical format.

---

## Decision Points

### DP-1: Are there too many personas?
- **>5 personas** → Consolidate. Each persona should represent a meaningfully different set of needs.
- **≤4** → Proceed.

### DP-2: Is a flow branching too much?
- **>5 branches per flow** → Simplify the flow or split it into multiple sub-flows. Excessive branching usually means the underlying IA is muddled.

### DP-3: Are wireframe descriptions too prescriptive?
- Aim for "specification", not "paint-by-numbers". Downstream designers should have creative latitude within the spec. If your wireframe describes pixel positions, you've gone too far.

---

## Output Format

`ux-plan.md` MUST follow this structure:

```markdown
# UX Plan

## Personas
<Persona 1>
<Persona 2>
...

## User Journeys
<Journey 1>
<Journey 2>
...

## User Flows
<Flow 1>
<Flow 2>
...

## Information Architecture
<sitemap>

## Navigation Model
<description + justification>

## Wireframes
<Screen 1>
<Screen 2>
...

## Screen States
<Screen 1 states>
<Screen 2 states>
...

## Responsive Behavior
<Screen 1 responsive>
...

## Animations and Microinteractions
<motion language>
<microinteractions list>
```

---

## Quality Checklist

- [ ] 2–4 personas, each with goals, frustrations, scenario, quote, JTBD.
- [ ] 2–3 user journeys with pain points and moments of truth.
- [ ] 6 required flows with branches and error paths.
- [ ] Sitemap covering the full product.
- [ ] Navigation model justified by personas/journeys.
- [ ] 10 required wireframes described (or 8+ with justification for omissions).
- [ ] Every major screen has all 7 states documented.
- [ ] Responsive behavior at 3 breakpoints for every major screen.
- [ ] Motion language includes duration tokens, easing curves, reduced-motion fallback.
- [ ] All microinteractions are specified.

---

## Integration Notes

- `Feature-Discovery.md` references UX flows when breaking down features.
- `Architecture-Planner.md` references screens and state to inform client-side state management and API design.
- Downstream UI generation skills convert these descriptions into actual React/Vue/Svelte components.
- The Subagent-Orchestrator (Phase 10) Senior UX Designer persona re-examines the UX plan.

---

## Changelog

- **1.0.0** — Initial release.
