# Acceptance Criteria

The reviewer checks evidence, not the number of technologies used. All mandatory items must be addressed; if a source limitation prevents a check, explain it and demonstrate the safe fallback in the brief rather than inventing data.

## Problem and scope
- [ ] The stated single business problem and primary user are addressed.
- [ ] Core scope is feasible for one person and exclusions are respected.

## Data and provenance
- [ ] Dataset is obtained from the documented publisher; period, retrieval date, original file name and selected subset recorded.
- [ ] Licence/attribution, data grain, field mapping, missing values and limitations documented.
- [ ] Raw data preserved locally; source records not represented as a real client engagement where synthetic.

## Project-specific evidence
- [ ] Join cardinality checked and distinct tests not confused with failure item counts.
- [ ] Cohort, period, reason grouping and code definitions recorded.
- [ ] Sample sizes/denominators visible; missing/unknown data explicitly handled.
- [ ] Three review priorities supported by output figures and scope limitations.

## Quality and reproducibility
- [ ] Setup and run instructions are complete, dependencies/version details recorded, no required paid service.
- [ ] Outputs are traceable to source data and the stated business decision.
- [ ] A concise handover identifies limitations and justified next steps.
- [ ] No secrets or prohibited personal information stored in Git; data redistribution obeys source terms.

## Submission
- [ ] All deliverables linked in `submission/FINAL_SUBMISSION.md`.
- [ ] Git history reflects individual effort; external/AI assistance declared.
- [ ] Designated Mettelo reviewer has access and final tag exists.
