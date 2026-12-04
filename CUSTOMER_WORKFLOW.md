# CUSTOMER_WORKFLOW.md

## Current customer workflow

1. Dispatcher or owner receives rate confirmation, BOL, POD, and later invoice/payment advice.
2. Documents sit in email or a shared folder.
3. Someone manually compares arrival/departure times against the free-time clause (if noticed).
4. Detention is billed only when someone remembers and has time; many loads are never checked.
5. Short payments are noticed only when the bank deposit is reconciled, often weeks later.
6. Recovery, if attempted, is a one-off email or call with incomplete evidence. Most items are written off.

Result: recoverable detention and short payments are left uncollected because the review cost exceeds the perceived value of any single load.

## Proposed customer workflow

1. Customer (or managed-service operator) uploads a completed-load package of synthetic or real documents into Freight Revenue Desk.
2. System stores the package and invokes Amazon Bedrock to extract only explicitly present contractual and timestamp fields, linking each extraction to source evidence.
3. Deterministic engine calculates supported detention or short-payment amounts, or marks the load INSUFFICIENT / CONFLICT / DUPLICATE.
4. Operator or customer reviews each candidate in the minimal UI: sees extracted fields, source snippets, calculation breakdown (or explicit block reason), and prior dispositions.
5. Reviewer approves, rejects, or requests more evidence. Approved items are packaged into a recovery package (summary + evidence links) for the customer to send to the broker or shipper.
6. Customer initiates the actual recovery outside the system. The desk records the outcome when the customer reports it.
7. Weekly or on-demand, the managed desk returns a recovery package and an audit log. No autonomous outreach or collection occurs.

The customer remains the sole decision-maker and the sole party that contacts counterparties. The service reduces review time and surfaces only evidence-backed items.
