# Example: Simple — "Build a todo app"

This walkthrough shows the Idea Architect pipeline running end-to-end on a simple, low-stakes idea: **a todo app**. It demonstrates that even for a "trivial" product, the pipeline surfaces meaningful decisions.

Each phase shows a *condensed* version of what the actual skill would produce. Real artifacts would be 5–10× longer.

---

## User Input

> "Build a todo app"

---

## Phase 1 — Understand the Idea

**Restated**: A todo-list application — likely for individual users, possibly with sharing features. Scope, monetization, and differentiation are unclear.

### Structured Fields (excerpt)

| Field | Value | Confidence |
|-------|-------|------------|
| Business type | [NEEDS CLARIFICATION] (Hypothesis: B2C freemium SaaS) | Low |
| Primary audience | [NEEDS CLARIFICATION] (Hypothesis: knowledge workers 25–45) | Low |
| Competitors | Todoist, Things 3, TickTick, Apple Reminders, Microsoft To Do | High |
| Target market | [NEEDS CLARIFICATION] (Hypothesis: global English-first) | Low |
| Platform | [NEEDS CLARIFICATION] (Hypothesis: web + iOS + Android, web first) | Low |
| Scale | Consumer mass market | Medium |
| Monetization | Candidates: freemium ($3–5/mo), one-time purchase, free+ads | Medium |
| UVP | Not yet articulable — needs Phase 3 brainstorming | Low |
| Risks | Saturation, free incumbent dominance, retention drop-off | High |
| Assumptions | Consumer (not B2B), cloud-first, mobile priority | Low |

---

## Phase 2 — Checklist Audit (excerpt)

| # | Category | Status | Rationale |
|---|----------|--------|-----------|
| 1 | Problem Validation | Risk | Todo apps are saturated; specific problem-to-solve is unspecified. |
| 6 | Business Model | Gap | No monetization hypothesis yet. |
| 14 | Security | Pass | Standard auth + CRUD; no sensitive data. |
| 17 | GDPR | Risk | EU users likely; data export and deletion flows required. |
| 21 | Accessibility | Pass | WCAG AA achievable with standard components. |
| 30 | Analytics | Gap | No product analytics planned. |
| 31 | AI Features | N/A | Not requested. |
| 42 | Growth Strategy | Gap | No acquisition or retention strategy. |
| 52 | Success Metrics | Gap | No north-star metric defined. |

**Counts**: 18 Pass / 14 Risk / 12 Gap / 8 N/A

---

## Phase 3 — Brainstorm (3 directions)

### Direction 1: "Hydra" — multi-list todo with smart prioritization
- **Axes**: B2C prosumer, web-first, single-player, AI-assisted prioritization, freemium
- **Scores**: Difficulty 3, Dev 10wk, Value 4, Innovation 3, Risk 2, Scale 4, Expansion 4, Monetization 3
- **Weighted total**: 3.6 / 5.0

### Direction 2: "Together" — shared todo lists for couples and families
- **Axes**: B2C consumer, mobile-first, small-group, no AI, freemium
- **Scores**: Difficulty 2, Dev 8wk, Value 3, Innovation 2, Risk 2, Scale 3, Expansion 3, Monetization 2
- **Weighted total**: 2.9 / 5.0

### Direction 3: "Deep" — single-list focus app with time-blocking
- **Axes**: B2C prosumer, web+desktop, single-player, no AI, paid upfront ($19)
- **Scores**: Difficulty 2, Dev 6wk, Value 4, Innovation 4, Risk 1, Scale 3, Expansion 3, Monetization 3
- **Weighted total**: 3.4 / 5.0

### Recommendation
**Direction 1: Hydra** — highest weighted total, strong expansion potential (could grow into a full productivity suite). Counterargument: most-differentiated entry in a saturated space. Make-or-break risk: AI prioritization must feel genuinely useful, not gimmicky.

### Startup-Validator verdict
**Pursue with caution** — TAM is large ($5B+ productivity software market) but willingness to pay is low ($3–5/mo ceiling). No moat at launch; switching costs emerge over time. LTV:CAC estimated 2.5:1 — below the 3:1 target. Consider annual pricing to improve LTV.

---

## Phase 4 — Branding (excerpt)

- **Mission**: Hydra helps knowledge workers tame overwhelming task lists by automatically prioritizing what matters now.
- **Vision**: A world where no one is paralyzed by their todo list.
- **Values**: Calm by default · Honest AI · Single source of truth
- **Archetype**: Sage (with Caregiver undertone)
- **Personality**: Competence 5, Sincerity 4, Excitement 2, Sophistication 2, Ruggedness 1
- **Voice**: Clear, Warm, Direct. We are: calm, specific, encouraging. We are not: peppy, generic, preachy.
- **Design direction**: "A clean desk" — minimal chrome, generous whitespace, no notification badges by default.

### Naming (top 3)
1. **Hydra** — evocative; pattern matches the multi-headed/multi-list metaphor; .com likely taken, hydra.app likely available
2. **Stacks** — descriptive; .com likely taken
3. **Tidal** — metaphor (waves of tasks); .com likely taken

### Copywriting (sample pattern)
> Empty state (no tasks yet):
> "Nothing on your plate. Add your first task below — Hydra will help you sort the rest."

---

## Phase 5 — Color Palette (recommended, excerpt)

**Palette 1: "Calm Desk"**
- Primary: #1E293B (slate-900)
- Accent: #6366F1 (indigo-500)
- Success: #10B981 (emerald-500)
- Warning: #F59E0B (amber-500)
- Error: #EF4444 (red-500)
- Background (light): #FAFAFA
- Background (dark): #0A0A0A

Accessibility: All text/background combinations pass WCAG AA. Accent-on-white = 4.6:1 (passes AA for normal text). Categorical chart colors derived from Okabe-Ito.

---

## Phase 6 — UX Planning (excerpt)

### Personas
1. **Maya, 32, product designer** — overwhelmed by side-project tasks; uses Apple Reminders but loses track of priorities
2. **Devin, 28, software engineer** — prefers keyboard-first; uses Todoist but finds AI features gimmicky

### User flow (sign-up → first task)
```
[Land on hydra.app]
   ↓
[Click "Try free"]
   ↓
[Sign up with Google]
   ↓
[Onboarding: "What do you want to focus on?"] (3 options)
   ↓
[Empty state: add first task]
   ↓
[Task created → Hydra auto-prioritizes → toast: "Added. Hydra ranked this #2."]
```

### Screens
1. Landing page
2. Sign-up
3. Onboarding (3 steps)
4. Today view (default)
5. All tasks view
6. Project view
7. Settings

---

## Phase 7 — Features (excerpt)

### Core (P0)
1. Email + Google sign-up
2. Create / edit / complete / delete tasks
3. Multiple lists ("projects")
4. AI prioritization (uses last 7 days of completion patterns)
5. Today / Upcoming / All views
6. Keyboard shortcuts (j/k to navigate, e to edit, space to complete)

### Secondary (P1)
- Recurring tasks
- Subtasks
- Tags
- Dark mode
- Mobile-responsive web app

### Premium (paid tier)
- Unlimited projects (free: 3)
- AI prioritization (free: 3×/day; paid: unlimited)
- Calendar integration
- Custom themes

---

## Phase 8 — Architecture (excerpt)

- **Style**: Modular monolith
- **Frontend**: Next.js 15 (App Router) + Tailwind + shadcn/ui + TanStack Query
- **Backend**: Node + Hono (deployed on Vercel Functions)
- **Database**: Postgres (Neon) + Drizzle ORM
- **Auth**: Clerk (Google + email)
- **AI**: OpenAI GPT-4o-mini for prioritization (cost ~$0.0001/request)
- **Hosting**: Vercel (frontend + API), Neon (DB), Cloudflare R2 (any file storage)
- **Monitoring**: Sentry (errors), PostHog (analytics), Better Stack (uptime)

### Folder structure
```
apps/web/                ← Next.js app
  app/
  components/
  lib/
packages/db/             ← Drizzle schema + migrations
packages/shared/         ← Zod schemas, types
```

---

## Phase 9 — Roadmap (excerpt)

| Milestone | Weeks | Effort |
|-----------|-------|--------|
| M0 Foundations | 1–2 | 8 days |
| M1 MVP | 3–8 | 35 days |
| M2 Polish | 9–10 | 10 days |
| M3 Public beta | 11–12 | 8 days |

**Critical path**: M0.1 (repo setup) → M0.2 (DB schema) → M1.1 (auth) → M1.2 (CRUD) → M1.4 (AI prioritization) → M1.6 (Today view) = ~25 days

---

## Phase 10 — Subagent Consensus (excerpt)

### Top 3 risks (panel consensus)
1. **AI prioritization quality** — if the AI suggestions feel random, users will disable the feature and the product becomes "another todo app". *Mitigation*: ship with a "why did Hydra rank this?" explanation for every suggestion.
2. **Free-tier limits** — 3 projects and 3 AI uses/day may be too restrictive for activation. *Mitigation*: test with 5 projects and 10 AI uses/day in private beta.
3. **Mobile web is not native** — competitor apps have native iOS/Android; web-only may feel slow. *Mitigation*: invest in PWA + installability; plan native apps for M5.

### Resolved decisions
| Decision | Outcome | Trade-off |
|----------|---------|-----------|
| Free tier limits | 5 projects, 10 AI uses/day | Lower revenue per free user, higher activation |
| Mobile strategy | PWA first, native in M5 | Slower mobile UX, faster time-to-market |
| AI model | GPT-4o-mini | Cheaper but less capable than GPT-4o; acceptable for prioritization |

### Unresolved decisions (escalated to Phase 11)
- Should the product launch with collaboration features (sharing)? PM says yes; Backend Architect says no (scope creep).

---

## Phase 11 — Clarification (questions to user)

1. **Who is your ideal first 100 users?** (Recommended: "knowledge workers who already use a todo app but feel overwhelmed")
2. **Web-only at launch, or also PWA-installable?** (Recommended: PWA-installable from day 1)
3. **Free tier: 3 projects + 3 AI uses/day, or 5 + 10?** (Recommended: 5 + 10 for activation)
4. **Launch with collaboration features?** (Recommended: no — defer to v1.1)

---

## Phase 12 — Confirmation (summary)

### Product
- **Name**: Hydra
- **Tagline**: "Your tasks, ranked."
- **Audience**: Knowledge workers who use todo apps but feel overwhelmed
- **Platform**: Web (PWA-installable) at launch; native mobile in M5

### Architecture
Next.js 15 + Hono + Postgres (Neon) + Clerk + OpenAI — monthly cost ~$85 at 1k users

### MVP scope (6 features, 35 days)
Sign-up, task CRUD, multiple projects, AI prioritization, Today/Upcoming/All views, keyboard shortcuts

### Brand
Sage archetype · Calm, clear, direct voice · Indigo accent on slate · "Calm Desk" palette

### Roadmap
4 milestones, 12 weeks total (team of 2)

### Consensus top risks
AI quality, free-tier limits, mobile-not-native

---

## Which direction would you like to continue with?

1. ✅ Approve and proceed to implementation
2. ✏️ Revise a specific area
3. 💾 Save and exit

---

## What this example demonstrates

Even for a "simple" idea like a todo app, the pipeline surfaced:
- A specific direction (AI-prioritized multi-list) out of three candidates
- A specific brand identity (Sage archetype, calm voice, indigo accent)
- A specific architecture (modular monolith on Vercel/Neon)
- A specific MVP scope (6 features, 35 days)
- Three concrete risks with mitigations
- Four clarifying questions for the user

Without the pipeline, an agent given "build a todo app" would have produced a generic CRUD app with no differentiation, no monetization plan, and no AI features — despite the brief being fundamentally about AI prioritization.
