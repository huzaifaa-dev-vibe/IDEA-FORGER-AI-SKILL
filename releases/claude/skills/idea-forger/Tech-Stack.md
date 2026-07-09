---
skill_name: Tech-Stack
phase: 8
parent_skill: Architecture-Planner
depends_on:
  - Architecture-Planner
produces:
  - .idea-architect/output/tech-stack.md
consumes:
  - .idea-architect/output/brief.md
  - .idea-architect/output/architecture.md
  - .idea-architect/output/features.md
invocation: "Invoke after Architecture-Planner.md completes. Translates the architecture into concrete technology choices with rationale, alternatives, cost implications, and learning curve notes."
agent_compatibility: [universal]
version: 1.0.0
---

# Tech Stack

> Translate the architecture into concrete technology choices: specific languages, frameworks, libraries, services, and tools — with rationale, alternatives, cost implications, and learning curve notes.

This skill owns the **stack-selection sub-phase** of Phase 8. Where `Architecture-Planner.md` describes *what* the system does, this skill names *what tools* will do it.

---

## Purpose

A tech stack is a multi-year commitment. Switching databases or frameworks mid-flight is expensive and risky. This skill forces every choice to be:

1. **Concrete** — name the specific tool, not "a relational database".
2. **Justified** — cite the architecture constraint that drove the choice.
3. **Compared** — name 1–2 alternatives and explain why they were rejected.
4. **Costed** — estimate the monthly cost at 1k, 10k, and 100k users.
5. **Risk-assessed** — note learning curve, hiring market, ecosystem maturity, and lock-in.

---

## When to Invoke

- After `Architecture-Planner.md` completes.

---

## Inputs

| Input | Source | Required? | Format |
|-------|--------|-----------|--------|
| `brief.md` | Prompt-Refiner | yes | Markdown |
| `architecture.md` | Architecture-Planner | yes | Markdown |
| `features.md` | Feature-Discovery | yes | Markdown |

---

## Outputs

| Output | Format | Consumed by |
|--------|--------|-------------|
| `tech-stack.md` | Markdown | Task-Decomposer, Output-Formatter, Confirmation |

---

## Workflow

For each layer in the architecture, document:

### Layer template

```markdown
## <Layer name>

### Choice
<specific tool / service / framework>

### Rationale
<2–3 sentences citing the architecture constraint that drove this choice>

### Alternatives considered
| Alternative | Why rejected |
|-------------|--------------|
| <alt 1>     | <reason>     |
| <alt 2>     | <reason>     |

### Cost at scale
| Users | Monthly cost |
|-------|--------------|
| 1k    | $X           |
| 10k   | $Y           |
| 100k  | $Z           |

### Learning curve
- **For developers experienced in <X>**: <low/medium/high>
- **For developers new to the ecosystem**: <low/medium/high>

### Hiring market
- **Talent availability**: <abundant / moderate / scarce>
- **Typical salary range (US)**: $X–Y

### Ecosystem maturity
- **Release stability**: <stable / maturing / experimental>
- **Community size**: <large / medium / small>
- **Key dependencies maintained**: <yes / concerns>

### Lock-in risk
- **Switching cost**: <low / medium / high>
- **Mitigation**: <e.g., "data is in standard Postgres, can migrate anytime">

### Specific version
<exact version recommended at project start>
```

### Required layers

Document each of the following layers using the template above:

1. **Frontend framework** (Next.js / Remix / SvelteKit / Nuxt / Astro / Vue / plain React)
2. **Frontend styling** (Tailwind / CSS Modules / vanilla-extract / Styled Components)
3. **Component library** (shadcn/ui / Radix / Mantine / Park UI / custom)
4. **Frontend state** (TanStack Query / SWR / Zustand / Jotai / Redux Toolkit)
5. **Forms** (React Hook Form / Formik / Conform / plain React)
6. **Validation library** (Zod / Valibot / Yup / Joi)
7. **Backend language** (TypeScript / Python / Go / Rust / Ruby / PHP / Java)
8. **Backend framework** (NestJS / Express / Fastify / FastAPI / Django / Rails / Axum / etc.)
9. **Database** (Postgres / MySQL / SQLite / MongoDB / D1 / Turso)
10. **ORM / query builder** (Drizzle / Prisma / Knex / Kysely / SQLAlchemy / raw SQL)
11. **Auth provider** (self-hosted / Clerk / Auth0 / WorkOS / Supabase Auth / Stytch)
12. **Background jobs** (in-DB / BullMQ / Sidekiq / Celery / SQS / Cloud Tasks / Inngest / Trigger.dev)
13. **Cache** (Redis / Upstash / Memcached / in-memory)
14. **Search** (Postgres FTS / Algolia / Meilisearch / Typesense / Elasticsearch)
15. **Object storage** (S3 / R2 / GCS / Azure Blob / Backblaze B2)
16. **Email** (Resend / Postmark / SendGrid / Amazon SES)
17. **Push notifications** (FCM / APNS / OneSignal / Expo)
18. **SMS** (Twilio / MessageBird / Vonage)
19. **Payments** (Stripe / Lemon Squeezy / Paddle / Polar / RevenueCat for mobile)
20. **Analytics** (PostHog / Mixpanel / Amplitude / Plausible / Umami)
21. **Error tracking** (Sentry / Bugsnag / Rollbar / GlitchTip)
22. **Logging** (Datadog / Logtail / Axiom / Loki / CloudWatch)
23. **Monitoring/uptime** (Better Stack / Pingdom / UptimeRobot)
24. **CI/CD** (GitHub Actions / GitLab CI / CircleCI / Dagger)
25. **Hosting — frontend** (Vercel / Netlify / Cloudflare Pages / self-hosted)
26. **Hosting — backend** (Fly.io / Railway / Render / AWS / GCP / Azure / self-hosted)
27. **IaC** (Terraform / Pulumi / CDK / SST)
28. **Feature flags** (PostHog / LaunchDarkly / Flagsmith / custom)
29. **AI/LLM provider** (if AI features) — OpenAI / Anthropic / Google / Cohere / Together / Replicate / self-hosted (Ollama, vLLM)
30. **CDN** (Cloudflare / Vercel Edge / Fastly / Bunny)

### Special considerations

#### If the brief specifies a mobile app
- **Cross-platform**: React Native / Expo / Flutter
- **Native**: Swift (iOS) / Kotlin (Android)
- **Hybrid (PWA + native shell)**: Capacitor / Tauri Mobile

#### If the brief specifies a desktop app
- **Cross-platform**: Tauri / Electron / Flutter Desktop
- **Native**: Swift (macOS) / WinUI (Windows)

#### If the brief specifies a CLI
- **Language**: Rust (clap) / Go (cobra) / TypeScript (Commander / oclif) / Python (Click / Typer)

#### If the brief specifies AI features
- **Model provider**: hosted (OpenAI, Anthropic, Google) vs. self-hosted (vLLM, Ollama)
- **Vector DB** (if RAG): pgvector / Pinecone / Weaviate / Qdrant
- **Embeddings**: OpenAI / Cohere / Voyage / self-hosted (BGE, e5)
- **Prompt management**: promptfoo / LangSmith / custom
- **Evaluation**: promptfoo / DeepEval / custom

### Cost summary

After all layers are documented, produce a monthly cost summary at 1k, 10k, and 100k users:

```markdown
## Monthly Cost Summary

| Layer | @ 1k users | @ 10k users | @ 100k users |
|-------|-----------|-------------|--------------|
| Frontend hosting | $20 | $100 | $500 |
| Backend hosting | $50 | $300 | $2,000 |
| Database | $25 | $200 | $1,500 |
| Auth | $0 (free tier) | $100 | $500 |
| ... | ... | ... | ... |
| **Total** | **$X** | **$Y** | **$Z** |
```

### Risk summary

List the top 5 technology risks:

1. **<risk>** — <mitigation>
2. **<risk>** — <mitigation>
3. ...

---

## Decision Points

### DP-1: Should we choose a less popular but better-fitting technology?
- **Default: yes**, if:
  - The fit is materially better (not just preference).
  - The team has experience or is willing to learn.
  - The hiring market is adequate.
- Otherwise, prefer the popular choice — switching cost matters more than marginal technical fit.

### DP-2: Should we use multiple databases (polyglot persistence)?
- **Default: no**. Use Postgres for everything until you hit a measurable bottleneck.
- **Exception**: dedicated search (Elasticsearch/Meilisearch), dedicated time-series (TimescaleDB), dedicated vector (pgvector usually suffices, Pinecone for scale).

### DP-3: Should we use a BaaS (Supabase, Firebase) instead of building?
- **Yes if**: MVP speed is critical AND the BaaS covers 90%+ of needs AND you can exit if needed.
- **No if**: the BaaS lacks features you need (e.g., complex auth flows, custom business logic) or lock-in is unacceptable.

### DP-4: Should we adopt AI/LLM features?
- **Yes if**: AI is core to the value proposition (per `brief.md`).
- **No if**: AI is bolted-on. AI as a feature rarely justifies its complexity.

---

## Output Format

`tech-stack.md` MUST follow this structure:

```markdown
# Tech Stack

## Summary Table

| Layer | Choice | Cost @ 10k users |
|-------|--------|------------------|
| Frontend | Next.js 15 | $100 (Vercel) |
| Backend | Node + Hono | $300 (Fly.io) |
| Database | Postgres (Neon) | $200 |
| ... | ... | ... |
| **Total @ 10k users** | | **$X** |

## Frontend
### Frontend framework
<layer template filled in>

### Frontend styling
...

(continue for all 30 required layers)

## Mobile / Desktop / CLI / AI Considerations
(if applicable)

## Monthly Cost Summary
<cost table>

## Risk Summary
<top 5 risks + mitigations>
```

---

## Quality Checklist

- [ ] All 30 required layers are documented.
- [ ] Each layer has rationale, alternatives, cost, learning curve, hiring market, ecosystem, lock-in, version.
- [ ] Cost summary table covers 1k / 10k / 100k users.
- [ ] Top 5 risks are listed with mitigations.
- [ ] Specific versions are named (not just "latest").
- [ ] Mobile / desktop / CLI / AI considerations are addressed if applicable.

---

## Integration Notes

- `Task-Decomposer.md` uses the tech stack to inform task complexity (a team unfamiliar with the stack adds ramp-up time).
- Downstream code generation skills use the stack to choose appropriate code patterns and dependencies.
- `Confirmation.md` surfaces the stack summary to the user.
- The Subagent-Orchestrator (Phase 10) Frontend Architect and Backend Architect personas re-examine the stack.

---

## Changelog

- **1.0.0** — Initial release.
