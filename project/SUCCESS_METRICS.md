# Success outcomes and measurement contract

**Business decision:** Prioritise three recorded failure categories for preventive-maintenance checklist investigation, not individual roadworthiness assessments.

**Tested scope:** 2025 results and failure-items extracts, one bounded cohort (up to 50,000 selected test IDs), one comparison segment when supported. If no documented shared key, report failure items only, not test rates.

| Metric | Formula / interpretation | Success target or reporting obligation |
|---|---|---|
| K1 — Item frequency | Count qualifying failure-item records by official group. | Reconcile sum to included item count, including unknown group. |
| K2 — Affected test share | Distinct eligible failed tests with category / all eligible failed tests ×100. | Report only if verified join/outcome; proportions can sum >100%. |
| K3 — Link completeness | Qualifying item rows linked to eligible selected test IDs / item rows expected within cohort; explain denominator. | Report actual, all unlinked visible; never silently drop. |
| K4 — Review evidence | Rank by declared metric for all eligible groups. | Top 3 reproducible; 5 source cases audited. |

## Worked calculation (illustrative only)
10 failed tests, category A present in 4 distinct tests through 6 failure item records: item frequency=6, test share=40%. A test with multiple categories is counted once in each group.

## Completion versus usefulness
Hard gates: source rights/provenance, required outputs, no fabricated results, test integrity, correct calculations, reproducibility and business recommendation. Proposed prototype performance targets (accuracy, coverage, forecast improvement) test a hypothesis; a miss requires a candid documented outcome, not a manipulated result. No claim of production performance or savings without measured evidence.

Record each K1–K4 in `outputs/metrics.csv` or equivalent with metric_id, scope, method, numerator, denominator, value, unit, target, status, evidence_path. Use blank/NA only where a ratio is undefined or a metric unsupported; state reason. Do not count unavailable data as zero.