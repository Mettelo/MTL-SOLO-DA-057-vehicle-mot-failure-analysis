# MTL-IND-DA-007 — Vehicle MOT Failure Analysis

**Mettelo Individual Project** | Data Analytics | Beginner–Intermediate | 7–10 days | 1 participant

## Challenge
A maintenance provider wants to improve its pre-inspection advisory checklist. It needs evidence about recurring recorded failure reasons, not a generic national safety dashboard or predictions of individual vehicle condition.

Use one official year of anonymised MOT results and failure item records to identify frequent failure categories within a bounded vehicle cohort.

## Business decision
Which three inspection-failure categories should the service manager investigate for preventive checklist improvements?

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

## Core deliverables
- Reproducible SQL/Python analysis and join-quality summary.
- Failure-category ranking with denominators and 3–4 visuals.
- Short operational recommendation memo.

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
- [Individual contribution standard](CONTRIBUTIONS.md)
- [Submission guide](submission/SUBMISSION_GUIDE.md)
- [Final submission template](submission/FINAL_SUBMISSION.md)

## Individual submission
This repository is the challenge specification. Create your own delivery repository named `MTL-IND-DA-007-<your-handle>` (or equivalent), invite your designated Mettelo reviewer, follow the repository structure, complete the final submission template, tag `v1.0-mettelo-submission`, and submit its URL. Work independently and declare external or AI-assisted contributions. Do not submit credentials or large raw files.

## Scope boundary
No prediction of individual roadworthiness, mechanical diagnosis or crash-risk assessment. Large national files remain local; do not commit raw archives.

---
**Mettelo — Built for What’s Next**
