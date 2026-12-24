---
name: clarity-overlapping-friction-signals
description: "Combine aggregate rage clicks, dead clicks, quick backs, click-related errors and script errors without double-counting affected sessions or confusing event totals with incidence."
---

# Overlapping friction signal triage

## Workflow

1. List each signal with its documented definition, unit, session/page scope and reporting window. Separate raw events/counts from flags and conditions. Treat behavior signals as heuristics, not proven human motivation.
2. Verify common base before constructing a comparison. If overlap counts are unavailable, do not add rates or infer intersection. For two matched session flags A and B, union bounds are max(A,B) through min(total,A+B); intersection bounds are max(0,A+B-total) through min(A,B).
3. Compare temporal and route patterns with known change log or synthetic QA; do not assume rage and dead clicks identify the same defect. Click-associated errors and script errors can have different mechanisms and units.
4. Rank evidence based on repeated matched patterns, severity of affected task, independent corroboration and reversibility. Avoid unsupported “revenue lost” estimates.
5. Assign one focused reproducibility check per mechanism and outcome. Preserve unverified overlap as unknown; request only an authorized aggregate overlap report if available.

## Deliverable

Return signal matrix with exact metric units, bounds when mathematically valid, mutually compatible versus separate hypotheses, priority and confirmation plan. No individual sessions.

## Worked fictional example

Fictional 1,000 matched sessions: 80 flagged rage, 60 dead; their union could be 80 to 140 sessions (8–14%). Intersection could be 0 to 60. Saying 14% experienced both is incorrect. A separate aggregate 20 click-error events has a different grain; do not add it. Test an authorized synthetic interaction on one high-priority control.

## Official references

- [Microsoft Learn: Semantic](https://learn.microsoft.com/en-us/clarity/insights/semantic-metrics)
- [Microsoft Learn: Export](https://learn.microsoft.com/en-us/clarity/setup-and-installation/clarity-data-export-api)
- [Microsoft Learn: Dashboard](https://learn.microsoft.com/en-us/clarity/insights/dashboard-features)

## Data and action boundaries

Use only fictional, non-identifying aggregate evidence prepared by an authorized project owner; minimize and sanitize inputs. Never access or process real session recordings, private screenshots, raw DOM/replay, personal data, user identifiers, credentials or private URLs. Do not scrape, profile people, join user histories, send data to unapproved recipients, or change live tracking, marketing, settings or experiments. Host prompts/files may be processed under its own policies; external tool use, provider terms, permission and consent must be separately verified. Do not promise offline execution or any current Automations.app Clarity connection. These are independent instruction-only analysis workflows with no connector or network program. Respect [Clarity terms](https://clarity.microsoft.com/terms) and current applicable privacy requirements.
