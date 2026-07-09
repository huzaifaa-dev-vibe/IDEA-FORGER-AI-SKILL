---
skill_name: Checklist
phase: 2
parent_skill: Idea-Architect
depends_on:
  - Prompt-Refiner
produces:
  - .idea-architect/output/audit.md
consumes:
  - .idea-architect/output/brief.md
invocation: "Invoke immediately after Prompt-Refiner completes. Runs a 40+ category audit to surface every risk, gap, and consideration before brainstorming."
agent_compatibility: [universal]
version: 1.0.0
---

# Checklist

> A 40+ category deep audit that forces the agent to consider everything from accessibility to GDPR to gamification before brainstorming solutions.

This skill owns **Phase 2** of the Idea Architect pipeline. It is deliberately exhaustive: the goal is to surface every category that *might* matter, then mark each as Pass / Risk / Gap / N/A.

---

## Purpose

The biggest source of rework in software projects is missing categories, not missing details. Teams forget about accessibility, then get sued. They forget about GDPR, then get fined. They forget about offline mode, then lose users in subways. They forget about content moderation, then their platform fills with abuse.

This checklist forces every category to be considered explicitly. Even when the answer is "Not Applicable", that decision is documented — so future contributors know it was considered, not forgotten.

---

## When to Invoke

- Always, after `Prompt-Refiner.md` and before `Product-Brainstorm.md`.
- Re-run when the brief is materially revised.

---

## Inputs

| Input | Source | Required? | Format |
|-------|--------|-----------|--------|
| `brief.md` | `Prompt-Refiner.md` | yes | Markdown |

---

## Outputs

| Output | Format | Consumed by |
|--------|--------|-------------|
| `audit.md` | Markdown | Product-Brainstorm, Startup-Validator, Architecture-Planner, Feature-Discovery |

---

## Workflow

For **each** of the 40+ categories below:

1. Read the brief.
2. Decide a status: **Pass**, **Risk**, **Gap**, or **N/A**.
3. Write a one-paragraph rationale (2–4 sentences).
4. If status is Risk or Gap, list concrete actions.
5. Move to the next category. Do not skip any.

After all categories are evaluated, produce a summary table at the top of `audit.md`.

---

## The 40+ Categories

### A. Product & Problem

#### 1. Problem Validation
Is the problem real, painful, and frequent? Who experiences it daily? Is there evidence (anecdotal, search volume, competitor traction) that this problem is worth solving?

#### 2. Market Validation
Is there a measurable market? Estimate size (TAM/SAM/SOM). Is the market growing or shrinking? Are there recent entrants or exits that signal timing?

#### 3. User Validation
Have real users confirmed the problem? If not, how will you validate before building? Surveys, interviews, landing page tests, concierge MVPs?

#### 4. Competition
Who are the direct and indirect competitors? What is their positioning, pricing, and feature gap? What is the defensible wedge against them?

#### 5. Target Audience
Have personas been defined? Are their jobs-to-be-done clear? What are their current tools and workarounds?

### B. Business

#### 6. Business Model
How does the business make money? Is the model proven in this category? What are unit economics (CAC, LTV, payback)?

#### 7. Pricing Strategy
Free, freemium, tiered, usage-based, per-seat, enterprise? What does the price anchor against? What is the price elasticity hypothesis?

#### 8. Cost Structure
What are the fixed and variable costs? Hosting, third-party APIs, payment processing, support, content moderation, customer success?

#### 9. Revenue Projection
12-month and 24-month revenue hypothesis. What are the conversion rate assumptions? What is the baseline churn assumption?

### C. Brand

#### 10. Brand Identity
Is there a brand direction? Mission, vision, values, personality, voice? (Phase 4 produces this, but Phase 2 flags the gap.)

#### 11. Brand Differentiation
How does the brand visually and tonally differ from competitors? Avoid "we are friendly and modern" — that's table stakes.

### D. Scalability

#### 12. Scalability
What is the projected 12-month, 24-month, 36-month load (users, requests, data)? What breaks first? Database, storage, API rate limits, support load?

#### 13. Future Expansion
What adjacent products or markets could this expand into? Is the architecture flexible enough to support them without a rewrite?

### E. Security & Compliance

#### 14. Security
What is the threat model? Authentication, authorization, secrets management, encryption at rest and in transit, rate limiting, audit logging. OWASP Top 10 coverage?

#### 15. Authentication
Email/password, OAuth, SSO, magic link, passkeys, biometric? MFA? Session strategy (stateful vs. JWT)? Password reset and account recovery flow?

#### 16. Privacy
What personal data is collected? Why? Is collection minimized? Is there a privacy policy? Is data access logged?

#### 17. GDPR
Are EU users possible? If yes: lawful basis for processing, data subject rights (access, erasure, portability), DPA with vendors, EU representative, breach notification process.

#### 18. Cookies
What cookies are set? Are they essential, functional, or tracking? Consent banner required? Cookie policy documented?

#### 19. Legal
Terms of service, privacy policy, acceptable use policy, DMCA process, dispute resolution clause, governing law. Jurisdiction-specific requirements?

#### 20. Content Moderation
If users generate content: what is prohibited? How is it detected (automated, manual, user reports)? Who reviews? What is the appeals process?

### F. Accessibility & Internationalization

#### 21. Accessibility
WCAG 2.2 AA compliance target? Keyboard navigation, screen reader support, color contrast, focus management, reduced-motion support. Accessibility testing in CI?

#### 22. Internationalization (i18n)
String externalization? RTL support? Pluralization rules? Date/number/currency formatting? Locale switching?

#### 23. Localization (l10n)
Which languages at launch? Translation workflow (human, machine, hybrid)? Translation memory? Cultural adaptation beyond translation?

### G. Performance & SEO

#### 24. Performance
Performance budget (LCP, FID, CLS, TTFB)? Caching strategy? Image optimization? Bundle size limit? Server-side rendering vs. client-side?

#### 25. SEO
Indexable pages? Sitemap.xml, robots.txt? Structured data (schema.org)? Meta tags, Open Graph, Twitter cards? Canonical URLs? Internal linking strategy?

### H. Core Platform Features

#### 26. Payments
Which payment provider(s)? Subscription billing, one-time, marketplaces, refunds, chargebacks, tax (Stripe Tax, Avalara)? PCI scope?

#### 27. Notifications
Email, push, SMS, in-app? Provider selection (SendGrid, Postmark, FCM, APNS, Twilio)? User preferences and opt-down/opt-out? Digest vs. real-time?

#### 28. Search
What is searchable? Provider (Postgres FTS, Algolia, Meilisearch, Elasticsearch)? Indexing strategy? Relevance tuning? Faceted search? Typo tolerance?

#### 29. Analytics
Product analytics (Posthog, Mixpanel, Amplitude)? Funnel and retention tracking? Event taxonomy? Privacy-respecting (cookieless, anonymized) options?

#### 30. Offline Mode
Is offline support needed? Sync strategy (CRDT, last-write-wins, manual merge)? Conflict resolution? Background sync?

### I. AI Features

#### 31. AI Features
Which features use AI? Model selection (hosted vs. self-hosted, OpenAI, Anthropic, open-source)? Prompt engineering approach? Fallback when AI is unavailable? Cost per query? Privacy of prompts?

### J. Engineering Operations

#### 32. Error Handling
Global error boundary? User-facing error states? Error reporting (Sentry, Bugsnag)? Error taxonomy (user error, system error, partial outage)?

#### 33. Monitoring
Application performance monitoring? Uptime monitoring? Alerting thresholds and on-call rotation? Synthetic monitoring?

#### 34. Logging
Log levels, structured logging, PII scrubbing, log retention. Centralized logging (Datadog, Logtail, self-hosted Loki)?

#### 35. Deployment
Deployment pipeline (CI/CD)? Environments (dev, staging, prod)? Rollback strategy? Blue/green, canary, or rolling? Database migration strategy?

#### 36. CI/CD
What runs on every PR? Linting, type-check, unit tests, integration tests, e2e tests, security scans, accessibility audits, bundle size check?

#### 37. Testing
Unit, integration, e2e, visual regression, load, accessibility. Coverage target? Test data strategy? Flaky test policy?

### K. Cost & Infrastructure

#### 38. Cost
Monthly cloud cost projection at 1k, 10k, 100k users? Cost-per-user? Which line items dominate? Where is the cost cliff?

### L. Strategy & Growth

#### 39. API Strategy
Public API? Webhooks? SDKs? Versioning? Rate limits? Developer documentation? Partner integrations?

#### 40. Developer Experience
If developers are users: CLI quality, SDKs, documentation, sample apps, sandbox environment, changelog, status page?

#### 41. Open Source Potential
Could any component be open-sourced for marketing and community benefit? License choice? Contribution guidelines? What stays proprietary?

#### 42. Growth Strategy
Acquisition channels (SEO, content, paid, viral, partnerships)? Activation milestone? Retention mechanism? Referral loop?

#### 43. Retention
What habit does the product create? What is the natural return frequency? What triggers re-engagement? Churn indicators?

#### 44. Gamification
If applicable: streaks, badges, leaderboards, progress visualization. Use sparingly — gamification that feels manipulative backfires.

#### 45. Community
Community spaces (Discord, Slack, forum, GitHub discussions)? Community guidelines? Moderation team? Power user program?

### M. Operations & Admin

#### 46. Admin Dashboard
Internal admin tools? Impersonation? Bulk operations? Audit log? Role-based access control?

#### 47. Settings
User settings scope (account, workspace, notifications, billing, integrations, accessibility)? Default values? Reset to defaults?

#### 48. Documentation
User docs, API docs, internal docs? Hosting (Mintlify, GitBook, self-hosted)? Search? Versioning? Code examples?

#### 49. Support
Support channels (email, chat, in-app)? SLA? Self-serve help center? Ticketing system? Knowledge base articles?

### N. Launch & Measurement

#### 50. Marketing
Brand site, blog, social presence, email list, launch channels (Product Hunt, Hacker News, Reddit, X)? Content cadence?

#### 51. Launch Strategy
Private alpha → public beta → GA? Soft launch geographic? Press list? Influencer partnerships? Launch day runbook?

#### 52. Success Metrics
North star metric? Supporting metrics (activation, retention, monetization)? Reporting cadence? Dashboard ownership?

---

## Output Format

`audit.md` MUST follow this structure:

```markdown
# Audit Report

## Summary

| Category | Status |
|----------|--------|
| 1. Problem Validation | Risk |
| 2. Market Validation | Gap |
| ... | ... |

**Counts**: X Pass / Y Risk / Z Gap / W N/A

---

## Detailed Findings

### 1. Problem Validation
**Status**: Risk

**Rationale**: The brief implies a productivity app, but the specific problem to solve is unspecified. Productivity is a saturated category; without a sharp problem statement, the product risks being a "me-too" tool.

**Actions**:
- Define the specific job-to-be-done before Phase 3 brainstorming.
- Identify 5+ real users to interview before MVP build.

### 2. Market Validation
**Status**: Gap
...
```

---

## Decision Points

### DP-1: Should a category be marked N/A?
Mark N/A only when there is a clear, defensible reason. Examples:
- "GDPR: N/A — internal tool for a US-only team, no EU users."
- "Offline mode: N/A — read-only dashboard backed by real-time APIs."

Vague justifications like "we'll worry about it later" are NOT acceptable. Mark as **Gap** instead.

### DP-2: When is a category a Risk vs. a Gap?
- **Risk** — the category is relevant and partially addressed, but with significant concerns.
- **Gap** — the category is relevant and completely unaddressed.

### DP-3: Should the audit stop the pipeline?
No. The audit informs Phase 3 brainstorming; it does not block it. Critical gaps are surfaced again in Phase 11 clarification.

---

## Quality Checklist

- [ ] All 52 categories evaluated.
- [ ] Each category has a status and a 2–4 sentence rationale.
- [ ] Risk and Gap categories have concrete actions.
- [ ] N/A categories have a defensible justification.
- [ ] Summary table at the top of `audit.md` is complete.
- [ ] No category is skipped or treated as an afterthought.

---

## Integration Notes

- The audit is intentionally broad. Not every category will require action — that's the point. Documenting "we considered X and decided it's N/A" is itself valuable.
- Downstream skills (especially `Architecture-Planner.md` and `Feature-Discovery.md`) read `audit.md` and convert Risk/Gap items into architecture decisions and feature tickets.
- Phase 11 clarification prioritizes questions arising from Gap items in this audit.

---

## Changelog

- **1.0.0** — Initial release with 52 categories.
