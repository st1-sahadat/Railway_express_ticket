# User Flows

## Railway Ticket Booking — MVP

**Source:** `docs/01-product/PRD.md`, `docs/02-requirements/SRS.md`
**Status:** Draft for review
**Scope:** Learning-focused full-stack web application

---

## 1. Passenger Registration and Login

```mermaid
flowchart TD
    A[Start] --> B{Has account?}
    B -- No --> C[Open registration]
    C --> D[Enter details]
    D --> E{Valid input?}
    E -- No --> F[Show validation errors]
    F --> D
    E -- Yes --> G[Create account]
    G --> H[Redirect to login]
    B -- Yes --> I[Open login]
    H --> I
    I --> J[Enter credentials]
    J --> K{Auth success?}
    K -- Yes --> L[Passenger dashboard]
    K -- No --> M[Show auth error]
    M --> J
```

Failure paths:

- Invalid input → validation errors (FR-VAL-01).
- Duplicate email/username → registration rejected (assumption; data model TBD).
- Unauthorized access → redirect to login (FR-AUTH-02).

## 2. Train Search and Seat Selection

```mermaid
flowchart TD
    A[Passenger dashboard] --> B[Enter origin, destination, date]
    B --> C{Valid search?}
    C -- No --> D[Show validation errors]
    D --> B
    C -- Yes --> E[Search trains]
    E --> F{Trains found?}
    F -- No --> G[Show no available trains]
    G --> B
    F -- Yes --> H[Show train list]
    H --> I[Select train]
    I --> J[Load seat map]
    J --> K{Seats available?}
    K -- No --> L[Show no seats available]
    L --> H
    K -- Yes --> M[Select seats]
    M --> N[Create 5-min hold]
    N --> O{Hold success?}
    O -- No --> P[Show seats unavailable]
    P --> J
    O -- Yes --> Q[Checkout]
```

Failure paths:

- No available trains → empty state (FR-SRCH-04).
- Unavailable seats → re-select (FR-SEAT-04, FR-VAL-04).
- Expired hold during selection → seats released (FR-SEAT-05).

## 3. Booking and Simulated Payment

```mermaid
flowchart TD
    A[Checkout with held seats] --> B[Review booking]
    B --> C[Confirm and pay simulated]
    C --> D{Payment success?}
    D -- Yes --> E[Create booking]
    E --> F[Mark seats booked]
    F --> G[Show confirmation + reference]
    G --> H[Booking history]
    D -- No --> I[Show payment failed]
    I --> J{Retry?}
    J -- Yes --> C
    J -- No --> K[Hold remains until expiry]
    K --> L[Seats released on expiry]
```

Failure paths:

- Failed payment → retry or hold expiry (FR-PAY-01/02).
- Duplicate payment → idempotent handling (assumption; to be defined).
- Expired hold before payment → booking blocked (FR-HOLD-02).

## 4. Ticket Generation and Booking History

```mermaid
flowchart TD
    A[Booking confirmed] --> B[Generate booking reference]
    B --> C[Store booking details]
    C --> D[Passenger views history]
    D --> E{Cancel requested?}
    E -- No --> D
    E -- Yes --> F{Within policy?}
    F -- Yes --> G[Cancel booking]
    G --> H[Release seats]
    H --> D
    F -- No --> I[Show not cancellable]
    I --> D
```

Failure paths:

- Unauthorized access to another user's booking → denied (FR-AUTH-04).
- Cancellation outside policy → blocked (FR-BOOK-06/07).

## 5. Admin Railway Management

```mermaid
flowchart TD
    A[Admin login] --> B[Admin dashboard]
    B --> C{Action?}
    C -- Trains --> D[CRUD trains]
    C -- Routes --> E[CRUD routes]
    C -- Schedules --> F[CRUD schedules/runs]
    C -- Seats --> G[CRUD seats]
    C -- Bookings --> H[View all bookings/holds]
    D & E & F & G --> I[Persist changes]
    I --> J[Reflect in availability]
    J --> B
    H --> K{Override/cancel?}
    K -- Yes --> L[Cancel booking (Could)]
    L --> M[Release seats]
    M --> B
    K -- No --> B
```

Failure paths:

- Unauthorized (non-admin) → access denied (FR-AUTH-04).
- Invalid CRUD input → validation errors (FR-VAL-01).
- Admin override cancellation gated on approval (FR-ADM-07, Could).

---

## Notes

- Flows reference requirement IDs from `docs/02-requirements/SRS.md`.
- Policies (cancellation, payment idempotency, hold extension) are flagged as ambiguities in SRS §11 and must be resolved before implementation.
- No technology or implementation details are specified.
