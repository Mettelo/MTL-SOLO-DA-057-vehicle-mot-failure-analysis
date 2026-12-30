# Project Brief — MTL-IND-DA-007

## 1. Business context
A maintenance provider wants to improve its pre-inspection advisory checklist. It needs evidence about recurring recorded failure reasons, not a generic national safety dashboard or predictions of individual vehicle condition.

## 2. Problem statement
Use one official year of anonymised MOT results and failure item records to identify frequent failure categories within a bounded vehicle cohort.

## 3. Primary user and decision
Service operations manager at a fictional vehicle maintenance business.

Which three inspection-failure categories should the service manager investigate for preventive checklist improvements?

## 4. Data scope and grain
DVSA Anonymised MOT test results and failure item extracts (2025) — [source](https://open.data.dvsa.gov.uk/mot-anonymised/index.html).

Download testing data results extracts (2025) and testing data failure item extracts (2025) ZIPs from the DVSA page. Read documentation/data definitions. Use chunked CSV reading / DuckDB to select a fixed manageable cohort, e.g. one month if dates permit or deterministic subset of up to 50,000 test IDs; filter failure items to those IDs. If a documented shared identifier cannot be confirmed, use failure items alone and report item counts, not test-level rates.

Test ID and date, outcome/result code, make/model, failure item identifier/description or code, severity if available; inspect actual schema and official code definitions. One test may have multiple failure items; count distinct tests separately from item records.

## 5. Required work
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

## 6. Technology and delivery constraints
Python/pandas or DuckDB SQL, notebook, Power BI/Excel optional. Use free/local tooling for the core. Record versions and local setup instructions, keep raw inputs unchanged, make configuration portable and limit data to the specified scope. Explain any deviations before interpreting results.

## 7. Out of scope
No prediction of individual roadworthiness, mechanical diagnosis or crash-risk assessment. Large national files remain local; do not commit raw archives.

## 8. Definition of success
- Join cardinality checked and distinct tests not confused with failure item counts.
- Cohort, period, reason grouping and code definitions recorded.
- Sample sizes/denominators visible; missing/unknown data explicitly handled.
- Three review priorities supported by output figures and scope limitations.
A new reviewer can follow your instructions to obtain the same permitted data/subset, reproduce the evidence and understand its relevance to the decision. See [acceptance criteria](ACCEPTANCE_CRITERIA.md).

## 9. Suggested timeline
Days 1–2: source and discovery; days 3–5: implementation; days 6–8: validation and analysis; remaining time: documentation and submission. Keep total effort within 7–10 days.
