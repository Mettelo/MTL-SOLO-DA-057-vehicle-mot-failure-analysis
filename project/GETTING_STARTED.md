# Getting started — Vehicle MOT Failure Analysis

This guide is designed for a participant who has completed a course or bootcamp and is starting their first independently delivered professional project. It provides a path, not a completed solution.

## Before you start

- Read the [main README](../README.md) and [business case](BUSINESS_CONTEXT.md).
- Basic prerequisites: familiarity with files, Git/GitHub, and the tools named below. It is fine to learn one unfamiliar tool during the assignment.
- Create your own delivery repository; preserve the specification and document the master commit you used. Keep data local and never publish secrets.
- SQL/DuckDB or Python/pandas; use a local disk and memory-conscious ingestion. A spreadsheet is optional for the final charts, not for loading full national archives.
- For Python work, create an isolated environment (`python -m venv .venv`); activate it on your OS, install the packages your chosen method requires and record tested versions in `requirements.txt` or equivalent. For GUI tools, record product/version and save an editable project file.
- Learning references: [DuckDB CSV import](https://duckdb.org/docs/stable/data/csv/overview.html) · [Pandas merge guide](https://pandas.pydata.org/docs/user_guide/merging.html).

## Milestone 1 — First working session (30–90 minutes, excluding large downloads/installation)

1. Go to the [DVSA anonymised MOT data portal](https://open.data.dvsa.gov.uk/mot-anonymised/index.html). Read the results and test-item documentation before downloading.
2. Select the 2025 [test results ZIP](https://edh-dvsa-data-gov-uk-files-prod.s3.eu-west-1.amazonaws.com/dft_test_result_extracts_2025.zip) and [test item ZIP](https://edh-dvsa-data-gov-uk-files-prod.s3.eu-west-1.amazonaws.com/dft_test_item_extracts_2025.zip).
3. Inspect archive members and actual field names. Select a documented date range or reproducible cohort of up to 50,000 distinct test IDs; filter item data to those IDs. Verify the shared key and failure outcome coding before joining. Use streamed/chunked extraction for large files.

1. Confirm your file can be opened (or queried) and inspect the first few rows or records.
2. Write down the field names, units, source date, data grain and apparent quality issues. Record source provenance in the [data source documentation](../data/README.md).
3. Confirm your first checkpoint: **You can inspect both source schemas, identify the actual join key (or document that it is not verifiable), and count a small cohort.** If this fails, resolve it before building.

## Milestone 2 — Decide the scope and success measures (day 1–2)

Write `docs/01-discovery/requirements.md` in your own repository. In plain language, record the decision, stakeholder, scope, inputs, outputs and how you will verify them.

- Decision: Prioritise three recorded failure categories for preventive-maintenance checklist investigation, not individual roadworthiness assessments.
- Bounded scope: 2025 results and failure-items extracts, one bounded cohort (up to 50,000 selected test IDs), one comparison segment when supported. If no documented shared key, report failure items only, not test rates.
- Required questions:
  - What are the three most common failure categories in the selected cohort?
  - How many distinct failed tests contain each category, versus the number of individual failure items?
  - Does the pattern differ across one supported segment (e.g. vehicle age group), and what should be investigated next?
- Record KPI definitions before analysis, using [success metrics](SUCCESS_METRICS.md). Freeze sample/split choices before scoring where applicable.

## Milestone 3 — Build and investigate (days 2–5, extend within timebox if needed)

### Step 1: Design the cohort
Choose a date range or bounded sample and read the data dictionary. Define failed-test outcome, item categories and grouping.

### Step 2: Clean and join
Check test key uniqueness and match rate; use only verified common keys and preserve unlinked/unknown items in quality reporting.

### Step 3: Analyse
Compute item frequency and, where valid, distinct test share per category. Compare a single segment with adequate counts (at least 30 observations per reported group).

Save reproducible code, queries or editable report files and intermediate evidence. Keep a short log of decisions and issues; don't copy an existing fully completed solution.

## Milestone 4 — Validate the result (days 5–7)

Reconcile totals, inspect five source cases, plot top categories with clear counts/denominators. Report join quality and exclusions.

Run and record these project-specific checks:

- **T1 One-to-many:** Fixture one failed test + two distinct items in same category. Expected: 2 item rows but 1 affected test.
- **T2 Code coverage:** Unmapped failure code / advisory fixture. Expected: Unknown retained; advisory excluded from failure metric unless source definition qualifies.
- **T3 Key validity:** Check result test IDs and unmatched item keys. Expected: No silent join inflation; fallback if relationship unproved.
- **T4 Reconcile:** Recalculate item totals and distinct test denominator separately. Expected: Exact match and exclusions logged.
- **T5 Segment/priority:** Verify five underlying cases, denominator eligibility and top 3 ranking. Expected: Agreement; suppressed small groups not ranked.

A failure is a finding, not something to hide. Record exact observations, remediation and retest or mark the check blocked with an explanation. Keep source facts, fixtures and assumptions visibly separate.

## Milestone 5 — Communicate and submit (final days)

Explain three areas that deserve inspection or investigation, without giving mechanical safety advice or declaring causes.

- D1: `data/metadata/SOURCE_MANIFEST.md`, `docs/01-discovery/requirements.md` — source definitions, sampling and inclusion/exclusion policy.
- D2: `analysis/mot_failure.sql` or notebook — repeatable cohort, joins, cleaning and group calculation.
- D3: `outputs/failure_summary.csv`, `outputs/join_quality.csv` and labelled charts — actual counts/rates and quality evidence.
- D4: `docs/03-validation/test_results.csv` and independent checks — T1–T5, five manual spot checks and reconciliation.
- D5: `docs/04-handover/recommendation.md` — three category priorities with counts/rates, limits and proposed investigations.
- D6: complete the final submission and contribution record, with reviewer access.

Re-run from your documented setup, confirm links open, and apply the [assessment rubric](ASSESSMENT_RUBRIC.md). Submit following the [submission guide](../submission/SUBMISSION_GUIDE.md).

## Common difficulties

Without a documented shared key and valid outcomes, analyse failure items only and do not report test-based rates. Multiple failures can belong to the same test, so distinct category shares may sum above 100%.

If a publisher changes a download, document the original link, observed change and approved alternative before continuing. The source links are provider pointers, not a guarantee that every environment can download or restore the data. Do not manufacture missing source records.

## Worked interpretation (illustrative, not project output)

10 failed tests, category A present in 4 distinct tests through 6 failure item records: item frequency=6, test share=40%. A test with multiple categories is counted once in each group.

Your submission should contain your own observed values and a clear decision based on them.
