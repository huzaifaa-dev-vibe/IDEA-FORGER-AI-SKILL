---
skill_name: Naming
phase: 4
parent_skill: Branding
depends_on:
  - Branding
produces:
  - .idea-architect/output/naming.md
consumes:
  - .idea-architect/output/brief.md
  - .idea-architect/output/brand.md
invocation: "Invoke after Branding.md produces the brand identity. Generates product names, company names, domain candidates, and taglines."
agent_compatibility: [universal]
version: 1.0.0
---

# Naming

> Generate product names, company names, domain candidates, and taglines consistent with the brand identity.

This skill owns the **naming sub-phase** of Phase 4. It is invoked by the orchestrator immediately after `Branding.md`.

---

## Purpose

A name is the single most repeated brand asset. It appears on the landing page, the app store listing, every email, every support ticket, every referral. A weak name is a permanent tax on growth; a strong name is a permanent subsidy.

Naming is also high-stakes because of legal and domain constraints. This skill produces candidates, scores them, and flags availability risks — but it cannot guarantee trademark availability or domain registration. Those are user responsibilities.

---

## When to Invoke

- After `Branding.md` produces the brand identity.
- Before `Copywriting.md` (which uses the chosen name in sample copy).

---

## Inputs

| Input | Source | Required? | Format |
|-------|--------|-----------|--------|
| `brief.md` | Prompt-Refiner | yes | Markdown |
| `brand.md` | Branding | yes | Markdown |

---

## Outputs

| Output | Format | Consumed by |
|--------|--------|-------------|
| `naming.md` | Markdown | Copywriting, Confirmation |

---

## Workflow

### Step 1 — Generate name candidates

Generate **at least 10** product name candidates using a mix of these naming patterns:

| Pattern | Example | When it works |
|---------|---------|---------------|
| **Evocative** | Apple, Stripe, Loom | When the brand wants emotional resonance over literal description |
| **Invented** | Kodak, Spotify, Etsy | When the brand needs a trademarkable, ownable word |
| **Compound** | Facebook, YouTube, Notion-less | When two simple words combine to create new meaning |
| **Founder** | Disney, Tesla, Ferrari | When the founder's name carries authority (skip for most tech products) |
| **Acronym** | IBM, IKEA, HBO | Rarely good for new products; skip unless the brief demands it |
| **Descriptive** | General Motors, Bank of America | When clarity matters more than emotion (enterprise, regulated) |
| **Metaphor** | Amazon, Salesforce | When the name evokes scale or function without being literal |
| **Misspelled** | Lyft, Tumblr, Flickr | Was popular 2010–2015; risky now (spelling friction) |
| **Suffixed** | Notion, Linear, Vercel | Modern tech aesthetic; -io, -ly, -ai suffixes are crowded |
| **Lexical** | Trello (from "trellis"), Slack | When a word evokes the function without being literal |

For each candidate, include:

- **Name**
- **Pattern used**
- **One-sentence rationale** (why this name fits the brand archetype and personality)
- **Pronunciation guide** if non-obvious

### Step 2 — Score each candidate

Score on these dimensions (1–5):

| Dimension | What it measures |
|-----------|------------------|
| Memorability | Will users remember it tomorrow? |
| Distinctiveness | Does it stand out from competitors? |
| Pronounceability | Can users say it without hesitation? |
| Spellability | Can users type it after hearing it once? |
| Trademark risk | How likely is the mark to be available? (5 = likely available, 1 = clearly taken) |
| Domain availability | Likelihood of getting a clean .com (5 = likely, 1 = clearly taken) |
| Brand fit | How well does it match the brand archetype and personality? |
| International fit | Will it work in non-English markets? Avoid embarrassing meanings in other languages. |

Compute a weighted total (default weights: memorability 0.15, distinctiveness 0.15, pronounceability 0.10, spellability 0.10, trademark risk 0.15, domain availability 0.15, brand fit 0.15, international fit 0.05).

### Step 3 — Recommend the top 3

Rank all candidates. Recommend the top 3 with a one-paragraph justification each. For each recommended name, provide:

- **Why it wins** (citing the score breakdown)
- **Risks** (e.g., "the .com is likely taken — fallback to .ai or get[named].com")
- **Trademark note** (always: "verify at uspto.gov and via a trademark attorney before launch")

### Step 4 — Domain candidates

For each of the top 3 names, list domain candidates in priority order:

1. `[name].com` — ideal but often taken
2. `[name].ai` — popular for tech products
3. `[name].app` — modern, mobile-friendly
4. `[name].io` — developer-friendly
5. `get[name].com` — common fallback
6. `[name]app.com` / `[name]hq.com` — secondary fallbacks
7. `try[name].com` — SaaS convention

**IMPORTANT**: This skill does NOT perform live WHOIS lookups. Mark each domain's availability as `Likely available` / `Likely taken` / `Uncertain — verify` based on heuristics. The user must confirm before purchase.

### Step 5 — Company name candidates

If the user is building a company (not just a product), generate 5+ company name candidates. Company names differ from product names — they tend to be broader, more abstract, and able to house multiple products over time.

Examples of company-vs-product distinctions:
- Company: Meta → Products: Facebook, Instagram, WhatsApp
- Company: Alphabet → Products: Google, YouTube, Waymo
- Company: Block → Products: Square, Cash App, Tidal

If the user's brief implies a single product, you may recommend product name = company name (single-brand strategy). Document the trade-off.

### Step 6 — Taglines

Generate **5+ taglines** for the top product name. Use a mix of patterns:

| Pattern | Example |
|---------|---------|
| **Benefit-driven** | "Think different." (Apple) |
| **Action-driven** | "Just do it." (Nike) |
| **Descriptive** | "The world's largest professional network." (LinkedIn) |
| **Aspirational** | "Belong anywhere." (Airbnb) |
| **Question** | "What's in your wallet?" (Capital One) |
| **Reframe** | "A bank in your pocket." (Venmo) |
| **Category creation** | "The operating system for your business." (Stripe) |

For each tagline, include pattern and a one-sentence rationale. Recommend the strongest 1–2.

### Step 7 — Write `naming.md`

Compile Steps 1–6 into the canonical format.

---

## Decision Points

### DP-1: Is a candidate name potentially offensive in another language?
- **Yes** → Discard. Always check: Spanish, French, German, Italian, Portuguese, Japanese (romaji), Mandarin (pinyin), Arabic (transliteration), Hindi, Russian, and any language relevant to the target market.
- **No** → Proceed.

### DP-2: Is the .com domain likely taken?
- **Yes** → Do not discard the name. Provide fallback domains and let the user decide.
- **No** → Highlight this as a positive.

### DP-3: Should the user run a trademark search now?
- Always recommend yes, especially before public launch. This skill cannot perform legal searches.

---

## Output Format

`naming.md` MUST follow this structure:

```markdown
# Naming

## Product Name Candidates

| # | Name | Pattern | Score | Notes |
|---|------|---------|-------|-------|
| 1 | ... | ... | X.X | ... |
| ... | ... | ... | ... | ... |

## Top 3 Recommendations

### Recommendation 1: <name>
**Why it wins**: <paragraph>

**Risks**: <paragraph>

**Trademark note**: <boilerplate>

**Domain candidates**:
1. <name>.com — Likely taken
2. <name>.ai — Likely available
3. ...

### Recommendation 2: <name>
...

### Recommendation 3: <name>
...

## Company Name Candidates
- <name> — <rationale>
- ...

## Taglines (for top recommendation)

| # | Tagline | Pattern | Rationale |
|---|---------|---------|-----------|
| 1 | ... | ... | ... |
| ... | ... | ... | ... |

**Recommended tagline**: "<tagline>"

## Action Items for User
- [ ] Run a trademark search at uspto.gov (and EU IPO if EU launch)
- [ ] Verify domain availability with a registrar
- [ ] Confirm pronunciation with 3+ people
- [ ] Check social media handle availability
```

---

## Quality Checklist

- [ ] At least 10 product name candidates are generated.
- [ ] Each candidate has a pattern, rationale, and 8-dimension score.
- [ ] Top 3 recommendations have one-paragraph justifications, risks, and domain candidates.
- [ ] At least 5 company name candidates (if company is being built).
- [ ] At least 5 taglines with pattern and rationale.
- [ ] A recommended tagline is selected.
- [ ] Action items section is included.
- [ ] No candidate has an obvious cross-language offense.

---

## Integration Notes

- `Copywriting.md` uses the recommended name (or the user's chosen name) in sample microcopy.
- `Confirmation.md` (Phase 12) surfaces the recommended name + tagline for user approval.
- The Subagent-Orchestrator (Phase 10) Brand Strategist persona re-examines the naming recommendation.

---

## Changelog

- **1.0.0** — Initial release.
