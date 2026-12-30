# Required Deliverables — D1–D6

## Mandatory data readiness gate (part of acquisition/discovery deliverable)

Before analysis, include the actual file name(s), source URL/edition, access date, byte size/hash, field mapping, five-row/cell inspection and scope/filter counts in `data/metadata/SOURCE_MANIFEST.md`. Demonstrate the approved source was opened and the required fields exist. Follow [download and access guide](../data/DOWNLOAD_GUIDE.md). If blocked, log the URL, problem and attempted equivalent route and obtain reviewer approval before using a different dataset. No screenshot-only deliverable or fabricated result.


Every output must have an executable or editable artefact where relevant, evidence of the result, date and status. Equivalent formats/paths are accepted only with an explicit mapping in the final evidence index. This is a solo assignment; do not add enterprise or team-sized requirements. No completed values in this master are claimed.

| ID | Required output and minimum contents | Requirement / gate |
|---|---|---|
| D1 | `data/metadata/SOURCE_MANIFEST.md`, `docs/01-discovery/requirements.md` — source definitions, sampling and inclusion/exclusion policy. | R1, AC1 |
| D2 | `analysis/mot_failure.sql` or notebook — repeatable cohort, joins, cleaning and group calculation. | R2–R3, AC2 |
| D3 | `outputs/failure_summary.csv`, `outputs/join_quality.csv` and labelled charts — actual counts/rates and quality evidence. | R3–R4, AC3 |
| D4 | `docs/03-validation/test_results.csv` and independent checks — T1–T5, five manual spot checks and reconciliation. | R4, AC4 |
| D5 | `docs/04-handover/recommendation.md` — three category priorities with counts/rates, limits and proposed investigations. | R5, AC5 |
| D6 | `submission/FINAL_SUBMISSION.md` and `CONTRIBUTIONS.md` — final commit/tag, all D/AC/T/K evidence, setup commands, reviewer access and assistance declaration. | AC6 |

## D1 — Discovery and source freeze
Before implementing, record the problem, R1–R5, decision, exact source/file/version, licence/credit, rights exceptions, scope, grain, data types, missing/suppressed rules, original SHA-256 and count/period, selected fields and predeclared metric or evaluation rules. Provide a source manifest and explain deviations. Do not use undocumented alternative data.

## D2 — Core implementation
`analysis/mot_failure.sql` or notebook — repeatable cohort, joins, cleaning and group calculation.

`outputs/failure_summary.csv`: cohort, failure_category, failure_item_count, distinct_failed_tests_with_category, eligible_failed_tests, share_pct, unmapped_flag; null for unsupported rate. `outputs/join_quality.csv`: input counts, unique keys, unmatched, excluded and accepted rows.

Document actual commands, exact dependency versions, configuration and critical implementation decisions. Keep raw data unchanged. The deliverable must work on normal local equipment and not require paid infrastructure. Include open/refresh instructions for reports.

## D3 — Measurable outputs
`outputs/failure_summary.csv`, `outputs/join_quality.csv` and labelled charts — actual counts/rates and quality evidence.

| Metric | Formula / interpretation | Success target or reporting obligation |
|---|---|---|
| K1 — Item frequency | Count qualifying failure-item records by official group. | Reconcile sum to included item count, including unknown group. |
| K2 — Affected test share | Distinct eligible failed tests with category / all eligible failed tests ×100. | Report only if verified join/outcome; proportions can sum >100%. |
| K3 — Link completeness | Qualifying item rows linked to eligible selected test IDs / item rows expected within cohort; explain denominator. | Report actual, all unlinked visible; never silently drop. |
| K4 — Review evidence | Rank by declared metric for all eligible groups. | Top 3 reproducible; 5 source cases audited. |

Every reported metric must include observed result, unit, scope, denominator where applicable, source/implementation evidence and target status. A screenshot without data lineage and a file with no observed output are insufficient.

## D4 — Validation
Execute T1–T5 in [acceptance criteria](ACCEPTANCE_CRITERIA.md). Use `docs/03-validation/test_results.csv`; fill actual observations, evidence path, status, defect and retest. Include the independent reconciliation specified by the project. Illustrative fixture: 10 failed tests, category A present in 4 distinct tests through 6 failure item records: item frequency=6, test share=40%. A test with multiple categories is counted once in each group.

## D5 — Sponsor handover
Provide a one-page recommendation (approximately 300–500 words) and runbook: 3 concrete findings with numbers/denominators or verified outputs, decision (Prioritise three recorded failure categories for preventive-maintenance checklist investigation, not individual roadworthiness assessments.), at least 2 next steps, at least 1 risk/unknown preventing a stronger claim, and actual target achievement/miss. If a target fails, recommend rework or retaining the existing process. Optional 3–5 minute walkthrough; not a prerequisite.

## D6 — Submission
Complete the final template with Git commit/tag, exact artefact paths, evidence for each D/AC/T/K identifier, cost, actual contribution and any external/AI assistance. Mettelo reviewer access required. No forced perfection or invented results.
