# Requirements traceability

| Requirement (MUST) | Deliverable | Acceptance gate | Domain test / evidence |
|---|---|---|---|
| R1 Freeze exact sources and official coding; choose cohort and eligibility before analysis; determine one-to-many test-item grain. | D1 | AC1 | T1 plus observed result |
| R2 Join only confirmed keys; report unmatched items, duplicated test IDs, excess item rows, accepted/rejected ledger. | D2 | AC2 | T2 plus observed result |
| R3 Map failure group codes using publisher definitions, preserve unknown; avoid treating advisories as failure outcomes. | D2 | AC2 | T3 plus observed result |
| R4 Compute item frequency and distinct failed-test share where linked, with denominators and optional segment minimum sizes (≥30 eligible failed tests). | D3 | AC3 | T4 plus observed result |
| R5 Provide three evidence-led review priorities and 3–4 visuals; audit five source-level cases independently. | D5 | AC5 | T5 plus observed result |

D4 must include all T1–T5 executed evidence, D6 indexes final commit and reviewer access. Add any approved deviation and affected metrics, artefacts and tests.