# Project Brief — MTL-SOLO-DA-057

## 1. Business context
A maintenance provider wants to improve its pre-inspection advisory checklist. It needs evidence about recurring recorded failure reasons, not a generic national safety dashboard or predictions of individual vehicle condition.

## 2. Problem statement
Use one official year of anonymised MOT results and failure item records to identify frequent failure categories within a bounded vehicle cohort.

## 3. Primary user and decision
Service operations manager at a fictional vehicle maintenance business.

Which three inspection-failure categories should the service manager investigate for preventive checklist improvements?

## 4. Commissioned scope and decision
Prioritise three recorded failure categories for preventive-maintenance checklist investigation, not individual roadworthiness assessments.

**Required boundary:** 2025 results and failure-items extracts, one bounded cohort (up to 50,000 selected test IDs), one comparison segment when supported. If no documented shared key, report failure items only, not test rates.

## 5. Data scope and grain
DVSA Anonymised MOT test results and failure item extracts (2025) — [source](https://open.data.dvsa.gov.uk/mot-anonymised/index.html).

Download testing data results extracts (2025) and testing data failure item extracts (2025) ZIPs from the DVSA page. Read documentation/data definitions. Use chunked CSV reading / DuckDB to select a fixed manageable cohort, e.g. one month if dates permit or deterministic subset of up to 50,000 test IDs; filter failure items to those IDs. If a documented shared identifier cannot be confirmed, use failure items alone and report item counts, not test-level rates.

Test ID and date, outcome/result code, make/model, failure item identifier/description or code, severity if available; inspect actual schema and official code definitions. One test may have multiple failure items; count distinct tests separately from item records.

## 6. Prioritised requirements (R1–R5, all MUST)
- R1 Freeze exact sources and official coding; choose cohort and eligibility before analysis; determine one-to-many test-item grain.
- R2 Join only confirmed keys; report unmatched items, duplicated test IDs, excess item rows, accepted/rejected ledger.
- R3 Map failure group codes using publisher definitions, preserve unknown; avoid treating advisories as failure outcomes.
- R4 Compute item frequency and distinct failed-test share where linked, with denominators and optional segment minimum sizes (≥30 eligible failed tests).
- R5 Provide three evidence-led review priorities and 3–4 visuals; audit five source-level cases independently.

## 7. Required work
### 1. Work package 1
Profile the source fields, confirm the official link key and qualifying failure codes, choose cohort before analysis and document sampling and coverage.

### 2. Work package 2
Clean and aggregate failure items to documented reason groups; retain an unknown/unmapped group. Avoid counting advisories as failures unless official definitions support it.

### 3. Work package 3
Calculate failure-item counts and, where joined, proportion of failed tests with each reason (denominator = eligible failed tests, multiple categories possible). Record unlinked records and duplication tests.

### 4. Work package 4
Compare frequency for one supported segment (e.g. age band if registration year available or make group) only when sample sizes are adequate; distinguish prevalence from risk.

### 5. Work package 5
Produce 3–4 clear visualisations and a concise maintenance investigation checklist; do not infer causal relationships or issue individual safety advice.

## 8. Technology and delivery constraints
Python/pandas or DuckDB SQL, notebook, Power BI/Excel optional. Use free/local tooling for the core. Record versions and local setup instructions, keep raw inputs unchanged, make configuration portable and limit data to the specified scope. Explain any deviations before interpreting results.

## 9. Out of scope
No prediction of individual roadworthiness, mechanical diagnosis or crash-risk assessment. Large national files remain local; do not commit raw archives.

## 10. Definition of success
- Join cardinality checked and distinct tests not confused with failure item counts.
- Cohort, period, reason grouping and code definitions recorded.
- Sample sizes/denominators visible; missing/unknown data explicitly handled.
- Three review priorities supported by output figures and scope limitations.
A new reviewer can follow your instructions to obtain the same permitted data/subset, reproduce the evidence and understand its relevance to the decision. See [acceptance criteria](ACCEPTANCE_CRITERIA.md).

## 11. Artefact / output contract
`outputs/failure_summary.csv`: cohort, failure_category, failure_item_count, distinct_failed_tests_with_category, eligible_failed_tests, share_pct, unmapped_flag; null for unsupported rate. `outputs/join_quality.csv`: input counts, unique keys, unmatched, excluded and accepted rows.

## 12. Decision metrics and assurance
| Metric | Formula / interpretation | Success target or reporting obligation |
|---|---|---|
| K1 — Item frequency | Count qualifying failure-item records by official group. | Reconcile sum to included item count, including unknown group. |
| K2 — Affected test share | Distinct eligible failed tests with category / all eligible failed tests ×100. | Report only if verified join/outcome; proportions can sum >100%. |
| K3 — Link completeness | Qualifying item rows linked to eligible selected test IDs / item rows expected within cohort; explain denominator. | Report actual, all unlinked visible; never silently drop. |
| K4 — Review evidence | Rank by declared metric for all eligible groups. | Top 3 reproducible; 5 source cases audited. |

Use NOT RUN, PASS, FAIL or BLOCKED. Acceptance gates must pass; model/pilot performance targets are evaluation hypotheses, not guaranteed results. A low score can still demonstrate excellent professional work if the evaluation is rigorous and recommendation is to retain baseline or rework. Never mark a check passed without observed evidence.

See [tests](ACCEPTANCE_CRITERIA.md), [rubric](ASSESSMENT_RUBRIC.md) and [traceability](REQUIREMENTS_TRACEABILITY.md).

## 13. Suggested timeline
Days 1–2: source and discovery; days 3–5: implementation; days 6–8: validation and analysis; remaining time: documentation and submission. Keep total effort within 7–10 days.
