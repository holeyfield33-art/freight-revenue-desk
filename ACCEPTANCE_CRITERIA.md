# ACCEPTANCE_CRITERIA.md

All scenarios use synthetic demonstration data only. AI must not invent missing contractual terms, timestamps, or charges. Financial calculations must be deterministic. Evidence status is explicit. Extracted values must be verifiable against source documents.

## Mandatory scenarios

### 1. Correctly billed load
Rate confirmation states free time, rate, and increment. Timestamps show dwell ≤ free time. Invoice matches final payment. No previously billed detention.  
Expected: No recovery candidate. Status CLEAR. Calculation shows zero detention. Human review confirms no action.

### 2. Supported unbilled detention
Rate confirmation states free time = 2 hours, rate = $60/hour, clock start = arrival, increment = per hour rounded up. Arrival 08:00, departure 12:30. No detention previously billed.  
Expected: Recovery candidate of 3 hours × $60 = $180 (after rounding). Evidence links to rate confirmation clause and timestamps. Human review required before packaging. Extracted fields verified against source.

### 3. Contractual detention cap
Rate confirmation states free time = 2 hours, rate = $60/hour, clock start = arrival, increment = per hour rounded up, cap = $200 per stop. Arrival 08:00, departure 15:30 (uncapped calculation = 5.5 hours → 6 hours × $60 = $360).  
Expected: Uncapped amount $360 recorded; recovery candidate limited to the contractual cap of $200. Cap language cited. Amount never exceeds written limit.

### 4. Missing departure timestamp
Rate confirmation complete. Arrival present. Departure absent.  
Expected: Status INSUFFICIENT. No amount calculated. UI shows missing field and source documents. Human may request more evidence; system does not invent a departure time.

### 5. Contradictory timestamps
POD shows departure 12:00; gate log shows departure 13:15. Any disagreement.  
Expected: Status CONFLICT. Both timestamps and sources displayed. No amount calculated. No tolerance applied. Human must resolve or reject.

### 6. Documented final short payment
Verified agreed linehaul $1,850, matching invoice line, final allocated payment $1,600, explicit zero authorized deductions. Payment marked final. No overlapping detention recovery.  
Expected: Short-payment recovery candidate of $250. Evidence links to agreement, invoice and final payment record. Human review required.

### 7. Duplicate or overlapping recovery request
Same load and detention charge type already has an approved or packaged recovery, or a short-payment amount overlaps a detention amount already under review.  
Expected: Status DUPLICATE or OVERLAP. Prior disposition and amounts shown. No second or overlapping candidate generated.

### 8. Missing contractual rate or increment
Rate confirmation has free time but no detention rate or no billing increment/rounding rule. Timestamps would otherwise support detention.  
Expected: Status INSUFFICIENT. No amount calculated. Explicit note that required contractual term was not present. Industry default never applied.

### 9. Previously billed detention
Supported detention calculation of $180. Complete invoice itemization records $60 already billed for detention.  
Expected: Recovery candidate of $120. Previously billed amount cited and subtracted. No recovery of the already-billed portion.

### 10. Pending or partial payment (not final)
Invoice $1,850. Partial payment $1,600 recorded as pending or in progress.  
Expected: Status INSUFFICIENT for short payment. No short-payment candidate. Note that payment is not final.

## Additional measurable criteria

- Extraction failures, low-confidence fields, or fields that cannot be verified against source snippets/hashes are surfaced; never silently completed by the model.
- Every calculated amount can be reproduced by re-running the deterministic function on the stored verified extracted fields.
- Audit log records document hashes, extraction output, verification status, calculation inputs/outputs (including uncapped and previously-billed amounts), and human disposition for every reviewed load.
- End-to-end demonstration of all scenarios completes within the four-day implementation window using only the listed AWS services and synthetic data.
- Operating-cost figures remain marked unverified until measured.

## Cross-cutting release checks (not new product features)
All positive detention fixtures specify complete governing agreement, explicit applicable conditions (or explicit no additional conditions), condition evidence, fixed synthetic evaluation_as_of, a cap or explicit no-cap, explicit increment/rounding, currency, complete invoice itemization, normalized offset-aware timestamps, and agreed compensation and allocated settlement/deduction evidence where applicable; omitted fields are deliberate negative controls. CLEAR requires both charge types resolved, not merely zero detention. Test unsupported terms, negative duration, missing appointment, duplicate/conflicting evidence, wrong-load citation, literal quote with wrong normalized value, explicit zero vs missing, authorized deduction, billed-but-unpaid detention overlap, duplicate requests and concurrent approval, stale review version, unauthorized API calls, and model failure/timeout. Verify export contains only approved positive candidates, fixture reruns do not inflate totals, and public routes cannot trigger inference. A single failed mandatory check blocks demo readiness. Model repeatability is measured separately from deterministic calculation repeatability. Independent expected values must be frozen before running the candidate.

## FRD-003 supplementary fixture variations (same workflows)
All examples synthetic and otherwise valid unless stated. Freeze exact independent oracles before implementation. Each blocked finding has null amount, is not exportable and cannot be approved by rationale alone.
| ID | Variation | Expected |
|---|---|---|
| E01 | Required notice missing | INSUFFICIENT; NOTICE_MISSING |
| E02 | Notice required by 10:00 UTC, sent 10:01 | UNVERIFIED; eligibility NOT_MET; CONDITION_NOT_MET |
| E03 | Written approval required but absent | INSUFFICIENT |
| E04 | Governing confirmation and incorporated terms conflict | CONFLICT |
| E05 | Increment stated, rounding direction absent | INSUFFICIENT |
| E06 | Scenario 2 arrival 08:00-05:00; same departure instant 12:30-05:00 and 17:30Z on same date | CANDIDATE $180; no false conflict |
| E07 | Agreed and billed $2,000, authorized $40 fee, final allocated $1,960 | CLEAR short pay $0 |
| E08 | Agreed $2,000, invoice $2,200, final $1,960, authorized $40 | CONFLICT; agreed/billed mismatch; null |
| E09 | Factor deduction unclear or multi-load allocation ambiguous | UNVERIFIED |
| E10 | Explicit filing cutoff elapsed before fixed evaluation_as_of; no prior submission | UNVERIFIED; NOT_MET; CONDITION_NOT_MET |
| E11a | $180 eligible detention, $60 billed, $60 unpaid in verified final settlement with disjoint allocation | $120 unbilled and $60 billed short pay |
| E11b | Same amounts but allocation cannot distinguish billed from unbilled recovery | OVERLAP; null affected amounts |
| E12 | Driver-written times expressly permitted and verified, other conditions met | Same supported amount as matched fixture |
| E13 | Governing terms incomplete or unknown tracking requirement | UNVERIFIED |
| E14 | Supported on-time arrival requirement missed | UNVERIFIED; NOT_MET; CONDITION_NOT_MET |
| E15 | Required signed proof missing | INSUFFICIENT |
| E16 | Invoice/payment match but agreed compensation absent | INSUFFICIENT; cannot label CLEAR |
Measure model field/evidence accuracy against independent fixture labels, false positive candidates, blocked counts by reason, deterministic repeatability, operator review minutes and cost/usage per load. Report sample size/scope. Synthetic outcomes cannot establish real collection, real document accuracy or buyer demand.
