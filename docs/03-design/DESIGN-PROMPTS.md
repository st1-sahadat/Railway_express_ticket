# Step-by-Step Design Prompts

## Railway Express Ticket Booking — MVP

**Status:** Draft — workflow aid, not an approved decision
**Location:** `docs/03-design/DESIGN-PROMPTS.md`
**Purpose:** A sequence of copy/paste prompts for designing the application. Each step produces or updates documentation only. No step authorizes implementation.

---

## How to use this file

1. Work through the steps in order. Do not skip approval gates.
2. Read only the documents listed in the step's **Context** section.
3. Paste the **Prompt** into your assistant or design session.
4. Review the **Expected output** against the approval gate.
5. Save accepted output to the named document, then continue to the next step.
6. If a prompt surfaces a new ambiguity, record it in the relevant document and stop that step until it is resolved.

**Global rules for every prompt:**

- Follow `AGENTS.md`. Never change a confirmed decision silently.
- Treat `docs/01-product/PRD.md` and `docs/02-requirements/SRS.md` as the source of truth for scope and requirement IDs.
- Propose options with trade-offs. Do not finalize a decision without explicit approval.
- Do not write or modify application code, install dependencies, or select technologies.
- Flag anything that is not present in approved documentation as an ambiguity.
- Never include secrets, tokens, or real credentials in any output.

---

## Step 1 — Establish the design brief and hard constraints

**Context:** `AGENTS.md`, `docs/01-product/PRD.md` §§5–6, `docs/02-requirements/SRS.md` §2.3, `docs/06-planning/READINESS-REVIEW.md`

**Prompt:**

> Summarize the design brief for this project in a table. List: confirmed decisions, product non-goals, business constraints BC-01..BC-07, and the blockers from the readiness review. Reference each item by its source document and section. Do not propose solutions yet. End with a list of questions that must be answered before design can proceed.

**Expected output:** A constraint/blockers table with source citations.

**Approval gate:** Confirm the summary is accurate before continuing.

---

## Step 2 — Resolve the documentation structure conflict

**Context:** `docs/README.md`, `docs/06-planning/READINESS-REVIEW.md` §2

**Prompt:**

> Compare the numbered folders (`01-product` … `06-planning`) with the legacy empty folders (`api`, `architecture`, `domain`, `requirements`, `testing`, `user-guides`). Propose a single canonical folder structure and a migration plan for existing files. Do not move or delete files. List the impact on existing document links.

**Expected output:** A recommended structure and migration plan.

**Approval gate:** Approve the canonical structure; record it in `docs/README.md`.

---

## Step 3 — Resolve the database decision conflict

**Context:** `docs/03-design/DATABASE-DESIGN.md`, `docs/03-design/ERD.md`, `docs/04-architecture/TECH-STACK.md` §2, `docs/04-architecture/ADR/0001-architecture.md`, `docs/06-planning/READINESS-REVIEW.md` §7

**Prompt:**

> The project has conflicting database decisions: MongoDB is recommended in TECH-STACK.md while DATABASE-DESIGN.md and ERD.md specify PostgreSQL. Produce an ADR-style comparison covering integrity of seat uniqueness per run, hold/booking transactions, learning value, and implementation complexity. Recommend one option with rationale, but mark it as proposed until approved. Describe what must change in DATABASE-DESIGN.md and ERD.md if MongoDB is chosen.

**Expected output:** A new or updated ADR under `docs/decisions/` (or the approved ADR folder) with a clear recommendation and migration impact.

**Approval gate:** Explicitly approve the database choice before any data-model work continues.

---

## Step 4 — Finalize the backend framework decision

**Context:** `docs/04-architecture/TECH-STACK.md` §1, `docs/04-architecture/ARCHITECTURE.md` §5, `docs/06-planning/READINESS-REVIEW.md` §7

**Prompt:**

> Compare Next.js full-stack (App Router with Server Actions/Route Handlers) against Next.js + Express (separate REST API) for this learning project. Evaluate learning value, API reuse, type sharing, and complexity. Recommend one option as proposed, list the consequences for API design and testing, and identify which open decisions in ARCHITECTURE.md §7 are resolved by each option.

**Expected output:** A proposed framework decision with consequences.

**Approval gate:** Approve the framework; update `TECH-STACK.md` and the ADR.

---

## Step 5 — Define the domain model and invariants

**Context:** `docs/02-requirements/SRS.md` §§3.3–3.5, `docs/03-design/USER-FLOWS.md`, `docs/03-design/ERD.md`

**Prompt:**

> Using the approved ERD as a starting point, define the domain entities, their responsibilities, and the invariants that must always hold. Explicitly cover: whole-run seat reservation (no segment logic), one active hold per seat per run, no booking on an expired hold, booking only after simulated payment success, and role boundaries for Passenger vs Admin. Present invariants as testable rules with requirement IDs. Do not define database-specific fields yet.

**Expected output:** Domain model description with a rule-to-requirement traceability list.

**Approval gate:** Approve the invariants; they become the contract for later data and API design.

---

## Step 6 — Design the chosen data model

**Context:** Approved output from Step 3, `docs/03-design/DATABASE-DESIGN.md`, `docs/03-design/ERD.md`

**Prompt:**

> Translate the approved domain model into a concrete data model for the selected database. Define collections/tables, keys, references, indexes, and uniqueness constraints needed to prevent double booking. For MongoDB, specify how partial/unique constraints from the PostgreSQL design will be enforced at the application layer and list the exact operations that must be transactional. For PostgreSQL, adapt DATABASE-DESIGN.md accordingly. Do not generate migration code.

**Expected output:** Updated data model document consistent with the approved database choice.

**Approval gate:** Approve schema and constraints before defining APIs.

---

## Step 7 — Design hold lifecycle, expiry, and concurrency

**Context:** `docs/02-requirements/SRS.md` FR-SEAT-03..05, FR-HOLD-01/02, `docs/04-architecture/ARCHITECTURE.md` §4, `docs/05-quality/SECURITY-ANALYSIS.md` §6

**Prompt:**

> Design the complete lifecycle of a 5-minute seat hold: creation, active state, expiry, conversion to booking, and release. Compare background job vs on-read cleanup for expiry and recommend one as proposed. Describe the concurrency control needed so two passengers cannot hold or book the same seat on the same run. Include failure paths for payment failure and expired holds. Keep the mechanism technology-neutral until the framework decision is approved.

**Expected output:** Hold state machine, expiry mechanism proposal, and concurrency rules.

**Approval gate:** Approve hold duration (currently subject to review) and expiry mechanism; record in the ADR.

---

## Step 8 — Define pricing and currency

**Context:** `docs/06-planning/READINESS-REVIEW.md` §1, `docs/03-design/DATABASE-DESIGN.md` §8

**Prompt:**

> The pricing and currency model is undefined. Propose 2–3 simple options suitable for a mocked learning application (for example fixed fare per run, per-seat-class fare, or seeded fare table). For each, list the fields that must be added to the data model, how totals are calculated, and what tests would be required. Recommend one as proposed. Do not implement pricing.

**Expected output:** Pricing proposal with data-model impact and test implications.

**Approval gate:** Approve pricing and currency before implementing checkout.

---

## Step 9 — Define cancellation and refund policy

**Context:** `docs/02-requirements/SRS.md` A-03, FR-BOOK-06/07, `docs/03-design/USER-FLOWS.md` §4

**Prompt:**

> Define a concrete cancellation/refund policy proposal for simulated bookings. Cover: who may cancel (Passenger own booking, Admin override as Could), any time window relative to departure, what happens to seats, and how a simulated refund is represented. Mark each rule as Must/Should/Could and map it to FR-BOOK-06/07 and FR-ADM-07. Flag anything that is not yet approved.

**Expected output:** Proposed cancellation policy with requirement traceability.

**Approval gate:** Policy must be approved before cancellation features are designed further.

---

## Step 10 — Settle account, checkout, and authorization rules

**Context:** `docs/02-requirements/SRS.md` A-01, A-04, A-06, §5; `docs/04-architecture/TECH-STACK.md` §3; `docs/05-quality/SECURITY-ANALYSIS.md` §§1–2

**Prompt:**

> Resolve the following open questions as proposals with trade-offs: guest checkout vs required accounts, authentication mechanism, Admin self-registration, whether Admin may create bookings for passengers, and object-level authorization for bookings/holds. For each, state the current assumption in SRS, the recommended resolution, and the impact on RBAC and API endpoints. Do not implement authentication.

**Expected output:** Proposed resolutions with RBAC impact.

**Approval gate:** Approve authentication and checkout rules; update SRS ambiguities.

---

## Step 11 — Define booking reference and ticket representation

**Context:** `docs/02-requirements/SRS.md` FR-BOOK-02, `docs/03-design/UI-UX-SPECIFICATION.md` §9, `docs/04-architecture/API-SPECIFICATION.md` (Ambiguity A-03)

**Prompt:**

> Propose a booking reference format and a ticket representation for the MVP. The ticket format (QR/PDF/none) is currently undefined. For each option, list the data required, the rendering approach at a high level, and the tests needed. Keep the proposal UI-agnostic and do not select a library.

**Expected output:** Proposed reference format and ticket representation options.

**Approval gate:** Approve ticket scope; record the decision.

---

## Step 12 — Define module boundaries and API contracts

**Context:** `docs/04-architecture/ARCHITECTURE.md` §§2–3, `docs/04-architecture/API-SPECIFICATION.md`, `docs/04-architecture/openapi.yaml`

**Prompt:**

> Using the approved framework decision, map the modules (`auth`, `catalog`, `search`, `booking`, `payment`, `admin`, `shared`) to concrete interfaces. For each module, list its public operations, inputs, outputs, and which requirement IDs it satisfies. Identify gaps in the current OpenAPI placeholders and propose the minimum endpoint/schema additions needed. Specify where Server Actions would be used instead of REST, if applicable. Do not write implementation code.

**Expected output:** Module interface map and API gap list.

**Approval gate:** Approve interfaces before UI implementation planning.

---

## Step 13 — Refine UI/UX design from approved flows

**Context:** `docs/03-design/USER-FLOWS.md`, `docs/03-design/UI-UX-SPECIFICATION.md`, `docs/02-requirements/SRS.md` §3

**Prompt:**

> Review the existing UI/UX specification against the approved user flows and requirement IDs. Identify missing states, validation messages, or accessibility considerations. Propose concrete additions to the component list and page routes without adding features outside approved documentation. Note any place where an unresolved decision (hold expiry, cancellation policy, ticket format) blocks a UI detail.

**Expected output:** UI/UX delta list and blocked-detail list.

**Approval gate:** Approve UI deltas; update `UI-UX-SPECIFICATION.md`.

---

## Step 14 — Design the test strategy for design-level risks

**Context:** `docs/05-quality/TEST-PLAN.md`, `docs/02-requirements/SRS.md` §8, `docs/05-quality/SECURITY-ANALYSIS.md` §§5–7

**Prompt:**

> Design a test strategy for the highest-risk areas: hold expiry, double-booking prevention, payment simulation idempotency, role authorization, and booking cancellation. For each area, list test levels (unit/integration/E2E), required fixtures, and how time-dependent hold expiry will be tested deterministically. Do not write tests or implement code.

**Expected output:** Risk-focused test design with fixtures and time-control approach.

**Approval gate:** Approve test strategy; update `TEST-PLAN.md`.

---

## Step 15 — Produce the final design review package

**Context:** All outputs from Steps 1–14, `docs/06-planning/READINESS-REVIEW.md`

**Prompt:**

> Compile a final design review package. Include: resolved blockers, unresolved ambiguities, the approved ADRs, the data model summary, module/API summary, UI delta summary, and test strategy summary. Restate `AGENTS.md` guardrails that still apply. Conclude with a clear READY / NOT READY recommendation for implementation, with reasons. Do not modify any existing document in this step.

**Expected output:** A review package and readiness recommendation.

**Approval gate:** Only after explicit approval of this package may implementation planning begin.

---

## Notes

- These prompts are a design workflow aid. They do not approve any feature, technology, or business rule.
- Only `AGENTS.md` and explicitly approved documents may change confirmed decisions.
- If a prompt produces a result that conflicts with `docs/06-planning/READINESS-REVIEW.md`, stop and resolve the conflict before continuing.
