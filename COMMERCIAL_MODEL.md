# COMMERCIAL_MODEL.md

## Recurring managed-service delivery model

Freight Revenue Desk is delivered as a managed revenue recovery desk, not a self-serve SaaS tool.

### Customer engagement
- Independent freight dispatch company supplies completed-load packages (documents + basic load metadata) on a weekly or bi-weekly cadence, or on demand.
- Provider (or designated operator) runs the analysis, performs the mandatory human review, and returns a recovery package containing only approved, evidence-backed items.
- Customer uses the package to pursue recovery with brokers or shippers through their existing channels.
- Customer reports outcomes (collected, disputed, written off) back to the desk for audit completeness. Reporting is optional for the customer and does not affect the service fee.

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
Independent dispatch companies lack dedicated revenue-recovery staff. The value is the combination of AI-assisted evidence extraction and human review performed as a service, not the software license alone. The four-day implementation demonstrates the core identification and review loop; commercial packaging follows successful demonstration.
