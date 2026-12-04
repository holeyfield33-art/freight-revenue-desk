# FRD-002 — API specification
Same-origin HTTPS HTTP API. Public GET / and static assets only. Protected /v1 routes use named-principal Lambda authorizer, not API Gateway API key as authentication. No unauthenticated inference, upload, list, document access or state mutation.
- POST /v1/loads: JSON bounded synthetic document bundle (base64 for PDF), business identifiers, synthetic attestation; client idempotency key. Returns 202 {package_id,version,processing_state}; conflict if key reused with different bytes.
- GET /v1/loads: bounded paginated load summaries, finding statuses, review states, verified amounts in cents or null.
- GET /v1/loads/{package_id}: processing/error, version, verified fields, evidence, per-charge calculations and review events. No exposed object keys or secrets.
- GET /v1/loads/{package_id}/documents/{doc_id}: authorized bounded download or short-lived signed URL after package/document ownership validation.
- POST /v1/loads/{package_id}/disposition: {version,finding_id,disposition,rationale}; reviewer derived from auth. Conditional transaction; blocked/stale/duplicate approvals rejected. 409 on conflict.
- POST /v1/loads/{package_id}/package: version and approved finding IDs, idempotency key. Create/retrieve stable recovery package atomically; only approved supported positive findings; 409 on stale/overlap. No external sending.
- GET /v1/packages/{package_id}: authorized JSON/CSV export with exact sources and calculation. CSV formula-safe text fields.
Errors: 400 invalid schema, 401/403 auth, 404 unknown, 409 stale/duplicate, 413 too large, 429 bounded usage, 503 dependency failure; stable error code, request ID and safe message. Worker failure explicit in job state. No raw exception or model output in public errors. No fixture runner endpoint; local test runner invokes API/worker under authorized credentials, expected results kept outside model input.
