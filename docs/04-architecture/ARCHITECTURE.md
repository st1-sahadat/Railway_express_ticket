# Architecture

## Railway Ticket Booking — MVP

**Status:** Proposed (pending approval)
**Style:** Modular Monolith

---

## 1. Overview

A single deployable application (modular monolith) with clearly separated domain modules. Modules communicate through well-defined interfaces, not direct database coupling. This balances learning simplicity (one deployable) with maintainable boundaries.

## 2. Module Boundaries

| Module    | Responsibility                         | Owns                        |
| --------- | -------------------------------------- | --------------------------- |
| `auth`    | Registration, login, sessions, roles   | User accounts, sessions     |
| `catalog` | Trains, routes, schedules/runs, seats  | Railway master data         |
| `search`  | Train search and availability queries  | Query/read models           |
| `booking` | Holds, bookings, cancellation          | Holds, bookings             |
| `payment` | Simulated payment processing           | Payment records (simulated) |
| `admin`   | Admin operations orchestration         | Admin workflows             |
| `shared`  | Cross-cutting types, validation, utils | Common utilities            |

### 2.1 Dependency Rules

- Modules depend on `shared` only.
- `booking` may depend on `catalog` interfaces (seat availability) and `payment` interface.
- `admin` orchestrates `catalog` and `booking` via their public APIs.
- No module accesses another module's data store directly.

## 3. Data Flow

1. Passenger searches via `search` (reads `catalog`).
2. Selects seats → `booking` creates hold (checks `catalog` availability).
3. Checkout → `payment` simulates charge → `booking` confirms and marks seats booked.
4. Admin manages via `admin` → `catalog`/`booking`.

## 4. Hold Expiry

- Holds carry start/expiry timestamps.
- Expiry handled by a background job or on-read cleanup (mechanism TBD, tech-neutral).
- Expired holds release seats (FR-SEAT-05).

## 5. Important Trade-offs

| Trade-off                         | Rationale                                                                          |
| --------------------------------- | ---------------------------------------------------------------------------------- |
| Modular monolith vs microservices | Simpler deploy/ops for learning; boundaries still enforce modularity.              |
| MongoDB vs relational             | Flexibility and faster iteration; weaker integrity, app-level validation required. |
| Better Auth vs custom             | Faster, safer baseline; less visibility into internals.                            |
| Server Actions vs REST            | Less boilerplate; harder to reuse outside Next.js.                                 |
| Whole-run reservation             | Simpler MVP; limits realism (segment booking deferred).                            |

## 6. Non-Goals (Architecture)

- No distributed systems, message brokers, or service mesh for MVP.
- No caching layer unless needed.

## 7. Open Decisions (pending approval)

- Hold expiry mechanism (cron vs on-read).
- Whether to expose a separate REST API for learning.
- Database hosting and connection strategy.
- Testing database (in-memory vs test instance).
