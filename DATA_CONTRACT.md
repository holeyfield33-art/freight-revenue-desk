# DATA_CONTRACT.md

## Core Entities

### LoadPackage
- load_id (string, PK)
- documents: list of {doc_id, type, s3_key, sha256, uploaded_at}
- status: CLEAR | CANDIDATE | INSUFFICIENT | CONFLICT | DUPLICATE | OVERLAP | UNVERIFIED | PENDING_REVIEW | APPROVED | REJECTED
- created_at, updated_at

### ExtractionResult
- extraction_id
- load_id
- model_id
- raw_output (JSON conforming to schema)
- fields: {free_time_hours, detention_rate_usd, clock_start_rule, billing_increment, rounding_rule, contractual_cap_usd, previously_billed_detention_usd, invoice_amount, final_paid_amount, payment_final: bool, ...}
- each field: {value, source_snippet, source_doc_id, verified: bool}
- verified_at

### CalculationResult
- calc_id
- load_id
- status
- uncapped_amount
- capped_amount
- previously_billed
- proposed_recovery
- short_payment_amount
- block_reason
- evidence_links
- calculated_at

### ReviewDecision
- decision_id
- load_id
- disposition: APPROVED | REJECTED | MORE_EVIDENCE
- rationale
- reviewer
- timestamp

### AuditEvent
- event_id
- load_id
- type: UPLOAD | EXTRACT | VERIFY | CALCULATE | REVIEW | PACKAGE
- payload
- timestamp

All monetary amounts in USD cents or decimal with explicit currency. All timestamps ISO-8601. Document hashes SHA-256. No PII in synthetic fixtures.

## Calculation Invariants

- proposed_recovery ≤ capped_amount ≤ uncapped_amount
- proposed_recovery = max(0, capped_amount - previously_billed) for detention
- No overlapping positive recovery amounts on the same load without explicit separation and human acknowledgment
- Every non-null field has a verified source_snippet
