# Readiness Review

## Railway Ticket Booking — MVP

**Conclusion:** NOT READY FOR IMPLEMENTATION

---

## 1. Requirement Gaps

- Cancellation/refund policy undefined (SRS A-03, PRD §12).
- Guest checkout vs accounts required undecided (SRS A-04).
- Seat hold extension not specified (SRS A-02).
- Data model field constraints not defined (SRS A-07).
- Pricing/currency model undefined.
- Ticket format (QR/PDF) undefined (API A-03).
- Hold expiry mechanism undecided (cron vs on-read).

## 2. Conflicting Decisions

- Database choice conflict: TECH-STACK.md recommends MongoDB; DATABASE-DESIGN.md/ERD.md design PostgreSQL. Must reconcile (ADR update).
- Backend technology previously "undecided"; TECH-STACK proposes Next.js but not finalized.
- Empty legacy doc folders (docs/api, architecture, decisions, domain, requirements, testing, user-guides) vs numbered folders; structure should be consolidated.

## 3. Domain Relationships & Constraints

- Seat uniqueness per run enforced via partial/unique indexes (PostgreSQL) — OK if PostgreSQL chosen.
- Whole-run reservation only; segment booking deferred — consistent.
- Hold expiry and conversion flow defined at high level; mechanism TBD.

## 4. API Coverage

- OpenAPI covers core endpoints but lacks full schema detail for all resources (stations/trains/etc. only placeholders).
- Idempotency specified for payments; booking idempotency recommended but not required.
- Pagination/filtering specifics TBD.

## 5. Security

- Auth mechanism undecided; security analysis recommends established library.
- Rate limiting and CSRF strategy TBD.
- No MFA (acceptable for learning scope but document).

## 6. Missing Tests

- Concurrency tests planned but time manipulation strategy TBD.
- Cancellation tests blocked on policy.
- Performance/accessibility only smoke-level (acceptable for learning scope).

## 7. Blockers (Must Resolve Before Implementation)

1. Reconcile database choice (MongoDB vs PostgreSQL) and update ADR/TECH-STACK.
2. Finalize backend framework decision (Next.js full-stack vs +Express).
3. Define cancellation/refund policy.
4. Decide guest checkout vs required accounts.
5. Finalize authentication mechanism.
6. Define pricing/currency model.
7. Consolidate documentation folder structure.
8. Approve hold duration (5 min) and expiry mechanism.

## 8. Unresolved Decisions (Non-blocking but needed)

- Seat hold extension.
- Ticket format.
- Admin override cancellation (Could).
- Multiple passengers per booking.
- Pagination/filtering specifics.
- Test database strategy.

## 9. Conclusion

NOT READY FOR IMPLEMENTATION until blockers are resolved and decisions approved. Once blockers cleared, proceed with Epic 0/1 vertical slices.
