---
name: clarity-performance-friction-triage
description: "Combine aggregate Clarity performance widget metrics with interaction friction, page context and independent measurement to prioritize loading, responsiveness or layout-stability hypotheses."
---

# Performance and behavioral friction

## Workflow

1. Identify exact Clarity performance measures and their aggregation/window, device, route and browser context. If reporting LCP, INP or CLS, preserve units and documented percentile/statistic rather than averaging samples. Do not conflate score with milliseconds.
2. Match friction flag scope and performance cohort. Separate affected-session rates, raw clicks and performance distribution; an aggregate association is not individualized linkage or causation.
3. Consider alternative mechanisms: slow response, large imagery, main-thread work, shifting layout, consent banner, navigation or changed traffic conditions. Use public synthetic performance tests supplied by user or separately authorized; do not fetch private URLs or real device histories.
4. Rank by impact on real task (submission, search, purchase) and reproducibility. A single score improvement cannot establish a user benefit; require independent task outcome and guardrails.
5. Recommend one precise technical investigation or reversible UI mitigation, its expected evidence, and a matched follow-up window. No code modification or provider calls through this skill.

## Deliverable

Return performance metric contract, compatible friction evidence, alternative hypotheses, one engineering/CRO handoff and test acceptance criteria. Explicitly mark provider vs independent measurements.

## Worked fictional example

Fictional mobile cohort shows higher measured interaction latency with 8% matched dead-click session incidence, desktop 2%. Device populations differ. A synthetic test finds sluggish product selector after tap; investigate event handling while measuring eligible selector completion and latency. Do not claim that reducing INP alone will recover purchases.

## Official references

- [Microsoft Learn: Performance](https://learn.microsoft.com/en-us/clarity/insights/performance-widget)
- [Microsoft Learn: Filters](https://learn.microsoft.com/en-us/clarity/clarity-filters)
- [Microsoft Learn: Semantic](https://learn.microsoft.com/en-us/clarity/insights/semantic-metrics)

## Data and action boundaries

Use only fictional, non-identifying aggregate evidence prepared by an authorized project owner; minimize and sanitize inputs. Never access or process real session recordings, private screenshots, raw DOM/replay, personal data, user identifiers, credentials or private URLs. Do not scrape, profile people, join user histories, send data to unapproved recipients, or change live tracking, marketing, settings or experiments. Host prompts/files may be processed under its own policies; external tool use, provider terms, permission and consent must be separately verified. Do not promise offline execution or any current Automations.app Clarity connection. These are independent instruction-only analysis workflows with no connector or network program. Respect [Clarity terms](https://clarity.microsoft.com/terms) and current applicable privacy requirements.
