# Freight Revenue Desk — SDLC and maintenance
Scope: four-day synthetic MVP; no authorization to implement, spend or deploy is conveyed by this document. Apply Software Research Studio proportionally (pinned 9aa7c0197811418e9506541a50a62af1ddbcfa74, docs/PRODUCT_INTENT.md and docs/AGENT_INTAKE.md) and VCSI evidence contract (2b9db9d836d0a112f398740df9b58639ca5ba2ad). These are read-only knowledge references, not runtime dependencies or a claim of formal conformance.

| Phase | Source of truth | Exit condition |
|---|---|---|
| Discover / product intent | PRODUCT_INTENT.md, COMMERCIAL_MODEL.md | Specific buyer and workflow; separate verified demand from hypothesis |
| Requirements / UX | REQUIREMENTS.md, CUSTOMER_WORKFLOW.md, UI_SPEC.md, NON_GOALS.md | Bounded requirements, failure states, owner agreement |
| Design | HLD.md, ARCHITECTURE.md, DATA_CONTRACT.md, API_SPEC.md | Versioned contract, architecture and scope accepted; dependencies and unknowns recorded |
| Plan | IMPLEMENTATION_PLAN.md, ACCEPTANCE_CRITERIA.md | Independent synthetic expected results frozen; exact baseline and allowed actions |
| Build | Feature branch, source, tests, pinned dependencies, SAM template | Smallest working slice; review changes against contracts; no unauthorized scope or cloud spend |
| Verify / retest | Executed tests and evidence linked to commit/environment | Unit and negative controls, independent acceptance rerun, actual Bedrock and deployed E2E distinct; record command, exit, expected/observed, limits; NOT_RUN is not PASS |
| Release / deploy | Release notes, deployed URL, deployment/rollback and teardown instructions | Owner authorizes deployment/release; costs/account/eligibility and judge access checked; unresolved release blockers reported |
| Maintain | Issues, README, CHANGELOG, relevant contract and tests | Reproduce issue, scope small fix, regression test, retest, document behavior and rollback; monitor costs/errors, update dependencies deliberately, preserve evidence |

## Working rules
Keep main as the accepted baseline. Use short feature branches and PRs for changes; pin the baseline, avoid unrelated edits, and preserve a coherent commit history. Define expected behavior before implementation. For financial logic test boundary values, missing/contradictory facts, duplicate/overlap, stale approval, and unauthorized access; only observed checks may pass. Report blockers and tradeoffs, not just counts. No invented customer demand or ROI. Documentation-only changes get link/consistency review, not invented runtime tests. Changes to scope, public exposure, real customer data or cloud spend need explicit owner authorization. No elaborate process or new infrastructure solely to satisfy the SDLC.

## Current phase
Product definition and architecture accepted for main integration. Application build, runtime tests, deployment and commercial validation not executed. AWS access, APN eligibility, spend and private judge repository setup remain open. Future OCR, controlled external uploads and multi-tenancy are design extension points only; see ARCHITECTURE.md. Update this phase record and README as actual work lands.
