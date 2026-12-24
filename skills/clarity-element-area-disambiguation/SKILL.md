---
name: clarity-element-area-disambiguation
description: "Interpret element-based Clarity click maps versus area maps for tap-target hierarchy, nonlink clicks, overlapping components and competing CTAs."
---

# Element vs area click evidence

## Workflow

1. Record map type, exact rendered page/variant and viewport, and actual numeric click distributions by element/area. Area selection may aggregate multiple child elements; do not combine overlapping selected areas as unique totals.
2. Map each visible aggregate target to its intended role using sanitized design structure: button, link, container, label, image, decorative or interactive item. Element association is not a coordinate map of exact user paths.
3. Compare intended action clicks with noninteractive area clicks; use raw clicks per matched page views only as event intensity, not unique CTR. If a nonlink gets many clicks, possibilities include an expected gesture, deceptive affordance, parent element, or instrumentation mismatch.
4. Verify UI geometry and hit targets using a synthetic test on an authorized test page or supplied nonprivate design. Dynamic sections and third-party frame coverage may be limited; no raw session evidence.
5. Suggest a design revision that aligns visible affordance with actual behavior, and verify with task completion plus error/friction guardrails.

## Deliverable

Return area/element attribution table, overlaps/unknowns, expected action, observed clue, possible structural explanation and reproducible test. Keep map scope and units visible.

## Worked fictional example

Fictional product card shows parent area 150 clicks; image child 65, CTA child 50. Do not total 265: parent area may include children. If image visually resembles a link but has no action, inspect a synthetic preview and clarify the affordance; compare purchase or detail-page completion under matched conditions.

## Official references

- [Microsoft Learn: Click](https://learn.microsoft.com/en-us/clarity/heatmaps/click-maps)
- [Microsoft Learn: Area](https://learn.microsoft.com/en-us/clarity/heatmaps/area-maps)
- [Microsoft Learn: Heatmaps](https://learn.microsoft.com/en-us/clarity/heatmaps-overview)
- [Microsoft Learn: Features](https://learn.microsoft.com/en-us/clarity/heatmaps-features)

## Data and action boundaries

Use only fictional, non-identifying aggregate evidence prepared by an authorized project owner; minimize and sanitize inputs. Never access or process real session recordings, private screenshots, raw DOM/replay, personal data, user identifiers, credentials or private URLs. Do not scrape, profile people, join user histories, send data to unapproved recipients, or change live tracking, marketing, settings or experiments. Host prompts/files may be processed under its own policies; external tool use, provider terms, permission and consent must be separately verified. Do not promise offline execution or any current Automations.app Clarity connection. These are independent instruction-only analysis workflows with no connector or network program. Respect [Clarity terms](https://clarity.microsoft.com/terms) and current applicable privacy requirements.
