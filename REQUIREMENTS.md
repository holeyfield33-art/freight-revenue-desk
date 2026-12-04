# Requirements — FRD-003
Baseline: FRD-002 on d033e19f91bab8765c14d18cfad57e10ca3b6f23. Synthetic single-stop US truckload MVP. No implementation, real-data use or AWS spending authorization implied.

## Customer and purpose
Independent dispatch companies managing approximately 5–40 trucks are the target hypothesis; owner/ops manager is the proposed buyer, not a validated purchasing path. Identify evidence-supported unbilled detention and final short-payment candidates, subject to human review. No collection or payment action.

## Input and verification
- Accept a bounded synthetic package: complete governing rate confirmation/expressly incorporated terms, timestamps/POD, itemized invoice and itemized final settlement. Supporting notice, approval and condition records can be included as labeled sections in the existing four-document bundle; preserve source identity. No OCR, external policy lookup, TMS, ELD or portal integration.
- Bedrock proposes typed facts and literal source spans; deterministic verifier independently checks typed value, source identity, clause relevance and completeness against supported synthetic grammar. Unknown, conflicting, conditional or unsupported terms cannot be assumed away. Model confidence is not evidence.
- Require explicit governing-document completeness in supported fixtures. Conflicting terms or uncertain precedence block; no automated legal interpretation or broker-wide defaults.
- Verify dates, offsets, event types and same-load/stop identity; normalize to UTC; no arbitrary time tolerance.

## Detention
- Require explicit free time, clock start (arrival/appointment/later-of), hourly rate, billing increment and rounding, cap or explicit no-cap, and complete invoice itemization showing previously billed detention (including explicit zero).
- Check applicable contractual prerequisites: timely arrival, notice timing, written approval, required proof and filing deadline. Only explicit bounded conditions defined in DATA_CONTRACT.md are evaluated; unsupported tracking, discretionary approval, unclear conditions or unresolved governing terms block. No universal notice or deadline; no statutory deadline inference. Explicit no additional conditions is acceptable only within the complete supported synthetic agreement.
- Missing condition evidence -> INSUFFICIENT; disagreement -> CONFLICT; unsupported/unverifiable condition -> UNVERIFIED; documented failure -> UNVERIFIED with CONDITION_NOT_MET and separate eligibility NOT_MET. Blocked amount is null and never exportable.
- Calculate only after applicable conditions pass: eligible minutes beyond free time, explicit increment/rounding, contractual hourly rate, cap, then subtract previously billed detention. Reject invalid times or ambiguous rules. No assumed industry terms.

## Short payment
- Verify carrier-facing agreed compensation and authorized line items against the complete invoice, not merely invoice totals. Require matching supported itemization; any unsupported charge or unexplained mismatch blocks the short-payment finding, even if another portion might be valid.
- Require final settlement for same load, explicit authorized deductions (or explicit zero), and line-level allocation of payments/deductions to supported charges. Pending, partial, disputed/unclear finality, complex factoring, cross-load offsets and multi-load remittance allocation are blocked.
- Calculate only supported billed and agreed balance less authorized deductions and final payments; ensure no overlapping recovery with unbilled detention. No default fees, rates or deductions.

## Review and results
Keep processing, finding and review states separate. Every positive candidate needs current-version authenticated human approval; blocked findings cannot be approved or overridden. Reviewer must supply corrected evidence and rerun or reject. No automatic sending. CLEAR requires resolved zero for both charge types; a blocked finding is not zero. Stable workspace/business/charge identities, conditional dedup and version-bound export; evidence hashes, inputs, condition checks, calculations and review history retained.

## AWS and cost
Keep Bedrock Converse, S3, Lambda, DynamoDB, API Gateway, IAM and minimal browser interface. Model/profile/account access and pricing unverified. Record actual token usage, retries, infrastructure usage and observed charges separately from review time. Do not infer commercial recovery or service margin from synthetic tests. See ARCHITECTURE.md, DATA_CONTRACT.md and ACCEPTANCE_CRITERIA.md.
