# Product Requirements Document (PRD)

## Railway Ticket Booking — MVP

**Status:** Draft for review
**Scope:** Learning-focused full-stack web application
**Audience:** Contributors, reviewers, and learners

---

## 1. Problem Statement

Learning full-stack development benefits from a realistic but bounded domain. A railway ticket booking system provides a rich set of flows (search, seat selection, booking, payment, administration) without requiring real-world integrations. This project uses mocked railway data and simulated booking/payment to teach end-to-end application design while keeping scope controllable.

## 2. Product Vision

Provide a small, self-contained railway ticket booking application where a Passenger can discover trains, select seats, and complete a simulated booking, and an Admin can manage the mocked railway data and bookings. The product prioritizes clarity of domain modeling and modular, typed code over production scale.

## 3. Personas

### 3.1 Passenger (Confirmed role)

- Wants to find trains between stations for a date.
- Wants to view seat availability and select seats.
- Wants to complete a booking with simulated payment.
- Wants to view and cancel their own bookings within policy.

### 3.2 Admin (Confirmed role)

- Wants to manage mocked trains, routes, schedules, and seats.
- Wants to view and manage bookings.
- Wants to monitor seat availability and holds.

## 4. Goals

- Teach full-stack flows end to end using mocked data.
- Keep the domain realistic but bounded.
- Produce modular, typed, testable code.
- Establish clear, approved requirements before implementation.

## 5. Non-Goals

- No real railway operator or ticketing integration.
- No real payment processing or financial transactions.
- No production-grade scale, performance, or security hardening.
- No mobile-native applications (web only, assumption).
- No third-party authentication providers (assumption).

## 6. Confirmed Decisions (from AGENTS.md)

These are approved and must not be changed silently:

- Roles are Passenger and Admin.
- Railway data is mocked.
- Booking and payment are simulated.
- No real railway or payment integration.
- MVP initially reserves seats for the entire train run (not per segment).
- Temporary seat hold is 5 minutes, subject to requirements review.
- Backend technology is undecided.

## 7. MVP Features (Proposed — subject to approval)

The following are proposed for the MVP and require explicit approval before implementation. Items marked **(assumption)** are not yet confirmed.

1. Train search by origin, destination, and date. (assumption)
2. Display train schedule with departure/arrival times. (assumption)
3. Seat map / seat availability view. (assumption)
4. Seat selection and temporary hold (5 minutes). (confirmed duration, implementation assumption)
5. Simulated checkout and payment confirmation. (assumption)
6. Booking creation and booking reference. (assumption)
7. Passenger booking history and cancellation within hold/policy. (assumption)
8. Admin CRUD for trains, routes, schedules, and seats. (assumption)
9. Admin view of bookings and seat holds. (assumption)
10. Authentication for Passenger and Admin accounts. (assumption)

## 8. Out-of-Scope Features

- Real payment gateway integration.
- Real railway data feeds or live schedules.
- Partial-route / segment-based seat reservations (post-MVP; MVP reserves whole run).
- Multi-currency or internationalization.
- Email/SMS notifications.
- Refund processing beyond simulated cancellation.
- Loyalty programs, discounts, or promotions.
- Mobile applications.

## 9. User Stories

### Passenger

- As a Passenger, I want to search trains by origin, destination, and date so that I can find available options.
- As a Passenger, I want to view seat availability so that I can choose seats.
- As a Passenger, I want to hold selected seats temporarily so that I can complete checkout without losing them.
- As a Passenger, I want to complete a simulated payment so that my booking is confirmed.
- As a Passenger, I want to view my bookings so that I can track my trips.
- As a Passenger, I want to cancel a booking (within policy) so that seats are released.

### Admin

- As an Admin, I want to manage trains, routes, and schedules so that the catalog stays current.
- As an Admin, I want to manage seats so that availability reflects reality (mocked).
- As an Admin, I want to view bookings and holds so that I can monitor activity.
- As an Admin, I want to cancel or override bookings when needed (assumption).

## 10. Business Assumptions

These are not confirmed decisions and require review:

- A booking is confirmed only after simulated payment succeeds.
- A temporary hold expires after 5 minutes and releases seats.
- Seats are reserved for the entire train run in the MVP (no segment logic).
- One Passenger account may hold multiple seats in one booking.
- Cancellation policy and refund simulation are to be defined.
- Admin accounts are provisioned manually or via seed data (no self-registration).
- Authentication mechanism is undecided.

## 11. Measurable Success Criteria

- A Passenger can complete search → seat selection → simulated payment → booking confirmation end to end.
- An Admin can create a train/schedule and observe resulting seat availability.
- Expired holds release seats and make them bookable again.
- All implemented features have automated tests.
- No secrets are exposed or committed.

## 12. Open Questions

- Exact cancellation/refund policy.
- Whether guest checkout is allowed or accounts are required.
- Seat hold duration confirmation (5 minutes currently subject to review).
- Authentication and authorization approach.
- Whether multiple passengers can share one booking.

---

**Note:** This document proposes features and assumptions. Only items listed under "Confirmed Decisions" are approved. All other items require explicit approval before implementation.
