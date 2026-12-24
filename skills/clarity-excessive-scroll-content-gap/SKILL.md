---
name: clarity-excessive-scroll-content-gap
description: "Analyze excessive scrolling alongside scroll reach, content hierarchy and search/navigation signals to distinguish poor discovery, expected reading and layout anomalies."
---

# Excessive-scroll and content discovery gaps

## Workflow

1. Record exact excessive-scroll flag and metric grain, matched route/device/content length and window. Clarity uses a heuristic for above-expected vertical scrolling; do not equate it automatically with failure or accessibility problems.
2. Compare scroll reach at meaningful content anchors with the page purpose, not arbitrary percentages alone. Separate long article reading, shopping exploration, repeated reverse scrolling, and navigation search hypotheses; aggregate data may not distinguish them.
3. Check layout/version, sticky headers, content length changes, section order and possible interaction affordances using public or sanitized page structures. No recordings or private screenshots.
4. Use independent aggregate outcomes (content completion, category discovery, verified conversion if available) and performance/error summaries. Excessive scrolling with good outcomes may be intentional.
5. Propose a specific test: improve table of contents, surface filters, simplify section hierarchy, or correct navigation. Set a success measure that rewards the real task, plus reading/engagement guardrail.

## Deliverable

Return anchor-reach/flag ledger, cohort scope and competing interpretations, evidence gaps, one intervention brief and test outcomes. Avoid user-level inference.

## Worked fictional example

Fictional guide: 24% flagged excessive scrolling with 70% reach at the FAQ and 12% completion; a shorter page shows 10% flag and 9% completion. These are different pages and not directly comparable. Test an anchor menu within the same guide; measure successful FAQ discovery and content completion, not just fewer scroll flags.

## Official references

- [Microsoft Learn: Semantic](https://learn.microsoft.com/en-us/clarity/insights/semantic-metrics)
- [Microsoft Learn: Scroll](https://learn.microsoft.com/en-us/clarity/scroll-maps)
- [Microsoft Learn: Content](https://learn.microsoft.com/en-us/clarity/content-insights)
- [Microsoft Learn: Filters](https://learn.microsoft.com/en-us/clarity/clarity-filters)

## Data and action boundaries

Use only fictional, non-identifying aggregate evidence prepared by an authorized project owner; minimize and sanitize inputs. Never access or process real session recordings, private screenshots, raw DOM/replay, personal data, user identifiers, credentials or private URLs. Do not scrape, profile people, join user histories, send data to unapproved recipients, or change live tracking, marketing, settings or experiments. Host prompts/files may be processed under its own policies; external tool use, provider terms, permission and consent must be separately verified. Do not promise offline execution or any current Automations.app Clarity connection. These are independent instruction-only analysis workflows with no connector or network program. Respect [Clarity terms](https://clarity.microsoft.com/terms) and current applicable privacy requirements.
