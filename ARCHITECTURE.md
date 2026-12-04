# ARCHITECTURE.md

## System Architecture

```mermaid
graph TD
    A[Browser UI] -->|HTTPS| B[API Gateway]
    B --> C[Lambda: API / Orchestration]
    C --> D[S3: Document Store]
    C --> E[DynamoDB: State & Audit]
    C --> F[Lambda: Extraction]
    F --> G[Amazon Bedrock<br/>Claude Haiku 5.5<br/>Structured Outputs]
    C --> H[Lambda: Verification & Calculation]
    H --> E
    H --> D
```

## Bedrock Model Selection

**Model**: `anthropic.claude-haiku-5-5` (or current Haiku-class equivalent with structured outputs).

- **Availability**: Generally available on bedrock-runtime in commercial regions.
- **Document input**: Supports text and PDF via Converse / Messages API.
- **Structured output**: Native JSON schema constrained generation (output_config.format or equivalent). Responses conform to defined schema without post-processing.
- **Pricing**: Approximately $0.10–$0.11 per 1M input tokens / $0.50–$0.55 per 1M output tokens (global endpoint, unverified until measured). Batch inference available for further reduction.

Extraction prompt supplies document text/PDF bytes and a strict schema requiring source snippets for every field. Missing fields are returned as null; the model is instructed never to invent values.

## Calculation Contract

Pure function in Lambda:

```
calculate(verified_extraction, timestamps) → {status, uncapped_amount, capped_amount, previously_billed, proposed_recovery, evidence_links, block_reason}
```

- Applies free time, rate, increment, rounding, and cap only when all are present and verified.
- Subtracts previously billed detention after cap.
- Detects overlap with short-payment candidates.
- Returns explicit status: CLEAR | CANDIDATE | INSUFFICIENT | CONFLICT | DUPLICATE | OVERLAP | UNVERIFIED.

## Data Schema

See DATA_CONTRACT.md.

## API Endpoints

See API_SPEC.md.

## Review State Transitions

- PENDING_REVIEW → APPROVED | REJECTED | MORE_EVIDENCE
- APPROVED → PACKAGED
- All transitions recorded with reviewer, timestamp, rationale.

## Error Handling

- Bedrock failure or schema violation → UNVERIFIED / extraction_failed; no calculation.
- Missing required field → INSUFFICIENT.
- Any timestamp disagreement → CONFLICT.
- Duplicate load+type → DUPLICATE.
- All errors return structured response with evidence context; never silent failure or invented data.

## Fixture Format

JSON fixtures under `fixtures/` containing synthetic document texts, expected extractions, and expected calculation outcomes for each acceptance scenario. Used by unit and end-to-end tests.

## Deployment Method

Single CDK or SAM template (or console for four-day demo) deploying API Gateway, Lambdas, DynamoDB table, S3 bucket, and IAM roles. Static UI hosted on S3 + CloudFront or API Gateway static, or local for demo. One codebase: Python Lambdas + static HTML/JS.

## Minimum Application Access Controls

- IAM least privilege for Lambdas (S3 read/write on prefix, DynamoDB, Bedrock invoke).
- API Gateway with IAM or simple API key / Cognito basic auth for demo.
- No public unauthenticated write. Documents private in S3.
- Audit log immutable (append-only DynamoDB or S3).

## Dependencies

Minimal: boto3, standard library. No external TMS, no Aletheia components, no heavy frameworks.
