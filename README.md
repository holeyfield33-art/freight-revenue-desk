# Freight Revenue Desk (FRD-001)

Product definition for the AWS MSP AI Hackathon — Track 2.

Smallest commercially meaningful AI-powered managed revenue recovery service for independent freight dispatch companies.

Identifies documented unpaid detention charges and short payments from completed freight loads.

## Documents

- [SDLC and maintenance](SDLC.md)

- [PRODUCT_INTENT.md](PRODUCT_INTENT.md)
- [REQUIREMENTS.md](REQUIREMENTS.md)
- [CUSTOMER_WORKFLOW.md](CUSTOMER_WORKFLOW.md)
- [ACCEPTANCE_CRITERIA.md](ACCEPTANCE_CRITERIA.md)
- [UI_SPEC.md](UI_SPEC.md)
- [NON_GOALS.md](NON_GOALS.md)
- [COMMERCIAL_MODEL.md](COMMERCIAL_MODEL.md)

Architecture accepted for integration into main by the owner; application implementation and AWS spend/deployment require separate authorization. See [architecture](ARCHITECTURE.md), [high-level design](HLD.md), [data contract](DATA_CONTRACT.md), [API](API_SPEC.md) and [implementation plan](IMPLEMENTATION_PLAN.md). Synthetic demonstration data only. Amazon Bedrock performs a meaningful runtime function. Financial calculations are deterministic. Human review is mandatory.
