# Database Design (PostgreSQL)

## Railway Ticket Booking — MVP

**Status:** Alternative design (not selected) — PostgreSQL (MongoDB chosen)
**Scope:** Learning-focused full-stack web application
**Note:** `docs/04-architecture/TECH-STACK.md` currently recommends MongoDB. This document proposes a PostgreSQL alternative and conflicts with that recommendation. Reconcile before implementation (see ADR).

---

## 1. Overview

Relational design with referential integrity, constraints, and indexes. Seats are reserved for the entire train run (MVP). A temporary hold lasts 5 minutes.

## 2. Tables

### 2.1 users

| Column        | Type         | Constraints                                     |
| ------------- | ------------ | ----------------------------------------------- |
| id            | uuid         | PK, default gen_random_uuid()                   |
| email         | varchar(255) | NOT NULL, UNIQUE                                |
| password_hash | varchar(255) | NOT NULL                                        |
| role          | varchar(20)  | NOT NULL, CHECK (role IN ('passenger','admin')) |
| created_at    | timestamptz  | NOT NULL, default now()                         |
| updated_at    | timestamptz  | NOT NULL, default now()                         |

### 2.2 stations

| Column     | Type         | Constraints             |
| ---------- | ------------ | ----------------------- |
| id         | uuid         | PK                      |
| code       | varchar(10)  | NOT NULL, UNIQUE        |
| name       | varchar(120) | NOT NULL                |
| city       | varchar(120) | NOT NULL                |
| created_at | timestamptz  | NOT NULL, default now() |

### 2.3 trains

| Column     | Type         | Constraints             |
| ---------- | ------------ | ----------------------- |
| id         | uuid         | PK                      |
| number     | varchar(20)  | NOT NULL, UNIQUE        |
| name       | varchar(120) | NOT NULL                |
| created_at | timestamptz  | NOT NULL, default now() |

### 2.4 routes

| Column                                              | Type | Constraints                                    |
| --------------------------------------------------- | ---- | ---------------------------------------------- |
| id                                                  | uuid | PK                                             |
| origin_station_id                                   | uuid | NOT NULL, FK → stations(id) ON DELETE RESTRICT |
| destination_station_id                              | uuid | NOT NULL, FK → stations(id) ON DELETE RESTRICT |
| CHECK (origin_station_id <> destination_station_id) |

### 2.5 train_runs

| Column                                       | Type        | Constraints                                           |
| -------------------------------------------- | ----------- | ----------------------------------------------------- |
| id                                           | uuid        | PK                                                    |
| train_id                                     | uuid        | NOT NULL, FK → trains(id) ON DELETE RESTRICT          |
| route_id                                     | uuid        | NOT NULL, FK → routes(id) ON DELETE RESTRICT          |
| service_date                                 | date        | NOT NULL                                              |
| departure_at                                 | timestamptz | NOT NULL                                              |
| arrival_at                                   | timestamptz | NOT NULL                                              |
| status                                       | varchar(20) | NOT NULL, CHECK (status IN ('scheduled','cancelled')) |
| created_at                                   | timestamptz | NOT NULL, default now()                               |
| UNIQUE (train_id, service_date) (assumption) |

### 2.6 seats

| Column                                | Type        | Constraints                                 |
| ------------------------------------- | ----------- | ------------------------------------------- |
| id                                    | uuid        | PK                                          |
| train_id                              | uuid        | NOT NULL, FK → trains(id) ON DELETE CASCADE |
| seat_number                           | varchar(10) | NOT NULL                                    |
| coach                                 | varchar(10) | NOT NULL                                    |
| class                                 | varchar(20) | NOT NULL                                    |
| UNIQUE (train_id, seat_number, coach) |

### 2.7 seat_holds

| Column                                                                  | Type        | Constraints                                                  |
| ----------------------------------------------------------------------- | ----------- | ------------------------------------------------------------ |
| id                                                                      | uuid        | PK                                                           |
| run_id                                                                  | uuid        | NOT NULL, FK → train_runs(id) ON DELETE CASCADE              |
| seat_id                                                                 | uuid        | NOT NULL, FK → seats(id) ON DELETE CASCADE                   |
| user_id                                                                 | uuid        | NOT NULL, FK → users(id) ON DELETE CASCADE                   |
| status                                                                  | varchar(20) | NOT NULL, CHECK (status IN ('active','expired','converted')) |
| expires_at                                                              | timestamptz | NOT NULL                                                     |
| created_at                                                              | timestamptz | NOT NULL, default now()                                      |
| UNIQUE (run_id, seat_id) WHERE status = 'active' (partial unique index) |

### 2.8 bookings

| Column       | Type          | Constraints                                                     |
| ------------ | ------------- | --------------------------------------------------------------- |
| id           | uuid          | PK                                                              |
| booking_ref  | varchar(20)   | NOT NULL, UNIQUE                                                |
| user_id      | uuid          | NOT NULL, FK → users(id) ON DELETE RESTRICT                     |
| run_id       | uuid          | NOT NULL, FK → train_runs(id) ON DELETE RESTRICT                |
| status       | varchar(20)   | NOT NULL, CHECK (status IN ('pending','confirmed','cancelled')) |
| total_amount | numeric(10,2) | NOT NULL, CHECK (>=0)                                           |
| currency     | varchar(3)    | NOT NULL                                                        |
| created_at   | timestamptz   | NOT NULL, default now()                                         |
| updated_at   | timestamptz   | NOT NULL, default now()                                         |

### 2.9 booking_seats

| Column                   | Type | Constraints                                      |
| ------------------------ | ---- | ------------------------------------------------ |
| booking_id               | uuid | NOT NULL, FK → bookings(id) ON DELETE CASCADE    |
| run_id                   | uuid | NOT NULL, FK → train_runs(id) ON DELETE RESTRICT |
| seat_id                  | uuid | NOT NULL, FK → seats(id) ON DELETE RESTRICT      |
| PK (booking_id, seat_id) |
| UNIQUE (run_id, seat_id) |

### 2.10 payments

| Column     | Type          | Constraints                                                  |
| ---------- | ------------- | ------------------------------------------------------------ |
| id         | uuid          | PK                                                           |
| booking_id | uuid          | NOT NULL, FK → bookings(id) ON DELETE RESTRICT               |
| amount     | numeric(10,2) | NOT NULL, CHECK (>=0)                                        |
| status     | varchar(20)   | NOT NULL, CHECK (status IN ('pending','succeeded','failed')) |
| simulated  | boolean       | NOT NULL, default true                                       |
| created_at | timestamptz   | NOT NULL, default now()                                      |

## 3. Relationships

- users 1..* bookings
- stations 1..* routes (as origin/destination)
- trains 1..* train_runs, seats
- routes 1..* train_runs
- train_runs 1..* seat_holds, bookings
- bookings 1..* booking_seats, payments
- seats 1..* seat_holds, booking_seats

## 4. Indexes

- idx_train_runs_service_date on train_runs(service_date)
- idx_train_runs_route on train_runs(route_id)
- idx_seats_train on seats(train_id)
- idx_seat_holds_run_status on seat_holds(run_id, status)
- idx_seat_holds_expires on seat_holds(expires_at) WHERE status='active'
- idx_bookings_user on bookings(user_id)
- idx_bookings_run on bookings(run_id)
- idx_booking_seats_run_seat unique (run_id, seat_id)
- idx_payments_booking on payments(booking_id)

## 5. Booking, Payment, Seat Reservation Constraints

- A seat can be in at most one active hold per run (partial unique index).
- A seat can be in at most one booking per run (unique (run_id, seat_id) in booking_seats).
- A booking is confirmed only after a succeeded payment (application-level + status flow).
- Holds convert to bookings; converted holds marked 'converted'.

## 6. Referential Integrity

- FKs with RESTRICT prevent deleting referenced master data (trains, stations, runs) when bookings exist.
- CASCADE used for dependent records (seats of a train, holds of a run) where appropriate.
- All FKs NOT NULL where relationship is mandatory.

## 7. Transactions and Concurrency Control (Double-Booking Prevention)

Approach (PostgreSQL):

1. Wrap hold/booking creation in a transaction.
2. Lock contended rows using `SELECT ... FOR UPDATE` on the relevant run/seats (or a dedicated lock row per run) before checking availability.
3. Check availability (no active hold, no existing booking for the seat/run).
4. Insert hold/booking and booking_seats within the same transaction.
5. Commit; rollback on any conflict.

Additional safeguards:

- Partial unique index on active holds and unique (run_id, seat_id) on booking_seats provide database-level enforcement even under race conditions.
- Use transaction isolation level `READ COMMITTED` with explicit row locking, or `SERIALIZABLE` for stricter safety (trade-off: more retries).
- Retry on serialization failures/deadlocks with bounded attempts.
- Idempotency keys for payment simulation to prevent duplicate charges (application-level).

Trade-offs: Row locking reduces concurrency but ensures correctness; partial indexes add write overhead but guarantee uniqueness.

## 8. Ambiguities / Open Items

- A-01: Currency and pricing model undecided.
- A-02: Whether seats are per-train or per-run (assumed per-train template).
- A-03: Hold extension/cancellation policy undefined.
- A-04: Reconciliation with MongoDB recommendation required.
- A-05: Enumerated statuses may expand.
