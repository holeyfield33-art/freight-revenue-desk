# HLD.md

## High-Level Design

Freight Revenue Desk is a minimal managed-service application that processes synthetic completed-load packages, extracts contractual evidence with Amazon Bedrock, calculates supported recovery amounts deterministically, and presents them for mandatory human review.

### Components

1. **Document Store (S3)** — Stores synthetic rate confirmations, POD/gate logs, invoices, and payment records. Content-addressed by SHA-256 hash.
2. **Extraction Service (Lambda + Bedrock)** — Invokes Claude Haiku 5.5 (or equivalent) with structured JSON schema output to extract only explicitly present fields and source snippets.
3. **Verification & Calculation Service (Lambda)** — Verifies extractions against source snippets/hashes, applies deterministic detention and short-payment rules, detects duplicates/overlaps, and produces recovery candidates or explicit block statuses.
4. **State Store (DynamoDB)** — Stores load packages, extraction results, verification status, calculation outputs, review decisions, and audit events.
5. **Review API (API Gateway + Lambda)** — REST endpoints for upload, list, detail, disposition, and package export.
6. **Minimal Browser UI** — Single-page review desk consuming the API. No framework beyond vanilla HTML/JS or minimal static hosting.

### Flow

Upload → S3 store + hash → Bedrock structured extraction → Verify against source → Deterministic calculate (or block) → Store candidate → Human review disposition → Recovery package export.

All paths preserve evidence links. No autonomous external actions.
