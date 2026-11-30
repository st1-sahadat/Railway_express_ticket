# Software Requirements Specification (SRS)

## Railway Ticket Booking — MVP

**Source:** `docs/01-product/PRD.md` (Draft)
**Status:** Draft for review
**Scope:** Learning-focused full-stack web application

---

## 1. Introduction

### 1.1 Purpose

This SRS translates the PRD into testable, uniquely identified requirements for the Railway Ticket Booking MVP. It does not repeat PRD content; it references PRD sections where context is needed.

### 1.2 Scope

In scope: mocked railway data, simulated booking and payment, Passenger and Admin roles, MVP whole-run seat reservation, 5-minute temporary seat hold (subject to review). Out of scope per PRD §8.

### 1.3 Definitions

- **Hold:** A temporary reservation of selected seats for a fixed duration.
- **Booking:** A confirmed ticket record created after successful simulated payment.
- **Run:** A single train service instance on a given date (whole-run reservation in MVP).

### 1.4 References

- `AGENTS.md` (confirmed decisions)
- `docs/01-product/PRD.md`

---

## 2. Overall Description

### 2.1 Product Perspective

Self-contained learning application. No external railway or payment systems. Data is mocked/seeded.

### 2.2 User Classes

- Passenger (PRD §3.1)
- Admin (PRD §3.2)

### 2.3 Constraints (Business / Technical)

- BC-01: Railway data is mocked; no real railway integration (AGENTS.md).
- BC-02: Booking and payment are simulated; no real payment processing (AGENTS.md).
- BC-03: MVP reserves seats for the entire train run; no segment-based logic (AGENTS.md).
- BC-04: Temporary seat hold duration is 5 minutes, subject to requirements review (AGENTS.md).
- BC-05: Backend technology is undecided; requirements must remain technology-neutral (AGENTS.md).
- BC-06: No secrets exposed or committed (AGENTS.md).
- BC-07: Features not in approved documentation must not be implemented (AGENTS.md).

---

## 3. Functional Requirements

Priority tags: **M** = Must, **S** = Should, **C** = Could, **W** = Won't (this release).

### 3.1 Authentication & Accounts

| ID         | Requirement                                                                        | Priority | Traceability                |
| ---------- | ---------------------------------------------------------------------------------- | -------- | --------------------------- |
| FR-AUTH-01 | The system shall allow a Passenger to register an account.                         | S        | PRD US-P (accounts implied) |
| FR-AUTH-02 | The system shall allow a Passenger to log in and log out.                          | M        | PRD US-P                    |
| FR-AUTH-03 | The system shall allow an Admin to log in and log out.                             | M        | PRD US-A                    |
| FR-AUTH-04 | The system shall distinguish Passenger vs Admin permissions.                       | M        | PRD §3                      |
| FR-AUTH-05 | Admin accounts shall be provisioned by seed/manual process, not self-registration. | S        | PRD §10                     |

**Ambiguity A-01:** Authentication mechanism (session/JWT/etc.) is undecided (PRD §12). Requirements are mechanism-neutral.

### 3.2 Train Search & Schedule

| ID         | Requirement                                                                | Priority | Traceability  |
| ---------- | -------------------------------------------------------------------------- | -------- | ------------- |
| FR-SRCH-01 | The system shall allow searching trains by origin, destination, and date.  | M        | PRD US-P1     |
| FR-SRCH-02 | The system shall display matching trains with departure and arrival times. | M        | PRD US-P1, P2 |
| FR-SRCH-03 | The system shall indicate seat availability count per train/run.           | M        | PRD US-P2     |
| FR-SRCH-04 | The system shall return no results gracefully when no trains match.        | S        | —             |

### 3.3 Seats & Holds

| ID         | Requirement                                                                                    | Priority | Traceability         |
| ---------- | ---------------------------------------------------------------------------------------------- | -------- | -------------------- |
| FR-SEAT-01 | The system shall display a seat map/availability for a selected train run.                     | M        | PRD US-P2            |
| FR-SEAT-02 | A Passenger shall be able to select one or more available seats.                               | M        | PRD US-P2, §10       |
| FR-SEAT-03 | Selected seats shall be placed on a temporary hold for 5 minutes.                              | M        | PRD US-P3, AGENTS.md |
| FR-SEAT-04 | Held seats shall be unavailable to other users during the hold.                                | M        | PRD US-P3            |
| FR-SEAT-05 | On hold expiry, seats shall be released and become bookable.                                   | M        | PRD §11              |
| FR-SEAT-06 | A Passenger shall be able to extend or re-hold only if seats are still available (assumption). | C        | PRD §10              |
| FR-HOLD-01 | The system shall record hold start time and expiry time.                                       | M        | —                    |
| FR-HOLD-02 | The system shall prevent booking of expired holds.                                             | M        | —                    |

**Ambiguity A-02:** Whether a Passenger may extend a hold is not specified (PRD §12). FR-SEAT-06 marked Could and flagged.

### 3.4 Booking & Payment (Simulated)

| ID         | Requirement                                                                       | Priority | Traceability |
| ---------- | --------------------------------------------------------------------------------- | -------- | ------------ |
| FR-BOOK-01 | The system shall create a booking only after simulated payment succeeds.          | M        | PRD §10      |
| FR-BOOK-02 | The system shall generate a unique booking reference.                             | M        | PRD US-P4    |
| FR-BOOK-03 | The system shall store booking details (passenger, train run, seats, status).     | M        | PRD US-P4    |
| FR-BOOK-04 | The system shall mark held seats as booked upon confirmation.                     | M        | —            |
| FR-PAY-01  | The system shall simulate payment and return success/failure.                     | M        | PRD US-P4    |
| FR-PAY-02  | On simulated payment failure, holds shall remain until expiry.                    | S        | —            |
| FR-BOOK-05 | A Passenger shall view their own bookings.                                        | M        | PRD US-P5    |
| FR-BOOK-06 | A Passenger shall cancel a booking within policy, releasing seats.                | S        | PRD US-P6    |
| FR-BOOK-07 | Cancellation policy and refund simulation shall be defined before implementation. | M        | PRD §10, §12 |

**Ambiguity A-03:** Cancellation/refund policy undefined (PRD §12). FR-BOOK-06/07 gated on policy approval.

### 3.5 Admin Management

| ID        | Requirement                                              | Priority | Traceability           |
| --------- | -------------------------------------------------------- | -------- | ---------------------- |
| FR-ADM-01 | Admin shall create/read/update/delete mocked trains.     | M        | PRD US-A1              |
| FR-ADM-02 | Admin shall create/read/update/delete routes.            | M        | PRD US-A1              |
| FR-ADM-03 | Admin shall create/read/update/delete schedules/runs.    | M        | PRD US-A1              |
| FR-ADM-04 | Admin shall create/read/update/delete seats for a train. | M        | PRD US-A2              |
| FR-ADM-05 | Admin shall view all bookings.                           | M        | PRD US-A3              |
| FR-ADM-06 | Admin shall view active holds.                           | M        | PRD US-A3              |
| FR-ADM-07 | Admin shall cancel/override a booking.                   | C        | PRD US-A4 (assumption) |
| FR-ADM-08 | Admin changes shall reflect in seat availability.        | M        | PRD US-A2              |

### 3.6 Validation

| ID        | Requirement                                                                    | Priority |
| --------- | ------------------------------------------------------------------------------ | -------- |
| FR-VAL-01 | Input validation on all user inputs (origin/destination/date, seat IDs, etc.). | M        |
| FR-VAL-02 | Date must be a valid, non-past date for search (assumption: future or today).  | S        |
| FR-VAL-03 | Origin and destination must differ.                                            | M        |
| FR-VAL-04 | Selected seats must be available at hold time.                                 | M        |
| FR-VAL-05 | Hold/booking operations require authenticated Passenger.                       | M        |

**Ambiguity A-04:** Whether guest checkout is allowed is undecided (PRD §12); FR-VAL-05 assumes accounts required. Marked assumption.

---

## 4. Non-Functional Requirements

| ID     | Category        | Requirement                                                   | Priority |
| ------ | --------------- | ------------------------------------------------------------- | -------- |
| NFR-01 | Maintainability | Code shall be modular and typed.                              | M        |
| NFR-02 | Testability     | All implemented features shall have automated tests.          | M        |
| NFR-03 | Simplicity      | Avoid unnecessary dependencies and abstractions.              | M        |
| NFR-04 | Documentation   | Follow approved documentation; read only relevant docs.       | M        |
| NFR-05 | Security        | No secrets exposed or committed.                              | M        |
| NFR-06 | Usability       | Web UI usable on desktop browsers (mobile not required).      | S        |
| NFR-07 | Reliability     | Expired holds release seats automatically.                    | M        |
| NFR-08 | Performance     | Reasonable response for learning-scale data (no SLA defined). | C        |

**Ambiguity A-05:** No performance thresholds defined (PRD non-goal: no production-grade performance). NFR-08 kept Could.

---

## 5. Role Permissions (RBAC)

| Capability                         | Passenger    | Admin                                 |
| ---------------------------------- | ------------ | ------------------------------------- |
| Register/login                     | Yes          | Login only (provisioned)              |
| Search trains                      | Yes          | Yes                                   |
| View seat map                      | Yes          | Yes                                   |
| Select/hold seats                  | Yes          | No (or admin override? not specified) |
| Complete booking                   | Yes          | No                                    |
| View own bookings                  | Yes          | No (views all)                        |
| Cancel own booking                 | Yes (policy) | Yes (override, Could)                 |
| CRUD trains/routes/schedules/seats | No           | Yes                                   |
| View all bookings/holds            | No           | Yes                                   |

**Ambiguity A-06:** Whether Admin may create bookings on behalf of passengers is not specified. Not included (default no).

---

## 6. Business Constraints (summary)

See §2.3 (BC-01..BC-07). These mirror AGENTS.md confirmed decisions and must not be changed silently.

---

## 7. Validation Requirements (summary)

See FR-VAL-01..FR-VAL-05. Additional cross-field validations to be defined per approved data model (not yet approved).

**Ambiguity A-07:** Data model and field-level constraints are not yet defined; deferred to design phase.

---

## 8. Testable Acceptance Criteria

| Req ID        | Acceptance Criterion                                                              |
| ------------- | --------------------------------------------------------------------------------- |
| FR-SRCH-01    | Given valid origin/destination/date, results list returned; empty input rejected. |
| FR-SEAT-03    | Held seat shows unavailable to second user within 5 min.                          |
| FR-SEAT-05    | After 5 min, seat becomes available without manual action.                        |
| FR-BOOK-01    | No booking record exists when simulated payment fails.                            |
| FR-BOOK-02    | Each confirmed booking has a unique reference.                                    |
| FR-PAY-01     | Payment simulation returns success or failure deterministically under test.       |
| FR-ADM-01..04 | Admin CRUD persists and reflects in search/availability.                          |
| NFR-02        | Test suite covers each implemented feature.                                       |

---

## 9. MoSCoW Summary

- **Must:** FR-AUTH-02/03/04, FR-SRCH-01/02/03, FR-SEAT-01/02/03/04/05, FR-HOLD-01/02, FR-BOOK-01/02/03/04, FR-PAY-01, FR-BOOK-05, FR-ADM-01..06/08, FR-VAL-01/03/04/05, NFR-01/02/03/04/05/07.
- **Should:** FR-AUTH-01/05, FR-SRCH-04, FR-PAY-02, FR-BOOK-06/07, FR-VAL-02, NFR-06.
- **Could:** FR-SEAT-06, FR-ADM-07, NFR-08.
- **Won't (this release):** Real integrations, segment reservations, notifications, mobile apps (PRD §8).

---

## 10. Traceability Matrix (PRD User Stories → Requirements)

| PRD User Story                    | Requirement IDs                                |
| --------------------------------- | ---------------------------------------------- |
| P: search trains                  | FR-SRCH-01, FR-SRCH-02                         |
| P: view seat availability         | FR-SEAT-01, FR-SRCH-03                         |
| P: hold seats temporarily         | FR-SEAT-02, FR-SEAT-03, FR-SEAT-04, FR-HOLD-01 |
| P: simulated payment              | FR-PAY-01, FR-BOOK-01                          |
| P: view bookings                  | FR-BOOK-05                                     |
| P: cancel booking                 | FR-BOOK-06, FR-BOOK-07                         |
| A: manage trains/routes/schedules | FR-ADM-01, FR-ADM-02, FR-ADM-03                |
| A: manage seats                   | FR-ADM-04, FR-ADM-08                           |
| A: view bookings/holds            | FR-ADM-05, FR-ADM-06                           |
| A: cancel/override bookings       | FR-ADM-07                                      |

---

## 11. Ambiguities (Flagged, Not Resolved)

- A-01: Authentication mechanism undecided.
- A-02: Seat hold extension not specified.
- A-03: Cancellation/refund policy undefined.
- A-04: Guest checkout vs accounts required undecided.
- A-05: No performance thresholds.
- A-06: Admin booking on behalf of passengers not specified.
- A-07: Data model/field constraints not yet defined.
- A-08: Whether multiple passengers share one booking undecided (PRD §12).

These must be resolved via approved documentation before implementation of affected features.
