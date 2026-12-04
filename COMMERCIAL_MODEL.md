# COMMERCIAL_MODEL.md

## Recurring managed-service delivery model

Freight Revenue Desk is delivered as a managed revenue recovery desk, not a self-serve SaaS tool.

### Customer engagement
- Independent freight dispatch company supplies completed-load packages (documents + basic load metadata) on a weekly or bi-weekly cadence, or on demand.
- Provider (or designated operator) runs the analysis, performs the mandatory human review, and returns a recovery package containing only approved, evidence-backed items.
- Customer uses the package to pursue recovery with brokers or shippers through their existing channels.
- Customer reports outcomes (collected, disputed, written off) back to the desk for audit completeness. Reporting is optional under a flat retainer; a future success-fee model would require verified collections, buyer acceptance and appropriate legal review. Prefer testing flat retainer first; no collection activity by the desk.

### Pricing (initial commercial hypothesis)
- Monthly retainer sized to expected load volume (example: $400–800/month for 100–200 loads), or
- Success-based component (example: 15–25 % of amounts the customer subsequently collects from items identified by the desk), with a modest base retainer to cover review labor.
- Exact commercial terms are outside the hackathon scope and will be validated with target customers after demonstration.

### Provider responsibilities
- Operate the AWS environment.
- Ensure Bedrock extraction and deterministic calculation remain within the stated evidence rules.
- Perform or oversee human review.
- Deliver recovery packages and audit logs.
- Maintain synthetic-data demonstration capability for onboarding.

### Customer responsibilities
- Supply complete load packages.
- Make final recovery decisions and perform all external communication and collection.
- Report outcomes if desired.

### Why managed
Whether target dispatch companies lack dedicated recovery staff or will pay for this desk is unverified. The value is the combination of AI-assisted evidence extraction and human review performed as a service, not the software license alone. The four-day implementation demonstrates the core identification and review loop; commercial packaging follows successful demonstration.

## Validation and economics
Published industry detention figures do not establish target-segment recoverable amounts. Short-pay prevalence, buyer willingness to pay, claim volumes and recovery rate are unknown. Price examples above are hypotheses, not validated offers. Measure operator minutes per reviewed load, blocked rate, false positives, inference retries/token use and actual AWS usage on synthetic qualification. Direct service cost = review hours × loaded hourly labor cost + AWS charges + other direct support costs. A paid pilot on authorized real data is required to validate customer ROI, service contribution and collection outcomes; none is authorized in the MVP. Avoid claiming savings or recovery based on synthetic output.
