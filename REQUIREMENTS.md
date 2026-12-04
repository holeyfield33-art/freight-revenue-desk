# REQUIREMENTS.md

## 1. Target customer and purchasing authority

Independent freight dispatch companies (typically 5–40 active trucks or owner-operators under management). Purchasing authority is the company owner or operations manager who already reviews rate confirmations and invoices.

## 2. Minimum functional requirements

- Accept a completed-load package: rate confirmation text/PDF, proof-of-delivery or gate timestamps, invoice amount, payment record, and any previously billed detention amount (all synthetic).
- Extract, via Amazon Bedrock at runtime, only the contractual fields that are explicitly present: free time, detention rate, clock-start rule, billing increment and rounding rule, contractual cap, previously billed detention (if stated), and any stated short-payment amount. Link every extracted value to a source snippet and document hash.
- Verify extracted evidence against source documents before calculation. Extraction failures or unverified fields block calculation.
- Calculate detention and short-payment amounts deterministically from verified extracted fields and timestamps. Never invent missing contractual terms, timestamps, rates, increments, or rounding rules.
- Subtract previously billed detention from any calculated detention amount. Do not propose recovery for amounts already billed.
- Distinguish final settled short payments from pending or partial payments. Only final underpayments with documented final paid amount are eligible.
- Prevent overlapping and duplicate recovery amounts across detention and short-payment on the same load, and across multiple submissions of the same load.
- Flag unsupported, missing, contradictory, or duplicate recovery candidates with explicit evidence status.
- Present every candidate for mandatory human review before it is marked recoverable or packaged for the customer.
- Store packages, extractions, verifications, and decisions with an audit trail sufficient for the managed-service model.

## 3. Document and data requirements

Required for a recoverable detention candidate:
- Rate confirmation containing free time, detention rate, clock-start rule, and explicit billing increment/rounding rule.
- Arrival and departure timestamps from a single consistent source (POD, gate log, or equivalent). Any disagreement between sources is CONFLICT with no tolerance applied.
- Load identifier.
- Complete synthetic invoice itemization proving the previously billed detention amount, including explicit zero. Missing or ambiguous billing evidence blocks the detention calculation. An explicit no-cap clause or a verified numeric per-stop cap is required. Other cap types, fee conditions, multiple stops, and ambiguous terms are unsupported.

Required for a short-payment candidate:
- Invoiced amount and final paid amount for the same load.
- Evidence that the payment is final (not pending or partial).
- Complete invoice and final settlement itemization, including explicitly documented authorized deductions (or explicit zero), matched by carrier/load/charge identity. Unexplained allocation or overlap blocks packaging.

All documents are synthetic. No live TMS, carrier system, or real customer data connections. Demonstration uses only synthetic fixtures.

## 4. Detention calculation rules and contractual limitations

- Detention = max(0, billable time beyond free time) × contractual rate, subject to stated increment, rounding rule, and cap, then minus previously billed detention.
- Clock start follows the explicit rule in the rate confirmation (arrival, appointment, or later of the two). If the rule is absent, calculation is blocked.
- Billing increment and rounding rule are taken only from the rate confirmation (examples: per hour rounded up, per 15 minutes nearest). If absent, calculation is blocked. No industry default is applied.
- Free time, rate, increment, rounding, and cap are taken only from the rate confirmation. Industry defaults are never applied.
- Caps are enforced exactly as written. The uncapped calculated amount must be recorded separately when a cap is applied.
- Previously billed detention is subtracted after cap application. Recovery is never proposed for an already-billed amount.
- Contradictory timestamps (any disagreement between sources) or missing departure time block calculation and surface the conflict. No tolerance is applied.

## 5. Missing or contradictory evidence handling

- Missing contractual rate, free time, clock-start rule, or billing increment/rounding rule → status INSUFFICIENT; no amount calculated.
- Missing departure timestamp → status INSUFFICIENT; no amount calculated.
- Contradictory timestamps (any disagreement) → status CONFLICT; both values and sources shown; no amount calculated. No tolerance applied.
- Short payment without documented final invoice and final paid amounts, or when payment is marked pending/partial → status INSUFFICIENT.
- Extracted field that cannot be verified against source snippet/hash → status UNVERIFIED; calculation blocked.
- AI output is never treated as a source of missing terms. Extraction failures are explicit.

## 6. Human review requirements

Every positive proposed recovery amount requires explicit human approval before it can be packaged; zero-dollar findings may be acknowledged separately, and blocked findings may be rejected or returned for more evidence. Only supported positive current-version approvals are exportable. The system records the reviewer, timestamp, and rationale.

## 7. AWS service requirements (minimal)

- Amazon Bedrock: runtime structured extraction (JSON schema) and evidence classification from document text/PDF. Preferred model: Claude Haiku 5.5, via the pinned Converse inference profile in ARCHITECTURE.md. Use canonical synthetic text (including text-layer PDFs); scanned PDFs are unsupported.
- Amazon S3: synthetic document storage with content hashes.
- AWS Lambda: deterministic calculation, verification, duplicate/overlap detection, and orchestration.
- Amazon DynamoDB: load packages, extraction results, verification status, review decisions, and audit log.
- Amazon API Gateway + minimal browser-based interface for the review desk.
- IAM least-privilege roles. No other managed services required for the four-day scope.

## 8. Operating cost estimates

All operating-cost figures are unverified estimates until measured on the actual implementation and synthetic workload.

Hackathon / demonstration: expected low single-digit dollars for the full demo dataset (unverified).
Small production volume (200 loads/month, ~4 documents each, Claude Haiku-class extraction): expected tens of dollars per month including Bedrock tokens, Lambda, DynamoDB, and S3 (unverified). Measure actual token counts, request charges and infrastructure usage; do not assume linear total costs or batch availability. Human review labor is a separate commercial cost.
