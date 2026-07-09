---
skill_name: Output-Formatter
phase: 12.5
parent_skill: Idea-Architect
depends_on:
  - all prior skills
produces:
  - .idea-architect/output/spec.json
consumes:
  - all artifacts in .idea-architect/output/
invocation: "Invoke after the user confirms Phase 12. Produces the canonical machine-readable spec.json that downstream skills consume."
agent_compatibility: [universal]
version: 1.0.0
---

# Output Formatter

> Produce the canonical machine-readable `spec.json` that downstream Architecture, Code Generation, UI Generation, Testing, Documentation, and Deployment skills consume without re-doing discovery.

This skill owns the **output contract** of the Idea Architect pipeline. It runs after Phase 12 confirmation.

---

## Purpose

The Idea Architect pipeline produces ~14 Markdown artifacts and 1 JSON palette file. That's a lot for a downstream skill to parse. Worse, the Markdown is human-oriented prose — slow to parse, easy to misread.

`Output-Formatter.md` consolidates everything into a single, deterministic, machine-readable `spec.json`. Downstream skills read ONE file and have everything they need.

This contract is the **public API** of the Idea Architect pipeline. Breaking changes to `spec.json` require a major version bump.

---

## When to Invoke

- After the user confirms in Phase 12 (option 1: Approve and proceed).
- Before handing off to a downstream coding/UI/testing/deployment skill.

---

## Inputs

| Input | Source | Required? | Format |
|-------|--------|-----------|--------|
| All artifacts in `.idea-architect/output/` | All prior skills | yes | Markdown + JSON |

---

## Outputs

| Output | Format | Consumed by |
|--------|--------|-------------|
| `spec.json` | JSON (validates against schema below) | Downstream skills |

---

## Workflow

### Step 1 — Read all artifacts

Read every file in `.idea-architect/output/`:

- `brief.md`
- `audit.md`
- `brainstorm.md`
- `validation.md`
- `brand.md`
- `naming.md`
- `copywriting.md`
- `palette.md` + `palette.json`
- `ux-plan.md`
- `features.md`
- `architecture.md`
- `tech-stack.md`
- `roadmap.md`
- `consensus.md`
- `confirmation.md`

### Step 2 — Produce `spec.json`

Compile all artifacts into a single JSON document that follows the schema below.

### Step 3 — Validate

Validate `spec.json` against the schema. If any required field is missing or malformed, re-invoke the upstream skill that owns that field.

### Step 4 — Hand off

Write `spec.json` to `.idea-architect/output/spec.json`. Return a pointer to the file.

---

## The `spec.json` Schema

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Idea Architect Output Spec",
  "type": "object",
  "required": [
    "version",
    "generated_at",
    "idea",
    "brief",
    "audit_summary",
    "product_direction",
    "brand",
    "naming",
    "voice",
    "palette",
    "ux",
    "features",
    "architecture",
    "tech_stack",
    "roadmap",
    "consensus",
    "confirmation"
  ],
  "properties": {

    "version": {
      "type": "string",
      "description": "Schema version, e.g., 1.0.0"
    },

    "generated_at": {
      "type": "string",
      "format": "date-time"
    },

    "idea": {
      "type": "object",
      "required": ["original", "restated"],
      "properties": {
        "original": { "type": "string" },
        "restated": { "type": "string" }
      }
    },

    "brief": {
      "type": "object",
      "required": [
        "business_type",
        "primary_audience",
        "competitors",
        "target_market",
        "platform",
        "scale",
        "business_goals",
        "monetization",
        "unique_value_proposition",
        "risks",
        "assumptions"
      ],
      "properties": {
        "business_type": { "type": "string" },
        "primary_audience": { "type": "string" },
        "competitors": { "type": "array", "items": { "type": "string" } },
        "target_market": { "type": "string" },
        "platform": { "type": "string" },
        "scale": { "type": "string" },
        "business_goals": { "type": "string" },
        "monetization": { "type": "string" },
        "unique_value_proposition": { "type": "string" },
        "risks": { "type": "array", "items": { "type": "string" } },
        "assumptions": { "type": "array", "items": { "type": "string" } }
      }
    },

    "audit_summary": {
      "type": "object",
      "required": ["counts", "top_risks"],
      "properties": {
        "counts": {
          "type": "object",
          "properties": {
            "pass": { "type": "integer" },
            "risk": { "type": "integer" },
            "gap": { "type": "integer" },
            "not_applicable": { "type": "integer" }
          }
        },
        "top_risks": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "category": { "type": "string" },
              "status": { "type": "string" },
              "rationale": { "type": "string" },
              "actions": { "type": "array", "items": { "type": "string" } }
            }
          }
        }
      }
    },

    "product_direction": {
      "type": "object",
      "required": ["recommended", "alternatives"],
      "properties": {
        "recommended": {
          "type": "object",
          "properties": {
            "name": { "type": "string" },
            "one_liner": { "type": "string" },
            "scoring": { "type": "object" },
            "validation_verdict": { "type": "string" }
          }
        },
        "alternatives": { "type": "array" }
      }
    },

    "brand": {
      "type": "object",
      "required": ["mission", "vision", "values", "archetype", "personality", "voice", "design_direction"],
      "properties": {
        "mission": { "type": "string" },
        "vision": { "type": "string" },
        "values": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "name": { "type": "string" },
              "definition": { "type": "string" }
            }
          }
        },
        "archetype": { "type": "string" },
        "personality": { "type": "object" },
        "voice": {
          "type": "object",
          "properties": {
            "attributes": { "type": "array" },
            "sliders": { "type": "object" }
          }
        },
        "design_direction": { "type": "string" }
      }
    },

    "naming": {
      "type": "object",
      "required": ["recommended_product_name", "tagline", "domain_candidates"],
      "properties": {
        "recommended_product_name": { "type": "string" },
        "company_name": { "type": "string" },
        "tagline": { "type": "string" },
        "domain_candidates": { "type": "array", "items": { "type": "string" } },
        "all_candidates": { "type": "array" }
      }
    },

    "voice": {
      "type": "object",
      "description": "From copywriting.md",
      "properties": {
        "vocabulary": { "type": "array" },
        "patterns": { "type": "array" },
        "microcopy_rules": { "type": "array" },
        "onboarding_screens": { "type": "array" },
        "email_templates": { "type": "array" }
      }
    },

    "palette": {
      "type": "object",
      "description": "Mirrors palette.json structure",
      "properties": {
        "recommended": { "type": "string" },
        "palettes": { "type": "array" }
      }
    },

    "ux": {
      "type": "object",
      "required": ["personas", "journeys", "flows", "information_architecture", "screens", "motion"],
      "properties": {
        "personas": { "type": "array" },
        "journeys": { "type": "array" },
        "flows": { "type": "array" },
        "information_architecture": { "type": "object" },
        "navigation_model": { "type": "string" },
        "screens": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "name": { "type": "string" },
              "purpose": { "type": "string" },
              "wireframe_description": { "type": "string" },
              "states": { "type": "array" },
              "responsive": { "type": "object" }
            }
          }
        },
        "motion": {
          "type": "object",
          "properties": {
            "duration_tokens": { "type": "object" },
            "easing": { "type": "string" },
            "microinteractions": { "type": "array" },
            "reduced_motion_fallback": { "type": "string" }
          }
        }
      }
    },

    "features": {
      "type": "object",
      "required": ["core", "secondary", "stretch", "future", "premium", "ai", "automation", "admin", "analytics"],
      "properties": {
        "core": { "type": "array", "items": { "$ref": "#/$defs/feature" } },
        "secondary": { "type": "array", "items": { "$ref": "#/$defs/feature" } },
        "stretch": { "type": "array", "items": { "$ref": "#/$defs/feature" } },
        "future": { "type": "array", "items": { "$ref": "#/$defs/feature" } },
        "premium": { "type": "array", "items": { "$ref": "#/$defs/feature" } },
        "ai": { "type": "array", "items": { "$ref": "#/$defs/feature" } },
        "automation": { "type": "array", "items": { "$ref": "#/$defs/feature" } },
        "admin": { "type": "array", "items": { "$ref": "#/$defs/feature" } },
        "analytics": { "type": "array", "items": { "$ref": "#/$defs/feature" } }
      }
    },

    "architecture": {
      "type": "object",
      "required": ["style", "frontend", "backend", "database", "auth", "hosting", "api_design", "folder_structure", "security", "scaling"],
      "properties": {
        "style": { "type": "string" },
        "diagram_ascii": { "type": "string" },
        "frontend": { "type": "object" },
        "backend": { "type": "object" },
        "database": { "type": "object" },
        "auth": { "type": "object" },
        "hosting": { "type": "object" },
        "storage": { "type": "object" },
        "queues": { "type": "object" },
        "caching": { "type": "object" },
        "search": { "type": "object" },
        "testing": { "type": "object" },
        "monitoring": { "type": "object" },
        "iac": { "type": "object" },
        "api_design": { "type": "object" },
        "folder_structure": { "type": "string" },
        "validation": { "type": "object" },
        "security": { "type": "object" },
        "scaling": { "type": "object" }
      }
    },

    "tech_stack": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "layer": { "type": "string" },
          "choice": { "type": "string" },
          "version": { "type": "string" },
          "rationale": { "type": "string" },
          "alternatives": { "type": "array" },
          "cost_at_scale": { "type": "object" }
        }
      }
    },

    "roadmap": {
      "type": "object",
      "required": ["milestones", "critical_path", "parallelizable_work"],
      "properties": {
        "milestones": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "id": { "type": "string" },
              "name": { "type": "string" },
              "goal": { "type": "string" },
              "weeks": { "type": "string" },
              "epics": { "type": "array" }
            }
          }
        },
        "critical_path": { "type": "array", "items": { "type": "string" } },
        "parallelizable_work": { "type": "array", "items": { "type": "array", "items": { "type": "string" } } },
        "total_estimate_weeks": { "type": "number" }
      }
    },

    "consensus": {
      "type": "object",
      "required": ["strengths", "risks", "resolved_decisions", "unresolved_decisions", "action_items"],
      "properties": {
        "strengths": { "type": "array", "items": { "type": "string" } },
        "risks": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "risk": { "type": "string" },
              "severity": { "type": "string" },
              "mitigation": { "type": "string" }
            }
          }
        },
        "resolved_decisions": { "type": "array" },
        "unresolved_decisions": { "type": "array" },
        "action_items": { "type": "array", "items": { "type": "string" } },
        "minority_reports": { "type": "array" }
      }
    },

    "confirmation": {
      "type": "object",
      "required": ["user_choice", "downstream_skill"],
      "properties": {
        "user_choice": { "type": "string", "enum": ["approve", "revise", "save_exit"] },
        "downstream_skill": { "type": "string" },
        "revised_phases": { "type": "array", "items": { "type": "string" } }
      }
    }
  },

  "$defs": {
    "feature": {
      "type": "object",
      "required": ["name", "description", "tier", "mvp_priority", "complexity"],
      "properties": {
        "name": { "type": "string" },
        "description": { "type": "string" },
        "user_story": { "type": "string" },
        "tier": { "type": "string" },
        "mvp_priority": { "type": "string", "enum": ["P0", "P1", "P2", "P3"] },
        "complexity": { "type": "string", "enum": ["S", "M", "L", "XL"] },
        "dependencies": { "type": "array", "items": { "type": "string" } },
        "risks": { "type": "string" },
        "success_metric": { "type": "string" }
      }
    }
  }
}
```

---

## Decision Points

### DP-1: Is a required field missing from an upstream artifact?
- **Yes** → Re-invoke the upstream skill that owns that field. Do NOT fabricate data to fill the gap.

### DP-2: Is the schema too rigid for an unusual project?
- **Yes** → Use the `notes` field at the root of `spec.json` to capture the unusual aspects. Do NOT extend the schema without a major version bump.

### DP-3: Should `spec.json` include the full content of every artifact?
- **No** — `spec.json` is a **summary contract**. It includes the structured data downstream skills need to start work. Full prose stays in the Markdown artifacts. Downstream skills that need more detail can read the Markdown files.

---

## Output Format

A single file: `.idea-architect/output/spec.json`. The file MUST:

- Be valid JSON (parseable by any standard JSON parser).
- Validate against the schema above.
- Be deterministic — re-running the formatter with the same inputs produces the same output (modulo `generated_at`).
- Include a `$schema` field pointing to this skill's schema URL.

---

## Quality Checklist

- [ ] `spec.json` is valid JSON.
- [ ] All required top-level fields are present.
- [ ] All required sub-fields are present (per the schema).
- [ ] No field contains placeholder text like "TODO" or "TBD".
- [ ] `palette` section mirrors `palette.json` content.
- [ ] `roadmap` section includes critical path.
- [ ] `consensus` section includes both resolved and unresolved decisions.
- [ ] `confirmation` section reflects the user's actual Phase 12 choice.

---

## Integration Notes

### For downstream skills

Downstream skills (Code Generation, UI Generation, Testing, Documentation, Deployment) should:

1. Read `.idea-architect/output/spec.json` as their primary input.
2. Read individual Markdown artifacts only when they need more detail than the JSON provides.
3. Treat the JSON as the source of truth — never re-derive facts from the original user input.
4. Respect dependencies in the roadmap (don't execute Task B before Task A if A is a dependency).
5. Surface unresolved decisions from the consensus to the user if they become blocking.

### Versioning

The schema is versioned with the skill pack. Breaking changes to the schema require a major version bump of the entire Idea Architect pack (e.g., v1.x.x → v2.0.0).

Downstream skills should declare which schema version they support. Mismatched versions are a hard error.

---

## Changelog

- **1.0.0** — Initial release with full schema.
