---
skill_name: Architecture-Planner
phase: 8
parent_skill: Idea-Architect
depends_on:
  - Prompt-Refiner
  - Checklist
  - Feature-Discovery
  - UI-Planning
produces:
  - .idea-architect/output/architecture.md
consumes:
  - .idea-architect/output/brief.md
  - .idea-architect/output/audit.md
  - .idea-architect/output/features.md
  - .idea-architect/output/ux-plan.md
invocation: "Invoke after Feature-Discovery completes. Produces the complete software architecture: frontend, backend, database, auth, hosting, deployment, storage, queues, caching, search, testing, monitoring, logging, infrastructure, API design, folder structure, state management, validation, security, and scaling."
agent_compatibility: [universal]
version: 1.0.0
---

# Architecture Planner

> Produce the complete software architecture covering frontend, backend, database, auth, hosting, deployment, storage, queues, caching, search, testing, monitoring, logging, infrastructure, API design, folder structure, state management, validation, security, and scaling.

This skill owns **Phase 8 (architecture)**. It is paired with `Tech-Stack.md` (concrete stack recommendations).

---

## Purpose

Most "architecture" docs are actually tech-stack lists: "We use Next.js and Postgres." That's not architecture — that's shopping.

Architecture is the **relationships** between components: who calls whom, who owns what data, how failures cascade, how the system scales, where state lives, what's synchronous vs. asynchronous, what's coupled vs. independent. This skill forces all of that to be explicit.

The output is consumed by `Task-Decomposer.md` (which turns it into work items) and by downstream code generation skills (which use it as the structural blueprint).

---

## When to Invoke

- After `Feature-Discovery.md` completes.
- Before `Tech-Stack.md` and `Task-Decomposer.md`.

---

## Inputs

| Input | Source | Required? | Format |
|-------|--------|-----------|--------|
| `brief.md` | Prompt-Refiner | yes | Markdown |
| `audit.md` | Checklist | yes | Markdown |
| `features.md` | Feature-Discovery | yes | Markdown |
| `ux-plan.md` | UI-Planning | yes | Markdown |

---

## Outputs

| Output | Format | Consumed by |
|--------|--------|-------------|
| `architecture.md` | Markdown | Tech-Stack, Task-Decomposer, Output-Formatter |

---

## Workflow

### Step 1 — Architecture style

Identify the overall architecture style. Choose one (or a documented hybrid):

- **Monolith** — single deployable, all features in one codebase. Best for MVPs.
- **Modular monolith** — single deployable, internally modular. Best for mid-scale products.
- **Microservices** — multiple deployables, each owning a bounded context. Best for scale, costly to operate.
- **Serverless** — functions-as-a-service, no server management. Best for sporadic workloads.
- **Hybrid** — e.g., modular monolith + serverless for specific workloads (AI, video processing).

Justify the choice with reference to scale, team size, and feature complexity.

### Step 2 — High-level diagram (ASCII)

Produce an ASCII diagram showing every major component and the data flow between them.

```
┌──────────────┐
│  Web client  │ (Next.js)
└──────┬───────┘
       │ HTTPS
       ▼
┌──────────────┐      ┌──────────────┐
│   CDN/WAF    │─────▶│  Web server  │
└──────────────┘      └──────┬───────┘
                             │
                  ┌──────────┼──────────┐
                  ▼          ▼          ▼
            ┌────────┐  ┌────────┐  ┌────────┐
            │  Auth  │  │  API   │  │ Workers│
            └───┬────┘  └───┬────┘  └───┬────┘
                │           │           │
                ▼           ▼           ▼
            ┌────────────────────────────────┐
            │       Postgres (primary)       │
            └────────────────────────────────┘
                            │
                ┌───────────┼───────────┐
                ▼           ▼           ▼
            ┌────────┐  ┌────────┐  ┌────────┐
            │ Redis  │  │  S3    │  │Search  │
            └────────┘  └────────┘  └────────┘
```

### Step 3 — Frontend architecture

Document:

- **Framework** (Next.js, Remix, SvelteKit, Nuxt, etc.)
- **Rendering strategy**: SSR, SSG, ISR, CSR, hybrid
- **Routing**: file-based, code-based
- **State management**: server state (React Query, SWR, TanStack Query), client state (Zustand, Jotai, Redux), URL state
- **Form handling**: React Hook Form, Formik, etc.
- **Validation**: Zod, Yup, Valibot — shared with backend if possible
- **Styling**: Tailwind, CSS Modules, Styled Components, vanilla-extract
- **Component library**: shadcn/ui, Radix, Mantine, custom
- **Animation**: Framer Motion, Motion One, GSAP
- **Bundle splitting strategy**: route-level, component-level
- **Performance budgets**: LCP, CLS, bundle size limits

### Step 4 — Backend architecture

Document:

- **Language + framework** (Node + Express, Node + NestJS, Python + FastAPI, Go + chi, Rust + Axum, etc.)
- **API style**: REST, GraphQL, tRPC, RPC, hybrid
- **API versioning**: URL-based (/v1/), header-based, none
- **Authentication strategy**: session cookies, JWT, both
- **Authorization model**: RBAC, ABAC, ownership-based, hybrid
- **Request validation**: at the edge (middleware), at the handler, schema-based
- **Error handling pattern**: uniform error envelope, problem+json, custom
- **Background jobs**: in-process, queue-based (BullMQ, Sidekiq, Celery), cron
- **Rate limiting**: per-IP, per-user, per-endpoint
- **File uploads**: direct-to-S3 presigned, multipart, chunked

### Step 5 — Database

Document:

- **Primary database**: Postgres, MySQL, SQLite, MongoDB, etc.
- **Why this database**: cite specific features needed (e.g., "Postgres for JSONB, full-text search, and row-level security")
- **Schema approach**: migrations (Drizzle, Prisma, Knex, raw SQL), schema-first or code-first
- **Multi-tenancy strategy** (if B2B): shared database with tenant_id, schema-per-tenant, database-per-tenant
- **Read replicas**: yes/no, how many, lag tolerance
- **Connection pooling**: PgBouncer, serverless pooler (Supabase, Neon)
- **Backups**: frequency, retention, restore testing cadence
- **Indexing strategy**: which columns, composite indexes, partial indexes, GIN/GIST for special types

### Step 6 — Authentication

Document:

- **Auth provider**: self-hosted, Auth0, Clerk, Supabase Auth, WorkOS, custom
- **Identity providers**: email/password, Google, GitHub, Apple, Microsoft, SAML (enterprise)
- **Session strategy**: stateful sessions in DB/Redis, JWT, both
- **MFA**: TOTP, SMS (discouraged), passkeys, WebAuthn
- **Password reset**: time-limited token, email confirmation
- **Account recovery**: recovery codes, email-based
- **Session invalidation**: server-side revocation list, JWT with short expiry + refresh token
- **OAuth scopes**: minimum necessary

### Step 7 — Hosting and deployment

Document:

- **Hosting provider**: Vercel, Netlify, AWS, GCP, Azure, Fly.io, Railway, self-hosted
- **Regions**: primary, replica (if multi-region)
- **CDN**: Cloudflare, Vercel Edge, Fastly
- **Environments**: dev, staging, prod (minimum). Optional: preview per PR.
- **CI/CD**: GitHub Actions, GitLab CI, CircleCI. Pipeline stages.
- **Deployment strategy**: rolling, blue/green, canary
- **Rollback strategy**: automatic on health check failure, manual button, both
- **Database migrations**: forward-only, with backward-compatible schema changes
- **Feature flags**: LaunchDarkly, Flagsmith, custom, PostHog

### Step 8 — Storage

Document:

- **Object storage**: S3, R2, GCS, Azure Blob
- **CDN in front of storage**: yes/no
- **Image processing**: on upload (Sharp, ImageMagick), on request (Cloudinary, Cloudflare Images), both
- **File size limits**: per file, per user, total
- **Virus scanning**: for user uploads (ClamAV, third-party)
- **Retention policy**: how long, how deleted

### Step 9 — Queues and background jobs

Document:

- **Queue provider**: in-DB, Redis (BullMQ, Sidekiq), SQS, Cloud Tasks
- **Job types**: email sending, report generation, AI inference, data sync
- **Retry strategy**: exponential backoff, max attempts, dead-letter queue
- **Concurrency**: per-worker, per-queue
- **Idempotency**: how duplicate jobs are deduplicated
- **Long-running jobs**: progress reporting, cancellation

### Step 10 — Caching

Document:

- **Cache layers**: CDN, HTTP cache, application cache (Redis), database query cache
- **What's cached**: HTML pages, API responses, database queries, computed aggregates
- **Cache invalidation**: TTL, event-driven, manual purge
- **Cache key conventions**: namespace, version, parameters
- **Cache stampede protection**: singleflight, lock, probabilistic early expiration

### Step 11 — Search

Document (if applicable):

- **Search provider**: Postgres FTS, Algolia, Meilisearch, Elasticsearch, Typesense
- **Indexing strategy**: real-time, batch, CDC
- **Relevance tuning**: field weights, typo tolerance, faceting
- **Multi-language search**: per-locale indexes, language detection
- **Search analytics**: query logging, zero-result tracking

### Step 12 — Testing

Document:

- **Unit tests**: framework (Jest, Vitest, Pytest), coverage target
- **Integration tests**: framework, test database strategy
- **E2E tests**: Playwright, Cypress. Critical paths only.
- **Visual regression**: Chromatic, Percy, Playwright snapshots
- **Load tests**: k6, Artillery. Tested endpoints and target RPS.
- **Accessibility tests**: axe-core in unit and E2E
- **Security tests**: dependency scanning (Snyk, Dependabot), SAST, DAST
- **Test data**: factories, fixtures, anonymized prod snapshots

### Step 13 — Monitoring and logging

Document:

- **APM**: Datadog, New Relic, Sentry Performance, OpenTelemetry
- **Error tracking**: Sentry, Bugsnag, Rollbar
- **Uptime monitoring**: Pingdom, UptimeRobot, Better Stack
- **Log aggregation**: Datadog, Loki, CloudWatch, self-hosted
- **Log structure**: JSON, structured fields, PII scrubbing
- **Log levels**: debug, info, warn, error — when each is used
- **Alerting**: thresholds, channels (Slack, PagerDuty, email), on-call rotation
- **Synthetic monitoring**: key user flows tested every N minutes

### Step 14 — Infrastructure as Code

Document:

- **IaC tool**: Terraform, Pulumi, CDK, Serverless Framework
- **State management**: remote backend, locking
- **Environment separation**: separate state files, workspaces
- **Secrets management**: Vault, AWS Secrets Manager, Doppler, 1Password
- **Drift detection**: periodic, automated remediation

### Step 15 — API design

Document:

- **Endpoint conventions**: REST resource naming, plural, kebab-case
- **Pagination**: cursor-based (recommended), offset-based
- **Filtering**: query params, RFC-style filtering
- **Sorting**: ?sort=field:asc
- **Field selection**: ?fields=id,name,email (optional)
- **Embedding related resources**: ?include=author,comments
- **Error format**: RFC 7807 problem+json recommended
- **Rate limit headers**: X-RateLimit-Limit, X-RateLimit-Remaining, Retry-After
- **Idempotency keys**: for POST/PUT that may retry
- **Versioning**: URL-based (/v1/) recommended for public APIs
- **Webhooks**: signature verification, retry strategy, event catalog

Produce a sample API spec snippet (OpenAPI or similar) for 3–5 core endpoints.

### Step 16 — Folder structure

Produce a concrete folder tree for both frontend and backend:

```
frontend/
├── src/
│   ├── app/                    ← routes (Next.js app router)
│   │   ├── (auth)/
│   │   │   ├── login/page.tsx
│   │   │   └── signup/page.tsx
│   │   ├── dashboard/page.tsx
│   │   └── settings/
│   │       ├── account/page.tsx
│   │       └── workspace/page.tsx
│   ├── components/
│   │   ├── ui/                 ← shadcn/ui primitives
│   │   └── features/           ← feature-scoped components
│   ├── lib/
│   │   ├── api/                ← API client
│   │   ├── auth/               ← auth utilities
│   │   └── utils/
│   ├── hooks/
│   └── types/
├── public/
└── package.json

backend/
├── src/
│   ├── routes/                 ← route definitions
│   ├── controllers/            ← request handlers
│   ├── services/               ← business logic
│   ├── repositories/           ← data access
│   ├── models/                 ← DB models / schemas
│   ├── middleware/
│   ├── jobs/                   ← background jobs
│   ├── lib/
│   └── types/
├── migrations/
├── tests/
└── package.json
```

### Step 17 — Validation

Document:

- **Where validation happens**: client (UX), API edge (security), database (last line of defense)
- **Shared schemas**: Zod / Valibot schemas shared between client and server where possible
- **Error response format**: field-level errors, machine-readable codes

### Step 18 — Security

Document:

- **OWASP Top 10 coverage**: how each is addressed
- **Secrets management**: where secrets live, rotation policy
- **Encryption**: at rest (DB, storage), in transit (TLS 1.2+, HSTS)
- **CORS**: allowed origins, preflight strategy
- **CSP**: Content Security Policy
- **SQL injection**: ORM parameterization, no raw SQL with user input
- **XSS**: framework auto-escaping, Trusted Types
- **CSRF**: SameSite cookies, CSRF tokens
- **SSRF**: allowlist for outbound requests
- **Rate limiting and DDoS**: at CDN, at API
- **Audit log**: what's logged, who can read, retention

### Step 19 — Scaling

Document:

- **Vertical scaling limits**: when does the single-instance approach break?
- **Horizontal scaling**: stateless services, sticky sessions if any
- **Database scaling**: read replicas, partitioning, sharding (last resort)
- **Cache scaling**: Redis cluster, eviction policy
- **Queue scaling**: more workers, partitioned queues
- **Cost scaling**: projected monthly cost at 1k, 10k, 100k users

### Step 20 — Write `architecture.md`

Compile Steps 1–19 into the canonical format.

---

## Decision Points

### DP-1: Should we start with a monolith or microservices?
- **Default: monolith (or modular monolith)** unless:
  - The team is >10 engineers AND
  - Multiple bounded contexts have independent scaling needs AND
  - The organization can absorb the operational overhead.
- If unsure, default to monolith. Microservices are reversible; monolith-to-microservices is a refactor, not a rewrite.

### DP-2: Should we use serverless?
- **Yes for**: sporadic workloads (cron jobs, webhooks, AI inference), bursty traffic.
- **No for**: long-lived connections (WebSockets), steady high traffic (cost cliff), cold-start-sensitive paths.

### DP-3: Should we self-host or use managed services?
- **Default: managed**. Operational overhead of self-hosting rarely pays off for teams <50.
- **Exception**: regulatory constraints, cost at scale (rare), specific feature needs.

### DP-4: Multi-tenant or single-tenant?
- **Default: multi-tenant with tenant_id**. Single-tenant is reserved for enterprise contracts or strict regulatory isolation.

---

## Output Format

`architecture.md` MUST follow this structure:

```markdown
# Software Architecture

## Architecture Style
<choice + justification>

## High-Level Diagram
<ASCII diagram>

## Frontend Architecture
<all sub-sections from Step 3>

## Backend Architecture
<all sub-sections from Step 4>

## Database
<Step 5>

## Authentication
<Step 6>

## Hosting and Deployment
<Step 7>

## Storage
<Step 8>

## Queues and Background Jobs
<Step 9>

## Caching
<Step 10>

## Search
<Step 11>

## Testing
<Step 12>

## Monitoring and Logging
<Step 13>

## Infrastructure as Code
<Step 14>

## API Design
<Step 15, including sample OpenAPI snippet>

## Folder Structure
<Step 16, concrete tree>

## Validation
<Step 17>

## Security
<Step 18, OWASP coverage table>

## Scaling
<Step 19, including cost projections>
```

---

## Quality Checklist

- [ ] All 19 sections are populated.
- [ ] Architecture style is chosen with justification (not default).
- [ ] High-level diagram shows every major component.
- [ ] Frontend, backend, database, auth sections are concrete (specific frameworks named).
- [ ] API design includes a sample OpenAPI snippet for 3+ endpoints.
- [ ] Folder structure is a concrete tree (not a description).
- [ ] OWASP Top 10 coverage table is complete.
- [ ] Scaling section includes cost projections at 1k/10k/100k users.
- [ ] Every choice has a "why" — not just a "what".

---

## Integration Notes

- `Tech-Stack.md` translates the architecture into concrete technology choices.
- `Task-Decomposer.md` uses the architecture + features to produce a roadmap.
- Downstream code generation skills use the folder structure and API design as the literal blueprint.
- The Subagent-Orchestrator (Phase 10) Frontend Architect, Backend Architect, Security Engineer, Performance Engineer, DevOps Engineer, and Database Architect personas re-examine this document.

---

## Changelog

- **1.0.0** — Initial release.
