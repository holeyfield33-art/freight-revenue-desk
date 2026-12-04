# PRODUCT_INTENT.md

**Freight Revenue Desk**  
Smallest commercially meaningful AI-powered managed revenue recovery service for independent freight dispatch companies.

## Intent

Independent freight dispatch companies lose recoverable detention charges and short payments because review is manual, documents are inconsistent, and contractual terms are load-specific. Freight Revenue Desk identifies documented, contractually supported unpaid detention and short payments from completed loads using structured evidence. It packages recoverable items for human review and customer-initiated recovery. It does not invent missing terms, timestamps, or charges.

## Target outcome

Dispatch operators recover more documented accessorial revenue with less manual review time, while remaining in full control of every claim. The service is delivered as a managed desk: the provider runs the analysis on customer-supplied documents and returns review-ready recovery packages.

## Scope boundaries

- Synthetic demonstration data only.
- Amazon Bedrock performs a meaningful runtime function (structured extraction and evidence classification from load documents).
- All financial calculations are deterministic and outside the model.
- Human review required before any recovery action.
- No autonomous collection, payment processing, or external TMS integrations.
- Four development days. Minimal dependencies.

## Success for hackathon

A working demonstration that correctly handles the mandatory acceptance scenarios on synthetic load packages and produces reviewable recovery recommendations with linked evidence. Operating cost estimate remains low for small independent dispatch volumes.

## Non-claim

The desk does not guarantee collection. It only surfaces items that are supported by the documents and contractual terms present in the package. Missing or contradictory evidence is explicitly flagged and withheld from calculation.
