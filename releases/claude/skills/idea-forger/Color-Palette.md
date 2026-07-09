---
skill_name: Color-Palette
phase: 5
parent_skill: Idea-Architect
depends_on:
  - Branding
produces:
  - .idea-architect/output/palette.json
  - .idea-architect/output/palette.md
consumes:
  - .idea-architect/output/brief.md
  - .idea-architect/output/brand.md
invocation: "Invoke after Branding.md produces the design direction. Generates 3+ complete color palettes with psychology, accessibility, light/dark, and semantic colors, then recommends the strongest."
agent_compatibility: [universal]
version: 1.0.0
---

# Color Palette

> Generate multiple complete color palettes — each with psychology, accessibility, light/dark themes, semantic colors, and state colors — then recommend the strongest.

This skill owns **Phase 5**. Color is the most-looked-at brand asset. A weak palette produces an unprofessional product; a strong palette is invisible in the best way.

---

## Purpose

A "color palette" in most tools means 5 hex values. That's not a palette — that's a starter kit. A production palette needs:

- **Psychology rationale** (why these colors evoke the right emotion)
- **Accessibility analysis** (WCAG AA/AAA contrast for every text/background combination)
- **Light theme tokens** (background, surface, text, border, etc.)
- **Dark theme tokens** (mirror of light, with adjusted contrast)
- **Semantic colors** (accent, warning, success, error, info)
- **Neutral ramp** (10 steps from white to black, not just gray)
- **Chart and graph colors** (categorical, sequential, diverging)
- **State colors** (hover, focus, active, disabled)

This skill produces 3+ complete palettes in this format, scores them, and recommends the strongest.

---

## When to Invoke

- After `Branding.md` (which produces the design direction).
- Before `UI-Planning.md` (which references palette tokens for states).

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
| `palette.json` | JSON (machine-readable) | Downstream code generation skills |
| `palette.md` | Markdown (human-readable) | UI-Planning, Confirmation |

---

## Workflow

### Step 1 — Generate 3+ palettes

For each palette, generate a complete token set. Use the brand archetype, personality, and design direction from `brand.md` to inform color choices.

#### Palette template

```markdown
## Palette N: <name>

### Concept
<1–2 sentences describing the visual mood and rationale>

### Psychology
- **Primary color**: <hex> — <emotion/association>
- **Accent color**: <hex> — <emotion/association>
- **Why this works for the brand**: <2–3 sentences linking to brand archetype and personality>

### Light Theme Tokens
| Token | Hex | Usage |
|-------|-----|-------|
| background.primary | #FFFFFF | Page background |
| background.secondary | #F8F9FA | Card background |
| background.tertiary | #F1F3F5 | Hover background |
| text.primary | #1A1B1E | Body text |
| text.secondary | #5C5F66 | Secondary text |
| text.tertiary | #868E96 | Tertiary / placeholder |
| border.subtle | #E9ECEF | Subtle borders |
| border.default | #DEE2E6 | Default borders |
| border.strong | #CED4DA | Strong borders |
| accent | <hex> | Brand accent |
| accent.hover | <darker hex> | Hover state |
| accent.active | <darker still> | Active state |
| accent.subtle | <tinted bg> | Subtle accent bg |
| warning | <hex> | Warnings |
| success | <hex> | Success |
| error | <hex> | Errors |
| info | <hex> | Informational |

### Dark Theme Tokens
(same structure, adjusted for dark mode)

### Neutral Ramp (10 steps)
| Step | Hex | Usage |
|------|-----|-------|
| 0 | #FFFFFF | White |
| 1 | #F8F9FA | ... |
| 2 | #F1F3F5 | ... |
| ... | ... | ... |
| 9 | #000000 | Black |

### Semantic Colors — Detailed
#### Accent
- Default: #...
- Hover: #...
- Active: #...
- Subtle (background): #...
- Strong (for emphasis): #...
- On-accent text color: #... (must hit 4.5:1 contrast)

#### Success
- Default: #... (green family)
- Subtle bg: #...
- On-success text: #...

#### Warning
- Default: #... (amber/orange family)
- Subtle bg: #...
- On-warning text: #...

#### Error
- Default: #... (red family)
- Subtle bg: #...
- On-error text: #...

### Chart Colors
#### Categorical (8 colors, distinguishable for colorblind users)
1. #...
2. #...
... (test with Okabe-Ito or similar colorblind-safe palette)

#### Sequential (for heatmaps, single-hue ramp)
- 5 stops from light to dark

#### Diverging (for centered data)
- 5 stops: extreme low → 0 → extreme high

### Accessibility Analysis
| Combination | Foreground | Background | Ratio | Pass AA? | Pass AAA? |
|-------------|-----------|------------|-------|----------|-----------|
| Body text on bg | text.primary | background.primary | X.X:1 | ✓/✗ | ✓/✗ |
| Secondary text on bg | text.secondary | background.primary | X.X:1 | ✓/✗ | ✓/✗ |
| Button text on accent | #FFFFFF | accent | X.X:1 | ✓/✗ | ✓/✗ |
| Link on bg | accent | background.primary | X.X:1 | ✓/✗ | ✓/✗ |
| ... | ... | ... | ... | ... | ... |

(Compute contrast ratios using the WCAG formula: `(L1 + 0.05) / (L2 + 0.05)` where L is relative luminance.)
```

### Step 2 — Score each palette

Score on these dimensions (1–5):

| Dimension | What it measures |
|-----------|------------------|
| Brand fit | How well it matches the brand archetype and personality |
| Accessibility | Do all key combinations pass WCAG AA? AAA? |
| Distinctiveness | Does it stand out from competitor palettes? |
| Light/dark coherence | Does the dark theme feel like a true sibling of light, not a different palette? |
| Chart color safety | Are categorical colors colorblind-safe? |
| Semantic clarity | Are success/warning/error instantly recognizable? |
| Cultural sensitivity | Do colors avoid negative associations in target markets? |
| Token completeness | Are all required tokens present? |

Compute weighted total (default: brand fit 0.20, accessibility 0.20, distinctiveness 0.10, light/dark 0.10, chart safety 0.10, semantic clarity 0.10, cultural 0.10, completeness 0.10).

### Step 3 — Recommend the strongest

Pick the highest-scoring palette. Write a one-paragraph justification citing the score breakdown and the brand rationale.

### Step 4 — Write `palette.json`

Produce a machine-readable JSON file with the recommended palette (and alternates). Schema:

```json
{
  "recommended": "palette-1",
  "palettes": [
    {
      "id": "palette-1",
      "name": "...",
      "concept": "...",
      "psychology": {
        "primary": "#...",
        "accent": "#...",
        "rationale": "..."
      },
      "light": {
        "background": { "primary": "#...", "secondary": "#...", "tertiary": "#..." },
        "text": { "primary": "#...", "secondary": "#...", "tertiary": "#..." },
        "border": { "subtle": "#...", "default": "#...", "strong": "#..." },
        "accent": { "default": "#...", "hover": "#...", "active": "#...", "subtle": "#...", "onAccent": "#..." },
        "semantic": {
          "success": { "default": "#...", "subtle": "#...", "onSuccess": "#..." },
          "warning": { "default": "#...", "subtle": "#...", "onWarning": "#..." },
          "error":   { "default": "#...", "subtle": "#...", "onError":   "#..." },
          "info":    { "default": "#...", "subtle": "#...", "onInfo":    "#..." }
        }
      },
      "dark": { "...same structure as light..." },
      "neutralRamp": ["#...", "#...", "..."],
      "chart": {
        "categorical": ["#...", "..."],
        "sequential":  ["#...", "..."],
        "diverging":   ["#...", "..."]
      },
      "accessibility": {
        "aaPass": true,
        "aaaPass": false,
        "notes": "..."
      },
      "score": 4.2
    }
  ]
}
```

### Step 5 — Write `palette.md`

Compile the human-readable version with all palettes, scoring table, recommendation, and accessibility matrix.

---

## Decision Points

### DP-1: A key combination fails WCAG AA
- **Yes** → Adjust the palette. AA is non-negotiable for any product that may have users with visual impairments (which is all products).
- **No** → Proceed.

### DP-2: The recommended palette's dark theme feels like a different palette
- **Yes** → Iterate. Dark mode is not just inverted colors; it requires adjusting hue, saturation, and contrast.
- **No** → Proceed.

### DP-3: Categorical chart colors are not colorblind-safe
- **Yes** → Use the Okabe-Ito palette as a starting point and adjust hues while maintaining distinguishability.
- **No** → Proceed.

### DP-4: A color has negative cultural associations in the target market
- **Yes** → Discard and replace. Examples: white in parts of Asia is associated with mourning; red in financial contexts in East Asia can mean "loss" rather than "gain".
- **No** → Proceed.

---

## Output Format

See Step 1's palette template for the structure of each palette in `palette.md`. The file must contain:

1. A scoring summary table at the top.
2. Full detail for each of the 3+ palettes.
3. The recommendation with justification.
4. The accessibility matrix for the recommended palette.
5. A pointer to `palette.json` for machine-readable consumption.

---

## Quality Checklist

- [ ] At least 3 complete palettes are generated.
- [ ] Each palette has light theme, dark theme, neutral ramp, semantic colors, chart colors.
- [ ] Accessibility matrix is computed for the recommended palette.
- [ ] All key combinations in the recommended palette pass WCAG AA.
- [ ] Chart categorical colors are colorblind-safe.
- [ ] `palette.json` is valid JSON and matches the schema.
- [ ] Recommendation cites the score and brand rationale.
- [ ] No color in the recommended palette has an unexamined cultural association.

---

## Integration Notes

- `UI-Planning.md` references palette tokens directly when describing states (hover, focus, error, etc.).
- Downstream code generation skills consume `palette.json` to produce Tailwind config, CSS variables, or design tokens.
- The Subagent-Orchestrator (Phase 10) includes an Accessibility Expert persona that re-examines the palette's contrast claims.

---

## Changelog

- **1.0.0** — Initial release.
