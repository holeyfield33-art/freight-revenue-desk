# FRD-002 — High-level design
Proposed, synthetic-only hackathon application. Independent dispatch operators submit completed-load packages; the desk identifies potential supported unpaid detention and documented final short payments, presents evidence, and exports approved positive candidates for customer-led recovery. No collection guarantee.

Browser -> API Gateway HTTP API -> API Lambda -> private S3 / DynamoDB. API asynchronously invokes a bounded worker Lambda; worker invokes Bedrock Converse, verifies source facts, performs deterministic calculation, and stores result. Lambda authorizer protects all review/data/inference routes. Public landing is non-mutating. One Python codebase, SAM deployment and vanilla UI. See ARCHITECTURE.md for exact boundaries and model profile, DATA_CONTRACT.md for financial/state semantics and API_SPEC.md for endpoints.

The model proposes facts, never money or approval. Verification is limited to supported synthetic document layouts and explicit clauses. Missing, conflicting or unsupported terms block affected findings. Human decisions are bound to a calculation version; no automatic external action. Audit records are application-append-only, not immutable or independently attested.

Success: mandatory fixtures and cross-cutting controls pass against pinned deployment; report actual token usage, costs, review time and limitations. Buyer demand and service margins remain hypotheses. No resources provisioned during design.
