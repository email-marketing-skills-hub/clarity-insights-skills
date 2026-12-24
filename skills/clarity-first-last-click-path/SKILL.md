---
name: clarity-first-last-click-path
description: "Use authorized aggregate first-click and last-click distributions to diagnose navigation, exit and decision points without inventing session paths or person-level recordings."
---

# First and last click interpretation

## Workflow

1. Document what the first/last-click maps denote in the specific Clarity surface and filter context. Confirm the base: number of measured clicks, page views or sessions. Do not confuse first page entry with first on-page interaction.
2. List the top aggregate elements by each map under unchanged layout and viewport. Label intended action, navigational element, informational module or noninteractive control based on approved page structure evidence.
3. Identify plausible patterns: a high first-click share on support might suggest navigational mismatch; a high last-click share on checkout could be expected success or departure. A last click is not necessarily abandonment.
4. Compare against aggregate funnel/completion evidence from the same scope. Do not infer exact sequence, time, path or unique user movement from separate marginal distributions. Never join raw user histories.
5. Choose one hypothesis and a confirmatory aggregate check or human-controlled synthetic navigation test. If layout, action definition or session filtering differs, decline to construct a path.

## Deliverable

Return element role/first/last distribution table, base/coverage notes, plausible mechanisms and disconfirming evidence, next check, and a short stakeholder statement avoiding causal language.

## Worked fictional example

Fictional landing page: among 200 recorded first clicks, 70 are on pricing; among 180 recorded last clicks, 65 are on help. These counts do not describe 65 users who first chose pricing then abandoned. Compare a separate authorized count of help-page entries and completed signups under aligned filters; inspect the documented nav hierarchy with a fictional browser test.

## Official references

- [Microsoft Learn: Click](https://learn.microsoft.com/en-us/clarity/heatmaps/click-maps)
- [Microsoft Learn: Heatmaps](https://learn.microsoft.com/en-us/clarity/heatmaps-overview)
- [Microsoft Learn: Semantic](https://learn.microsoft.com/en-us/clarity/insights/semantic-metrics)

## Data and action boundaries

Use only fictional, non-identifying aggregate evidence prepared by an authorized project owner; minimize and sanitize inputs. Never access or process real session recordings, private screenshots, raw DOM/replay, personal data, user identifiers, credentials or private URLs. Do not scrape, profile people, join user histories, send data to unapproved recipients, or change live tracking, marketing, settings or experiments. Host prompts/files may be processed under its own policies; external tool use, provider terms, permission and consent must be separately verified. Do not promise offline execution or any current Automations.app Clarity connection. These are independent instruction-only analysis workflows with no connector or network program. Respect [Clarity terms](https://clarity.microsoft.com/terms) and current applicable privacy requirements.
