---
name: clarity-heatmap-confidence
description: "Assess whether an aggregate Clarity heatmap comparison is informative enough to motivate a design hypothesis; detect sparse evidence, crop/layout mismatches and cap/coverage limitations."
---

# Heatmap evidence confidence and sample gates

## Workflow

1. Identify exact route/template, page version, device/viewport, date bounds, filters, observed page views, map type and UI/export timestamp. Compare like with like; never pool different layouts by color similarity.
2. Compare sample coverage and actual numeric measurements rather than only the red-to-blue overlay. A hotter color within a map does not prove a larger absolute click count than another map; compare the documented labels/values.
3. Note documented heatmap coverage limits and dynamic element/screenshot limitations. Treat incomplete or transformed screenshot geometry as a fidelity issue, not lack of interaction. Never assume third-party iframe content is represented.
4. Set an evidence gate proportionate to risk: small samples, schema changes, rare outcomes or large segment imbalances require more data or an independent check. Do not present a universal minimum sample threshold or confidence interval without a defined estimand and design.
5. Output a graded decision: useful descriptive clue, weak/insufficient, or incompatible comparison; suggest a low-risk confirmation method and explicit “do not change yet” condition.

## Deliverable

Return comparison contract, sample/coverage check, observed measurements, confidence grade with rationale, competing explanations, and next human aggregate check. Use only sanitized numeric summaries; no raw heatmap screenshots.

## Worked fictional example

Fictional map A shows 8 clicks on a banner from 40 page views; map B shows 80 from 500. The proportions of click events to page views differ (0.20 vs 0.16), but repeat clicks may occur and A is much smaller. Avoid declaring A superior. Ask for matched page versions, aggregate element-level numbers and corresponding outcome data.

## Official references

- [Microsoft Learn: Features](https://learn.microsoft.com/en-us/clarity/heatmaps-features)
- [Microsoft Learn: Heatmaps](https://learn.microsoft.com/en-us/clarity/heatmaps-overview)
- [Microsoft Learn: Filters](https://learn.microsoft.com/en-us/clarity/clarity-filters)

## Data and action boundaries

Use only fictional, non-identifying aggregate evidence prepared by an authorized project owner; minimize and sanitize inputs. Never access or process real session recordings, private screenshots, raw DOM/replay, personal data, user identifiers, credentials or private URLs. Do not scrape, profile people, join user histories, send data to unapproved recipients, or change live tracking, marketing, settings or experiments. Host prompts/files may be processed under its own policies; external tool use, provider terms, permission and consent must be separately verified. Do not promise offline execution or any current Automations.app Clarity connection. These are independent instruction-only analysis workflows with no connector or network program. Respect [Clarity terms](https://clarity.microsoft.com/terms) and current applicable privacy requirements.
