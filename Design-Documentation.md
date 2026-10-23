# Design Documentation

**Version:** 2.0

**Last updated on:** 2026-10-23

## Table of contents

- [1. Document revision history](#1-document-revision-history)
- [2. System design](#2-system-design)
  - [2.1. System architecture](#21-system-architecture)
    - [Overall architecture](#211-overall-architecture)
    - [Frontend class diagram](#212-frontend-class-diagram)
    - [Backend class diagram](#213-backend-class-diagram)
    - [External libraries and services](#214-external-libraries-and-services)
    - [Architectural decisions](#215-architectural-decisions)
  - [2.2. Design details](#22-design-details)
    - [Main flow and APIs](#221-main-flow-and-apis)
    - [Data model](#222-data-model)
    - [Channels and the conversation runtime](#223-channels-and-the-conversation-runtime)
    - [Scheduling algorithm](#224-scheduling-algorithm)
    - [Approval, booking and recovery](#225-approval-booking-and-recovery)
    - [Implementation decisions and security](#226-implementation-decisions-and-security)
  - [2.3. Design patterns](#23-design-patterns)

## 1. Document revision history

| Version | Date | Key changes |
|---|---|---|
| 1.0 | 2026-10-09 | Initial Version |
| 2.0 | 2026-10-23 | Aligned with the implemented system on `main`: Find Me a Time naming, Google-only calendars, account-free requesters, email/MCP/CLI channels, the real modules, tables and patterns; removed the manual calendar, member preferences, voice input, private notes, reminders and the Expo prototype |

## 2. System design

### 2.1. System architecture

#### 2.1.1. Overall architecture

Find Me a Time coordinates one host and one external requester per meeting. Hosts sign in with Google and use the web workspace `/app`; requesters never create an account and reach the host through the public page `/{handle}`, email, or their own personal agent. A single eve agent, the assistant **Thyme**, runs the conversations. Every channel calls the same server-side commands, which check identity, resource access and the expected revision before they change state. Supabase provides Google sign-in and PostgreSQL; durable jobs in the database perform calendar analysis, feasibility evaluation, booking and email delivery. Model output, a tool call or an OAuth grant never stands in for a person's agreement or the host's approval.

The web and agent services are composed into one Vercel deployment by the root `vercel.ts` (`withEve`), in region `cle1` beside the shared Supabase project, serving `findmeatime.com` and `release.findmeatime.com`.

```mermaid
flowchart TD
    B["Browser: /app, /{handle}, /booking/[bookingId]"] --> W
    PA["Personal agents: MCP clients and the fmat CLI"] -->|"OAuth, /mcp and /{handle}/mcp"| W
    EM["Requester email via AgentMail"] -->|"signed webhook /agentmail/*"| E
    IM["Host iMessage via Photon Spectrum (not built)"] -.-> E
    W["Web service: Next.js, apps/web"] -->|"application-owned sessions"| E["Agent service: eve, agent/"]
    W --> AU["Supabase Auth: Google sign-in"]
    W --> D["Domain modules: lib/server"]
    E -->|"audience tools"| D
    D <--> DB[("Supabase Postgres, private app schema")]
    DB -->|"pg_net wake-up, pg_cron sweep"| J["Job worker: /api/internal/jobs"]
    J --> D
    D <--> P["Google Calendar, Google Routes, Cloudflare Email, AgentMail"]
    E --> O["OpenAI gpt-5.6-terra"]
    D --> O
```

Implementation status (from the [acceptance record](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/technical_specification/07_acceptance_record.md)): Phases 1–2 (foundation, host onboarding) are deployed; Phase 3 (requester intake and feasibility) is released with its acceptance evidence pending; Phase 4 (host review and booking) is released and checked on production; Phases 5 (agent access: MCP, OAuth, CLI) and 7 (requester email) are built with local evidence only; Phase 6 (host iMessage) has not started.

#### 2.1.2. Frontend class diagram

```mermaid
classDiagram
    class HostWorkspace {
      app/_components/host-workspace.tsx
      /app setup chat
    }
    class SetupCards {
      setup/setup-cards.tsx
      calendar, analysis, review cards
    }
    class HostRequests {
      host/host-requests.tsx
      request review in /app
    }
    class HostRequestCards {
      host/host-request-cards.tsx
      ProposalReviewCard, SuggestionCard, BookingCard
    }
    class GuestWorkspace {
      guest/guest-workspace.tsx
      public host page and booking page
    }
    class GuestConversation {
      guest/guest-conversation.tsx
      one thread, cards in place
    }
    class RequestCards {
      requester/request-cards.tsx
      ReviewCard, CandidatesCard, ProposalCard
    }
    class Receipt {
      booking-receipt.tsx
    }
    class ChatUI {
      components/chat
      ChatConversation, ChatComposer
    }
    class ChatClients {
      lib/chat, lib/setup
      useHostDiscussion, guestDiscussionClient,
      postHostCommand, runSetupCommand
    }
    HostWorkspace --> SetupCards
    HostWorkspace --> HostRequests
    HostRequests --> HostRequestCards
    HostRequests --> Receipt
    GuestWorkspace --> GuestConversation
    GuestWorkspace --> RequestCards
    HostWorkspace --> ChatUI
    GuestConversation --> ChatUI
    HostWorkspace --> ChatClients
    HostRequests --> ChatClients
    GuestWorkspace --> ChatClients
```

The boxes are React components and TypeScript modules under `apps/web/`, not JavaScript classes. `app/app/page.tsx` renders `HostWorkspace`, which shows either the setup conversation with its action cards or the host's requests. `app/[handle]/page.tsx` and `app/booking/[bookingId]/page.tsx` both render `GuestWorkspace`: the guest's conversation is one thread from the first message, and every card (identity, review, details, candidate times, proposal) sits inside it, with at most one open. The client modules call the web routes with a retry key and the expected revision; the browser renders only the audience projection the server returns and never decides eligibility, agreement, approval or a booking outcome.

#### 2.1.3. Backend class diagram

```mermaid
classDiagram
    class Routes {
      apps/web/app/api, /mcp, /oauth, /connect
    }
    class EveAgent {
      agent/agent.ts, channels/, tools/
    }
    class Identity {
      supabase-auth, eve-auth, host-eligibility,
      booking-links, agent-authorize
    }
    class CommandPipeline {
      commands.ts runCommand
      command_outcomes
    }
    class Setup {
      setup, setup-commands, calendar-roles, analysis
    }
    class Requests {
      request-start, request-reviews,
      request-proposals, request-lifecycle
    }
    class Feasibility {
      evaluation, feasibility, local-windows
    }
    class Booking {
      bookings, calendar-events
    }
    class Jobs {
      jobs, job-worker, job-handlers
    }
    class Delivery {
      email-delivery, booking-emails, agentmail
    }
    class ProviderAdapters {
      google-calendar, routes-client,
      cloudflare-email, agentmail
    }
    class Database {
      database.ts, postgres.js, app schema
    }
    Routes --> Identity
    EveAgent --> Identity
    Routes --> CommandPipeline
    EveAgent --> CommandPipeline
    CommandPipeline --> Setup
    CommandPipeline --> Requests
    CommandPipeline --> Booking
    Requests --> Feasibility
    Booking --> Jobs
    Feasibility --> Jobs
    Jobs --> Delivery
    Feasibility --> ProviderAdapters
    Booking --> ProviderAdapters
    Delivery --> ProviderAdapters
    CommandPipeline --> Database
```

The boxes group modules in `lib/server/` (a flat directory) and their entry points; they are not JavaScript classes. Web routes, MCP tools and eve tools are thin adapters: they resolve the actor from verified credentials and call the same commands. Identity covers the Supabase session for hosts, the booking link for requesters and OAuth grants for agent clients; host eligibility is one shared guard (active account for hosting operations, completed setup for a public booking profile). Calendar and Routes data never reach the model directly: domain code reads them and passes evaluated candidates.

| Component | Module | Responsibility |
|---|---|---|
| Web UI | `apps/web/` | Host `/app`, public `/{handle}`, protected `/booking/[bookingId]`, consent pages under `/connect`, public `/SKILL.md`, `/{handle}/SKILL.md` and `/llms.txt` |
| Identity | `lib/server/supabase-auth.ts`, `eve-auth.ts`, `host-eligibility.ts`, `booking-links.ts`, `agent-authorize.ts`, `agent-tokens.ts` | Verify the Supabase session, the booking link or the agent access token, then check host standing, request scope and grant scope |
| Conversation | `agent/`, `lib/server/conversations.ts`, `guest-conversations.ts`, `model-limits.ts` | One eve agent with three audiences; the application owns session creation and message acceptance; every model call passes the limit wrapper |
| Commands | `lib/server/commands.ts` | Authenticate, validate, take the retry-key lock, replay or reject a used key, run the command and save its outcome in one transaction |
| Setup | `lib/server/setup.ts`, `setup-commands.ts`, `calendar-roles.ts`, `analysis.ts`, `handles.ts` | Draft and confirmed settings, calendar roles, calendar analysis suggestions, handles |
| Requests and feasibility | `lib/server/request-*.ts`, `evaluation.ts`, `feasibility.ts`, `shared-changes.ts`, `request-exceptions.ts` | Intake, reviews, proposal versions, agreement, exceptions and deterministic evaluation |
| Booking | `lib/server/bookings.ts`, `calendar-events.ts` | Approval, reservation, revalidation, event creation and reconciliation |
| Jobs and delivery | `lib/server/jobs.ts`, `job-worker.ts`, `job-handlers.ts`, `email-delivery.ts`, `agentmail*.ts`, `email-*.ts` | Durable jobs, transactional email through Cloudflare, requester email threads through AgentMail |
| Agent access | `lib/server/agent-mcp.ts`, `agent-host-tools.ts`, `agent-requester-tools.ts`, `agent-oauth-routes.ts`, `cli/` | MCP server, OAuth authorization server and the `fmat` CLI |
| Data | `lib/server/database.ts`, `supabase/schemas/`, `supabase/migrations/` | postgres.js access to the private `app` schema; the desired schema and the reviewed migration chain |

#### 2.1.4. External libraries and services

Versions are from the root `package.json` on `main`.

| Dependency | Use | Status |
|---|---|---|
| Next.js 16.3.8, React 19.2.8, TypeScript 7.0.2 | Web service in `apps/web/` | In use |
| eve 0.80.1 and AI SDK (`ai`) 7.0.143 | Conversation runtime, tools and channels in `agent/`; model wrapper middleware | In use |
| OpenAI `gpt-5.6-terra` | Conversations and candidate ranking, called directly through eve's bundled OpenAI provider (no AI Gateway) | In use |
| Supabase Auth with `@supabase/supabase-js` 2.118.0 and `@supabase/ssr` 0.12.7 | Google-only host sign-in and sessions | In use |
| Supabase PostgreSQL with `postgres` (postgres.js) 3.4.9 | All domain data in the private `app` schema; `pg_cron` and `pg_net` for job wake-ups | In use |
| Google Calendar API | Host and requester calendar reads, event creation with Google Meet; plain `fetch` clients | In use |
| Google Routes API | Travel-time estimates for both legs, cached for 24 hours | Built; live routing check pending |
| Cloudflare Email Service | Transactional email from `no-reply@findmeatime.com` (booking link, confirmation, booking notices) | In use |
| AgentMail | Requester email conversations in one product inbox | Built; inbox and production evidence pending |
| Photon Spectrum | Host iMessage channel | Selected, not built |
| Vercel | Hosting of the web and agent services (`findmeatime-release`, region `cle1`) | In use |
| Zod 4.4.3 | Input and output schemas for commands, routes and tools | In use |
| shadcn/ui (`radix-ui` 1.6.7, Tailwind CSS 4.3.3), `streamdown` 2.7.0 | UI components and streamed Markdown rendering | In use |
| Vitest 5.0.5, Playwright 1.64.1, pgTAP | Unit, integration, browser and database tests | In use |

Time zones and daylight-saving rules are handled with the built-in `Intl` API (`lib/contracts/timezone.ts`, `lib/server/local-windows.ts`); no Temporal polyfill is used.

#### 2.1.5. Architectural decisions

| Decision | Reason |
|---|---|
| One command pipeline for web, eve tools, MCP and CLI | Every client sees the same request, proposal version and permissions, and a retried action returns the recorded outcome. |
| Human decisions are not model tools | Confirming settings, agreeing, approving, declining, withdrawing and booking are card actions or commands; the model can read, draft and propose only. With today's channels, host approval always needs the host's click in `/app`, even when an agent client is connected; the planned iMessage channel will accept only an explicit reply bound to the current proposal. |
| Deterministic feasibility before AI ranking | Calendar conflicts, buffers and travel gaps cannot be waived by generated text; the model only reorders valid candidates. |
| Audience projections and per-audience tools | A requester session has no host tool registered, and every result is filtered on the server before serialization and model context. |
| Domain logic in TypeScript, not database RPCs | Shared by web routes and eve tools and unit-testable; Postgres functions are kept for narrow atomic operations such as job claiming. |
| Durable jobs in Postgres instead of a separate worker app | Jobs are published in the same transaction as the domain change, so a rolled-back change publishes nothing and a lost wake-up only delays work. |
| Google event ID fixed before dispatch | A timeout or restart is reconciled by reading the same event, and Google refuses a second insert with that ID. |
| Direct OpenAI with a durable per-attempt reservation | Model spend is bounded per attempt, principal and service regardless of eve retries. |

### 2.2. Design details

#### 2.2.1. Main flow and APIs

A host signs in with Google, which creates an active host account. The setup conversation guides calendar selection (conflict calendars and a booking destination), analyzes the saved calendars over the past and next four weeks, suggests meeting windows, weekly load, note-like entries to exclude and places, asks meeting mode, location, travel mode and travel buffer explicitly, and saves settings only after the host confirms them. Once settings, time zone, a unique handle and a writable booking destination are in place, the host shares `findmeatime.com/{handle}`.

A guest's first message on `/{handle}` creates a hidden **draft** request (decision D13): one per browser tab, invisible to the host, deleted after 24 hours unless the guest gives a name and email. Identification turns it into a request, emails the booking link `/booking/[bookingId]`, and keeps the same conversation. The guest reviews extracted details, optionally connects Google Calendar, finds times, chooses a candidate (a new proposal version) and agrees to it. The host reviews the proposal in `/app?request={requestId}`, approves, requests changes or declines. Approval reserves a booking and a job creates the Google Calendar event. A requester can also start by email (an authenticated message to the product inbox naming `@handle`), and a personal agent can do the same steps through MCP or the CLI.

Request states (the `app.requests.state` check):

| State | Meaning |
|---|---|
| `draft` | Guest conversation before name and email; invisible to the host |
| `gathering` | Required details are missing |
| `negotiating` | Candidates are being discussed |
| `awaiting_host_approval` | The requester agreed to the current proposal version |
| `booking` | Approved; revalidation and event creation in progress (shown as **Booking in progress**) |
| `booked` | The event exists in Google Calendar |
| `declined`, `withdrawn`, `expired` | Closed; actionable requests expire seven days after creation or at the end of the requested window, whichever is earlier |

A host's request for changes returns the request to `negotiating` with a new version; a conflict found at booking also returns it to `negotiating`; a stale decision or a rejected write spends the approval and returns it to `awaiting_host_approval`.

Interfaces and the operations they call:

| Interface | Entry points | Operations |
|---|---|---|
| Host web | `/api/setup/*`, `/api/host/requests/*`, `/api/chat/*` (Supabase session) | `setup.update_draft`, `setup.save_calendar_roles`, `setup.confirm_settings`; `request.approve`, `request.decline`, `request.suggest_changes`, `request.share_changes`, `request.waive_weekly_limit`, `request.allow_host_trip`, `booking.check` |
| Requester web | `/api/requests/start`, `/api/requests/[bookingId]/*` (booking link) | `request.start`, `request.identify`, `request.update_details`, `request.evaluate`, `request.choose_candidate`, `request.agree`, `request.withdraw`, `calendar.select`, `calendar.disconnect`, `contact.resend_confirmation` |
| eve tools | `agent/tools/setup.ts`, `agent/tools/request.ts` | Host setup: `read_setup_state`, `draft_settings`. Host review: `read_request`, `list_host_requests`, `evaluate_candidates`, `propose_shared_changes`, `read_booking_status`. Requester: `read_request`, `draft_request_review`, `ask_for_identity`, `evaluate_candidates`, `read_booking_status` |
| MCP | `/mcp` (host), `/{handle}/mcp` (requester of one ready host) | Host tools include `get_setup`, `confirm_setup`, `list_requests`, `get_request`, `suggest_changes`, `share_changes`, `check_booking`, `request_host_decision` (returns the `/app` review link). Requester tools include `get_host`, `create_request`, `update_request_details`, `find_times`, `choose_time`, `agree_to_proposal`, `withdraw_request`, `check_booking` |
| OAuth | `/.well-known/*`, `/connect/authorize`, `/connect/consent`, `/oauth/token`, `/oauth/register`, `/oauth/revoke` | Discovery, consent, PKCE code exchange, refresh, revocation; scopes `host:*` and `request:*` |
| CLI | `fmat` (`cli/`) | A thin client of the MCP endpoints with JSON output |
| Operator | `npm run admin -- <show\|suspend\|restore>` (`scripts/admin.ts`) | Host lookup, suspension and restoration under separate operator authority |

Every mutation carries a resource ID, an expected revision where relevant and a retry key. `runCommand` hashes the input, holds an advisory lock on the actor and retry key, and stores the outcome in `app.command_outcomes`: an exact retry returns the saved result, and the same key with different input fails with `retry_conflict`. Actor claims in the input are rejected; the actor comes only from verified credentials. Errors return stable categories, not provider messages or another user's data.

#### 2.2.2. Data model

All application tables (51 on `main`) live in the private `app` schema, which the Supabase Data API does not expose. RLS is enabled with no policies, so the `anon` and `authenticated` roles have no access; the server connects as the schema owner. The desired schema is in `supabase/schemas/app/` and is applied through the reviewed chain in `supabase/migrations/`.

| Area | Main tables |
|---|---|
| Hosts | `host_accounts` (active or suspended), `google_identities`, `host_handles`, `handle_assignments`, `signup_attempts` |
| Setup | `setup_drafts`, `host_settings` (confirmed policy, the only source feasibility reads), `calendar_roles`, `calendar_analyses` (deleted after 24 hours), `provider_grants` (Google only, sealed refresh token) |
| Requests | `requests` (state, revision, details, contact), `booking_links` (hash plus sealed copy, 30 days), `request_reviews`, `contact_confirmations`, `requester_grants` (request-bound Google identity and Calendar grants) |
| Feasibility and decisions | `evaluations`, `route_estimates`, `travel_allowances`, `request_exceptions`, `shared_change_drafts`, `proposals` (immutable, unique per request and version), `agreements`, `approvals` |
| Booking | `bookings` (`reserved`, `dispatching`, `confirmed`, `failed`, `cancelled`; derived Google event ID; at most one live booking per request) |
| Conversations | `discussions` (one audience each), `agent_sessions`, `agent_session_events`, `conversation_inputs`, `model_reservations` |
| Email | `email_deliveries` (outbox), `email_threads`, `email_links`, `email_receivers`, `email_receipts`, `email_replies` |
| Agent access | `agent_clients`, `agent_grants`, `agent_authorization_codes`, `agent_authorization_transactions`, `agent_refresh_tokens`, `agent_protocol_attempts` |
| Platform | `jobs`, `command_outcomes`, `operator_actions`, `admission_windows`, `request_creations`, rate-limit tables |

How the version 1.0 logical records map to the implementation:

| 1.0 record | Implementation |
|---|---|
| `Host` | `host_accounts` plus `host_handles`; setup readiness is derived, not stored |
| `HostRules` | `setup_drafts` (draft) and `host_settings` (confirmed), with `calendar_roles` |
| `CalendarGrant` | `provider_grants` for hosts and `requester_grants` for requesters, both Google only |
| `Request` / `RequestGrant` | `requests` and `booking_links`; the booking link is the requester's only credential |
| `Conversation` | `discussions`, with eve sessions indexed in `agent_sessions` |
| `Proposal`, `Agreement`, `HostDecision` | `proposals`, `agreements`, `approvals`; a decline is the request state `declined`. Decisions reference the proposal and the request revision instead of a detail digest |
| `Booking` / `BookingAttempt` | `bookings`, with an `attempts` count |
| `DeliveryOutbox` | `email_deliveries` and `jobs` |
| `AgentGrant` | `agent_grants` with scopes, resource and revocation |
| `ManualCalendarEntry`, `MemberPreference`, `PrivateNote` | Not in scope: calendars are Google only, requesters have no accounts, and the host has no note feature |

Times are stored as `timestamptz` instants; the host's and requester's IANA time zones are kept for display and for evaluating local windows. Proposals are never updated, only inserted as the next version.

#### 2.2.3. Channels and the conversation runtime

One eve agent (`agent/agent.ts`) serves three audiences, each a separate session: host setup (`host:{hostId}`), host-private request review (one per host and request) and the shared requester discussion (`request:{requestId}`, starting as the draft). The audience comes from the authenticated session principal, never from message text. Base instructions in `agent/instructions/base.md` are always on; one fragment per audience is resolved per session.

Permissions are layered. Calendar and Routes are never tools, and every domain operation returns an audience projection; tools are registered per audience, so a requester session has no host tool to call; each tool derives the actor from the session and the domain operation rechecks authority and revision. Only the last layer, the instructions, is soft. Evals in `evals/requester/` check that last layer against ambiguous Korean times, natural-language assent, prompt injection and the requester tool list.

Only application code creates eve sessions and sends messages. A browser message goes to an application route, which checks the caller, records the accepted input, and calls eve with a 60-second bearer signed with `EVE_INTERNAL_SIGNING_KEY`; `agent/channels/eve.ts` authenticates every `/eve/v1` route through `appAuth`, which fails closed.

| Channel | Path | Status |
|---|---|---|
| Web | `/app` for hosts; `/{handle}` and `/booking/[bookingId]` for requesters | Deployed |
| Requester email | `agent/channels/agentmail.ts` receives signed AgentMail webhooks; a job forwards verified text into the request's existing discussion and sends one reply per message | Built; local evidence only |
| Personal agents | MCP at `/mcp` and `/{handle}/mcp` with OAuth; `fmat` CLI over the same endpoints | Built; named-client checks pending |
| Host iMessage | Photon Spectrum | Not started |

#### 2.2.4. Scheduling algorithm

Evaluation runs as a durable job (`lib/server/evaluation.ts`) with one 18-second deadline across Calendar reads, Routes and ranking. The pure engine in `lib/server/feasibility.ts`:

1. Builds the host's weekly windows as instants in the host time zone; an ambiguous or nonexistent local boundary yields no window.
2. Intersects them with the requester's windows on a 15-minute start grid, keeping only full future intervals.
3. Removes candidates that overlap host busy intervals widened by the host's buffers, and requester busy intervals when the requester connected Google Calendar.
4. Orders weeks below the host's weekly meeting limit first. The limit is a preference: when every candidate falls in a full week, nothing is offered until the host waives it for the request or the requester widens the window.
5. For in-person candidates, checks both travel legs (from the previous commitment and to the next one on the same local day) for the host and, with a requester calendar, for the requester. Each gap must cover the route estimate plus the buffer. A missing location, unsupported route or failed estimate leaves the candidate unresolved until clarified or covered by a manual allowance for that leg (5–240 minutes); it never means zero travel.

The model then reorders at most 20 valid candidates; it cannot add or relax one. Explanations shown to the requester are computed from the candidate's basis, without event titles, attendees or locations. A failed Calendar read is recorded as a failure, never as free time. Results are published only if the request and settings revisions are unchanged.

#### 2.2.5. Approval, booking and recovery

`request.approve` records the host's approval of the exact current, agreed version and reserves a booking under the request lock and a per-host advisory lock, then publishes the `booking` job. The job:

1. Revalidates the reservation: the request is still booking and unexpired, the agreement and approval name the latest version, the host is active, and the interval is still feasible with fresh Calendar reads and the host's other dispatching and confirmed bookings counted as busy.
2. Freezes the event payload and marks the booking `dispatching` before any network call.
3. Inserts the event with the host's own Google grant in the confirmed booking destination, under an ID derived from the booking ID, with a Google Meet link for online meetings.
4. Confirms the booking (the request becomes `booked`), or fails it definitively, or, when the outcome is unknown, retries as a reconciliation.

A dispatching booking is only reconciled: the job reads the event by its fixed ID and re-inserts the same frozen payload under that ID if Google has none, up to 8 attempts, after which the request shows **Booking in progress** with **Check booking status**. If the booking is still unconfirmed after 15 minutes, the requester gets one "still in progress" email. Google sends its own invitation, and both parties receive a confirmation email built from the confirmed event; the receipt at `/booking/[bookingId]` shows the same details. Delivery failure is tracked separately and never creates another event. The service sends no reminders; the event keeps the calendar's default reminders. Rescheduling and cancellation after booking happen in the calendar, outside the product.

A lost booking link is resent only to a confirmed contact address; the link is stored as a hash and a sealed copy and lasts at most 30 days. A closed request keeps read-only access to its status and receipt.

#### 2.2.6. Implementation decisions and security

| Concern | Design |
|---|---|
| Concurrency | Commands lock the request row, then the per-host advisory lock, then the booking row; they recheck authority and the expected revision inside the transaction. No transaction is held during provider calls. |
| Idempotency | `command_outcomes` stores each actor and retry key with an input hash; jobs deduplicate by kind and key; the Google event ID is fixed before dispatch. |
| Availability caching | Calendar reads are never reused as booking authority; route estimates are reused for 24 hours during evaluation and refetched at booking when older than an hour. |
| Authorization | Hosts by verified Supabase session and host standing; requesters by the booking link; agent clients by Ed25519 JWT access tokens bound to one MCP resource with scoped, revocable grants. OAuth consent is distinct from Google consent and from host approval. |
| Data access | Domain code reaches Postgres through the Supabase pooler with postgres.js as the `app` schema owner; RLS with no policies blocks direct client access. Host and requester projections are built on the server. |
| Secrets and privacy | Provider refresh tokens are sealed with AES-256-GCM (`TOKEN_ENCRYPTION_KEY`); booking links and link codes are stored hashed and sealed. Credentials in conversation input are redacted before persistence. Requester calendar events are read only inside the travel check and never stored or shown. Calendar analysis evidence is deleted after 24 hours. |
| Model limits | Every model call passes `limitModel`: inputs over 128 KiB are rejected, output is capped at 4,096 tokens (2,048 for ranking), and USD 0.60 is reserved durably per attempt before the call. |
| Abuse limits | At most 3 new host accounts per source and 100 service-wide per 24 hours; request creation limits per source and service-wide; at most 2 handle changes per 30 days; operator suspension. |
| Environments | Jobs record their producer environment and the worker runs only in production. Preview deployments send no messages, and local runs send only to loopback stand-ins. |
| Accessible web UI | Responsive layouts for phone and desktop, keyboard access, labeled controls and status that does not rely on color; one open card at a time. |

### 2.3. Design patterns

The patterns below are applied in the current code on `main`.

#### 2.3.1. Lazy module-level Singleton

- **Implementation:** `lib/server/database.ts`, `database()`.
- **Problem and choice:** Commands, tools, jobs and routes all need a Postgres client for the same `DATABASE_URL`. A module-level instance created on first use avoids opening a connection pool per call and keeps creation in one importable module. Per-user state is never shared through it: the Supabase Auth client, which carries request credentials, is created per request instead (`createRequestAuthClient` in `lib/server/supabase-auth.ts`).
- **Benefit:** One place configures the pooler setting (`prepare: false`); tests and evals create their own client with `createDatabase(url)`.
- **Roles:** `createDatabase` is the factory; `client` is the single instance; `database()` is the accessor; domain modules are consumers.

```ts
let client: Database | undefined;

export function createDatabase(url: string) {
  return postgres(url, { prepare: false });
}

export function database() {
  if (!client) {
    const url = process.env.DATABASE_URL;

    if (!url) {
      throw new Error("DATABASE_URL is not set.");
    }

    client = createDatabase(url);
  }

  return client;
}
```

#### 2.3.2. Command objects with an idempotent pipeline

- **Implementation:** `lib/server/commands.ts`, `CommandDefinition` and `runCommand`.
- **Problem and choice:** The same mutation (for example `request.agree`) can arrive from the web, an eve tool, MCP or the CLI, and any of them may retry. Each operation is a `CommandDefinition` object with a name, an input schema and a `run` function; one runner applies the shared steps in order: reject actor claims, authenticate, check configuration, validate, then in one transaction take the retry-key lock, replay or reject a used key, run the command and save the outcome.
- **Benefit:** Authorization, validation and idempotency are written once, so a new interface cannot skip them, and an exact retry returns the recorded result instead of acting twice.
- **Roles:** `CommandDefinition` is the command; `runCommand` is the invoker; `CommandDependencies.authenticate` supplies the actor; `app.command_outcomes` stores outcomes; routes and tools are clients.

```ts
export type CommandDefinition<Input, Result> = {
  readonly operation: string;
  readonly input: z.ZodType<Input>;
  // Environment variables the command's provider needs. When one is missing the
  // command reports unavailable configuration instead of running.
  readonly requires?: readonly string[];
  readonly run: (tx: Transaction, context: CommandContext<Input>) => Promise<Result>;
};
```

```ts
    const outcome = (await deps.db.begin(async (tx) => {
      await assertCommandRole(tx);
      await tx`select pg_advisory_xact_lock(hashtextextended(${`app.command:${key}:${retryKey}`}, 0))`;

      const [saved] = await tx<{ input_hash: string; operation: string; resource_id: string; result: Result }[]>`
        select operation, resource_id, input_hash, result
        from app.command_outcomes
        where actor = ${key} and retry_key = ${retryKey}
      `;

      if (saved) {
        if (
          saved.operation !== command.operation ||
          saved.resource_id !== request.resourceId ||
          saved.input_hash !== inputHash
        ) {
          throw new CommandError("retry_conflict");
        }

        return { replayed: true, result: saved.result };
      }
      // ...
```

#### 2.3.3. Transactional outbox with a handler registry

- **Implementation:** `lib/server/jobs.ts` (`publishJob`), `lib/server/job-handlers.ts` (`JOB_HANDLERS`), `lib/server/job-worker.ts` (`runWorkerBatch`).
- **Problem and choice:** Booking, evaluation, calendar analysis and email must happen after a domain change commits, survive restarts and run at most once in effect. A command inserts a row into `app.jobs` inside its own transaction; the worker route, woken by a `pg_net` trigger and a once-a-minute `pg_cron` sweep, claims due jobs with a lease and fence and dispatches each by kind through a registry of handlers.
- **Benefit:** A rolled-back change publishes nothing, a lost wake-up only delays work, and adding a job kind means registering one handler.
- **Roles:** `publishJob` is the producer; `app.jobs` is the outbox; `JOB_HANDLERS` maps each kind to its handler; `runWorkerBatch` is the dispatcher.

```ts
export async function publishJob(
  tx: Transaction,
  job: JobPublication,
  environment: DeploymentEnvironment = deploymentEnvironment(),
) {
  const [row] = await tx<{ id: string }[]>`
    insert into app.jobs (kind, payload, dedupe_key, producer_environment, max_attempts, run_after)
    values (
      ${job.kind}, ${tx.json((job.payload ?? {}) as Parameters<typeof tx.json>[0])}, ${job.dedupeKey ?? null},
      ${environment}, ${job.maxAttempts ?? 5}, coalesce(${job.runAfter ?? null}::timestamptz, now())
    )
    on conflict (kind, dedupe_key) do nothing
    returning id
  `;

  return row?.id ?? null;
}
```

```ts
// Handlers by job kind. The worker claims only kinds registered here, so a job
// whose handler is not deployed yet stays pending and visible.
export const JOB_HANDLERS: Readonly<Record<string, JobHandler>> = {
  [BOOKING_JOB]: createBookingHandler(),
  [BOOKING_PENDING_JOB]: createBookingPendingHandler(),
  [CALENDAR_ANALYSIS_JOB]: createCalendarAnalysisHandler(),
  [EMAIL_DELIVERY_JOB]: createEmailDeliveryHandler(),
  [EMAIL_RECEIPT_JOB]: createEmailReceiptHandler(),
  [EMAIL_REPLY_JOB]: createEmailReplyHandler(),
  [EVALUATION_JOB]: createEvaluationHandler(),
  [LINK_RESEND_JOB]: createLinkResendHandler(),
  [REQUEST_EXPIRY_JOB]: createRequestExpiryHandler(),
};
```
