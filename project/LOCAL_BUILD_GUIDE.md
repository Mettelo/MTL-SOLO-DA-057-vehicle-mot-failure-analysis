# Local build and reproducibility guide

## Recommended workflow
Download 2025 results and failure-item ZIPs from DVSA's official page. Use DuckDB CSV/chunked pandas to filter one fixed cohort and preserve key/code types. Map official definitions only; retain source/filtered row counts and run independent aggregate SQL. No need for national full-year dashboard.

## A practical two-week schedule
Day 1–2: verify source terms, record source freeze, profile and approve fixed scope. Day 3–5: implement R2–R3 and verify core artefact. Day 6–8: evaluate/validate T1–T5, reconcile K1–K4; remaining days: fix critical defects, clean rerun and complete sponsor recommendation. No new infrastructure requirements.

## Participant run contract
Record OS, local hardware where relevant, Python/runtime and exact dependency versions after testing (do not fabricate version pins). In your delivery README document exact commands or GUI steps for source acquire/restore, setup, transform/train/load, produce outputs, test/reconcile and reproduce/refresh. If script-based, include a command that runs the core task from the approved input/config and a separate evaluation/check command. Free equivalents allowed if all evidence reproduced.

## Output contract
`outputs/failure_summary.csv`: cohort, failure_category, failure_item_count, distinct_failed_tests_with_category, eligible_failed_tests, share_pct, unmapped_flag; null for unsupported rate. `outputs/join_quality.csv`: input counts, unique keys, unmatched, excluded and accepted rows.

## Recovery
Missing input or incompatible schema: fail visibly, record error, recheck source and approved fallback. Do not overwrite raw files. Fix calculation/validation defects and rerun affected output. For model projects do not tune on held-out results; if changes follow review, declare post-test revision and new evaluation as appropriate. Record runtime actually observed, not promised service levels.