# API_SPEC.md

Base path: `/v1`
Auth: IAM or API key (demo minimum)

## Endpoints

### POST /loads
Upload load package (multipart or pre-signed S3 + metadata).
Response: {load_id, status: "processing"}

### GET /loads
List loads with status, proposed_amount, review_state.
Query: status, review_state

### GET /loads/{load_id}
Detail: documents, extraction fields with snippets, calculation breakdown or block reason, review history.

### POST /loads/{load_id}/disposition
Body: {disposition: "APPROVED"|"REJECTED"|"MORE_EVIDENCE", rationale: string}
Response: updated status.

### GET /packages
List approved recovery packages.

### GET /packages/export
CSV or JSON of approved candidates with evidence summary.

## Error Responses

All errors: {error: string, status: string, evidence: object}
No silent success on calculation failure.

## Fixture Endpoints (test only)

POST /fixtures/run/{scenario_id} — load synthetic fixture and return expected vs actual for verification.
