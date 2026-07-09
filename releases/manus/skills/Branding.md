---
skill_name: Branding
phase: 4
parent_skill: Idea-Architect
depends_on:
  - Prompt-Refiner
  - Product-Brainstorm
produces:
  - .idea-architect/output/brand.md
consumes:
  - .idea-architect/output/brief.md
  - .idea-architect/output/brainstorm.md
  - .idea-architect/output/validation.md
invocation: "Invoke after the recommended direction is identified. Produces a complete brand identity: mission, vision, values, personality, voice, design direction, and brand story."
agent_compatibility: [universal]
version: 1.0.0
---

# Branding

> Produce a complete brand identity: mission, vision, values, personality, voice, design direction, and brand story.

This skill owns **Phase 4 (identity)**. It is paired with `Naming.md` (names + domains) and `Copywriting.md` (voice + microcopy).

---

## Purpose

A product without a brand is a feature. Branding answers: *what does this product feel like?* That answer drives every visual and tonal decision downstream — color palette, typography, copy, motion, illustrations, even error messages.

Branding forces the agent to commit to a personality. Vague briefs like "modern and friendly" are forbidden. Every brand attribute must be specific enough that two designers working independently would converge on a similar look.

---

## When to Invoke

- After the recommended product direction is identified (post-validation).
- Before `Naming.md` and `Copywriting.md`.

---

## Inputs

| Input | Source | Required? | Format |
|-------|--------|-----------|--------|
| `brief.md` | Prompt-Refiner | yes | Markdown |
| `brainstorm.md` | Product-Brainstorm | yes | Markdown |
| `validation.md` | Startup-Validator | yes | Markdown |

---

## Outputs

| Output | Format | Consumed by |
|--------|--------|-------------|
| `brand.md` | Markdown | Naming, Copywriting, Color-Palette, UI-Planning |

---

## Workflow

### Step 1 — Brand foundation

Produce each of the following as a single, sharp sentence (not a paragraph):

#### Mission
What does the company do, for whom, and why? Formula: *"[Company] helps [audience] [achieve outcome] by [unique approach]."*

Bad: "We make people more productive."  
Good: "Lumen helps knowledge workers reclaim deep-focus time by gently blocking digital distractions."

#### Vision
What future does the company want to bring into existence? Formula: *"A world where [state]."*

Bad: "A world where everyone is productive."  
Good: "A world where deep work is the default, not the exception."

#### Core Values
List 3–5 values. Each value must be:
- One or two words.
- Followed by a one-sentence definition that distinguishes it from a generic platitude.

Bad: "Integrity — we do the right thing."  
Good: "Calm by default — we treat user attention as sacred; no engagement-bait, no manipulative nudges."

### Step 2 — Brand archetype

Identify the primary brand archetype (using Mark & Pearson's 12 archetypes):

- **Innocent** — purity, optimism (Dove, Coca-Cola)
- **Explorer** — freedom, discovery (Patagonia, Jeep)
- **Sage** — wisdom, truth (Google, BBC)
- **Hero** — mastery, courage (Nike, FedEx)
- **Outlaw** — disruption, rebellion (Harley-Davidson, Diesel)
- **Magician** — transformation (Apple, Disney)
- **Regular Guy** — belonging (IKEA, Budweiser)
- **Lover** — intimacy, passion (Chanel, Victoria's Secret)
- **Jester** — fun, pleasure (M&M's, Old Spice)
- **Caregiver** — compassion (Johnson & Johnson, Campbell's)
- **Creator** — innovation, expression (LEGO, Adobe)
- **Ruler** — control, authority (Mercedes, Rolex)

Pick ONE primary archetype. Optionally pick a secondary archetype for nuance. Justify the choice with reference to the mission, audience, and competitive positioning.

### Step 3 — Brand personality

Use Jennifer Aaker's 5 dimensions, scoring each on a 1–5 scale:

| Dimension | Low (1) | High (5) |
|-----------|---------|----------|
| Sincerity | down-to-earth | exciting |
| Excitement | cool | daring |
| Competence | reliable | successful |
| Sophistication | upper-class | charming |
| Ruggedness | outdoorsy | tough |

Write a 2–3 sentence synthesis: *"The brand is primarily [dimension] with a [dimension] undertone. It feels [adjectives] but never [anti-adjectives]."*

### Step 4 — Tone of voice

Produce a voice guide with:

- **Three voice attributes** (e.g., "Clear, Warm, Direct"). Each attribute must include:
  - A one-line definition.
  - "We are" — 2–3 descriptors.
  - "We are not" — 2–3 descriptors (the anti-voice).

- **Voice slider positions** (1–5 scale):
  - Formal ←→ Casual
  - Serious ←→ Playful
  - Matter-of-fact ←→ Enthusiastic
  - Respectful ←→ Irreverent
  - Professional ←→ Friendly
  - Terse ←→ Lyrical

- **Sample sentences**: rewrite a generic sentence ("Your password was incorrect") in the brand voice ("That password doesn't match. Try again?").

### Step 5 — Design direction

Produce a 1-paragraph design direction that informs `Color-Palette.md` and `UI-Planning.md`. Include:

- **Visual metaphor**: what should the UI evoke? (e.g., "a clean desk", "a workshop", "a control room", "a garden")
- **Density**: minimal whitespace vs. dense information vs. balanced
- **Form language**: rounded vs. sharp, organic vs. geometric, soft vs. precise
- **Materiality**: flat vs. layered vs. glassmorphic vs. neumorphic
- **Motion language**: snappy vs. fluid, abundant vs. restrained
- **Reference touchpoints**: 2–3 existing products whose design language is a useful reference (not to copy — to calibrate)

### Step 6 — Logo and icon concepts

Describe 2–3 logo concepts in text. For each:

- **Concept name**
- **Visual description** (3–5 sentences — specific enough for a designer to execute)
- **Symbolism** (what each element represents)
- **Where it works** (app icon, wordmark, social avatar, favicon)
- **Where it fails** (sizes, contexts, backgrounds)

Do NOT generate the actual logo image — that is downstream. Concept descriptions only.

### Step 7 — Brand story

Write a 200–300 word brand story. It must:

1. Open with the founder's lived experience of the problem (real or invented as a hypothesis).
2. Name the moment of insight.
3. Connect the insight to the mission.
4. End with a forward-looking commitment to the customer.

The story is internally consistent fiction. It serves as a reference for all copywriters, designers, and marketers.

### Step 8 — Visual identity summary

Compile a 1-page visual identity summary including:

- Typography recommendations (heading + body + numeric — name specific font families)
- Illustration style (e.g., "geometric line art with 2-color palette")
- Photography style (e.g., "natural light, candid, muted tones")
- Motion style (e.g., "300ms ease-out for entrances, 150ms for exits, no bounce")
- UI personality (e.g., "calm, focused, low-chrome")

### Step 9 — Write `brand.md`

Compile Steps 1–8 into the canonical format.

---

## Decision Points

### DP-1: Is the brand archetype fighting the product?
- **Yes** (e.g., Jester archetype for a medical app) → Flag the conflict and recommend an alternative archetype. Document the trade-off.
- **No** → Proceed.

### DP-2: Are the voice attributes internally contradictory?
- **Yes** (e.g., "Warm" + "Terse") → Either resolve the contradiction or pick which dominates in which context.
- **No** → Proceed.

### DP-3: Should there be a sub-brand?
- For products with multiple distinct audiences (e.g., consumer + enterprise), consider a primary brand + sub-brand. Document the relationship.

---

## Output Format

`brand.md` MUST follow this structure:

```markdown
# Brand Identity

## Mission
<one sentence>

## Vision
<one sentence>

## Core Values
1. **<Value>** — <definition>
2. **<Value>** — <definition>
3. **<Value>** — <definition>

## Brand Archetype
**Primary**: <archetype> — <justification>
**Secondary** (optional): <archetype>

## Brand Personality
| Dimension | Score | Notes |
|-----------|-------|-------|
| Sincerity | X/5 | ... |
| Excitement | X/5 | ... |
| Competence | X/5 | ... |
| Sophistication | X/5 | ... |
| Ruggedness | X/5 | ... |

**Synthesis**: <2–3 sentences>

## Tone of Voice
### Attributes
1. **<Attribute>** — <definition>
   - We are: ...
   - We are not: ...

### Voice Sliders
| Slider | Position (1–5) |
|--------|----------------|
| Formal ←→ Casual | X |
| ... | X |

### Sample Rewrites
| Generic | Brand voice |
|---------|-------------|
| "Your password was incorrect." | "<rewrite>" |
| "Error 404." | "<rewrite>" |

## Design Direction
<paragraph>

## Logo Concepts
### Concept 1: <name>
<description>

## Brand Story
<200–300 words>

## Visual Identity Summary
### Typography
- Headings: <font>
- Body: <font>
- Numeric: <font>

### Illustration Style
...

### Photography Style
...

### Motion Style
...

### UI Personality
...
```

---

## Quality Checklist

- [ ] Mission, vision, and values are each one sentence (values may have one-sentence definitions).
- [ ] Brand archetype is chosen with justification.
- [ ] Personality is scored on all 5 Aaker dimensions.
- [ ] Voice has 3 attributes, each with "we are / we are not" descriptors.
- [ ] Voice sliders are filled in for all 6 dimensions.
- [ ] At least 3 sample rewrites are provided.
- [ ] Design direction is specific enough to inform color and UI choices.
- [ ] At least 2 logo concepts are described.
- [ ] Brand story is 200–300 words.
- [ ] Visual identity summary covers typography, illustration, photography, motion, and UI personality.

---

## Integration Notes

- `Naming.md` uses the archetype, personality, and voice to generate name candidates.
- `Copywriting.md` uses the voice attributes and sliders to draft microcopy.
- `Color-Palette.md` uses the design direction and personality scores to generate palettes.
- `UI-Planning.md` uses the design direction to inform wireframes and motion.

---

## Changelog

- **1.0.0** — Initial release.
