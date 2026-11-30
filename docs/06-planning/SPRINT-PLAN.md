# Sprint Plan

## Railway Ticket Booking — Next Iteration

**Status:** Planning proposal — no implementation performed
**Scope:** Foundation and readiness closure, then a conditional authentication slice
**Capacity assumption:** One developer, one week, ~17 points. Adjust after the team confirms actual capacity.
**Point scale:** Relative complexity: `1` trivial, `2` small, `3` moderate, `5` complex, `8` split before committing.

---

## 1. Planning Baseline and Readiness Verdict

Sources reviewed: `AGENTS.md`, `PRODUCT-BACKLOG.md` (including DoR/DoD), `READINESS-REVIEW.md`, `PRD.md`, `SRS.md`, `ARCHITECTURE.md`, `TECH-STACK.md`, `ADR/0001-architecture.md`, `API-SPECIFICATION.md`, `DATABASE-DESIGN.md`, `USER-FLOWS.md`, `UI-UX-SPECIFICATION.md`, `TEST-PLAN.md`, and `SECURITY-ANALYSIS.md`.

| Source | Current signal | Planning impact |
| ------ | -------------- | --------------- |
| `AGENTS.md` | Confirmed decisions are approved | Authoritative constraints: mocked data, simulated payment, Passenger/Admin roles, whole-run reservation, 5-minute hold (subject to review). |
| `PRODUCT-BACKLOG.md` | Marked **Proposed (pending approval)** | Used as the prioritization source, but its DoR applies before development starts. |
| `READINESS-REVIEW.md` | **NOT READY FOR IMPLEMENTATION** | Blocker list must be cleared before feature work. |
| `PRD.md`, `SRS.md`, design and test docs | Draft / Proposed | Acceptance criteria can be planned, but not treated as final until approved. |
| `ADR/0001-architecture.md` and `TECH-STACK.md` | MongoDB appears selected in headers/status, but body text still says proposed/pending | Decision conflict must be reconciled before tooling or schema work. |
| `DATABASE-DESIGN.md` / `ERD.md` | PostgreSQL design marked "not selected" | Cannot be used directly as the approved schema; translate only after the DB decision is recorded. |

**Verdict:** **No backlog story currently satisfies DoR.** The highest-priority *ready* set is empty. The plan below therefore commits to a foundation/unblocking iteration first; feature work is conditional on the exit gates in §7.

---

## 2. Iteration Goal

> **Goal:** Clear the foundation blockers, establish a consistent approved technical baseline, and make the Epic 1 authentication slice Ready — without starting feature implementation in this plan.

**Committed iteration:** Sprint 0 — Foundation and Readiness
**Conditional follow-on:** Sprint 1 — Authentication vertical slice (Epic 1), only after Sprint 0 exit gates pass.

---

## 3. Highest-Priority Stories

### 3.1 Ready now

None. Per DoR, every candidate is blocked by at least one unresolved decision or missing design/API detail.

### 3.2 Priority order once gates are cleared

| Rank | Story | Source | Priority | Ready now? | Gate to become Ready | Points |
| ---- | ----- | ------ | -------- | ---------- | -------------------- | ------ |
| 1 | Reconcile foundation decisions | `READINESS-REVIEW.md` §7 + E0-1 | Must | No | Single approved ADR for DB, framework/API surface, auth mechanism, account policy, and hold-expiry mechanism. | 9 |
| 2 | Set up repo tooling/config | E0-2 | Must | No | Depends on rank 1; lint/format/type/test commands must be defined. | 3 |
| 3 | Create seed data scripts | E0-3 | Must | No | Depends on ranks 1–2 and an approved field-level data model. | 5 |
| 4 | Passenger registration/login | E1-1 | Must (MVP) | No | Depends on E0; guest-checkout/account decision must be closed. | 5 |
| 5 | Admin login | E1-2 | Must | No | Admin provisioning approach must be approved; no self-registration. | 3 |
| 6 | Role-based route protection | E1-3 | Must | No | Depends on E1-1/E1-2 and approved RBAC from `SRS.md` §5. | 4 |
| 7 | Admin catalog CRUD | E2-1..E2-5 | Must | No | Defer: depends on E1 and approved catalog design/API schema detail. | 8+ each |
| 8 | Booking/payment/hold flows | E3–E4 | Must | No | Defer: cancellation/pricing/expiry decisions unresolved. | 8+ each |
| 9 | Cancellation | E5 | Should | No | Defer: policy approval required. | TBD |

**Committed this iteration:** ranks 1–3 (17 points). Ranks 4–6 are planned in §6 but are **not committed**.

---

## 4. Dependency Check

| Story | Depends on | Current blocker | Unblocks | Iteration effect |
| ----- | ---------- | --------------- | -------- | ---------------- |
| Rank 1: foundation decisions | Approved constraints in `AGENTS.md` | ADR/status conflict, DB reconciliation, framework decision, auth mechanism, guest checkout, hold expiry | Tooling, schema, seed data, Epic 1 | Must be cleared first. |
| Rank 2: tooling | Rank 1 | Cannot choose DB/auth/test tooling while stack is unsettled | Lint/type gates, tests, CI | Included after rank 1. |
| Rank 3: seed data | Rank 1, Rank 2, field-level model | `SRS.md` A-07; PostgreSQL design not selected | Search/catalog demos, auth admin provisioning | Included after ranks 1–2. |
| E1-1 / E1-2 | E0, account policy, auth mechanism | `SRS.md` A-01 and A-04 | E1-3, protected admin pages | Conditional follow-on. |
| E1-3 | E1-1, E1-2, RBAC table | Server-side enforcement approach not confirmed | E2 admin features | Conditional follow-on. |
| E2 catalog CRUD | E1, approved catalog schema/API details | API resource schemas are placeholders (`API-SPECIFICATION.md` §§3–6) | Search and seat availability | Deferred. |
| E3 holds/search | E2, hold-expiry mechanism | Expiry mechanism and time-manipulation test approach TBD | Booking | Deferred. |
| E4 booking/payment | E3, pricing/currency model | Pricing/currency undefined; payment idempotency needs test strategy | Confirmation/history | Deferred. |
| E5 cancellation | E4, cancellation policy | Policy undefined | Admin override | Deferred. |
| E7 tests | Each implemented feature | Test DB strategy TBD (`TEST-PLAN.md` §7) | DoD test gate | Add tests with each story, not as a late phase. |

---

## 5. Committed Iteration Backlog — Sprint 0

All tasks must additionally satisfy the DoD checklist in `PRODUCT-BACKLOG.md`.

### Story R0-1 — Close foundation readiness blockers (9 points)

**Story acceptance criteria**

- One approved ADR set is consistent with `ARCHITECTURE.md`, `TECH-STACK.md`, `DATABASE-DESIGN.md`, and `ERD.md`.
- Framework/API surface, auth mechanism, account policy, and hold-expiry mechanism are decided or explicitly deferred with an owner.
- Affected ambiguities in `SRS.md` §11 and `READINESS-REVIEW.md` §7 are closed or updated.
- A reviewer confirms that E0-2 and E0-3 satisfy DoR.

| Task | Description | Points | Acceptance criteria |
| ---- | ----------- | ------ | ------------------- |
| SP0-1 | Reconcile database decision. | 2 | ADR status and decision text agree; selected DB is named once; alternative DB docs are marked as alternatives; ERD/design docs no longer contradict the ADR. |
| SP0-2 | Confirm framework and API surface. | 2 | Decision recorded for full-stack framework vs separate REST service; `API-SPECIFICATION.md` status updated to match; no unresolved "backend undecided" statement remains in approved docs. |
| SP0-3 | Confirm auth mechanism and account policy. | 2 | Auth library/mechanism and Passenger/Admin account rules recorded; guest-checkout vs required accounts closed; `SRS.md` A-01/A-04 and RBAC table updated; admin provisioning documented. |
| SP0-4 | Confirm hold-expiry mechanism and pricing/currency treatment. | 2 | Cron vs on-read expiry recorded; 5-minute hold status resolved or explicitly approved as-is; pricing/currency either defined or formally deferred with owner and affected epics marked blocked. |
| SP0-8 | Align documentation statuses and folder structure. | 1 | `docs/README.md` matches actual folders; document statuses are consistent; traceability references still resolve; no approved decision changed silently. |

### Story E0-2 — Repo tooling/config (3 points)

**Story acceptance criteria**

- Linting, formatting, TypeScript checking, unit/integration tests, and E2E tooling are configured and documented.
- Commands exit successfully on the clean scaffold.
- No secrets are present; `.env.example` contains keys only.

| Task | Description | Points | Acceptance criteria |
| ---- | ----------- | ------ | ------------------- |
| SP0-5 | Establish tooling baseline. | 3 | Lint/format/type commands exit `0`; Vitest and Playwright smoke tests run green; `.env.example` and `.gitignore` prevent secret commits; test DB strategy recorded per `TEST-PLAN.md` §7. |

### Story E0-3 — Seed data scripts (5 points)

**Story acceptance criteria**

- Deterministic seed data exists for the minimum catalog and roles.
- Reset/re-seed behavior is documented and tested.
- Seed data contains no real PII, secrets, or bookings that depend on unresolved policy/pricing.

| Task | Description | Points | Acceptance criteria |
| ---- | ----------- | ------ | ------------------- |
| SP0-6 | Define approved field-level data model. | 3 | Constraints for users, stations, trains, routes, runs, seats, holds, bookings, and payments are defined for the selected DB; one-active-hold and one-booking-per-seat/run invariants documented; `SRS.md` A-07 closed. |
| SP0-7 | Create seed fixtures and reset script. | 2 | Stations, trains, routes, runs, seats, one passenger, and one admin are seeded deterministically; repeated run/reset is safe; smoke test verifies counts and uniqueness; no secrets or real PII. |

**Sprint 0 total:** 17 points.

---

## 6. Conditional Follow-On — Sprint 1 (Not Committed)

Only plan this after Sprint 0 exit gates pass and each story satisfies DoR.

| Task | Description | Points | Acceptance criteria |
| ---- | ----------- | ------ | ------------------- |
| SP1-1 | Wire approved auth module and session config. | 3 | Approved auth library integrated; session cookies follow `SECURITY-ANALYSIS.md` §1; `/auth/me` returns current user; no secrets in repo. |
| SP1-2 | Implement Passenger registration and login. | 3 | Valid credentials register/login; invalid input and duplicate email use the standard error format from `API-SPECIFICATION.md` §16; redirects follow `USER-FLOWS.md` §1. |
| SP1-3 | Implement logout and session invalidation. | 3 | Logout invalidates the session; protected pages redirect to login; replayed logged-out session is rejected; tests cover both paths. |
| SP1-4 | Provision Admin account. | 2 | Admin is created by seed/manual process only; Passenger cannot self-register as Admin; admin login succeeds. |
| SP1-5 | Enforce server-side RBAC. | 3 | Admin endpoints require Admin role; passenger-owned data is not exposed to other passengers; denied requests return 403 and mutate nothing (`SRS.md` §5). |
| SP1-6 | Add auth test suite. | 3 | Unit, API, and E2E tests cover invalid credentials, duplicate email, unauthorized/forbidden access, and logout; full suite green. |
| SP1-7 | Update auth documentation and close DoD checks. | 1 | API spec, SRS status, UI status, and user guide reflect implemented behavior; no Critical/High defects remain. |

**Sprint 1 candidate total:** 18 points. Split into two iterations if capacity is below 18 points.

---

## 7. Exit Gates and Definition of Ready for Next Iteration

Sprint 0 is complete only when all of the following are true:

- [ ] All Sprint 0 tasks satisfy the DoD in `PRODUCT-BACKLOG.md`.
- [ ] No statement in approved docs contradicts the selected DB, framework, auth mechanism, or account policy.
- [ ] Hold-expiry mechanism is approved or explicitly deferred with owner and affected epics marked blocked.
- [ ] Field-level model constraints are approved and seed data is reproducible.
- [ ] Lint, format, type-check, unit, and E2E commands are green.
- [ ] Each conditional Sprint 1 story has linked requirement IDs, AC, dependencies, designs/API sections, edge cases, and a size that fits the iteration.
- [ ] No blocker from `READINESS-REVIEW.md` §7 remains open for Epic 1.

If any gate fails, do not start Sprint 1; refine the backlog instead.

---

## 8. Technical Risks

| ID | Risk | Severity | Affected work | Mitigation / gate |
| -- | ---- | -------- | ------------- | ----------------- |
| R1 | Decision/status conflict: ADR header says accepted, body says proposed; DB docs disagree. | High | R0-1, all later work | SP0-1/SP0-2; require one approved ADR as source of truth. |
| R2 | MongoDB consistency: transactions need a replica set, and index/uniqueness semantics differ from the PostgreSQL design. | High | E3, E4, SP0-6 | Remap invariants to the selected DB in SP0-6; prove them with concurrency tests before hold/booking stories. |
| R3 | Hold-expiry mechanism unresolved; tests need deterministic time control. | High | E3, E7 | SP0-4 must choose mechanism; `TEST-PLAN.md` time manipulation ambiguity closed before implementation. |
| R4 | Auth/account policy unresolved; guest checkout would change E1 scope. | High | E1, E4 | SP0-3 closes `SRS.md` A-01/A-04 before Sprint 1. |
| R5 | RBAC enforced only in UI, allowing server-side bypass. | High | E1, E2, E6 | SP1-5 requires server-side checks and negative tests. |
| R6 | Test DB strategy and reset approach undecided. | Medium | E0-2, E7 | SP0-5 records strategy and proves reset in seed smoke test. |
| R7 | Field-level constraints and pricing/currency undefined. | Medium | E2, E4 | SP0-6 closes data model ambiguity; pricing/currency deferred explicitly if not approved. |
| R8 | Next.js version-specific APIs may differ from common patterns. | Medium | E0-2, Sprint 1 | Follow `AGENTS.md`: read relevant local Next docs before writing code; verify with smoke tests. |
| R9 | Secrets or real PII committed through seed/config work. | Medium | E0-2, E0-3 | `.env.example` keys only, `.gitignore`, seeded fake data, review check in DoD. |
| R10 | Scope creep into cancellation, ticket format, or admin override. | Medium | E5, E4, E6 | Keep these out until policy/format decisions are approved; backlog status remains unchanged. |

---

## 9. Out of Scope for This Iteration

- Cancellation/refund policy implementation (E5).
- Seat holds, booking creation, and simulated payment (E3–E4).
- Ticket format (QR/PDF) decisions or generation.
- Admin catalog CRUD UI (E2) beyond data model and seed fixtures.
- Production hardening, MFA, rate limiting beyond documented learning scope.
- Any application code change from this planning document.

---

## 10. Traceability

| Plan artifact | Source |
| ------------- | ------ |
| Priorities and epics | `docs/06-planning/PRODUCT-BACKLOG.md` |
| Ready/Done criteria | `docs/06-planning/PRODUCT-BACKLOG.md` §§Definition of Ready / Definition of Done |
| Blockers and conflicts | `docs/06-planning/READINESS-REVIEW.md` §§2, 7 |
| User stories and requirements | `docs/01-product/PRD.md` §9; `docs/02-requirements/SRS.md` §§3, 8, 10 |
| API behavior and errors | `docs/04-architecture/API-SPECIFICATION.md` §§13–16 |
| Architecture constraints | `docs/04-architecture/ARCHITECTURE.md`, `docs/04-architecture/ADR/0001-architecture.md` |
| Data constraints | `docs/03-design/DATABASE-DESIGN.md` (alternative only until reconciled) |
| Test expectations | `docs/05-quality/TEST-PLAN.md` §§1–4, 7 |
| Security expectations | `docs/05-quality/SECURITY-ANALYSIS.md` §§1–4 |
