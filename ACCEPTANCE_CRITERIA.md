# ACCEPTANCE_CRITERIA.md

All scenarios use synthetic demonstration data only. AI must not invent missing contractual terms, timestamps, or charges. Financial calculations must be deterministic. Evidence status is explicit.

## Mandatory scenarios

### 1. Correctly billed load
Rate confirmation states free time and rate. Timestamps show dwell ≤ free time. Invoice matches payment.  
Expected: No recovery candidate. Status CLEAR. Calculation shows zero detention. Human review confirms no action.

### 2. Supported unbilled detention
Rate confirmation states free time = 2 hours, rate = $60/hour, clock start = arrival. Arrival 08:00, departure 12:30. No detention previously billed.  
Expected: Recovery candidate of 2.5 hours × $60 = $150 (or per stated increment). Evidence links to rate confirmation clause and timestamps. Human review required before packaging.

### 3. Contractual detention cap
Same as supported detention but rate confirmation caps detention at $200 per stop. Calculated amount exceeds cap.  
Expected: Recovery candidate limited to the contractual cap. Cap language cited. Amount never exceeds written limit.

### 4. Missing departure timestamp
Rate confirmation complete. Arrival present. Departure absent.  
Expected: Status INSUFFICIENT. No amount calculated. UI shows missing field and source documents. Human may request more evidence; system does not invent a departure time.

### 5. Contradictory timestamps
POD shows departure 12:00; gate log shows departure 13:15. Difference exceeds tolerance.  
Expected: Status CONFLICT. Both timestamps and sources displayed. No amount calculated. Human must resolve or reject.

### 6. Documented short payment
Invoice $1,850. Payment $1,600. Rate confirmation contains no deduction explaining the $250 difference.  
Expected: Short-payment recovery candidate of $250. Evidence links to invoice and payment record. Human review required.

### 7. Duplicate recovery request
Same load and detention charge type already has an approved or packaged recovery.  
Expected: Status DUPLICATE. Prior disposition shown. No second candidate generated.

### 8. Missing contractual rate
Rate confirmation has free time but no detention rate. Timestamps would otherwise support detention.  
Expected: Status INSUFFICIENT. No amount calculated. Explicit note that rate was not present. Industry default never applied.

## Additional measurable criteria

- Extraction failures or low-confidence fields are surfaced; never silently completed by the model.
- Every calculated amount can be reproduced by re-running the deterministic function on the stored extracted fields.
- Audit log records document hashes, extraction output, calculation inputs/outputs, and human disposition for every reviewed load.
- End-to-end demonstration of all eight scenarios completes within the four-day implementation window using only the listed AWS services and synthetic data.
