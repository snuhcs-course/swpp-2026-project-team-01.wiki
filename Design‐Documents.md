# Find Me a Time — Design Documents

**Status:** Architecture overview for team review  
**Demo baseline:** [dodo/mvp-2](https://github.com/snuhcs-course/swpp-2026-project-team-01/tree/dodo/mvp-2)  
**Source documents:** [Technical Specification](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/dodo/mvp-2/documentations/03_technical_specification.md) · [User Journeys](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/dodo/mvp-2/documentations/user_experience/01_user_journeys.md)

> This is a concise design overview. It separates the implemented foundation described in the branch from broader channel/client designs that still need integration verification.

## 1. Design goals

- Make scheduling feel conversational and reduce the need to navigate a large settings interface.
- Keep the host's final approval explicit and tied to the exact meeting proposal being approved.
- Let web, email, iMessage, and supported agents continue one shared request rather than creating separate workflows.
- Keep private calendar data, credentials, and host-only discussion away from requesters and their agents.
- Recover safely from retries, delayed messages, calendar conflicts, and uncertain event creation.

## 2. System architecture

The selected branch documents a React/Vite web application, shared TypeScript contracts, and a TypeScript/Deno API and worker using Hono. Vercel serves the web application. Supabase provides PostgreSQL, Auth, Edge Functions, Queues, and Cron. The application owns request state; external providers supply calendar, travel, AI, and messaging capabilities.

**Interaction flow:** Host/requester/agent → web, booking link, or channel adapter → shared API and domain operations → PostgreSQL and authorized provider adapters → durable queue/worker → booking and recovery → host calendar.

Channel adapters translate messages and verify identity/context, then call shared domain operations. They must not implement independent booking or approval rules. Detailed production integrations and compatibility evidence are tracked in the branch's technical documents.

## 3. Main modules and responsibilities

- **Web and conversation surfaces:** collect missing details, show a reviewable settings summary, and support phone-friendly host review. Use explicit forms where identity, consent, or precise confirmation requires them.
- **Request and proposal service:** maintain one request lifecycle and immutable proposal versions. A material change creates a new current proposal.
- **Availability service:** normalize time zones, read authorized calendars, and apply duration, host rules, location, travel estimates, and buffers. Deterministic checks filter candidates before AI ranks them.
- **AI orchestration:** help extract intent, ask clarifying questions, and rank already-feasible candidates. It cannot change permissions, waive hard constraints, approve a meeting, or create a calendar event directly.
- **Booking service:** require current requester agreement and explicit host approval; revalidate before event creation and reconcile uncertain writes before retrying.
- **Channel adapters and delivery workers:** handle web/email/iMessage/agent messages, persist work, deduplicate retries, and keep host-private and requester-visible content separate.

## 4. Data and state model

Core records include **Host and scheduling rules**, **Calendar connections**, **Request**, **versioned Proposal**, **Requester agreement**, **Host decision**, **Conversation/message**, **Agent or channel grant**, **Booking operation**, and **durable job/outbox event**. Provider identifiers are references, not the source of scheduling authority. Secrets are kept out of client-visible data and model context.

A request moves through these user-visible states:

**Gathering details → Negotiating → Awaiting host approval → Booking → Booked**

It may instead end as **Declined**, **Withdrawn**, or **Expired**. An uncertain calendar write remains pending in Booking until reconciled; a timeout alone is not treated as proof of failure.

## 5. Approval and booking sequence

1. Collect meeting details and clarify anything ambiguous.
2. Generate candidates from authorized calendar data and host constraints; do not reserve a suggested slot.
3. Let the requester agree to one current proposal.
4. Show the full proposal to the host and obtain an explicit decision for that version.
5. Recheck the calendar, rules, proposal version, and permissions immediately before booking.
6. Create one durable booking operation and event. On timeout, check the existing operation/event before retrying.
7. Report **Booked** only after creation is confirmed; track invitation delivery separately.

Any change to shared meeting details invalidates the old requester agreement and host approval. A change to private exceptions requires new host approval.

## 6. Security and privacy boundaries

- Enforce host ownership and request-scoped requester access on the server.
- Keep host and requester calendars in separate authorization paths; requester access is optional and availability-only.
- Return different host and requester views from the backend. Never rely on the UI alone to hide private fields.
- Treat messages, email contents, calendar text, and agent/model output as untrusted input.
- OAuth or agent access authorizes only scoped operations; it never grants blanket meeting approval.
- Require a verified host decision bound to the current proposal. Stale, ambiguous, or requester-originated decisions cannot book.

## 7. Decisions and verification status

**Selected/implemented foundation described by the branch:** React/Vite web app; Supabase PostgreSQL/Auth/Edge Functions/Queues/Cron; shared API/domain logic; server-side Google Calendar integration and durable booking/recovery design. The technical specification records implementation and test evidence by component.

**Design direction that still requires end-to-end verification:** remote MCP and CLI client compatibility; complete linked-host onboarding and live Calendar consent/booking; production email and iMessage request/approval journeys. Deployment of a service or a successful provider probe alone does not prove the full user journey works. Check the [demo branch README](https://github.com/snuhcs-course/swpp-2026-project-team-01/tree/dodo/mvp-2) and [implementation plan](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/dodo/mvp-2/documentations/technical_specification/04_implementation_plan.md) for current evidence and remaining gates.

## References

- [Technical Specification on dodo/mvp-2](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/dodo/mvp-2/documentations/03_technical_specification.md)
- [Backend Architecture](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/dodo/mvp-2/documentations/technical_specification/01_backend_architecture.md)
- [User Journeys](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/dodo/mvp-2/documentations/user_experience/01_user_journeys.md)
- [Request and Booking Runtime](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/dodo/mvp-2/documentations/technical_specification/07_request_and_booking_runtime.md)
