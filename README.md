# Clarity Insights Skills - Automations.app

![Clarity Insights heatmap and behavior analysis cover](assets/cover.png)

**If these skills help, [please give this repository a star ⭐](https://github.com/email-marketing-skills-hub/clarity-insights-skills).**

[Automations.app](https://automations.app/) · [MIT License](LICENSE)

17 advanced Microsoft Clarity (MSFT) Insights Agent Skills for behavioral metric contracts, heatmap confidence, click and scroll diagnosis, conversion maps, content and user intent, performance and script errors, funnel evidence, cohort mix, export limits, and consent-aware CRO decisions. Turn matched Clarity Insights and heatmap evidence into defensible usability, conversion and instrumentation decisions, with exact metric denominators, confidence checks, competing hypotheses and practical experiment handoffs.

This advanced pack complements [Microsoft Clarity Skills](https://github.com/email-marketing-skills-hub/microsoft-clarity-skills), which provides broader audit, mobile, recording-review-planning, accessibility and reporting workflows. Here the focus is specific behavior evidence contracts: first/last-click interpretation, overlapping flags, quick-back and scroll intent, area vs element maps, conversion maps, content/intent cohorts, release regressions, cohort mix shifts and export completeness.

Independent educational Agent Skills by Automations.app about Microsoft Clarity (MSFT). Not affiliated with, endorsed by or sponsored by Microsoft.

## Use

Clone or download. For Claude Code where supported:

```sh
git clone https://github.com/email-marketing-skills-hub/clarity-insights-skills.git
claude --plugin-dir ./clarity-insights-skills
```

Try `/clarity-insights-skills:clarity-cohort-mix-decomposition`. Other [Agent Skills](https://agentskills.io/specification)-compatible hosts can load individual folders using their host's instructions. These are Markdown instruction skills, not an API client, connector, MCP server, recording viewer, telemetry collector, or account automation.

Use fictional or authorized non-identifying aggregate summaries. No raw recordings, personal data, private screenshots, identifiers, credentials or private URLs. Host prompts/files may be processed under host policy; provider permission and consent remain separate from capability. No offline-processing promise and no claim that Automations.app currently provides a Clarity connector.

## Skills

| Skill | Use it for |
|---|---|
| [Behavior metric denominator contract](skills/clarity-insight-metric-contract/SKILL.md) | Reconcile Clarity insight counts, flagged-session incidence, page views, clicks and nonadditive metrics before presenting behavior analytics or comparing CRO indicators. |
| [Heatmap evidence confidence and sample gates](skills/clarity-heatmap-confidence/SKILL.md) | Assess whether an aggregate Clarity heatmap comparison is informative enough to motivate a design hypothesis; detect sparse evidence, crop/layout mismatches and cap/coverage limitations. |
| [First and last click interpretation](skills/clarity-first-last-click-path/SKILL.md) | Use authorized aggregate first-click and last-click distributions to diagnose navigation, exit and decision points without inventing session paths or person-level recordings. |
| [Quick-back and landing intent mismatch](skills/clarity-quick-back-intent-gap/SKILL.md) | Interpret Clarity quick-back signals by landing intent, referral/campaign context and page/navigation state; form testable content, performance or routing hypotheses. |
| [Excessive-scroll and content discovery gaps](skills/clarity-excessive-scroll-content-gap/SKILL.md) | Analyze excessive scrolling alongside scroll reach, content hierarchy and search/navigation signals to distinguish poor discovery, expected reading and layout anomalies. |
| [Overlapping friction signal triage](skills/clarity-overlapping-friction-signals/SKILL.md) | Combine aggregate rage clicks, dead clicks, quick backs, click-related errors and script errors without double-counting affected sessions or confusing event totals with incidence. |
| [Element vs area click evidence](skills/clarity-element-area-disambiguation/SKILL.md) | Interpret element-based Clarity click maps versus area maps for tap-target hierarchy, nonlink clicks, overlapping components and competing CTAs. |
| [Responsive fold and CTA opportunity](skills/clarity-fold-opportunity-contract/SKILL.md) | Evaluate CTA reach and content anchor placement across comparable responsive layouts without treating scroll percentage, average fold or click counts as unique visibility/conversion. |
| [E-commerce conversion map evidence](skills/clarity-conversion-map-contract/SKILL.md) | Interpret Microsoft Clarity e-commerce conversion maps and clicked-area outcome associations using exact displayed definitions, separate revenue denominators and guardrails against causal claims. |
| [Content Insights and article reading quality](skills/clarity-content-insight-depth/SKILL.md) | Interpret Clarity article/content reading metrics, headline abandonment and browsing patterns from aggregate Content Insights to improve educational or editorial pages. |
| [User intent category interpretation](skills/clarity-user-intent-cohort-review/SKILL.md) | Analyze Clarity user-intent categories and their relationship to web behavior and aggregate outcomes without profiling, labeling individuals or asserting inferred motivations. |
| [Performance and behavioral friction](skills/clarity-performance-friction-triage/SKILL.md) | Combine aggregate Clarity performance widget metrics with interaction friction, page context and independent measurement to prioritize loading, responsiveness or layout-stability hypotheses. |
| [Script error release regression review](skills/clarity-script-error-release-triage/SKILL.md) | Diagnose aggregate Clarity script-error and error-click trend changes around releases, browser versions and route changes without reading raw stack traces, recording content or private user data. |
| [Smart event and funnel evidence contract](skills/clarity-event-funnel-proof/SKILL.md) | Validate Clarity dashboard smart-event or funnel aggregates with exact event definitions, ordered progression, coverage and separate business outcome before proposing conversion changes. |
| [Cohort composition and Simpson effects](skills/clarity-cohort-mix-decomposition/SKILL.md) | Explain changes in aggregate Clarity behavior rates by separating within-cohort rates from changes in device, source or page-template composition using compatible numerator and denominator. |
| [Data Export API window, limits and completeness](skills/clarity-data-export-window-limit/SKILL.md) | Review an authorized sanitized Microsoft Clarity Data Export API result or plan a secure bounded aggregate export contract; diagnose UTC rolling windows, three-dimension limit, quotas, row cap and missing coverage. |
| [Consent and coverage discontinuity diagnosis](skills/clarity-consent-coverage-discontinuity/SKILL.md) | Identify whether a change in Clarity aggregate behavior trends plausibly reflects consent, masking, tracking or retention discontinuity rather than UX change; prescribe privacy-preserving measurement triage. |

## Try it

> My fictional dashboard shows a rise in rage-session incidence from 12.5% to 17%. Rates by device didn't change. Reconcile the weighted mix, bound overlap with dead-click flags, check CTA visibility evidence, and recommend one measurable CRO test.

See [the fictional evidence and decision walkthrough](examples/fictional-insight-decision.md).

## Technical and evidence limits

Microsoft documents the dashboard Data Export API as a rolling recent aggregate export (one to three days, UTC response), with up to three dimensions, ten requests per project per day and a 1,000-row nonpaginated limit. These constraints do not imply historical recordings, arbitrary report completeness or permission to redistribute data. Verify the exact current official source and account capabilities. Preserve unknowns, matched grain, consent changes and overlap. Never turn heuristic behaviors into individual labels or guarantees of revenue or conversion lift.

## Official references

- [Microsoft Learn: Semantic](https://learn.microsoft.com/en-us/clarity/insights/semantic-metrics)
- [Microsoft Learn: Filters](https://learn.microsoft.com/en-us/clarity/clarity-filters)
- [Microsoft Learn: Heatmaps](https://learn.microsoft.com/en-us/clarity/heatmaps-overview)
- [Microsoft Learn: Click](https://learn.microsoft.com/en-us/clarity/heatmaps/click-maps)
- [Microsoft Learn: Scroll](https://learn.microsoft.com/en-us/clarity/scroll-maps)
- [Microsoft Learn: Area](https://learn.microsoft.com/en-us/clarity/heatmaps/area-maps)
- [Microsoft Learn: Conversion](https://learn.microsoft.com/en-us/clarity/heatmaps/conversion-maps)
- [Microsoft Learn: Features](https://learn.microsoft.com/en-us/clarity/heatmaps-features)
- [Microsoft Learn: Content](https://learn.microsoft.com/en-us/clarity/content-insights)
- [Microsoft Learn: Intent](https://learn.microsoft.com/en-us/clarity/insights/user-intent-metrics)
- [Microsoft Learn: Performance](https://learn.microsoft.com/en-us/clarity/insights/performance-widget)
- [Microsoft Learn: Dashboard](https://learn.microsoft.com/en-us/clarity/insights/dashboard-features)
- [Microsoft Learn: Export](https://learn.microsoft.com/en-us/clarity/setup-and-installation/clarity-data-export-api)
- [Microsoft Learn: Masking](https://learn.microsoft.com/en-us/clarity/clarity-masking)
- [Microsoft Learn: Retention](https://learn.microsoft.com/en-us/clarity/setup-and-installation/data-retention)
- [Microsoft Learn: Faq](https://learn.microsoft.com/en-us/clarity/faq)
- [Microsoft Clarity terms](https://clarity.microsoft.com/terms)
