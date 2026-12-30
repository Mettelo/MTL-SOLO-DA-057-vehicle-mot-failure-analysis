# Validation and assurance

Run all tests in [acceptance criteria](../../project/ACCEPTANCE_CRITERIA.md), complete `test_results.csv` with actual results, and attach independently calculated evidence. Record evaluator, timestamp, environment, defects and retests. Do not convert NOT RUN to PASS without proof.

| Test ID | Procedure | Expected observable result |
|---|---|---|
| T1 One-to-many | Fixture one failed test + two distinct items in same category. | 2 item rows but 1 affected test. |
| T2 Code coverage | Unmapped failure code / advisory fixture. | Unknown retained; advisory excluded from failure metric unless source definition qualifies. |
| T3 Key validity | Check result test IDs and unmatched item keys. | No silent join inflation; fallback if relationship unproved. |
| T4 Reconcile | Recalculate item totals and distinct test denominator separately. | Exact match and exclusions logged. |
| T5 Segment/priority | Verify five underlying cases, denominator eligibility and top 3 ranking. | Agreement; suppressed small groups not ranked. |

Report K1–K4 per [success metrics](../../project/SUCCESS_METRICS.md).