# Example: Enterprise — "Build an ERP for SMBs"

This walkthrough shows the Idea Architect pipeline on an enterprise-grade idea: **an ERP (Enterprise Resource Planning) system for SMBs**. It demonstrates how the pipeline handles multi-tenant architecture, regulatory complexity, and integration-heavy requirements.

This is a *condensed* walkthrough — real artifacts would be 15× longer.

---

## User Input

> "Build an ERP for SMBs"

---

## Phase 1 — Understand the Idea

**Restated**: An ERP system targeting small-to-medium businesses (10–500 employees). Modules likely include accounting, inventory, HR, CRM, and reporting. Integration-heavy, regulatory-heavy, security-critical.

### Structured Fields (excerpt)

| Field | Value | Confidence |
|-------|-------|------------|
| Business type | B2B SaaS (enterprise) | High |
| Primary audience | SMB founders, COOs, finance leads (10–500 employee companies) | High |
| Competitors | NetSuite, Odoo, Zoho One, Sage Intacct, Microsoft Dynamics, QuickBooks Enterprise | High |
| Target market | US first (complex tax), EU second, global later | Medium |
| Platform | Web-first (desktop-class), mobile companion | High |
| Scale | 100 tenants at MVP, 10,000 tenants at scale | High |
| Monetization | Per-seat subscription + module add-ons ($30–80/user/mo) | High |
| UVP | [NEEDS CLARIFICATION] — must differentiate from Odoo (open source) and NetSuite (incumbent) | Low |
| Risks | Regulatory (SOX, tax, GAAP), integration scope creep, long sales cycles, security breaches | High |
| Assumptions | Multi-tenant SaaS, SOC 2 from day 1, US-GAAP accounting first, English-first | Medium |

---

## Phase 2 — Checklist Audit (key findings)

| # | Category | Status | Rationale |
|---|----------|--------|-----------|
| 6 | Business Model | Pass | Per-seat SaaS proven in this category. |
| 14 | Security | Risk | Financial data + PII + multi-tenant = high-value target. SOC 2 mandatory. |
| 16 | Privacy | Risk | Employee PII (SSN, salary) requires special handling. |
| 17 | GDPR | Risk | EU employees and customers likely; full DPA, lawful basis, DSR flows. |
| 19 | Legal (SOX, GAAP) | Risk | Public-company customers require SOX-aligned controls. GAAP compliance for accounting. |
| 21 | Accessibility | Pass | WCAG AA — enterprise customers require it. |
| 27 | Notifications | Risk | Multi-channel (email, Slack, Teams, SMS) for approval workflows. |
| 29 | Analytics | Pass | Built-in analytics is a core feature. |
| 31 | AI Features | Opportunity | AI for anomaly detection in expenses, invoice OCR, cash flow forecasting. |
| 39 | API Strategy | Risk | Public API + webhooks expected; ERP is the system of record. |
| 40 | Developer Experience | Risk | Customers will integrate; SDKs and docs are critical. |
| 46 | Admin Dashboard | Pass | Multi-tenant admin tools mandatory. |
| 48 | Documentation | Risk | User docs, API docs, implementation guides — substantial investment. |
| 49 | Support | Risk | Enterprise support SLA, implementation services, CSM. |
| 52 | Success Metrics | Pass | Per-tenant ARR, NRR, churn, module attach rate. |

**Counts**: 20 Pass / 24 Risk / 8 Gap / 0 N/A

---

## Phase 3 — Brainstorm (3 directions)

### Direction 1: "Ledger" — accounting-first ERP with modular add-ons
- **Axes**: B2B SMB, web-first, modular monolith, AI-assisted reconciliation, per-seat subscription
- **Scores**: Difficulty 4, Dev 26wk, Value 5, Innovation 3, Risk 3, Scale 4, Expansion 5, Monetization 5
- **Weighted total**: 4.1 / 5.0

### Direction 2: "People" — HR-first ERP with payroll + benefits administration
- **Axes**: B2B SMB, web-first, modular monolith, AI for compliance, per-seat + per-employee pricing
- **Scores**: Difficulty 5, Dev 32wk, Value 5, Innovation 3, Risk 5, Scale 4, Expansion 4, Monetization 5
- **Weighted total**: 3.9 / 5.0

### Direction 3: "Flow" — operations-first ERP for product-based SMBs (inventory + order management + CRM)
- **Axes**: B2B SMB (product businesses only), web + mobile, modular monolith, AI for demand forecasting, per-seat
- **Scores**: Difficulty 4, Dev 24wk, Value 4, Innovation 4, Risk 3, Scale 4, Expansion 4, Monetization 4
- **Weighted total**: 3.8 / 5.0

### Recommendation
**Direction 1: Ledger** — strongest weighted total, broadest TAM (every business needs accounting), easiest path to expansion (add HR, then ops). Counterargument: accounting is the most-regulated module. Make-or-break risk: GAAP compliance must be audit-defensible from day 1.

### Startup-Validator verdict
**Pursue** — TAM is enormous ($50B+ ERP market, $10B+ SMB segment), willingness to pay is high ($30–80/user/mo), moat is switching costs (data lock-in once ERP is the system of record). LTV:CAC estimated 5:1+ (enterprise sales motion). Regulatory risk is high but manageable with SOC 2 + GAAP audit. Unit economics improve dramatically at scale.

---

## Phase 4 — Branding (excerpt)

- **Mission**: Ledger helps small businesses run their finances with the rigor of a public company — without the overhead.
- **Vision**: A world where every business owner understands their numbers.
- **Values**: Precision without pretension · Audit-defensible by default · Customers over features · Boring is beautiful
- **Archetype**: Sage (pure)
- **Personality**: Competence 5, Sincerity 4, Excitement 1, Sophistication 3, Ruggedness 2
- **Voice**: Precise, Confident, Plain. We are: specific, calm, accountable. We are not: hype-y, vague, evasive.
- **Design direction**: "A well-organized ledger book" — dense but legible, monospaced numerals, generous tables, no decorative animation.

### Naming
1. **Ledger** — descriptive, broad, ownable as a brand; ledger.com likely taken, useledger.com or ledger.app likely available
2. **Tally** — evocative of counting; tallied.app likely available
3. **Post** — accounting reference (journal entries); getpost.com likely available

### Copywriting (sample patterns)
> First-run welcome:
> "Welcome to Ledger. Let's set up your chart of accounts — we'll guide you through it."

> Empty state (no transactions yet):
> "No transactions recorded yet. Import your bank feed or create your first journal entry."

> Error (reconciliation mismatch):
> "This reconciliation is off by $42.10. Common causes: missing transaction, duplicate entry, or bank fee not yet recorded."

---

## Phase 5 — Color Palette (recommended)

**Palette: "Balance Sheet"**
- Primary: #0F172A (slate-900)
- Accent: #2563EB (blue-600) — trustworthy, financial, distinct from QuickBooks green
- Success: #059669 (emerald-600) — for positive numbers
- Warning: #D97706 (amber-600)
- Error: #DC2626 (red-600) — for negative numbers
- Background (light): #FFFFFF
- Background (dark): #0A0F1E
- Numeric color: #0F172A — high contrast for tabular numerals

Accessibility: All combinations pass WCAG AAA. Negative numbers in red + bold for colorblind users.

---

## Phase 6 — UX Planning (excerpt)

### Personas
1. **Sarah, 42, founder of 30-person manufacturing company** — needs visibility into cash flow; currently uses QuickBooks + Excel
2. **David, 38, fractional CFO serving 5 SMBs** — needs multi-tenant access; currently juggles 5 QuickBooks instances
3. **Maria, 28, office manager** — handles AP/AR; needs approval workflows; currently emails PDFs

### Information architecture
```
- Dashboard
  - Cash position
  - AP / AR aging
  - Recent transactions
  - Pending approvals
- Accounting
  - Chart of accounts
  - Journal entries
  - General ledger
  - Reconciliation
  - Financial statements (P&L, Balance Sheet, Cash Flow)
- Banking
  - Bank feeds
  - Reconciliation
  - Transfers
- AP (Accounts Payable)
  - Bills
  - Vendors
  - Payments
  - Approvals
- AR (Accounts Receivable)
  - Invoices
  - Customers
  - Receipts
  - Dunning
- Reporting
  - Standard reports
  - Custom reports
  - Saved reports
  - Export (Excel, PDF, CSV)
- Settings
  - Organization
  - Users & roles
  - Chart of accounts
  - Tax codes
  - Integrations
  - Audit log
  - Billing
- Admin (multi-tenant)
  - Tenants
  - Impersonation
  - Feature flags
  - System health
```

### Key flows (6)
1. Sign-up → create organization → import chart of accounts → first bank reconciliation
2. Vendor bill → approval → payment → reconciliation
3. Customer invoice → send → receipt → reconciliation
4. Month-end close → reconciliation → financial statements → lock period
5. Add user → assign role → user accepts invite → first login
6. Audit log review → export → compliance report

---

## Phase 7 — Features (excerpt)

### Core (P0)
1. Multi-tenant sign-up (email + SSO for enterprise)
2. Chart of accounts (CRUD, templated by industry)
3. Journal entries (single + recurring)
4. General ledger
5. Bank feeds (Plaid integration)
6. Bank reconciliation
7. Bills + vendors (AP)
8. Invoices + customers (AR)
9. Approval workflows (multi-level)
10. Financial statements (P&L, Balance Sheet, Cash Flow)
11. Reporting (standard + custom)
12. User management + RBAC
13. Audit log
14. Multi-currency
15. Tax codes (US sales tax + VAT)

### Secondary (P1)
- Budgets vs. actuals
- Departments / classes / locations
- Custom fields
- Document storage (bills, invoices)
- Mobile companion app (approvals + receipt capture)

### Stretch
- Inventory (for product-based businesses)
- Project accounting
- Multi-entity consolidation
- API v1 (public)

### Premium add-ons
- Payroll (third-party integration: Gusto)
- Expense management (third-party: Expensify)
- Advanced analytics
- Custom workflows

### AI features
- Bank feed auto-categorization (fine-tuned classifier)
- Invoice OCR (extract data from uploaded bills)
- Anomaly detection (flag unusual transactions)
- Cash flow forecasting (next 13 weeks)
- Natural language reporting ("show me AP aging by vendor")

### Automation
- Recurring journal entries
- Recurring invoices
- Dunning emails
- Period close checklist
- Audit log retention policies

### Admin features
- Tenant impersonation (audited)
- Bulk tenant operations
- Feature flags per tenant
- System-wide audit log
- Tenant data export (for offboarding)

### Analytics
- Per-tenant financial dashboards
- SaaS metrics (MRR, churn, expansion)
- Module attach rate
- Cohort analysis

---

## Phase 8 — Architecture (excerpt)

- **Style**: Modular monolith (domain modules: auth, accounting, banking, AP, AR, reporting, admin)
- **Frontend**: Next.js 15 (App Router) + Tailwind + shadcn/ui + TanStack Query + TanStack Table (for dense data tables)
- **Backend**: Node + NestJS (domain modules mirror frontend)
- **Database**: Postgres (AWS RDS Multi-AZ) — primary, with row-level security for tenant isolation
- **Search**: Postgres FTS for transactions; OpenSearch at scale for cross-tenant admin search
- **Auth**: WorkOS (SSO/SAML for enterprise) + RBAC + custom approval workflow engine
- **Storage**: S3 (documents — bills, invoices, receipts) + CloudFront CDN
- **Queue**: SQS — for bank feed sync, report generation, dunning emails
- **Cache**: Redis (ElastiCache) — for hot reports, session data, rate limiting
- **Bank integration**: Plaid (bank feeds), Modern Treasury (payment initiation)
- **Payment**: Stripe (for our own billing)
- **Monitoring**: Sentry + Datadog + AWS CloudWatch + Tines (security automation)
- **Compliance**: SOC 2 Type II from day 1 (Vanta), GAAP-aligned accounting logic, audit log for every mutation
- **IaC**: Terraform (AWS infrastructure), Atlantis for PR-based applies

### Multi-tenancy strategy
- **Database**: shared database, `tenant_id` column on every table, enforced by row-level security policies
- **Application**: tenant context in every request, middleware-enforced
- **Storage**: S3 prefix per tenant (`s3://bucket/{tenant_id}/...`)
- **Cache**: keys prefixed with `tenant:{tenant_id}:`
- **Trade-off**: simpler ops vs. stricter isolation. Acceptable for SMB segment; would revisit for enterprise tier.

### API design (excerpt)
```
POST   /v1/tenants                       ← create tenant
GET    /v1/tenants/:id                   ← get tenant
POST   /v1/journal-entries               ← create journal entry
GET    /v1/accounts                      ← list accounts
POST   /v1/bills                         ← create bill
POST   /v1/bills/:id/approve             ← approve bill
POST   /v1/invoices                      ← create invoice
GET    /v1/reports/:type                 ← generate report
GET    /v1/audit-log                     ← query audit log
```

All mutations return audit log entry IDs. All list endpoints support cursor pagination. All write endpoints require idempotency keys.

### Folder structure
```
apps/web/                ← Next.js app
packages/api/            ← NestJS backend
  src/modules/
    auth/
    accounting/
    banking/
    ap/
    ar/
    reporting/
    admin/
    audit/
packages/db/             ← Drizzle schema + migrations + RLS policies
packages/shared/         ← Zod schemas, types
packages/ai/             ← AI features (categorization, OCR, forecasting)
packages/integrations/   ← Plaid, Modern Treasury, Stripe, Gusto
infra/                   ← Terraform
docs/                    ← User docs, API docs
```

### Security
- **OWASP Top 10**: full coverage documented
- **Tenant isolation**: enforced at DB layer (RLS), application layer (middleware), and storage layer (S3 prefix + signed URLs)
- **Encryption**: at rest (RDS, S3), in transit (TLS 1.2+, HSTS, CSP)
- **Audit log**: every mutation logged with user, tenant, before/after, timestamp; immutable for 7 years
- **Secrets**: AWS Secrets Manager + rotation
- **Penetration testing**: scheduled annually + before enterprise deals

### Scaling
- 100 tenants at MVP → 10,000 at scale
- Read replicas for reporting queries
- Partition `journal_entries` by `tenant_id` at 1,000 tenants
- Extract reporting service at 5,000 tenants (read replica + dedicated compute)
- Projected monthly cost at 100 tenants: $4,500; at 10,000 tenants: $85,000

---

## Phase 9 — Roadmap (excerpt)

| Milestone | Weeks | Effort |
|-----------|-------|--------|
| M0 Foundations (infra, auth, multi-tenant) | 1–4 | 28 days |
| M1 Accounting core (GL, JE, reconciliation) | 5–14 | 60 days |
| M2 AP + AR | 15–22 | 50 days |
| M3 Reporting + audit + SOC 2 prep | 23–28 | 35 days |
| M4 Private beta (5 design partners) | 29–32 | 20 days |
| M5 Public launch (US, accounting only) | 33–38 | 30 days |
| M6 Mobile companion + payroll integration | 39+ | TBD |

**Critical path**: M0 → M1.1 (multi-tenant RLS) → M1.3 (journal entries) → M1.5 (reconciliation) → M2.1 (AP) → M2.4 (AR) → M3.2 (financial statements) → M4 = ~32 weeks

---

## Phase 10 — Subagent Consensus (key findings)

### Top 5 risks (panel consensus)
1. **GAAP compliance defects** — accounting logic that produces incorrect financial statements is existential. *Mitigation*: hire a CPA consultant to review accounting logic before M4; build automated regression tests against known-correct QuickBooks outputs.
2. **SOC 2 timeline** — enterprise customers will require SOC 2; the audit takes 3–6 months. *Mitigation*: start Vanta onboarding in M0; target SOC 2 Type I by M4, Type II by M6.
3. **Multi-tenant data leakage** — a single RLS policy bug exposes every tenant's data. *Mitigation*: automated tenant-isolation tests in CI; pen test before public launch.
4. **Plaid dependency** — bank feeds depend on Plaid; outage = product broken. *Mitigation*: queue transactions locally; document degraded mode; build fallback to manual CSV import.
5. **Sales cycle length** — SMB ERP sales cycles are 30–90 days; pipeline must be built 6 months before launch. *Mitigation*: hire 1 AE (account executive) in M3; start design partner outreach in M1.

### Resolved decisions
| Decision | Outcome | Trade-off |
|----------|---------|-----------|
| Multi-tenant strategy | Shared DB + RLS | Simpler ops; isolation risk mitigated by automated tests |
| SSO provider | WorkOS | Higher cost; faster enterprise readiness than building |
| Accounting logic | Custom (not third-party) | Higher dev cost; full control over GAAP compliance |
| Mobile strategy | Companion app (approvals + receipts) | Not full ERP on mobile; matches actual usage |
| Monetization | Per-seat ($30/user/mo) + module add-ons | Lower than NetSuite; competitive for SMB segment |
| API public launch | M5 (with public launch) | Earlier than comfortable; required for design partners |

### Unresolved decisions (escalated to Phase 11)
- Geographic launch: US-only at MVP or US+Canada?
- Tax engine: build vs. integrate (Avalara, TaxJar)?
- Payroll: build vs. integrate (Gusto, Rippling)?
- Implementation services: in-house vs. partner network?
- Pricing: $30 vs. $45 vs. $60 per seat?

---

## Phase 11 — Clarification (questions to user)

1. **Geographic launch?** Recommended: US-only at MVP; Canada + UK in M7. Tax complexity compounds with each country.
2. **Tax engine?** Recommended: integrate Avalara for sales tax; build simple VAT module for UK launch.
3. **Payroll?** Recommended: integrate Gusto (US) at M6; defer international payroll to M9.
4. **Implementation services?** Recommended: in-house for design partners and enterprise; partner network for SMB tier.
5. **Pricing?** Recommended: $45/user/mo for accounting; $15/user/mo add-on for AP/AR workflows. Higher than competitors but differentiated by UX and AI features.
6. **Sales motion?** Recommended: product-led growth for <50 employee companies; sales-led for 50–500.

---

## Phase 12 — Confirmation (summary)

### Product
- **Name**: Ledger
- **Tagline**: "Public-company rigor. SMB simplicity."
- **Audience**: SMB founders, COOs, and finance leads at 10–500 employee US companies
- **Platform**: Web-first (desktop-class), mobile companion in M6
- **Launch**: US-only at MVP

### Architecture
NestJS modular monolith + Postgres (RDS Multi-AZ, RLS) + WorkOS + Plaid + S3 + Redis + SQS. Monthly cost ~$4,500 at 100 tenants.

### MVP scope (15 features, 175 days)
Multi-tenant auth, chart of accounts, journal entries, GL, bank feeds, reconciliation, AP, AR, approvals, financial statements, reporting, RBAC, audit log, multi-currency, tax codes.

### Brand
Sage archetype · Precise, confident, plain voice · Blue accent on slate · "Balance Sheet" palette

### Roadmap
6 milestones, 38 weeks to public launch (team of 6: 4 eng, 1 PM, 1 designer; +1 CPA consultant, +1 AE in M3)

### Consensus top risks
GAAP compliance, SOC 2 timeline, multi-tenant isolation, Plaid dependency, sales cycle length

---

## Which direction would you like to continue with?

1. ✅ Approve and proceed to implementation
2. ✏️ Revise a specific area
3. 💾 Save and exit

---

## What this example demonstrates

An ERP is the hardest kind of product to plan: regulated, multi-tenant, integration-heavy, sales-cycle-driven, security-critical. The pipeline surfaced every hard problem before any code was written:

- **Multi-tenant strategy** (shared DB + RLS, with isolation tests)
- **SOC 2 timeline** (start in M0, not M5)
- **GAAP compliance** (CPA review + regression tests against QuickBooks)
- **Plaid dependency risk** (queue + manual fallback)
- **Sales cycle length** (hire AE 6 months before launch)
- **Tax engine** (integrate vs. build)
- **Payroll** (integrate Gusto; defer international)
- **Pricing** (per-seat + module add-ons)

A naive agent given "build an ERP" would produce a CRUD app with chart of accounts and journal entries — and discover the hard problems in month 12, after launch. The pipeline surfaces them in week 1.
