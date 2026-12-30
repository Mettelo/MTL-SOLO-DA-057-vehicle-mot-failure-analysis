# Discovery and requirements

Use one official year of anonymised MOT results and failure item records to identify frequent failure categories within a bounded vehicle cohort.

Prioritise three recorded failure categories for preventive-maintenance checklist investigation, not individual roadworthiness assessments.

Record source freeze, exact fields and data grain, declared scope: 2025 results and failure-items extracts, one bounded cohort (up to 50,000 selected test IDs), one comparison segment when supported. If no documented shared key, report failure items only, not test rates.

- R1 Freeze exact sources and official coding; choose cohort and eligibility before analysis; determine one-to-many test-item grain.
- R2 Join only confirmed keys; report unmatched items, duplicated test IDs, excess item rows, accepted/rejected ledger.
- R3 Map failure group codes using publisher definitions, preserve unknown; avoid treating advisories as failure outcomes.
- R4 Compute item frequency and distinct failed-test share where linked, with denominators and optional segment minimum sizes (≥30 eligible failed tests).
- R5 Provide three evidence-led review priorities and 3–4 visuals; audit five source-level cases independently.

Deliver D1 with source manifest, requirements and documented assumptions before model or implementation selection.