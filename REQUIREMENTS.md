# REQUIREMENTS.md

## 1. Target customer and purchasing authority

Independent freight dispatch companies (typically 5–40 active trucks or owner-operators under management). Purchasing authority is the company owner or operations manager who already reviews rate confirmations and invoices.

## 2. Minimum functional requirements

- Accept a completed-load package: rate confirmation text/PDF, proof-of-delivery or gate timestamps, invoice amount, and payment record (all synthetic).
- Extract, via Amazon Bedrock at runtime, only the contractual fields that are explicitly present: free time, detention rate, clock-start rule, billing increment, contractual cap, and any stated short-payment amount.
- Calculate detention and short-payment amounts deterministically from extracted fields and timestamps. Never invent missing contractual terms, timestamps, or rates.
- Flag unsupported, missing, contradictory, or duplicate recovery candidates with explicit evidence status.
- Present every candidate for mandatory human review before it is marked recoverable or packaged for the customer.
- Detect and suppress duplicate recovery requests on the same load and charge type.
- Store packages and decisions with an audit trail sufficient for the managed-service model.

## 3. Document and data requirements

Required for a recoverable detention candidate:
- Rate confirmation containing free time, detention rate, and clock-start rule.
- Arrival and departure timestamps from a single consistent source (POD, gate log, or equivalent).
- Load identifier.

Required for a short-payment candidate:
- Invoiced amount and paid amount for the same load.
- Evidence that the difference is not explained by a contractual deduction already present in the rate confirmation.

All documents are synthetic. No live TMS or carrier system connections.

## 4. Detention calculation rules and contractual limitations

- Detention = max(0, billable time beyond free time) × contractual rate, subject to stated increment and cap.
- Clock start follows the explicit rule in the rate confirmation (arrival, appointment, or later of the two). If the rule is absent, calculation is blocked.
- Free time, rate, increment, and cap are taken only from the rate confirmation. Industry defaults are never applied.
- Caps are enforced exactly as written. Partial hours follow the stated increment only.
- Contradictory timestamps or missing departure time block calculation and surface the conflict.

## 5. Missing or contradictory evidence handling

- Missing contractual rate, free time, or clock-start rule → status INSUFFICIENT; no amount calculated.
- Missing departure timestamp → status INSUFFICIENT; no amount calculated.
- Contradictory timestamps (different sources disagree beyond a configurable tolerance, default 5 minutes) → status CONFLICT; both values shown; no amount calculated.
- Short payment without documented invoice and payment amounts → status INSUFFICIENT.
- AI output is never treated as a source of missing terms. Extraction failures are explicit.

## 6. Human review requirements

Every proposed recovery amount, including zero-dollar “no recovery” findings on reviewed loads, requires explicit human disposition (approve, reject, or request more evidence) before it is included in a customer recovery package. The system records the reviewer, timestamp, and rationale.

## 7. AWS service requirements (minimal)

- Amazon Bedrock: runtime structured extraction and evidence classification from document text.
- Amazon S3: synthetic document storage.
- AWS Lambda: deterministic calculation, duplicate detection, and orchestration.
- Amazon DynamoDB: load packages, extraction results, review decisions, and audit log.
- Amazon API Gateway + minimal frontend (or Amplify) for the review interface.
- IAM least-privilege roles. No other managed services required for the four-day scope.

## 8. Estimated operating costs

Hackathon / demonstration: < $20 for the full demo dataset.  
Small production volume (200 loads/month, ~4 documents each, Claude Haiku-class or Nova Lite extraction): approximately $30–80/month including Bedrock tokens, Lambda, DynamoDB, and S3. Costs scale linearly with document volume. Batch inference can reduce Bedrock cost further if latency is acceptable for the managed desk.
