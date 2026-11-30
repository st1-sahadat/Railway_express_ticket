# ADR 0001: Architecture and Technology Stack

## Status

Accepted (MongoDB selected)

## Context

The project needs a stack and architecture suitable for a learning-focused full-stack railway booking MVP with mocked data and simulated payments. Confirmed decisions: roles Passenger/Admin, mocked data, simulated booking/payment, whole-run seat reservation, 5-minute hold (subject to review), backend undecided.

## Decision (Proposed)

- Architecture: Modular Monolith (single deployable, module boundaries).
- Framework: Next.js (App Router, full-stack).
- Database: MongoDB.
- Authentication: Better Auth (role-based).
- Validation: Zod.
- Testing: Vitest + Playwright.

## Consequences

- Faster iteration and simpler operations for learners.
- Module boundaries enforce separation without distributed complexity.
- MongoDB requires app-level validation and careful transaction handling for holds/bookings.
- Better Auth abstracts auth details; security review still required.
- Recommendations are not finalized; require explicit approval.

## Alternatives Considered

- Next.js + Express.js: clearer REST separation but higher complexity.
- Relational database (PostgreSQL): stronger integrity but more schema rigidity.
- Custom auth: more learning depth but higher risk and effort.

## References

- `docs/01-product/PRD.md`
- `docs/02-requirements/SRS.md`
- `docs/04-architecture/TECH-STACK.md`
- `docs/04-architecture/ARCHITECTURE.md`
