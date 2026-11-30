# UI/UX Specification

## Railway Ticket Booking — MVP

**Status:** Proposed (pending approval)
**Scope:** Learning-focused full-stack web application
**Follows:** `docs/03-design/USER-FLOWS.md`, `docs/04-architecture/API-SPECIFICATION.md`

---

## 1. Information Architecture

### 1.1 Passenger Pages

| Route             | Purpose                     |
| ----------------- | --------------------------- |
| /                 | Home / search entry         |
| /search           | Search results (train list) |
| /runs/:id/seats   | Seat selection              |
| /checkout         | Booking review + payment    |
| /bookings         | Booking history             |
| /bookings/:id     | Booking detail / ticket     |
| /login, /register | Auth                        |

### 1.2 Admin Pages

| Route           | Purpose               |
| --------------- | --------------------- |
| /admin          | Dashboard             |
| /admin/stations | Station CRUD          |
| /admin/trains   | Train CRUD            |
| /admin/routes   | Route CRUD            |
| /admin/runs     | Schedule/run CRUD     |
| /admin/seats    | Seat management       |
| /admin/bookings | Bookings & holds view |

## 2. Navigation

- Passenger: top nav (Search, My Bookings, Account, Logout).
- Admin: sidebar (Dashboard, Stations, Trains, Routes, Runs, Seats, Bookings).
- Breadcrumbs on detail/edit pages.
- Protected routes redirect to login (FR-AUTH-02/04).

## 3. Reusable Components

- `AppShell` (nav + content)
- `SearchForm` (origin, destination, date)
- `TrainCard` / `RunRow`
- `SeatMap` + `Seat`
- `HoldTimer` (countdown 5 min)
- `BookingSummary`
- `PaymentForm` (simulated)
- `DataTable` (admin lists)
- `CrudForm` (admin create/edit)
- `EmptyState`, `ErrorState`, `LoadingSkeleton`, `SuccessToast`
- `ConfirmDialog`

## 4. Forms and Validation

- Client-side validation mirrors API (Zod schemas) for origin≠destination, valid date, required fields, email/password rules.
- Inline field errors; submit disabled until valid.
- Server errors mapped to field/global messages.

## 5. Responsive Behavior

- Mobile-first but desktop-optimized (mobile native out of scope).
- Seat map scrolls horizontally on small screens.
- Admin tables collapse to cards on mobile (Could).
- Breakpoints: sm/md/lg (framework defaults).

## 6. States

- Loading: skeletons/spinners.
- Empty: friendly message + CTA (e.g., "No trains found").
- Error: message + retry.
- Success: toast + redirect where appropriate.
- Expired hold: banner + return to seat selection.

## 7. Wireframes (Text)

### Home / Search

```
+--------------------------------------+
| Logo   Search  MyBookings  Account    |
+--------------------------------------+
|  [Origin] [Destination] [Date] [Search]
+--------------------------------------+
```

### Search Results

```
+--------------------------------------+
| <- Back   Results for A->B on date    |
+--------------------------------------+
| Train 1 | dep 08:00 arr 12:00 | seats 42 | [Select]
| Train 2 | ...                         |
+--------------------------------------+
| EmptyState if none                    |
```

### Seat Selection

```
+--------------------------------------+
| Train info + HoldTimer (04:59)        |
+--------------------------------------+
| [Seat Map grid]                       |
| Legend: available / held / booked / selected
+--------------------------------------+
| Selected: 2 seats  Total: ...  [Checkout]
+--------------------------------------+
```

### Checkout / Payment

```
+--------------------------------------+
| Booking summary (run, seats)          |
+--------------------------------------+
| Payment form (simulated)              |
| [Pay]                                 |
+--------------------------------------+
| Success -> confirmation + reference    |
```

### Booking History

```
+--------------------------------------+
| My Bookings                           |
+--------------------------------------+
| Ref | Route | Date | Status | [View/Cancel]
+--------------------------------------+
```

### Admin Dashboard

```
+--------------------------------------+
| Sidebar | Dashboard cards (counts)    |
+--------------------------------------+
```

### Admin CRUD (example Trains)

```
+--------------------------------------+
| Trains  [+ Add]                       |
+--------------------------------------+
| Table: number, name, actions           |
| Form modal/page for create/edit       |
+--------------------------------------+
```

## 8. Accessibility (Baseline)

- Semantic HTML, labels for inputs.
- Keyboard navigation for seat selection.
- Color not sole indicator (icons/patterns).
- Focus management on modals.

## 9. Ambiguities

- Ticket rendering (QR/PDF) not defined (API A-03).
- Exact visual design/theme not specified (no tech selected beyond framework).
- Mobile admin experience not prioritized.
