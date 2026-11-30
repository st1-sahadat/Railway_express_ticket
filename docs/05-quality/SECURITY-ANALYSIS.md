# Security Analysis

## Railway Ticket Booking — MVP

**Status:** Proposed (pending approval)
**Scope:** Learning-focused full-stack web application

---

## 1. Authentication

- Use established auth (Better Auth proposed) with secure password hashing (bcrypt/argon2).
- Protect session tokens (httpOnly, secure, sameSite cookies or secure bearer storage).
- Enforce logout/session invalidation.
- No custom crypto; rely on vetted libraries.

## 2. Authorization

- Role-based access (Passenger vs Admin) enforced server-side on every request.
- Object-level checks: users can only access their own bookings/holds.
- Admin endpoints require admin role; otherwise 403.
- Never trust client role claims.

## 3. Passenger Data Protection

- Minimize stored PII; store only needed fields.
- Hash passwords; never log secrets/tokens.
- Avoid exposing other users' data in list endpoints.
- Use parameterized queries/ORM to prevent injection.

## 4. Input Validation

- Validate all inputs at API boundary (Zod).
- Sanitize/validate IDs, dates, emails.
- Reject unknown fields where feasible.
- Enforce length and range limits.

## 5. API Abuse Mitigation

- Rate limiting on auth and payment endpoints (basic, in-memory or gateway).
- Idempotency keys for payments to prevent duplicate charges.
- CSRF protection if cookie-based sessions.
- CORS restricted to known origins.

## 6. Double Booking Prevention

- Database-level uniqueness (partial unique active holds, unique run+seat in booking_seats).
- Transactional locking (SELECT FOR UPDATE) before insert.
- Idempotent booking creation via holds.
- Retry handling for serialization failures.

## 7. Payment Integrity (Simulated)

- Payments are simulated; no real financial data.
- Mark payment simulated=true; never collect real card data.
- Confirm booking only after simulated success.
- Idempotency prevents duplicate payment processing.
- Log payment events without sensitive data.

## 8. Secrets Management

- No secrets in repository; use environment variables.
- `.env` in .gitignore; provide `.env.example` without values.
- Rotate secrets if leaked.

## 9. Learning-Scope Notes

- Production-grade hardening (WAF, HSM, etc.) is non-goal.
- Focus on correct patterns over enterprise scale.
- Document threat model assumptions.

## 10. Ambiguities

- Auth token mechanism undecided.
- Rate-limiting strategy TBD.
- Admin MFA not specified (likely out of scope).
