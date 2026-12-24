---
name: clarity-conversion-map-contract
description: "Interpret Microsoft Clarity e-commerce conversion maps and clicked-area outcome associations using exact displayed definitions, separate revenue denominators and guardrails against causal claims."
---

# E-commerce conversion map evidence

## Workflow

1. Confirm the project and feature support conversion maps for the specific e-commerce context. Save actual map definition, selected area, filter set, device, time window and reporting grain from approved aggregate summaries.
2. Record each displayed conversion or purchase metric exactly. Verify denominator from the actual screen/documentation; do not invent purchase event rules, revenue attribution, unique buyers, assisted conversion windows or support for arbitrary sites.
3. Compare selected areas only where audience and period align. Areas may overlap, and purchasers may interact with multiple elements. Do not sum area conversion metrics as site revenue or interpret associations as treatment effects.
4. Consider selection bias: returning shoppers may select size guides, while high-intent shoppers click cart. Verify price, stock, channel mix and tracking quality using authorized aggregate business data separately.
5. Propose a controlled CRO experiment with primary purchase/completion rate, refund/returns or error guardrails where applicable. Preserve privacy and no individual purchase details.

## Deliverable

Return clicked-area association ledger, displayed metric meaning and denominator, overlap/attribution caveats, competing explanations, prioritized test and guardrail. No monetary guarantee.

## Worked fictional example

Fictional conversion map shows selected size-guide area has displayed purchase-associated rate 8%, gallery 4%. These are observational associations under a defined surface; customers may click both and already differ in intent. Do not claim replacing gallery with size guide doubles sales. Test a clearer size guide and verify a separate matched purchase KPI.

## Official references

- [Microsoft Learn: Conversion](https://learn.microsoft.com/en-us/clarity/heatmaps/conversion-maps)
- [Microsoft Learn: Heatmaps](https://learn.microsoft.com/en-us/clarity/heatmaps-overview)
- [Microsoft Learn: Dashboard](https://learn.microsoft.com/en-us/clarity/insights/dashboard-features)

## Data and action boundaries

Use only fictional, non-identifying aggregate evidence prepared by an authorized project owner; minimize and sanitize inputs. Never access or process real session recordings, private screenshots, raw DOM/replay, personal data, user identifiers, credentials or private URLs. Do not scrape, profile people, join user histories, send data to unapproved recipients, or change live tracking, marketing, settings or experiments. Host prompts/files may be processed under its own policies; external tool use, provider terms, permission and consent must be separately verified. Do not promise offline execution or any current Automations.app Clarity connection. These are independent instruction-only analysis workflows with no connector or network program. Respect [Clarity terms](https://clarity.microsoft.com/terms) and current applicable privacy requirements.
