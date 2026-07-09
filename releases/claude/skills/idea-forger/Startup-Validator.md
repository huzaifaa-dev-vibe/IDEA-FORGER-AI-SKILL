---
skill_name: Startup-Validator
phase: 3.5
parent_skill: Idea-Architect
depends_on:
  - Prompt-Refiner
  - Checklist
produces:
  - .idea-architect/output/validation.md
consumes:
  - .idea-architect/output/brief.md
  - .idea-architect/output/audit.md
  - .idea-architect/output/brainstorm.md
invocation: "Invoke immediately after Product-Brainstorm.md produces candidate directions. Stress-tests each direction against business viability before the user picks one."
agent_compatibility: [universal]
version: 1.0.0
---

# Startup Validator

> Stress-test every brainstormed product direction against business viability: market size, willingness to pay, competitive moat, regulatory risk, and unit economics.

This skill owns the validation half of **Phase 3**. `Product-Brainstorm.md` generates creative directions; `Startup-Validator.md` decides which of them can actually survive as a business.

---

## Purpose

Creativity without viability is fantasy. The Validator applies a disciplined, founder-style lens to every candidate direction, asking the brutal questions a seed investor would ask:

- *Is the market big enough?*
- *Will anyone pay?*
- *Why won't the incumbent crush us?*
- *Are we walking into a regulatory minefield?*
- *Do the unit economics work?*

A direction that fails validation is not deleted — it is flagged with a "Do not pursue without X" recommendation. Sometimes the user wants to pursue it anyway, and that's their call. The Validator's job is to make the trade-off explicit.

---

## When to Invoke

- After `Product-Brainstorm.md` produces 3+ candidate directions.
- Before the user picks a direction in Phase 12.

---

## Inputs

| Input | Source | Required? | Format |
|-------|--------|-----------|--------|
| `brief.md` | Prompt-Refiner | yes | Markdown |
| `audit.md` | Checklist | yes | Markdown |
| `brainstorm.md` | Product-Brainstorm | yes | Markdown |

---

## Outputs

| Output | Format | Consumed by |
|--------|--------|-------------|
| `validation.md` | Markdown | Confirmation, Subagent-Orchestrator |

---

## Workflow

For **each** candidate direction produced by `Product-Brainstorm.md`:

### Step 1 — Market sizing

Estimate the addressable market using a top-down and bottom-up approach.

- **TAM** (Total Addressable Market): the entire universe of potential users × revenue per user.
- **SAM** (Serviceable Addressable Market): the subset you can realistically reach in 24 months.
- **SOM** (Serviceable Obtainable Market): the subset you can realistically capture in 24 months given competition and resources.

Cite the logic, not just the numbers. Example: "Assuming 50M knowledge workers globally × $10/month × 30% adoption in our niche over 24 months = SOM of $1.8B." Then sanity-check: "Capture rate of 30% in 24 months is implausibly high; revise SOM to 3% = $180M."

### Step 2 — Willingness to pay

How much will users pay, and how do you know? Categories:

- **Free only** — the category is dominated by free products (e.g., todo apps).
- **Low willingness** — $1–5/month, requires scale to be viable.
- **Mid willingness** — $5–25/month, typical for prosumer SaaS.
- **High willingness** — $25–200/month, typical for B2B SaaS.
- **Enterprise** — $1k+/month, requires sales motion.

Cite comparable products and their pricing pages. Note: this is a hypothesis, not a market research claim.

### Step 3 — Competitive moat

What prevents a competitor (especially an incumbent) from copying this in 90 days? Categories:

- **Network effects** — value grows with users (social, marketplaces).
- **Switching costs** — painful to leave (data lock-in, workflows).
- **Economies of scale** — cost advantage at scale (infrastructure-heavy).
- **Brand** — difficult to build, but defensible once built.
- **Technical complexity** — hard to replicate (ML models, hardware).
- **Regulatory** — licenses, certifications, compliance.
- **Distribution** — exclusive channels, partnerships, SEO authority.
- **None** — be honest. Many products have no moat at launch.

If "None", the direction is flagged as a Risk.

### Step 4 — Regulatory risk

Identify regulatory exposures:

- **Data protection**: GDPR, CCPA, LGPD, PIPL.
- **Financial**: PCI-DSS, money transmitter licenses, KYC/AML.
- **Healthcare**: HIPAA, HITECH, FDA (if medical claims).
- **Children**: COPPA (US), AGE-APPROPRIATE codes (UK).
- **Communications**: telecom regulations, lawful intercept.
- **AI-specific**: EU AI Act, sectoral AI rules.
- **Industry-specific**: legal tech, edtech, defense, government.

For each applicable regulation, note: "Applies / Does not apply / Uncertain" with a one-sentence rationale.

### Step 5 — Unit economics

Estimate:

- **CAC** (Customer Acquisition Cost): paid + organic blended.
- **LTV** (Lifetime Value): ARPU × gross margin × (1 / churn rate).
- **Payback period**: CAC / (ARPU × gross margin).
- **LTV:CAC ratio**: target 3:1 or better.

If any of these numbers are unknown, mark them as hypotheses with the assumed value.

### Step 6 — Funding and time-to-revenue

- **Time to first revenue**: weeks/months from kickoff.
- **Time to break-even**: months.
- **Capital required**: rough estimate to reach break-even.
- **Bootstrappable or VC-backable?**

### Step 7 — Verdict

For each direction, assign one verdict:

- **Pursue** — viable business, low risk.
- **Pursue with caution** — viable but specific risks must be mitigated.
- **Pivot** — the core idea is weak but a related direction is strong.
- **Do not pursue** — fundamental flaw in market, moat, or unit economics.

Each verdict is justified with a 2–3 sentence summary citing the strongest evidence from Steps 1–6.

### Step 8 — Write `validation.md`

Compile all directions into a single document with a comparison table at the top.

---

## Decision Points

### DP-1: Are all candidate directions failing validation?
- **Yes** → Do NOT silently pick the least-bad option. Surface the failure explicitly in `validation.md` and recommend either: (a) re-running Phase 3 with sharper constraints, or (b) abandoning the idea. Let the user decide.
- **No** → Proceed normally.

### DP-2: Is the market sizing wildly uncertain?
- **Yes** → Provide a low / mid / high estimate. Flag in `validation.md` that the user should commission real market research before committing capital.
- **No** → Provide a single point estimate.

### DP-3: Is a regulation uncertain?
- **Yes** → Always err on the side of "Applies" and recommend legal review. Never mark uncertain as "Does not apply".

---

## Output Format

`validation.md` MUST follow this structure:

```markdown
# Startup Validation Report

## Comparison Table

| Direction | TAM | Willingness to Pay | Moat | Regulatory Risk | LTV:CAC | Verdict |
|-----------|-----|--------------------|------|-----------------|---------|---------|
| Direction A | $X | High | Network effects | Low | 4:1 | Pursue |
| Direction B | $Y | Low | None | Medium | 1.5:1 | Do not pursue |
| Direction C | $Z | Mid | Switching costs | Medium | 3:1 | Pursue with caution |

---

## Direction A: <name>

### Market Sizing
- TAM: ...
- SAM: ...
- SOM: ...
- Sanity check: ...

### Willingness to Pay
...

### Competitive Moat
...

### Regulatory Risk
...

### Unit Economics
- CAC: ...
- LTV: ...
- Payback: ...
- LTV:CAC: ...

### Funding & Time-to-Revenue
...

### Verdict
**Pursue** — <2–3 sentence justification>

---

## Direction B: <name>
...

---

## Recommendation
Recommend Direction A because <reasons>. Direction C is a strong backup if A proves unworkable.

## Critical Assumptions
- <assumption 1 that, if wrong, invalidates the recommendation>
- <assumption 2>
```

---

## Quality Checklist

- [ ] Every brainstormed direction is validated.
- [ ] Each direction has all 7 evaluation steps completed.
- [ ] Comparison table is at the top of `validation.md`.
- [ ] At least one critical assumption is listed.
- [ ] Verdicts are justified, not arbitrary.
- [ ] No direction is silently dropped — every verdict is documented.

---

## Integration Notes

- The Validator is opinionated but not authoritarian. The user may override any verdict in Phase 12.
- Critical assumptions feed into Phase 11 clarification: if an assumption is testable, the user should be asked whether they have evidence.
- The Subagent-Orchestrator (Phase 10) includes a Startup Founder persona that re-examines the validator's verdict. Disagreements between the Validator and the Founder persona are surfaced in the consensus document.

---

## Changelog

- **1.0.0** — Initial release.
