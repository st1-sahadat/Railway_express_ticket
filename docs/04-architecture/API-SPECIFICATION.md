# API Specification

## Railway Ticket Booking — MVP

**Style:** REST (JSON)
**Base URL:** `/api/v1` (proposed)
**Auth:** Bearer token (session/JWT mechanism TBD; see SRS A-01)
**Status:** Proposed (pending approval)

---

## 1. Conventions

- All requests/responses use `application/json`.
- IDs are UUIDs (per PostgreSQL design).
- Timestamps ISO-8601 UTC.
- Pagination: `?page=&limit=` (defaults page=1, limit=20).
- Errors use standard envelope (§8).

## 2. Authentication

| Method | Path           | Auth   | Description        |
| ------ | -------------- | ------ | ------------------ |
| POST   | /auth/register | Public | Register passenger |
| POST   | /auth/login    | Public | Login              |
| POST   | /auth/logout   | Auth   | Logout             |
| GET    | /auth/me       | Auth   | Current user       |

Register request: `{ email, password }`. Login: `{ email, password }`. Response: `{ user, token }`.

## 3. Stations

| Method | Path           | Auth   | Description   |
| ------ | -------------- | ------ | ------------- |
| GET    | /stations      | Public | List stations |
| GET    | /stations/{id} | Public | Get station   |
| POST   | /stations      | Admin  | Create        |
| PUT    | /stations/{id} | Admin  | Update        |
| DELETE | /stations/{id} | Admin  | Delete        |

## 4. Trains

| Method | Path         | Auth   | Description |
| ------ | ------------ | ------ | ----------- |
| GET    | /trains      | Public | List trains |
| GET    | /trains/{id} | Public | Get train   |
| POST   | /trains      | Admin  | Create      |
| PUT    | /trains/{id} | Admin  | Update      |
| DELETE | /trains/{id} | Admin  | Delete      |

## 5. Routes

| Method | Path         | Auth   | Description                          |
| ------ | ------------ | ------ | ------------------------------------ |
| GET    | /routes      | Public | List routes                          |
| GET    | /routes/{id} | Public | Get route                            |
| POST   | /routes      | Admin  | Create (origin/destination stations) |
| PUT    | /routes/{id} | Admin  | Update                               |
| DELETE | /routes/{id} | Admin  | Delete                               |

## 6. Schedules / Train Runs

| Method | Path       | Auth   | Description                      |
| ------ | ---------- | ------ | -------------------------------- |
| GET    | /runs      | Public | List runs (filter by date/route) |
| GET    | /runs/{id} | Public | Get run                          |
| POST   | /runs      | Admin  | Create run                       |
| PUT    | /runs/{id} | Admin  | Update                           |
| DELETE | /runs/{id} | Admin  | Delete                           |

## 7. Search

| Method | Path           | Auth   | Description                         |
| ------ | -------------- | ------ | ----------------------------------- |
| GET    | /search/trains | Public | Search by origin, destination, date |

Query: `origin`, `destination`, `date`. Response: list of runs with availability count.

## 8. Seats & Holds

| Method | Path             | Auth        | Description                    |
| ------ | ---------------- | ----------- | ------------------------------ |
| GET    | /runs/{id}/seats | Public/Auth | Seat map with availability     |
| POST   | /holds           | Passenger   | Create hold for selected seats |
| GET    | /holds/{id}      | Owner/Admin | Get hold                       |
| DELETE | /holds/{id}      | Owner       | Release hold                   |

Create hold request: `{ runId, seatIds[] }`. Response includes `expiresAt`.

## 9. Bookings

| Method | Path                  | Auth            | Description                 |
| ------ | --------------------- | --------------- | --------------------------- |
| POST   | /bookings             | Passenger       | Create booking from hold    |
| GET    | /bookings             | Passenger/Admin | List (own or all for admin) |
| GET    | /bookings/{id}        | Owner/Admin     | Get booking                 |
| POST   | /bookings/{id}/cancel | Owner/Admin     | Cancel booking              |

Create booking request: `{ holdId }`. Idempotency via `Idempotency-Key` header.

## 10. Payments (Simulated)

| Method | Path           | Auth        | Description                  |
| ------ | -------------- | ----------- | ---------------------------- |
| POST   | /payments      | Passenger   | Simulate payment for booking |
| GET    | /payments/{id} | Owner/Admin | Get payment                  |

Request: `{ bookingId, amount }`. Header `Idempotency-Key` required. Response: `{ status: succeeded|failed }`.

## 11. Tickets

| Method | Path                  | Auth        | Description                  |
| ------ | --------------------- | ----------- | ---------------------------- |
| GET    | /bookings/{id}/ticket | Owner/Admin | Get ticket details/reference |

## 12. Admin Operations

| Method | Path                        | Auth  | Description             |
| ------ | --------------------------- | ----- | ----------------------- |
| GET    | /admin/bookings             | Admin | List all bookings       |
| GET    | /admin/holds                | Admin | List active holds       |
| POST   | /admin/bookings/{id}/cancel | Admin | Override cancel booking |

## 13. Validation

- All inputs validated (Zod) at boundary.
- Origin ≠ destination.
- Date valid (future/today, assumption).
- Seat IDs must exist and be available at hold time.
- Amounts ≥ 0.

## 14. Authorization

- Public endpoints: search, stations/trains/routes/runs listing, seat map.
- Passenger: holds, bookings, payments, own data.
- Admin: CRUD master data, view all, override cancel.
- Unauthorized → 401; Forbidden → 403.

## 15. HTTP Status Codes

- 200 OK, 201 Created, 204 No Content
- 400 Bad Request (validation)
- 401 Unauthorized
- 403 Forbidden
- 404 Not Found
- 409 Conflict (double booking, duplicate)
- 410 Gone (expired hold)
- 422 Unprocessable Entity
- 500 Internal Server Error

## 16. Error Format

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Human-readable message",
    "details": [{ "field": "email", "message": "Invalid email" }]
  }
}
```

## 17. Idempotency

- `Idempotency-Key` header required for POST /payments and recommended for POST /bookings.
- Duplicate keys return original response without reprocessing.

## 18. Ambiguities

- A-01: Auth token mechanism undecided.
- A-02: Pagination/filtering specifics TBD.
- A-03: Ticket format (QR/PDF) not defined.
- A-04: Admin override cancellation gated (Could).
