# CUSTOMER_WORKFLOW.md

## Hypothesized current customer workflow (not measured in target segment)

1. Dispatcher or owner receives rate confirmation, BOL, POD, and later invoice/payment advice.
2. Documents sit in email or a shared folder.
3. Someone manually compares arrival/departure times against the free-time clause (if noticed).
4. Detention is billed only when someone remembers and has time; many loads are never checked.
5. Short payments are noticed only when the bank deposit is reconciled, often weeks later.
6. Recovery, if attempted, is a one-off email or call with incomplete evidence. Some items may be written off; prevalence unknown.

Hypothesis: some eligible amounts are missed because of review effort or incomplete evidence. Frequency, labor and collection outcomes are unmeasured.

## Proposed customer workflow

1. Customer (or managed-service operator) uploads a completed-load package of synthetic documents only into Freight Revenue Desk.
2. System stores the package and invokes Amazon Bedrock to extract only explicitly present contractual and timestamp fields, linking each extraction to source evidence.
3. Verifier checks contractual eligibility and agreed compensation, then deterministic engine calculates supported amounts or returns explicit blocked status and reason. No positive calculation when prerequisites fail.
4. Operator or customer reviews each candidate in the minimal UI: sees extracted fields, source snippets, calculation breakdown (or explicit block reason), and prior dispositions.
5. Reviewer approves, rejects, or requests more evidence. Approved items are packaged into a recovery package (summary + evidence links) for the customer to send to the broker or shipper.
6. Customer initiates the actual recovery outside the system. The desk records the outcome when the customer reports it.
7. Weekly or on-demand, the managed desk returns a recovery package and an audit log. No autonomous outreach or collection occurs.

The customer remains the sole decision-maker and the sole party that contacts counterparties. The service aims to reduce review time and surface only evidence-backed items; actual benefit is not yet measured.
