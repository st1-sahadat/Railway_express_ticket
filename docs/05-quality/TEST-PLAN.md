# Test Plan

## Railway Ticket Booking — MVP

**Status:** Proposed (pending approval)

---

## 1. Test Levels

- **Unit:** Pure functions, validation schemas, utilities.
- **Integration:** Module interactions with test database.
- **API:** Endpoint request/response, auth, validation, status codes.
- **E2E:** Browser flows (Playwright) for passenger and admin journeys.
- **Concurrency:** Race condition tests for seat holds/bookings.

## 2. Tools (Proposed)

- Vitest for unit/integration.
- Playwright for E2E.
- Test database: isolated instance or in-memory (TBD).

## 3. Required Scenarios

### 3.1 Concurrent Seat Booking

- Two users attempt to hold/book the same seat simultaneously.
- Expected: only one succeeds; other gets 409; DB uniqueness holds.

### 3.2 Expired Reservation

- Hold created; wait for expiry (or manipulate time in tests).
- Expected: seat released; booking from expired hold blocked (410).

### 3.3 Failed Payment

- Simulated payment returns failure.
- Expected: no booking confirmed; hold remains until expiry; retry allowed.

### 3.4 Duplicate Payment Callback

- Same idempotency key sent twice.
- Expected: single processing; second returns original result; no duplicate booking.

### 3.5 Unauthorized Admin Access

- Passenger attempts admin endpoint.
- Expected: 403; no data mutation.

## 4. Additional Coverage

- Auth register/login/logout.
- Search with no results.
- Seat selection unavailable.
- Admin CRUD operations.
- Cancellation within/outside policy (once defined).
- Input validation errors.

## 5. Non-Functional Tests (Learning Scope)

- Basic performance smoke (no SLA).
- Accessibility smoke (keyboard nav).

## 6. Test Data

- Seed scripts for stations, trains, routes, runs, seats, users.
- Reset DB per test run or transaction rollback.

## 7. Ambiguities

- Test DB strategy TBD.
- Time manipulation approach for expiry tests TBD.
- Cancellation policy TBD (affects tests).
