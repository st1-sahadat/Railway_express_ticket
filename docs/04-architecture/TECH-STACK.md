# Technology Stack Evaluation

## Railway Ticket Booking — MVP

**Status:** Approved — MongoDB selected (user decision)
**Scope:** Learning-focused full-stack web application

---

## 1. Comparison: Next.js Full-Stack vs Next.js + Express.js

| Aspect         | Next.js Full-Stack (App Router)  | Next.js + Express.js                         |
| -------------- | -------------------------------- | -------------------------------------------- |
| Deployment     | Single deployable                | Two services/processes                       |
| API surface    | Server Actions / Route Handlers  | Separate REST API                            |
| Learning value | Modern full-stack React patterns | Clear client/server separation, classic REST |
| Complexity     | Lower (one project)              | Higher (two projects, CORS, proxies)         |
| Flexibility    | Tied to Next conventions         | Express middleware ecosystem                 |
| Type sharing   | Easy (same repo/types)           | Requires shared package                      |
| Scaling        | Monolithic scale                 | Independent scale (overkill for MVP)         |

**Recommendation (pending approval):** Next.js full-stack (App Router) for lower complexity and faster learning iteration. Express remains an option if explicit REST API separation is desired.

## 2. Database: MongoDB

- Document store; fits mocked, evolving domain models.
- Flexible schema aids learning iterations.
- Relations (bookings ↔ seats ↔ runs) handled via references; transactions available (replica set) for hold/booking consistency.
- Trade-off: weaker relational integrity than SQL; requires careful validation at app layer.

**Recommendation (pending approval):** MongoDB (via a driver/ODM) for schema flexibility in a learning context.

## 3. Authentication: Better Auth

- TypeScript-first auth library; supports email/password, sessions, role-based access.
- Integrates with Next.js and MongoDB.
- Reduces custom auth code while remaining inspectable for learning.
- Trade-off: library abstraction may hide details; must review security implications.

**Recommendation (pending approval):** Better Auth with role-based sessions (Passenger/Admin).

## 4. Validation

- **Zod** for runtime schema validation + TypeScript inference.
- Use at API boundaries and form inputs.

**Recommendation (pending approval):** Zod.

## 5. Testing

- **Unit/Integration:** Vitest (fast, TS-native).
- **E2E:** Playwright (browser flows).
- **API/contract:** Supertest-like via framework test utilities (if applicable).

**Recommendation (pending approval):** Vitest + Playwright.

## 6. Summary Recommendation (pending approval)

- Framework: Next.js (App Router, full-stack)
- Database: MongoDB
- Auth: Better Auth
- Validation: Zod
- Testing: Vitest + Playwright
- Architecture: Modular Monolith (see ARCHITECTURE.md)

**Note:** These are recommendations, not finalized decisions. Require explicit approval before implementation. Backend technology previously undecided; this proposes a resolution but does not finalize it.
