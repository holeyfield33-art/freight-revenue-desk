# IMPLEMENTATION_PLAN.md

Four-day sequence. Implementation not authorized until this design is accepted. All work on feature branches; no merge to main until review.

## Day 1 — Foundation & Extraction
- Deploy minimal CDK/SAM: S3 bucket, DynamoDB table, Lambda stubs, API Gateway, IAM.
- Implement Bedrock structured extraction Lambda with Claude Haiku 5.5, strict schema requiring source snippets.
- Unit tests for schema validation and null-on-missing behavior.
- Acceptance: fixture for missing rate returns INSUFFICIENT with no invented value.

## Day 2 — Verification & Deterministic Calculation
- Implement verification (snippet/hash match).
- Implement calculation function covering free time, increment/rounding, cap, previously billed subtraction, short-payment finality, overlap/duplicate detection.
- Pure unit tests with synthetic fixtures for all 10 acceptance scenarios.
- Independent retest: second run of same fixtures produces identical outputs.

## Day 3 — Review API & Minimal UI
- API endpoints for list/detail/disposition.
- Static browser UI: load list, detail with evidence snippets and calc breakdown, disposition form.
- End-to-end test of upload → extract → calculate → review on synthetic data.
- Acceptance: human disposition required; no auto-package.

## Day 4 — Fixtures, Audit, Demo & Measurement
- Complete fixture suite covering all mandatory scenarios (including corrected cap, previously billed, pending payment, overlap).
- Audit log verification.
- Measure actual Bedrock token cost on demo dataset; update cost estimates from unverified to measured.
- Demo script and independent test-and-retest of full suite.
- Final review package.

## Verification Approach

- Every acceptance scenario has a fixture with expected status, amounts, and evidence links.
- Tests are executable (pytest or equivalent) and re-run independently.
- Evidence contract: no calculation without verified source snippets; all costs marked unverified until measured.
- No new product features beyond approved amendments.

## Non-Implementation

No cloud provisioning, application code, or merge to main under this design phase.
