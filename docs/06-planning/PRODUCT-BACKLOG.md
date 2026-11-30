# Product Backlog

## Railway Ticket Booking — MVP

**Status:** Proposed (pending approval)

---

## Definition of Ready (DoR)

A task or user story is **Ready** only when every criterion below is satisfied. An item with an unchecked criterion stays in the backlog and is not started. Evidence (links to requirement IDs, designs, or decisions) should be recorded on the item so readiness can be checked without a meeting.

- [ ] **Clear description and scope.** One-sentence outcome, epic/task ID, and explicit in/out of scope; no feature outside approved documentation (AGENTS.md).
- [ ] **Business requirements and user story.** Linked PRD/SRS requirement IDs and a story in "As a Passenger/Admin, I want … so that …" form, using the roles in `SRS.md` §2.2.
- [ ] **Acceptance criteria.** Testable criteria (given/when/then or checklist) for both success and failure paths, traceable to requirement IDs.
- [ ] **Dependencies identified.** Blocking epics, decisions, and ADRs named by ID or path; any unresolved blocker in `READINESS-REVIEW.md` §7 or **Open Dependencies / Blockers** below keeps the item Not Ready.
- [ ] **Relevant designs and API specifications available.** Applicable user flows, UI/UX spec, ERD/database design, and API sections linked. If the backend/database choice is still undecided, the item is held until an approved ADR exists.
- [ ] **Edge cases and validation rules identified.** Edge cases and boundary/validation rules are captured in the acceptance criteria or linked from `SRS.md` §3.6 and `TEST-PLAN.md` §§3–4.
- [ ] **Task is sufficiently small and understandable.** One developer can implement and demo it within a single slice/iteration; split it if it spans multiple unrelated decisions or epics.

## Definition of Done (DoD)

A task or feature is **Done** only when every criterion below is satisfied for the delivered change. Partial work is reported as incomplete; evidence (PR, test run, or demo note) should be linked on the item.

- [ ] **All acceptance criteria satisfied.** Each criterion from the Ready item has been demonstrated and none has been dropped or silently narrowed.
- [ ] **Implementation follows approved architecture.** Code matches the approved ADR(s) and the architecture, tech-stack, and database-design docs; deviations require a new or updated approved ADR before merge.
- [ ] **Input validation and error handling implemented.** Boundary validation and error responses follow `API-SPECIFICATION.md` §§13, 15–16; invalid input and expected failures produce documented results with no unhandled exceptions in normal flows.
- [ ] **Authentication and authorization verified where applicable.** Role and ownership rules from `SRS.md` §5 and `SECURITY-ANALYSIS.md` §2 are checked for protected endpoints; denied requests return 401/403 and cause no data mutation.
- [ ] **Relevant automated tests written and passing.** Tests cover changed behavior at the levels defined in `TEST-PLAN.md` §§1–4; the full suite is green locally/CI, including concurrency and hold-expiry cases where relevant.
- [ ] **Linting and type checking pass.** Project lint and TypeScript checks exit with zero errors, plus formatting checks where configured; no new suppressions or ignored failures are introduced.
- [ ] **Code reviewed.** Changes are reviewed (peer review preferred; self-review acceptable for solo learning work), with review comments resolved or explicitly waived and recorded.
- [ ] **Relevant documentation updated.** Backlog status and any affected SRS, API, design, or user-guide docs are updated; decisions are recorded in `docs/decisions/`; no approved decision is changed silently.
- [ ] **No known critical or high-severity defects.** Defects found in the changed flow are triaged; none of Critical/High severity remain open. Lower-severity items are recorded with an owner and any learning-scope waiver is explicit.

---

## Epic 0: Project Foundation

- **Priority:** Must
- **Tasks:**
  - E0-1: Finalize technology stack (DB, auth, framework) — depends on approvals.
  - E0-2: Set up repo tooling/config (lint, format, TS) — after stack approval.
  - E0-3: Create seed data scripts.
- **Acceptance:** Approved ADR + running dev environment.

## Epic 1: Authentication & Accounts (Vertical Slice)

- **Priority:** Must (MVP)
- **Tasks:**
  - E1-1: Implement passenger registration/login.
  - E1-2: Implement admin login (provisioned accounts).
  - E1-3: Role-based route protection.
- **Dependencies:** E0.
- **Acceptance:** Passenger can register/login; admin can login; unauthorized blocked.

## Epic 2: Catalog Management (Admin)

- **Priority:** Must
- **Tasks:**
  - E2-1: Station CRUD.
  - E2-2: Train CRUD.
  - E2-3: Route CRUD.
  - E2-4: Run/schedule CRUD.
  - E2-5: Seat management.
- **Dependencies:** E1.
- **Acceptance:** Admin can manage master data; changes reflect in search/availability.

## Epic 3: Search & Seat Selection

- **Priority:** Must
- **Tasks:**
  - E3-1: Train search by origin/destination/date.
  - E3-2: Display run list + availability count.
  - E3-3: Seat map view.
  - E3-4: Seat selection + 5-min hold.
- **Dependencies:** E2.
- **Acceptance:** Passenger can search and hold seats; hold expiry releases.

## Epic 4: Booking & Simulated Payment

- **Priority:** Must
- **Tasks:**
  - E4-1: Booking creation from hold.
  - E4-2: Simulated payment endpoint.
  - E4-3: Confirmation + booking reference.
  - E4-4: Booking history.
- **Dependencies:** E3.
- **Acceptance:** End-to-end booking completes; failed payment doesn't confirm.

## Epic 5: Cancellation (Policy TBD)

- **Priority:** Should
- **Tasks:**
  - E5-1: Define cancellation/refund policy (doc approval).
  - E5-2: Implement passenger cancellation.
  - E5-3: Admin override cancellation (Could).
- **Dependencies:** E4, policy approval.
- **Acceptance:** Cancellation releases seats per approved policy.

## Epic 6: Admin Monitoring

- **Priority:** Must
- **Tasks:**
  - E6-1: View all bookings.
  - E6-2: View active holds.
- **Dependencies:** E4.
- **Acceptance:** Admin can monitor activity.

## Epic 7: Quality & Testing

- **Priority:** Must
- **Tasks:**
  - E7-1: Unit tests for modules.
  - E7-2: API tests.
  - E7-3: E2E tests for main flows.
  - E7-4: Concurrency tests for double booking.
- **Dependencies:** Epics 1-6.
- **Acceptance:** Test suite covers implemented features.

## Vertical Slices

1. Slice A: Auth + Admin catalog + search (read-only) — validates data flow.
2. Slice B: Seat selection + hold + expiry.
3. Slice C: Booking + simulated payment + history.
4. Slice D: Admin monitoring + cancellation.

## Open Dependencies / Blockers

- Technology stack approval.
- Database choice reconciliation.
- Cancellation policy.
- Guest checkout decision.
- Auth mechanism.
- Pricing/currency model.
