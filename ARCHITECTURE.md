# FRD-002 — Architecture (design candidate)
Status: accepted for integration into main by the owner; implementation and deployment not performed or authorized by this merge.
Baseline design: 45c0f7cf4694be81c50798365508061907550606. Main: dacf5cd33b08e0049772d7827e434325eaef12e8.

## Runtime
```mermaid
flowchart TD
  U[Browser: public demo page / authenticated review] --> G[API Gateway HTTP API]
  G --> A[API Lambda]
  G -. protected routes .-> Z[Lambda authorizer]
  A --> S[S3 private document store]
  A --> D[DynamoDB state and event records]
  A -->|async invoke| W[Worker Lambda]
  W --> B[Bedrock Runtime Converse]
  W --> S
  W --> D
```
One Python 3.12 codebase, two application handlers and a small authorizer handler, vanilla HTML/CSS/JS served by API Lambda (same origin). AWS SAM template; no CloudFront, Step Functions, vector store, separate frontend framework or TMS. Keep S3 private. Public landing shows synthetic demo sample only; judge/operator credentials unlock the working workflow. Confirm judge access arrangements before deployment.

## Model and source verification
Preferred source region us-east-1, profile global.anthropic.claude-haiku-5-5, bedrock-runtime Converse with structured output (outputConfig.textFormat; verify actual SDK request shape and supported schema with first authenticated smoke invocation). Base model ID is not the selected on-demand runtime profile. Use standard on-demand only; no batch assumption. Synthetic text is suitable for global routing. No real documents. AWS model card: https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-haiku-5-5.html ; structured output: https://docs.aws.amazon.com/bedrock/latest/userguide/structured-output.html . Exact AWS Marketplace rate and credit coverage must be checked in account before paid tests; cost unverified. Cap input size, output tokens, inference attempts and worker concurrency; record usage and actual selected model. No model fallback without an explicit recorded configuration change.

Accept UTF-8 text and text-layer PDF only, 4 documents, <=256 KiB each, <=1 MiB total; reject image-only, encrypted or unreadable PDF. Pin pypdf if PDF support is included; no OCR. Store original bytes and canonical page text with independent hashes. Bedrock proposes typed values, document IDs, page and literal source spans (null for unknown). No tools or side effects. Deterministic verifier checks exact span, document/page/field relevance, independently parses supported literal syntax to typed value, and cross-checks all relevant sections of supported fixtures for competing values, identity and completeness. A quote match alone is insufficient; unrecognized clauses, conditions, unsupported format, extraction disagreement, or uncertain absence blocks the affected candidate. Do not use model confidence as proof. Fixture grammar is deliberately bounded; no general contract-understanding claim. FRD-003 requires the verifier to enumerate and verify governing clauses and prerequisite evidence before detention arithmetic, and reconcile agreed compensation with invoice and final settlement itemization before short-pay arithmetic. Condition evidence fits as identified sections of the existing four-document synthetic bundle. Unsupported or unresolved conditions and unsupported billed lines block; see DATA_CONTRACT.md. Keep condition outcome, reason, evaluation_as_of and source references in versioned result. No new AWS services or policy library.

## Processing and state
POST /loads creates versioned job and persists original documents; respond 202 without waiting on inference. API invokes worker asynchronously; dispatch failure sets explicit retryable failure. Worker claims job via conditional state transition, validates documents, calls model, verifies fields, calculates and persists an atomic result/audit event. Duplicate delivery is idempotent; expired processing lease becomes explicit failure, bounded retries only; no silent hang. Browser polls GET /loads/{id}. API response never waits for Bedrock. Worker timeout and concurrency capped; no open inference endpoint.

Use separate processing, finding and review states per DATA_CONTRACT. Candidate identity includes carrier, broker, load reference and charge type; separate detention and short-payment findings, conservative overlap block until itemized disjoint evidence. Transactional conditional writes prevent duplicate approval/export and stale-review races. Append-only application event records, not tamper-proof or immutable storage. Reviewer identity comes from authenticated context, not request payload.

## Access and operations
Public landing/static assets only; all data, inference and mutation routes require Lambda authorizer. API Gateway usage-plan keys are not authentication (https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-api-usage-plans.html). Operator/judge high-entropy tokens mapped to named principals, only hashes provisioned outside source via protected deployment parameters; constant-time comparison, no auth caching, never log credentials, browser keeps token in memory. No secret in JS bundle. Separate least-privilege IAM roles and S3 prefix permissions; server validates content size/type and synthetic fixture designation; no external customer data accepted. Public landing cannot invoke Bedrock. Set request throttles, reserved worker concurrency, daily request cap, short log retention and teardown plan; monitor AWS budget (alert, not hard cap). A publicly reachable synthetic demo is not a production multi-tenant service.

## Release gates
Confirm account/profile entitlement, exact rate/credits, APN eligibility, private source repository/judge access and public URL before submission. Design-only; no runtime claim. Record tests against pinned candidate and independent expected outcomes. Studio reference 9aa7c0197811418e9506541a50a62af1ddbcfa74 (product intent and agent intake); VCSI reference 2b9db9d836d0a112f398740df9b58639ca5ba2ad (evidence contract). No inherited implementation or selector.

## Evolution without MVP expansion
Keep explicit interfaces between document intake/canonicalization, evidence extraction, deterministic verification/calculation, review and persistence. No plugin framework or second implementation. Original bytes, canonical source records, stable IDs and schema versions must survive reprocessing. An OCR adapter (e.g. Textract, subject to validation) can later emit canonical page text with bounding boxes and confidence; uncertain evidence remains blocked. Do not enable scanned input today. The intake API is the extension point for future authenticated customer uploads, with tenant-scoped presigned URLs, quotas, validation and isolated processing; unrestricted anonymous uploads are not a production goal. For the MVP bind every request to one server-assigned workspace ID, use workspace-prefixed business keys, storage paths and repository access methods, and never trust a client-supplied workspace. This is a single-workspace convention, not production tenant isolation. Future tenant-aware identity/authorization, onboarding, billing, deletion/retention, real-data privacy, per-tenant quota and isolation tests require a separately approved design and migration. Do not promise production readiness or implement these deferred capabilities now.
