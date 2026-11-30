# Entity Relationship Diagram (ERD)

## Railway Ticket Booking — MVP (PostgreSQL)

See `docs/03-design/DATABASE-DESIGN.md` for full column definitions.

```mermaid
erDiagram
    USERS ||--o{ BOOKINGS : places
    USERS ||--o{ SEAT_HOLDS : holds
    STATIONS ||--o{ ROUTES : origin
    STATIONS ||--o{ ROUTES : destination
    TRAINS ||--o{ TRAIN_RUNS : has
    TRAINS ||--o{ SEATS : has
    ROUTES ||--o{ TRAIN_RUNS : serves
    TRAIN_RUNS ||--o{ SEAT_HOLDS : has
    TRAIN_RUNS ||--o{ BOOKINGS : has
    BOOKINGS ||--o{ BOOKING_SEATS : contains
    BOOKINGS ||--o{ PAYMENTS : has
    SEATS ||--o{ SEAT_HOLDS : held
    SEATS ||--o{ BOOKING_SEATS : booked
    TRAIN_RUNS ||--o{ BOOKING_SEATS : run

    USERS {
        uuid id PK
        varchar email
        varchar password_hash
        varchar role
        timestamptz created_at
        timestamptz updated_at
    }
    STATIONS {
        uuid id PK
        varchar code
        varchar name
        varchar city
    }
    TRAINS {
        uuid id PK
        varchar number
        varchar name
    }
    ROUTES {
        uuid id PK
        uuid origin_station_id FK
        uuid destination_station_id FK
    }
    TRAIN_RUNS {
        uuid id PK
        uuid train_id FK
        uuid route_id FK
        date service_date
        timestamptz departure_at
        timestamptz arrival_at
        varchar status
    }
    SEATS {
        uuid id PK
        uuid train_id FK
        varchar seat_number
        varchar coach
        varchar class
    }
    SEAT_HOLDS {
        uuid id PK
        uuid run_id FK
        uuid seat_id FK
        uuid user_id FK
        varchar status
        timestamptz expires_at
    }
    BOOKINGS {
        uuid id PK
        varchar booking_ref
        uuid user_id FK
        uuid run_id FK
        varchar status
        numeric total_amount
        varchar currency
    }
    BOOKING_SEATS {
        uuid booking_id FK
        uuid run_id FK
        uuid seat_id FK
    }
    PAYMENTS {
        uuid id PK
        uuid booking_id FK
        numeric amount
        varchar status
        boolean simulated
    }
```

## Notes

- Partial unique index on active holds and unique (run_id, seat_id) on booking_seats are not expressible in standard erDiagram; see DATABASE-DESIGN.md.
- Reconcile database choice (PostgreSQL vs MongoDB) with TECH-STACK.md before implementation.
