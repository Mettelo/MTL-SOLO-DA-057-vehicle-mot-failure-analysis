# Implementation and output contract

`analysis/mot_failure.sql` or notebook — repeatable cohort, joins, cleaning and group calculation.

`outputs/failure_summary.csv`: cohort, failure_category, failure_item_count, distinct_failed_tests_with_category, eligible_failed_tests, share_pct, unmapped_flag; null for unsupported rate. `outputs/join_quality.csv`: input counts, unique keys, unmatched, excluded and accepted rows.

Record exact runnable commands or report refresh instructions, tested versions, inputs, method, output lineage and any deviations. All paths refer to the participant's delivery repository.