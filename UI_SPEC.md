# UI_SPEC.md

## Minimum user interface

Single-page review desk sufficient for the managed-service operator and the customer.

### Load list
- Columns: Load ID, processing state, per-charge finding (CLEAR / CANDIDATE / INSUFFICIENT / CONFLICT / DUPLICATE / OVERLAP / UNVERIFIED), supported proposed amount or null, review state (Pending / Approved / Rejected / More evidence / Packaged). Show unresolved findings separately; never represent a blocked amount as zero.
- Filter by status and review state.
- Click row to open detail.

### Load detail
- Document list with download links (S3).
- Extracted fields table: field name, value, confidence or extraction note, source snippet, source document.
- Calculation breakdown for CANDIDATE; explicit block reason and unmet/missing condition evidence for blocked findings. Show agreed compensation, invoice variance and supported short-payment amount separately; show eligibility snapshot/as-of when relevant. Blocked amount is null, not zero.
- Explicit evidence status banner for INSUFFICIENT, CONFLICT, DUPLICATE, OVERLAP or UNVERIFIED; show failed/processing job separately.
- Human disposition controls: Approve supported positive candidates only; Reject, Request more evidence, or acknowledge zero findings separately. Require rationale; bind every decision to the current calculation version and authenticated reviewer.
- Audit trail of prior dispositions on the same load.

### Recovery package view
- List of currently approved candidates.
- Export summary (CSV or JSON) containing load ID, amount, evidence summary, and reviewer note, condition evidence and evaluation snapshot. No automated sending.

### Constraints
- No dashboards, charts, or analytics beyond the list and status counts.
- No document editor. Upload only.
- No multi-user collaboration. Public landing with synthetic sample; authenticated judge/operator workflow via named-principal authorization defined in ARCHITECTURE.md.
- Responsive enough for laptop use by a dispatcher; mobile not required.

The UI exists only to support human review of evidence-backed candidates. It does not initiate collection or communicate with external parties.
