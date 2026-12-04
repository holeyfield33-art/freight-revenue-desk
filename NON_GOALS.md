# NON_GOALS.md

The following are explicitly out of scope for the four-day synthetic hackathon implementation; commercial launch needs separate validation and authorization:

- Autonomous collection, dunning emails, or payment processing.
- Integration with any Transportation Management System (TMS), accounting system, or carrier portal.
- Use of any existing Aletheia components, kernels, or provenance systems.
- Invention or defaulting of missing contractual terms, free time, rates, or timestamps.
- Real customer data or live broker/shipper connections. Synthetic demonstration data only.
- Multi-tenant billing, complex role-based access, or white-label branding.
- Advanced analytics, predictive models, or trend reporting.
- Mobile applications or native clients.
- OCR and scanned/image-only PDF support. Synthetic text and text-layer PDF only; unsupported documents return an explicit block.
- Automated legal or contractual interpretation beyond extraction of explicitly stated fields.
- Support for layover, lumper, or other accessorials in the initial release.
- Continuous monitoring of open loads or real-time GPS ingestion.

Any feature not required to demonstrate the eight mandatory acceptance scenarios on synthetic data is deferred.

Deferred production capabilities: OCR for scans, controlled authenticated customer uploads, production tenant isolation and onboarding. See ARCHITECTURE.md for extension boundaries; unrestricted anonymous uploads are not a future goal.
