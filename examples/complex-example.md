# Example: Complex — "Build a social media app"

This walkthrough shows the Idea Architect pipeline on a complex, high-stakes idea: **a social media app**. It demonstrates how the pipeline surfaces architectural, regulatory, and brand decisions that a naive agent would miss.

This is a *condensed* walkthrough — real artifacts would be 10× longer.

---

## User Input

> "Build a social media app"

---

## Phase 1 — Understand the Idea

**Restated**: A social media application. Platform, audience, content type, monetization, and differentiation are unspecified.

### Structured Fields (excerpt)

| Field | Value | Confidence |
|-------|-------|------------|
| Business type | [NEEDS CLARIFICATION] (Hypothesis: B2C social network, ad-supported or freemium) | Low |
| Primary audience | [NEEDS CLARIFICATION] (Hypothesis: 18–34, urban, mobile-first) | Low |
| Competitors | TikTok, Instagram, X, Threads, Mastodon, Bluesky, Reddit | High |
| Platform | [NEEDS CLARIFICATION] (Hypothesis: mobile-first, web secondary) | Medium |
| Scale | Consumer mass market (1M+) | High |
| Monetization | Candidates: ads, creator subscriptions, tips, marketplace | Low |
| UVP | Not articulable without narrowing niche | Low |
| Risks | Saturation, moderation cost, regulatory risk (DSA, GDPR, COPPA), CAC cliff | High |
| Assumptions | Consumer, mobile-first, US+EU launch, English-first | Medium |

---

## Phase 2 — Checklist Audit (key findings)

| # | Category | Status | Rationale |
|---|----------|--------|-----------|
| 4 | Competition | Risk | Hyper-saturated; incumbents have network effects. |
| 14 | Security | Risk | User data + DMs + auth = high-value target. |
| 17 | GDPR | Risk | EU users likely; full DPA, lawful basis, DSR flows required. |
| 19 | Legal (DSA) | Risk | EU Digital Services Act applies if EU users >45M; even below threshold, transparency obligations apply. |
| 20 | Content Moderation | Risk | User-generated content = mandatory moderation infrastructure. |
| 21 | Accessibility | Pass | WCAG AA achievable; live regions for feed updates. |
| 27 | Notifications | Gap | Push + email + in-app strategy undefined. |
| 29 | Analytics | Gap | Event taxonomy undefined. |
| 31 | AI Features | Risk | Recommendation algorithm is core; bias and filter bubble risks. |
| 44 | Gamification | Risk | Engagement metrics can incentivize addictive patterns; design carefully. |
| 45 | Community | Gap | Community guidelines, moderation team, appeals process undefined. |

**Counts**: 14 Pass / 22 Risk / 10 Gap / 6 N/A

---

## Phase 3 — Brainstorm (3 directions)

### Direction 1: "Echo" — slow social, long-form only, no algorithm
- **Axes**: B2C prosumer, web-first, single-feed, no algorithmic ranking, paid ($5/mo)
- **Scores**: Difficulty 3, Dev 14wk, Value 4, Innovation 5, Risk 2, Scale 3, Expansion 3, Monetization 3
- **Weighted total**: 3.5 / 5.0

### Direction 2: "Hobby" — interest-based communities (Reddit-style) with mobile-first UX
- **Axes**: B2C consumer, mobile-first, community-graph, AI-assisted moderation, ad-supported
- **Scores**: Difficulty 4, Dev 22wk, Value 4, Innovation 3, Risk 3, Scale 5, Expansion 4, Monetization 4
- **Weighted total**: 3.7 / 5.0

### Direction 3: "Wave" — short-form video for niche creators (TikTok for X niche)
- **Axes**: B2C creator-economy, mobile-only, video-feed, AI curation, hybrid ads+subscriptions
- **Scores**: Difficulty 5, Dev 30wk, Value 4, Innovation 3, Risk 5, Scale 5, Expansion 3, Monetization 4
- **Weighted total**: 3.2 / 5.0

### Recommendation
**Direction 2: Hobby** — strongest combination of monetization potential and scalability. Counterargument: Reddit is entrenched. Make-or-break risk: content moderation at scale will define the product's reputation.

### Startup-Validator verdict
**Pursue with caution** — TAM is large ($50B+ social media ad market) but CAC for social products is brutal ($5–15 per install). Moat = community-led network effects (slow to build, durable). Regulatory exposure: DSA, GDPR, COPPA (if any under-18 users). Unit economics only work if retention >40% at 30 days.

---

## Phase 4 — Branding (excerpt)

- **Mission**: Hobby helps people find and grow their niche communities without algorithmic noise.
- **Vision**: A world where every interest has a thriving, kind community.
- **Values**: Niche-first · Kind by default · People over engagement · Moderation as care
- **Archetype**: Regular Guy (with Caregiver undertone)
- **Personality**: Sincerity 5, Competence 4, Excitement 2, Sophistication 1, Ruggedness 2
- **Voice**: Warm, Plain, Inclusive. We are: curious, kind, low-key. We are not: hype-y, snarky, edgy.
- **Design direction**: "A community bulletin board" — content-forward, low-chrome, generous whitespace, no engagement-bait UX.

### Naming
1. **Hobby** — descriptive, broad enough to house multiple products, hobby.app likely available
2. **Nook** — evocative of small, cozy spaces
3. **Trove** — implies collection of valuable things

### Copywriting (sample patterns)
> First-run welcome:
> "Welcome to Hobby. Find your people — or start something new."

> Empty state (no communities joined yet):
> "You're not in any communities yet. Search for an interest, or browse what's trending."

> Error (couldn't post):
> "Your post didn't go through. We saved it as a draft — try again when you're ready."

---

## Phase 5 — Color Palette (recommended)

**Palette: "Bulletin Board"**
- Primary: #1F2937 (slate-800)
- Accent: #F97316 (orange-500) — warm, friendly, distinct from competitor blues
- Success: #10B981
- Warning: #F59E0B
- Error: #EF4444
- Background (light): #FFFBF5 (warm off-white)
- Background (dark): #171717

Accessibility: All combinations pass WCAG AA. Orange accent on warm-white = 4.8:1.

---

## Phase 6 — UX Planning (excerpt)

### Personas
1. **Aisha, 24, urban planner** — wants to find local urbanism communities; frustrated by Reddit's toxicity
2. **Marcus, 38, amateur woodworker** — wants to share projects with people who care; Facebook groups feel spammy
3. **Elena, 19, college student** — wants to discover niche interests without algorithmic noise

### Information architecture
```
- Home (feed from joined communities)
  - For you (chronological, all joined)
  - Trending in your communities
- Discover
  - Browse by interest
  - Trending communities
  - New communities
- Communities
  - Joined
  - Created
  - Pending invites
- Notifications
  - Mentions
  - Replies
  - Community invites
- Profile
  - Posts
  - Comments
  - Saved
- Settings
  - Account
  - Privacy
  - Notifications
  - Blocked users
  - Content preferences
  - Data export
  - Delete account
```

### Key flows (5)
1. Sign-up → onboarding (pick 3 interests) → join first community → make first post
2. Create a community → invite members → moderate first post
3. Report content → moderator reviews → action taken → reporter notified
4. Receive notification → tap → land on the conversation
5. Delete account → data export → confirmation → 30-day grace period

---

## Phase 7 — Features (excerpt)

### Core (P0)
1. Email + Google + Apple sign-up
2. Create / join / leave communities
3. Text + image posts
4. Comments (nested 2 levels deep)
5. Upvote / downvote
6. Notifications (in-app + email digest)
7. User profiles
8. Community moderation tools (remove post, ban user)
9. Content reporting
10. Block users

### Secondary (P1)
- Video posts (60s max)
- DMs (1:1 only initially)
- Search (communities + posts)
- Trending algorithm
- Community analytics for mods

### Stretch
- Live audio rooms
- Cross-posting to other communities
- Community custom themes

### Premium (paid tier for creators)
- Verified badge
- Analytics dashboard
- Schedule posts
- Pin posts to profile

### AI features
- Auto-tagging reported content for moderators
- Spam detection (training classifier on report history)
- Recommended communities (collaborative filtering, opt-in)

### Admin features
- Impersonation (for support)
- Bulk content removal
- Audit log
- Feature flags
- Server-side moderation (Trust & Safety team tools)

### Automation
- Weekly digest email
- New community recommendations
- Stale community archival
- Welcome message on first community join

---

## Phase 8 — Architecture (excerpt)

- **Style**: Modular monolith (start) → extract services at scale
- **Frontend**: React Native (Expo) for mobile, Next.js for web
- **Backend**: Node + NestJS (modular by domain: auth, communities, posts, feed, notifications, moderation)
- **Database**: Postgres (Neon) — primary, with read replicas at scale
- **Search**: Meilisearch (self-hosted on Fly.io) — for community + post search
- **Auth**: Clerk + custom MFA for moderators
- **Storage**: Cloudflare R2 (images, videos) + Cloudflare Stream (video transcoding)
- **Queue**: BullMQ on Upstash Redis — for notifications, image processing, moderation AI
- **Cache**: Redis — for feed materialization, hot posts, session data
- **Monitoring**: Sentry + Datadog + Better Stack
- **Moderation AI**: OpenAI Vision for image classification + custom classifier for text (fine-tuned on report history)

### API design (excerpt)
```
POST   /v1/communities              ← create community
GET    /v1/communities/:id          ← get community
POST   /v1/communities/:id/posts    ← create post
GET    /v1/feed                     ← get feed (cursor pagination)
POST   /v1/posts/:id/comments       ← create comment
POST   /v1/posts/:id/report         ← report post
POST   /v1/moderation/actions       ← moderator action
```

### Folder structure
```
apps/mobile/             ← React Native (Expo)
apps/web/                ← Next.js
packages/api/            ← NestJS backend
  src/modules/
    auth/
    communities/
    posts/
    feed/
    notifications/
    moderation/
packages/db/             ← Drizzle schema
packages/shared/         ← Zod schemas, types
packages/ai/             ← moderation AI client
infra/                   ← Terraform
```

---

## Phase 9 — Roadmap (excerpt)

| Milestone | Weeks | Effort |
|-----------|-------|--------|
| M0 Foundations | 1–3 | 18 days |
| M1 MVP (private alpha) | 4–14 | 70 days |
| M2 Polish + moderation | 15–20 | 35 days |
| M3 Public beta | 21–26 | 30 days |
| M4 GA | 27–32 | 30 days |
| M5 Mobile native apps | 33+ | TBD |

**Critical path**: M0 → M1.1 (auth) → M1.3 (communities) → M1.4 (posts) → M1.5 (feed) → M2.4 (moderation tools) → M3 = ~22 weeks

---

## Phase 10 — Subagent Consensus (key findings)

### Top 5 risks (panel consensus)
1. **Content moderation at scale** — even with AI, the human moderation queue will be the bottleneck. *Mitigation*: hire 2 moderators before public beta; build mod tooling in M1, not M2.
2. **DSA compliance** — EU Digital Services Act requires transparency reports, notice-and-action, trusted flagger relationships. *Mitigation*: engage EU legal counsel before EU launch; defer EU launch to M4.
3. **Cold-start problem** — social products need critical mass per community. *Mitigation*: seed 20 communities manually before public launch; curate founders' content.
4. **Recommendation algorithm bias** — early algorithms will be weak; bad recommendations hurt retention. *Mitigation*: start with chronological + collaborative filtering only; defer ML ranking to M5+.
5. **Image moderation** — CSAM and NCMEC reporting requirements are mandatory. *Mitigation*: integrate PhotoDNA for CSAM detection from day 1; integrate Reality Defender for deepfake detection in M3.

### Resolved decisions
| Decision | Outcome | Trade-off |
|----------|---------|-----------|
| Mobile-first or web-first | Mobile-first (React Native), web in M2 | Slower web launch, but matches user behavior |
| Moderation AI | OpenAI Vision + custom text classifier | Higher cost, faster launch than building from scratch |
| Feed algorithm | Chronological + collaborative filtering | Less engaging than full ML ranking, but transparent and defensible |
| DMs in MVP | Defer to M2 | Less social engagement at launch, simpler moderation |
| Monetization | Ads in M3 (after PMF); creator subs in M4 | Slower revenue, cleaner UX at launch |

### Unresolved decisions (escalated to Phase 11)
- Age gate: 13+ (COPPA-aligned) or 16+ (avoid under-18 moderation complexity)?
- Geographic launch: US-only at first, or US+EU (with DSA investment)?
- Native iOS first or React Native cross-platform from day 1?

---

## Phase 11 — Clarification (questions to user)

1. **Age gate?** Recommended: 16+ for MVP to avoid COPPA compliance complexity. Add 13+ in M4 with parental controls.
2. **Geographic launch?** Recommended: US-only at MVP; add EU after DSA compliance work in M3.
3. **Native iOS or React Native?** Recommended: React Native — faster cross-platform launch; native only if performance proves inadequate.
4. **Seed communities strategy?** Recommended: founders manually create and curate 20 communities across 5 interest verticals before public launch.
5. **Moderation team: hire or outsource?** Recommended: hire 2 in-house moderators before public beta; outsource 24/7 coverage to a Trust & Safety firm.
6. **Funding: bootstrapped or VC?** Recommended: VC-backed given capital needs for moderation and growth.

---

## Phase 12 — Confirmation (summary)

### Product
- **Name**: Hobby
- **Tagline**: "Find your people."
- **Audience**: Adults 18–34 looking for niche interest communities without algorithmic noise
- **Platform**: Mobile-first (React Native) + web in M2
- **Launch**: US-only at MVP, EU in M4

### Architecture
NestJS modular monolith + Postgres + Meilisearch + Cloudflare R2 + BullMQ/Redis + OpenAI Vision. Monthly cost ~$1,200 at 10k users (moderation AI dominates).

### MVP scope (10 features, 70 days)
Sign-up, communities CRUD, posts, comments, voting, notifications, profiles, mod tools, reporting, blocking.

### Brand
Regular Guy archetype · Warm, plain, inclusive voice · Orange accent on warm off-white · "Bulletin Board" palette

### Roadmap
5 milestones, 32 weeks to GA (team of 4: 2 eng, 1 mod, 1 PM)

### Consensus top risks
Moderation scale, DSA compliance, cold-start, algorithm bias, CSAM detection

---

## Which direction would you like to continue with?

1. ✅ Approve and proceed to implementation
2. ✏️ Revise a specific area
3. 💾 Save and exit

---

## What this example demonstrates

A naive agent given "build a social media app" would build a CRUD app with posts, comments, and likes — and miss every hard problem:

- **Content moderation infrastructure** (mandatory, not optional)
- **CSAM detection** (legally required)
- **DSA compliance** (EU regulatory exposure)
- **Cold-start strategy** (the actual problem for social products)
- **Algorithm bias** (the actual reputational risk)
- **Moderation team staffing** (the actual operational cost)
- **Age gate trade-offs** (COPPA vs. UX)
- **Geographic launch sequencing** (US-first vs. global)

The pipeline surfaced all of these before a single line of code was written. That is the value of discovery.
