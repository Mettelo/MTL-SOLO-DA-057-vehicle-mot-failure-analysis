# Business Case Study — Vehicle MOT Failure Analysis

## Simulated commission
Service operations manager at a fictional vehicle maintenance business.

A maintenance provider wants to improve its pre-inspection advisory checklist. It needs evidence about recurring recorded failure reasons, not a generic national safety dashboard or predictions of individual vehicle condition.

**Problem:** Use one official year of anonymised MOT results and failure item records to identify frequent failure categories within a bounded vehicle cohort.

**Sponsor decision:** Prioritise three recorded failure categories for preventive-maintenance checklist investigation, not individual roadworthiness assessments.

## How the finished work will be used
The sponsor needs evidence to decide, not a generic dashboard, model or prototype demonstration. The project must produce 2025 results and failure-items extracts, one bounded cohort (up to 50,000 selected test ids), one comparison segment when supported. if no documented shared key, report failure items only, not test rates. The reviewer should be able to trace a reported figure or recommendation to an artefact and specific observed data. The case is fictional; the source data is separately identified as public or synthetic by its provider.

## Stakeholder needs and decision boundaries
| Stakeholder (simulated role) | Need | Evidence / guardrail |
|---|---|---|
| Primary user | Clear answer to commissioned problem | D3 outputs and K1–K4 with units, scope and denominators |
| Delivery practitioner (solo participant) | Manageable reproducible workflow | D1–D2 frozen inputs, model/data/code and documented choices |
| Operational sponsor | Actionable evidence and uncertainty | D5 recommendation, one next step and one condition preventing roll-out |
| Mettelo reviewer | Verify quality without relying on screenshots | D4 executed tests and D6 final-commit evidence index |

## Scenario / interpretation example
10 failed tests, category A present in 4 distinct tests through 6 failure item records: item frequency=6, test share=40%. A test with multiple categories is counted once in each group.

Illustrative values are not findings and must not enter production data or final results. Use the existing source dataset for analysis; lightweight test fixtures are permitted only to test logic and must be labelled.

## Scope and limits
2025 results and failure-items extracts, one bounded cohort (up to 50,000 selected test IDs), one comparison segment when supported. If no documented shared key, report failure items only, not test rates.

No prediction of individual roadworthiness, mechanical diagnosis or crash-risk assessment. Large national files remain local; do not commit raw archives.

No invented client value, financial benefits, deployed impact or business testimonials. State what remains unknown and what evidence would be needed next.