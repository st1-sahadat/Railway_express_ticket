# AGENTS.md

Permanent rules for contributors and agents working on the Railway Ticket Booking learning project.

## Project

- Learning-focused full-stack web application.
- Roles: Passenger and Admin.
- Railway data is mocked.
- Booking and payment are simulated.
- No real railway or payment integration.
- MVP initially reserves seats for the entire train run.
- Temporary seat hold: 5 minutes, subject to requirements review.
- Backend technology is undecided.

## Engineering Rules

- Follow approved documentation.
- Read only documents relevant to the current task.
- Never invent business rules or change approved decisions silently.
- Avoid unnecessary dependencies and abstractions.
- Keep code modular, typed and maintainable.
- Add tests for implemented features.
- Do not implement unapproved features.
- Never expose or commit secrets.

## Documentation

- All business rules, requirements, and decisions must be documented and approved before implementation.
- Read only the documents relevant to the current task.
- Do not change approved decisions without explicit approval.
- Architecture Decision Records live in `docs/decisions/`.

## Scope Guardrails

- Do not select or install technologies until approved.
- Do not write application code until approved.
- Do not implement features not present in approved documentation.
- Preserve existing files; do not delete or overwrite without approval.

<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->
