# Vehicle MOT Failure Analysis

**MTL-SOLO-DA-057 · Mettelo Solo Project · Data Analytics · Beginner–Intermediate · 7–10 days · One participant**

## 1. What you are building

A maintenance provider wants to improve its pre-inspection advisory checklist. It needs evidence about recurring recorded failure reasons, not a generic national safety dashboard or predictions of individual vehicle condition.

Your task: **Use one official year of anonymised MOT results and failure item records to identify frequent failure categories within a bounded vehicle cohort.**

**Who needs your work?** Service operations manager at a fictional vehicle maintenance business. At the end, your evidence should help them answer: Which three inspection-failure categories should the service manager investigate for preventive checklist improvements?

This is a bounded, simulated professional assignment using published data. You are not expected to build a production system, and you do not need a team or a paid service.

## 2. Start here: get the data

**Download first:** [Data download and access guide](data/DOWNLOAD_GUIDE.md) — direct file links, alternate publisher routes, exact file choices, large-file handling and first data check.

- [2025 MOT test result ZIP](https://edh-dvsa-data-gov-uk-files-prod.s3.eu-west-1.amazonaws.com/dft_test_result_extracts_2025.zip)
- [2025 MOT failure item ZIP](https://edh-dvsa-data-gov-uk-files-prod.s3.eu-west-1.amazonaws.com/dft_test_item_extracts_2025.zip)



**Dataset:** [DVSA Anonymised MOT test results and failure item extracts (2025)](https://open.data.dvsa.gov.uk/mot-anonymised/index.html).

1. Go to the [DVSA anonymised MOT data portal](https://open.data.dvsa.gov.uk/mot-anonymised/index.html). Read the results and test-item documentation before downloading.
2. Select the 2025 [test results ZIP](https://edh-dvsa-data-gov-uk-files-prod.s3.eu-west-1.amazonaws.com/dft_test_result_extracts_2025.zip) and [test item ZIP](https://edh-dvsa-data-gov-uk-files-prod.s3.eu-west-1.amazonaws.com/dft_test_item_extracts_2025.zip).
3. Inspect archive members and actual field names. Select a documented date range or reproducible cohort of up to 50,000 distinct test IDs; filter item data to those IDs. Verify the shared key and failure outcome coding before joining. Use streamed/chunked extraction for large files.

**What to look for:** Test ID and date, outcome/result code, make/model, failure item identifier/description or code, severity if available; inspect actual schema and official code definitions. One test may have multiple failure items; count distinct tests separately from item records.

**Data scope:** 2025 results and failure-items extracts, one bounded cohort (up to 50,000 selected test IDs), one comparison segment when supported. If no documented shared key, report failure items only, not test rates.

**Licence and attribution:** UK Open Government Licence; DVSA attribution and OGL link https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/; do not attempt re-identification. Record the exact file, version, acquisition date, licence, hash where applicable and original source in your source manifest. Keep raw files locally; do not automatically publish them. See the [data guide](data/README.md) and [source register](data/SOURCE_REGISTER.md).

## 3. Questions your work must answer

1. What are the three most common failure categories in the selected cohort?
2. How many distinct failed tests contain each category, versus the number of individual failure items?
3. Does the pattern differ across one supported segment (e.g. vehicle age group), and what should be investigated next?

These questions guide the analysis or build; the final recommendation should answer each with measured evidence, not assumed results.

## 4. How to complete the project

| Stage | What to do |
|---|---|
| 1. Design the cohort | Choose a date range or bounded sample and read the data dictionary. Define failed-test outcome, item categories and grouping. |
| 2. Clean and join | Check test key uniqueness and match rate; use only verified common keys and preserve unlinked/unknown items in quality reporting. |
| 3. Analyse | Compute item frequency and, where valid, distinct test share per category. Compare a single segment with adequate counts (at least 30 observations per reported group). |
| 4. Check and visualise | Reconcile totals, inspect five source cases, plot top categories with clear counts/denominators. Report join quality and exclusions. |
| 5. Recommend | Explain three areas that deserve inspection or investigation, without giving mechanical safety advice or declaring causes. |

**First checkpoint:** You can inspect both source schemas, identify the actual join key (or document that it is not verifiable), and count a small cohort.

**Tools:** SQL/DuckDB or Python/pandas; use a local disk and memory-conscious ingestion. A spreadsheet is optional for the final charts, not for loading full national archives. If you are new to the tools, start with the [guided walkthrough](project/GETTING_STARTED.md), which includes setup, checkpoints and troubleshooting. Learn the relevant concepts using [DuckDB CSV import](https://duckdb.org/docs/stable/data/csv/overview.html) · [Pandas merge guide](https://pandas.pydata.org/docs/user_guide/merging.html).

## 5. What you must submit

- **D1:** `data/metadata/SOURCE_MANIFEST.md`, `docs/01-discovery/requirements.md` — source definitions, sampling and inclusion/exclusion policy.
- **D2:** `analysis/mot_failure.sql` or notebook — repeatable cohort, joins, cleaning and group calculation.
- **D3:** `outputs/failure_summary.csv`, `outputs/join_quality.csv` and labelled charts — actual counts/rates and quality evidence.
- **D4:** `docs/03-validation/test_results.csv` and independent checks — T1–T5, five manual spot checks and reconciliation.
- **D5:** `docs/04-handover/recommendation.md` — three category priorities with counts/rates, limits and proposed investigations.
- **D6:** `submission/FINAL_SUBMISSION.md` and `CONTRIBUTIONS.md` — final commit/tag, evidence links, run instructions and assistance disclosure.

The [deliverables guide](project/DELIVERABLES.md) specifies the contents and evidence required for each deliverable. An editable report or runnable code is required where specified; screenshots alone are not enough.

## 6. How you know you have finished

- Join cardinality checked and distinct tests not confused with failure item counts.
- Cohort, period, reason grouping and code definitions recorded.
- Sample sizes/denominators visible; missing/unknown data explicitly handled.
- Three review priorities supported by output figures and scope limitations.
- All five specified validation tests have recorded results (pass, fail or blocked with evidence).
- All required metrics have measured values and denominators, and the recommendation follows the evidence.
- Another person can reproduce the work from your instructions.

**Metrics to report:** Item frequency; Affected test share; Link completeness; Review evidence. See [success metrics and targets](project/SUCCESS_METRICS.md) for exact formulas and proposed decision thresholds. A model that misses a proposed target can still be a good submission if evidence is honest and the decision is justified; do not invent results.

**Illustrative example (not actual data):** 10 failed tests, category A present in 4 distinct tests through 6 failure item records: item frequency=6, test share=40%. A test with multiple categories is counted once in each group.

## 7. Where to find the detailed instructions

| Read when | Document |
|---|---|
| Before you begin | [Guided walkthrough](project/GETTING_STARTED.md) • [Business case study](project/BUSINESS_CONTEXT.md) |
| Planning your work | [Project brief](project/PROJECT_BRIEF.md) • [Requirements and traceability](project/REQUIREMENTS_TRACEABILITY.md) • [Repository structure](project/REPOSITORY_STRUCTURE.md) |
| Building | [Local build guide](project/LOCAL_BUILD_GUIDE.md) • [Deliverables](project/DELIVERABLES.md) |
| Testing your work | [Success metrics](project/SUCCESS_METRICS.md) • [Acceptance criteria](project/ACCEPTANCE_CRITERIA.md) |
| Before submitting | [Assessment rubric](project/ASSESSMENT_RUBRIC.md) • [Submission guide](submission/SUBMISSION_GUIDE.md) |

## 8. Submit your own work

This is the master challenge repository. Create your own delivery repository named `MTL-SOLO-DA-057-<your-handle>` (or equivalent), follow the repository structure, invite your designated Mettelo reviewer, complete the [final submission template](submission/FINAL_SUBMISSION.md), tag `v1.0-mettelo-submission` and submit its URL. Follow the [solo contribution standard](CONTRIBUTIONS.md); declare assistance and do not commit credentials, environments or large raw files.

**Scope boundary:** No prediction of individual roadworthiness, mechanical diagnosis or crash-risk assessment. Large national files remain local; do not commit raw archives.

---
**Mettelo — Built for What’s Next**
