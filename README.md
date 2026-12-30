# MTL-SOLO-DA-057 — Vehicle MOT Failure Analysis

**Mettelo Solo Project** | Data Analytics | Beginner–Intermediate | 7–10 days | 1 participant

## Challenge
A maintenance provider wants to improve its pre-inspection advisory checklist. It needs evidence about recurring recorded failure reasons, not a generic national safety dashboard or predictions of individual vehicle condition.

Use one official year of anonymised MOT results and failure item records to identify frequent failure categories within a bounded vehicle cohort.

## Business decision
Which three inspection-failure categories should the service manager investigate for preventive checklist improvements?

## Commissioned decision and success outcomes
Prioritise three recorded failure categories for preventive-maintenance checklist investigation, not individual roadworthiness assessments.

**Bounded delivery:** 2025 results and failure-items extracts, one bounded cohort (up to 50,000 selected test IDs), one comparison segment when supported. If no documented shared key, report failure items only, not test rates.

| Metric | Formula / interpretation | Success target or reporting obligation |
|---|---|---|
| K1 — Item frequency | Count qualifying failure-item records by official group. | Reconcile sum to included item count, including unknown group. |
| K2 — Affected test share | Distinct eligible failed tests with category / all eligible failed tests ×100. | Report only if verified join/outcome; proportions can sum >100%. |
| K3 — Link completeness | Qualifying item rows linked to eligible selected test IDs / item rows expected within cohort; explain denominator. | Report actual, all unlinked visible; never silently drop. |
| K4 — Review evidence | Rank by declared metric for all eligible groups. | Top 3 reproducible; 5 source cases audited. |

These are assignment-level evidence requirements and illustrative pilot targets, not promised performance. The success of the submission is shown by reproducible results, executed checks and a justified decision even if a prototype does not exceed its target.

## Core objectives
1. Profile the source fields, confirm the official link key and qualifying failure codes, choose cohort before analysis and document sampling and coverage.
2. Clean and aggregate failure items to documented reason groups; retain an unknown/unmapped group. Avoid counting advisories as failures unless official definitions support it.
3. Calculate failure-item counts and, where joined, proportion of failed tests with each reason (denominator = eligible failed tests, multiple categories possible). Record unlinked records and duplication tests.
4. Compare frequency for one supported segment (e.g. age band if registration year available or make group) only when sample sizes are adequate; distinguish prevalence from risk.
5. Produce 3–4 clear visualisations and a concise maintenance investigation checklist; do not infer causal relationships or issue individual safety advice.

## Official / published dataset
[DVSA Anonymised MOT test results and failure item extracts (2025)](https://open.data.dvsa.gov.uk/mot-anonymised/index.html)

UK Open Government Licence; DVSA attribution and OGL link https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/; do not attempt re-identification.

Raw data is sourced from the provider using the acquisition instructions, not bundled in this specification repo. Use the specified manageable subset. Source metadata must be captured before analysis.

## Required artefacts (D1–D6)
- **D1:** `data/metadata/SOURCE_MANIFEST.md`, `docs/01-discovery/requirements.md` — source definitions, sampling and inclusion/exclusion policy.
- **D2:** `analysis/mot_failure.sql` or notebook — repeatable cohort, joins, cleaning and group calculation.
- **D3:** `outputs/failure_summary.csv`, `outputs/join_quality.csv` and labelled charts — actual counts/rates and quality evidence.
- **D4:** `docs/03-validation/test_results.csv` and independent checks — T1–T5, five manual spot checks and reconciliation.
- **D5:** `docs/04-handover/recommendation.md` — three category priorities with counts/rates, limits and proposed investigations.
- **D6:** `submission/FINAL_SUBMISSION.md` and `CONTRIBUTIONS.md` — final commit/tag, all D/AC/T/K evidence, setup commands, reviewer access and assistance declaration.

See [deliverable evidence requirements](project/DELIVERABLES.md).

## Recommended stack
Python/pandas or DuckDB SQL, notebook, Power BI/Excel optional.

The core solution must be achievable without a required paid API, cloud subscription or production deployment. A local/free equivalent is acceptable. Timebox optional extensions; do not expand the scope.

## Start here
- [Business case study](project/BUSINESS_CONTEXT.md)
- [Project brief](project/PROJECT_BRIEF.md)
- [Required deliverables](project/DELIVERABLES.md)
- [Acceptance criteria](project/ACCEPTANCE_CRITERIA.md)
- [Repository structure](project/REPOSITORY_STRUCTURE.md)
- [Data acquisition and source licence](data/README.md)
- [Solo contribution standard](CONTRIBUTIONS.md)
- [Submission guide](submission/SUBMISSION_GUIDE.md)
- [Final submission template](submission/FINAL_SUBMISSION.md)

- [Requirements and traceability](project/REQUIREMENTS_TRACEABILITY.md)
- [Success metrics](project/SUCCESS_METRICS.md)
- [Assessment rubric](project/ASSESSMENT_RUBRIC.md)
- [Local build guide](project/LOCAL_BUILD_GUIDE.md)
- [Data source register](data/SOURCE_REGISTER.md)

## Repository identity

Catalogue ID: `MTL-SOLO-DA-057`. Intended canonical repository name: `MTL-SOLO-DA-057-vehicle-mot-failure-analysis`. Until the GitHub repository is renamed, its current URL remains valid.

## Solo submission
This repository is the challenge specification. Create your own delivery repository named `MTL-SOLO-DA-057-<your-handle>` (or equivalent), invite your designated Mettelo reviewer, follow the repository structure, complete the final submission template, tag `v1.0-mettelo-submission`, and submit its URL. Work independently and declare external or AI-assisted contributions. Do not submit credentials or large raw files.

## Scope boundary
No prediction of individual roadworthiness, mechanical diagnosis or crash-risk assessment. Large national files remain local; do not commit raw archives.

---
**Mettelo — Built for What’s Next**
