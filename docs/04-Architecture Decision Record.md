# ADR-001: Adopt a Modular Monolith Architecture for MVP

## Status

Accepted

---

## Context

Portfolio OS is a new AI-powered investment platform being developed by a small cross-functional team.

The primary objective of Version 1 is to validate the product hypothesis, rapidly iterate on customer feedback, and deliver business value with minimal operational overhead.

The expected team size for the MVP is:

- 1 Product Lead
- 1 Engineering Lead
- 3 Full Stack Engineers
- 1 AI Engineer
- 1 QA Engineer
- 1 SRE

---

## Decision

Portfolio OS Version 1 will be implemented as a Modular Monolith.

The application will consist of independent business modules deployed as a single application.

Each module will encapsulate its own:

- Controllers
- Services
- Domain Model
- Repositories
- Business Logic

while sharing a common deployment unit and relational database.

---

## Rationale

The Modular Monolith architecture has been selected because it:

- Minimises operational complexity.
- Accelerates product delivery.
- Simplifies debugging and testing.
- Reduces infrastructure costs.
- Enables rapid product iteration.
- Preserves clear business boundaries for future service extraction.

---

## Consequences

### Advantages

- Faster development.
- Easier onboarding.
- Simpler deployment.
- Lower cloud costs.
- Easier local development.
- Easier debugging.

### Disadvantages

- Single deployment unit.
- Shared database.
- Limited independent scaling.

These limitations are acceptable for the MVP.

---

## Future Evolution

The architecture is intentionally designed so that individual modules can later be extracted into independent services.

Candidate services include:

- Recommendation Engine
- AI Intelligence
- Notifications
- Market Data

No code rewrites should be required when extracting these modules.
