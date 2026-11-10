# Design Documentation

**Version:** 3.0

**Last updated on:** 2026-11-06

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
| 3.1 | 2026-11-10 | Host onboarding in iMessage and WhatsApp (`host-onboarding-in-chat`, issue #166, in progress): main flow, setup tools and the settings decision rule describe the default calendar, the two questions, the slot image and saving on the host's yes |
| 3.0 | 2026-11-06 | Iteration 3 on `main`: host iMessage, WhatsApp and Telegram channels and guest updates in iMessage and WhatsApp; host decisions in words in linked chats and through host agents (replacing "approval is always a click in `/app`"); the guest start page, revised requests and calendar recheck at agreement; timetable OCR, settings panel and same-day trip ranking; the serif-spread design system; refreshed diagrams, modules, tools, tables (59), job handlers (14) and phase status |

## 2. System design

### 2.1. System architecture

#### 2.1.1. Overall architecture

Find Me a Time coordinates one host and one external requester per meeting. Hosts sign in with Google and use the web workspace `/app`, and may link one private chat (iMessage, WhatsApp or Telegram) for everyday notifications and decisions. Requesters never create an account and reach the host through the public page `/{handle}`, email, or their own personal agent, and may get updates in iMessage or WhatsApp. A single eve agent, the assistant **Thyme**, runs the conversations. Every channel calls the same server-side commands, which check identity, resource access and the expected revision before they change state. Supabase provides Google sign-in and PostgreSQL; durable jobs in the database perform calendar analysis, feasibility evaluation, booking, email and chat delivery. A model may carry out a decision only when the person clearly made it, on exactly the current version, through the same command and guards; an OAuth grant or a model's own judgment never stands in for a person's agreement or the host's approval.

The web and agent services are composed into one Vercel deployment by the root `vercel.ts` (`withEve`), in region `cle1` beside the shared Supabase project, serving `findmeatime.com` and `release.findmeatime.com`. `vercel.ts` routes `/agentmail/*`, `/photon/*` and `/telegram/*` webhooks to the eve service and everything else to the web service.

```mermaid
flowchart TD
    B["Browser: /, /app, /{handle}, /booking/[bookingId]"] --> W
    PA["Personal agents: MCP clients and the fmat CLI"] -->|"OAuth, /mcp and /{handle}/mcp"| W
    EM["Requester email via AgentMail"] -->|"signed webhook /agentmail/*"| E
    IM["Host iMessage and WhatsApp Business via Photon Spectrum; guest updates"] -->|"signed webhook /photon/webhook"| E
    TG["Host Telegram via Bot API"] -->|"secret-header webhook /telegram/webhook"| E
    W["Web service: Next.js, apps/web"] -->|"application-owned sessions"| E["Agent service: eve, agent/"]
    W --> AU["Supabase Auth: Google sign-in"]
    W --> D["Domain modules: lib/server"]
    E -->|"audience tools"| D
    D <--> DB[("Supabase Postgres, private app schema")]
    DB -->|"pg_net wake-up, pg_cron sweep"| J["Job worker: /api/internal/jobs"]
    J --> D
    D <--> P["Google Calendar, Google Routes, Cloudflare Email, AgentMail, Photon, Telegram Bot API"]
    E --> O["OpenAI gpt-5.6-terra"]
    D --> O
```

Implementation status (from the [acceptance record](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/technical_specification/07_acceptance_record.md), [decision log](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/technical_specification/08_decision_log.md) and [provider setup](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/technical_specification/03_provider_setup.md) on 2026-11-06):

| Phase | Change | Status |
|---|---|---|
| 1–2 | `application-foundation`, `host-onboarding` | Deployed |
| 3 | `requester-intake-and-feasibility` (archived 2026-11-02) | Released; acceptance evidence pending |
| 4 | `host-review-and-booking` | Released and checked on production |
| 5 | `agent-access` (MCP, OAuth, CLI) | Built; local evidence only, named-client checks pending |
| 6 | `host-imessage-channel` | Built and deployed; production iMessage number on Photon's shared line since 2026-11-04; controlled-iPhone evidence pending |
| 7 | `requester-email-channel` | Built; local evidence only, AgentMail inbox blocked by the three-inbox limit |
| 8 | `operations-and-release` | Production latency measured 2026-10-23; other evidence local |
| 9 | `host-whatsapp-channel` | Migrated and deployed 2026-11-04 on +1 555-701-1140 after Meta restored the account; templates not registered, no Android run |
| 10 | `host-telegram-channel` | Merged (PRs #113, #127, #130); production token, webhook and migration pending |

Smaller open changes built in Iteration 3: `guest-flow-completion`, `channel-actions-in-words`, `agent-decisions-in-words`, `agreement-calendar-recheck`, `imessage-number-registration`, `guest-whatsapp-link`, `same-day-trips`, `host-schedule-image` and `host-settings-dashboard`. In Iteration 4, `host-onboarding-in-chat` (issue #166) is in progress on branch `feat/host-onboarding-in-chat`: it moves host setup into iMessage and WhatsApp. Production deploys are still run by hand; open PR #163 adds a workflow that, on every push to `main`, applies migrations, deploys production and checks `/eve/v1/health`.

#### 2.1.2. Frontend class diagram

```mermaid
classDiagram
    class Landing {
      ink/landing.tsx
      landing and channel starts
    }
    class LinkStep {
      ink/link-step.tsx
      full-screen link after sign-in
    }
    class HostWorkspace {
      host-workspace.tsx
      /app conversation
    }
    class SetupCards {
      setup/setup-cards.tsx, calendar-cards.tsx
      calendar, timetable, analysis, review
    }
    class HostRequests {
      host/host-requests.tsx
      request review in /app
    }
    class HostRequestCards {
      host/host-request-cards.tsx
      ProposalReviewCard, SuggestionCard, BookingCard
    }
    class ChannelCard {
      imessage/imessage-card.tsx
      iMessage, WhatsApp, Telegram linking
    }
    class HostSettingsDialog {
      host-settings-dialog.tsx
      weekly windows, accept requests
    }
    class GuestStart {
      guest/guest-start.tsx
      public host page, agent or web start
    }
    class GuestWorkspace {
      guest/guest-workspace.tsx
      /booking/[bookingId]
    }
    class GuestConversation {
      guest/guest-conversation.tsx
      one thread, cards in place
    }
    class RequestCards {
      requester/request-cards.tsx
      ReviewCard, CandidatesCard, ProposalCard, DetailsCard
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
      useHostDiscussion, guest, host-requests, setup client
    }
    Landing --> LinkStep
    LinkStep --> HostWorkspace
    HostWorkspace --> SetupCards
    HostWorkspace --> HostRequests
    HostWorkspace --> ChannelCard
    HostWorkspace --> HostSettingsDialog
    HostRequests --> HostRequestCards
    HostRequests --> Receipt
    GuestStart --> GuestWorkspace
    GuestWorkspace --> GuestConversation
    GuestWorkspace --> RequestCards
    GuestWorkspace --> Receipt
    HostWorkspace --> ChatUI
    GuestConversation --> ChatUI
    HostWorkspace --> ChatClients
    GuestWorkspace --> ChatClients
```

The boxes are React components and TypeScript modules under `apps/web/app/_components/` and `apps/web/lib/`, not JavaScript classes. `app/page.tsx` renders the landing, which starts sign-in or a channel flow. `app/app/page.tsx` renders the sign-in card or the workspace menu with `LinkStep` around `HostWorkspace`, which shows the setup conversation with its action cards, the channel card and the host's requests; the settings gear opens `HostSettingsDialog`. `app/[handle]/page.tsx` renders `GuestStart`: **Start with agent** shows a prompt to paste into the guest's own agent, and **Continue with web** shows two fixed messages and the identity card without running the model. **Continue with Google** or **Continue without Google** runs `request.start`, and the guest continues at `app/booking/[bookingId]/page.tsx`, which renders `GuestWorkspace` (or the receipt and resend form once the request is closed). Every card (identity, review, details, candidate times, proposal, chat updates) sits inside one thread, with at most one open; answered cards fold into the guest's reply with **Change**. The `ink/` components implement the serif-spread design system in `DESIGN.md` (Instrument Serif and Hahmlet display, Geist body, tokens in `globals.css`, English and Korean copy). The client modules call the web routes with a retry key and the expected revision; the browser renders only the audience projection the server returns and never decides eligibility, agreement, approval or a booking outcome. Open PR #102 adds read-only **iMessage** and **WhatsApp** tabs in `/app` (`host/messaging-discussion.tsx`, `components/chat/tabs.tsx`).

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
      setup, setup-commands, calendar-roles,
      analysis, host-schedule-image, host-intake
    }
    class Requests {
      request-start, request-reviews, request-proposals,
      request-lifecycle, revised-requests
    }
    class Feasibility {
      evaluation, feasibility, local-windows
    }
    class Booking {
      bookings, calendar-events
    }
    class MessagingChannels {
      photon, whatsapp, telegram*, imessage-*,
      channel-*, requester-imessage-*
    }
    class Jobs {
      jobs, job-worker, job-handlers
    }
    class Delivery {
      email-delivery, booking-emails, agentmail
    }
    class Operations {
      operator*, diagnostics*,
      recovery-operations, data-deletion
    }
    class ProviderAdapters {
      google-calendar, routes-client, cloudflare-email,
      agentmail, photon, telegram
    }
    class Database {
      database.ts, postgres.js, app schema
    }
    Routes --> Identity
    EveAgent --> Identity
    EveAgent --> MessagingChannels
    Routes --> CommandPipeline
    EveAgent --> CommandPipeline
    MessagingChannels --> CommandPipeline
    CommandPipeline --> Setup
    CommandPipeline --> Requests
    CommandPipeline --> Booking
    Requests --> Feasibility
    Booking --> Jobs
    Feasibility --> Jobs
    Jobs --> Delivery
    Jobs --> MessagingChannels
    Operations --> CommandPipeline
    Feasibility --> ProviderAdapters
    Booking --> ProviderAdapters
    Delivery --> ProviderAdapters
    MessagingChannels --> ProviderAdapters
    CommandPipeline --> Database
```

The boxes group modules in `lib/server/` (a flat directory) and their entry points; they are not JavaScript classes. Web routes, MCP tools, eve tools and chat receivers are thin adapters: they resolve the actor from verified credentials (a session, a booking link, an agent token or a linked chat binding) and call the same commands. Host eligibility is one shared guard (active account for hosting operations, completed setup and accepting requests for a public booking profile). Calendar and Routes data never reach the model directly: domain code reads them and passes evaluated candidates.

| Component | Module | Responsibility |
|---|---|---|
| Web UI | `apps/web/` | Landing `/`, host `/app`, public `/{handle}`, protected `/booking/[bookingId]`, consent pages under `/connect`, `/privacy` and `/terms-of-service`, public `/SKILL.md`, `/{handle}/SKILL.md` and `/llms.txt` |
| Identity | `lib/server/supabase-auth.ts`, `eve-auth.ts`, `host-eligibility.ts`, `booking-links.ts`, `agent-authorize.ts`, `agent-tokens.ts` | Verify the Supabase session, the booking link or the agent access token, then check host standing, request scope and grant scope |
| Conversation | `agent/`, `lib/server/conversations.ts`, `guest-conversations.ts`, `guest-thread.ts`, `model-limits.ts` | One eve agent with three audiences; the application owns session creation and message acceptance; every model call passes the limit wrapper |
| Commands | `lib/server/commands.ts` | Authenticate, validate, take the retry-key lock, replay or reject a used key, run the command and save its outcome in one transaction |
| Setup | `lib/server/setup.ts`, `setup-commands.ts`, `setup-channel-tools.ts`, `calendar-roles.ts`, `analysis.ts`, `handles.ts`, `host-schedule-image*.ts`, `host-intake.ts` | Draft and confirmed settings, calendar roles, calendar analysis suggestions, timetable OCR, handles, accepting requests |
| Requests and feasibility | `lib/server/request-*.ts`, `revised-requests.ts`, `evaluation.ts`, `feasibility.ts`, `shared-changes.ts`, `request-exceptions.ts`, `host-review-tools.ts` | Intake, reviews, proposal versions, agreement with calendar recheck, revised requests, exceptions, deterministic evaluation and host decisions in words |
| Booking | `lib/server/bookings.ts`, `calendar-events.ts` | Approval, reservation, revalidation, event creation and reconciliation |
| Messaging channels | `lib/server/photon.ts`, `photon-receiver.ts`, `whatsapp.ts`, `telegram.ts`, `telegram-receiver.ts`, `telegram-jobs.ts`, `imessage-*.ts`, `channel-selection.ts`, `channel-texts.ts`, `channel-language.ts`, `requester-imessage-*.ts`, `messaging.ts` | Linking, receipts and routing for iMessage, WhatsApp and Telegram, exact commands, notices and sends with window and outcome tracking, guest update bindings |
| Jobs and delivery | `lib/server/jobs.ts`, `job-worker.ts`, `job-handlers.ts`, `email-delivery.ts`, `agentmail*.ts`, `email-*.ts` | Durable jobs, transactional email through Cloudflare, requester email threads and status notices through AgentMail |
| Agent access | `lib/server/agent-mcp.ts`, `agent-host-tools.ts`, `agent-requester-tools.ts`, `agent-oauth-routes.ts`, `cli/` | MCP server, OAuth authorization server and the `fmat` CLI |
| Operations | `lib/server/operator*.ts`, `diagnostics*.ts`, `recovery-operations.ts`, `data-deletion.ts` | Suspension, diagnostics, job and booking recovery, deletion on request |
| Data | `lib/server/database.ts`, `supabase/schemas/`, `supabase/migrations/` | postgres.js access to the private `app` schema; the desired schema and the reviewed migration chain |

#### 2.1.4. External libraries and services

Versions are from the root `package.json` on `main`.

| Dependency | Use | Status |
|---|---|---|
| Next.js 16.3.8, React 19.2.8, TypeScript 7.0.2 | Web service in `apps/web/` | In use |
| eve 0.80.1 and AI SDK (`ai`) 7.0.143 | Conversation runtime, tools and channels in `agent/`; model wrapper middleware | In use |
| OpenAI `gpt-5.6-terra` | Conversations and candidate ranking through eve's bundled OpenAI provider (no AI Gateway); timetable and calendar-screenshot OCR through the Responses API, off unless `CALENDAR_OCR_ENABLED` | In use |
| Supabase Auth with `@supabase/supabase-js` 2.118.0 and `@supabase/ssr` 0.12.7 | Google-only host sign-in and sessions | In use |
| Supabase PostgreSQL with `postgres` (postgres.js) 3.4.9 | All domain data in the private `app` schema; `pg_cron` and `pg_net` for job wake-ups | In use |
| Google Calendar API | Host and requester calendar reads, event creation with Google Meet; plain `fetch` clients | In use |
| Google Routes API | Travel-time estimates for both legs, cached for 24 hours | Built; live routing check pending |
| Cloudflare Email Service | Transactional email from `no-reply@findmeatime.com` (booking link, confirmation, booking notices) | In use |
| AgentMail | Requester email conversations and status notices in one product inbox | Built; inbox and production evidence pending |
| Photon Spectrum (`@spectrum-ts/core`, `@spectrum-ts/imessage`, `@spectrum-ts/whatsapp-business` 12.14.0; `@photon-ai/whatsapp-business` 0.3.2) | Host and guest iMessage on a shared Free-plan line (up to 10 registered users); host and guest WhatsApp Business | In use; no controlled-device evidence, WhatsApp templates not registered |
| Telegram Bot API (`@findmeatime_bot`) | Host Telegram chat over plain `fetch`; `@spectrum-ts/telegram` rejected because it needs a WebSocket | Built; not deployed |
| Vercel | Hosting of the web and agent services (`findmeatime-release`, region `cle1`) | In use |
| Zod 4.4.3 | Input and output schemas for commands, routes and tools | In use |
| shadcn/ui (`radix-ui` 1.6.7, Tailwind CSS 4.3.3), `streamdown` 2.7.0, `lucide-react` 1.33.0, `uqr` 0.1.2 | UI components, streamed Markdown rendering, icons and link QR codes | In use |
| Vitest 5.0.5, Playwright 1.64.1, pgTAP, oxlint 1.88.0 | Unit, integration, browser and database tests; lint | In use |

Time zones and daylight-saving rules are handled with the built-in `Intl` API (`lib/contracts/timezone.ts`, `lib/server/local-windows.ts`); no Temporal polyfill is used.

#### 2.1.5. Architectural decisions

| Decision | Reason |
|---|---|
| One command pipeline for web, eve tools, chat receivers, MCP and CLI | Every client sees the same request, proposal version and permissions, and a retried action returns the recorded outcome. |
| Decisions belong to people; a model may only carry out a decision a person clearly made | On the web, confirming settings, agreeing, approving and declining are buttons. In a linked iMessage, WhatsApp or Telegram chat, the host-review tools `approve_proposal`, `decline_request`, `share_changes` and `dismiss_changes` and the setup tool `confirm_settings` act on the host's own words, only when the turn came from a verified linked-chat receipt, only on the current version, suggestion or settings review (in setup, only after the slot image of that review was sent, per issue #166 in progress), and through the same command as the button (retry key `tool:{callId}`); a conditional or hedged reply is refused. A host agent needs `host:decide` and passes the host's words as `hostInstruction`. Guests decide in words through `apply_request_review`, `choose_time`, `agree_to_proposal`, `change_agreement` and `withdraw_request`. Booking itself is never a tool. |
| Deterministic feasibility before AI ranking | Calendar conflicts, buffers and travel gaps cannot be waived by generated text; the model only reorders valid candidates. |
| Audience projections and per-audience tools | A requester session has no host tool registered, and every result is filtered on the server before serialization and model context. |
| One messaging layer for three chat apps | iMessage, WhatsApp and Telegram share receipts, bindings, outbox, notices and commands (`imessage_*` tables with a `channel` column); each platform keeps only its transport, sender format and limits (WhatsApp's 24-hour window, Telegram buttons). A host links one channel at a time. |
| Domain logic in TypeScript, not database RPCs | Shared by web routes, eve tools and receivers and unit-testable; Postgres functions are kept for narrow atomic operations such as job claiming. |
| Durable jobs in Postgres instead of a separate worker app | Jobs are published in the same transaction as the domain change, so a rolled-back change publishes nothing and a lost wake-up only delays work. |
| Google event ID fixed before dispatch | A timeout or restart is reconciled by reading the same event, and Google refuses a second insert with that ID. |
| Direct OpenAI with a durable per-attempt reservation | Model spend is bounded per attempt, principal and service regardless of eve retries; the reservation is settled to actual cost when usage is reported. |

### 2.2. Design details

#### 2.2.1. Main flow and APIs

A host signs in with Google, which creates an active host account, and is offered a full-screen step to link iMessage, WhatsApp or Telegram (or continue on the web). On the web, the setup conversation guides calendar selection (conflict calendars and a booking destination), analyzes the saved calendars over the past and next four weeks or reads an uploaded timetable image, suggests meeting windows, note-like entries to exclude and places (it shows the weekly load as context but never infers a weekly limit, which stays off unless the host sets one), asks meeting mode, location, travel mode and travel buffer explicitly, and saves settings only after the host confirms them. With `host-onboarding-in-chat` (issue #166, in progress), a host who links iMessage or WhatsApp finishes setup there instead: the service saves the primary calendar as the default roles and starts the analysis, sends one hours question when it settles (weekdays from the second-earliest start to the second-latest end of counted events, or 10:00–20:00 with fewer than five), and Thyme asks one place question that suggests areas from up to five frequent event locations (quoted data) and also asks meeting and travel mode. `preview_next_week` queues next week's open slots and the place as one PNG (rendered at send time with `next/og` and a bundled Korean font), and `confirm_settings` saves only when the latest image sent is for the current review, accepting the stated answers it shows. Once settings, time zone, a unique handle and a writable booking destination are in place, the host shares `findmeatime.com/{handle}`.

A guest on `/{handle}` chooses **Start with agent** or **Continue with web**. On the web, identification (**Continue with Google** or **Continue without Google**) creates a hidden draft request, emails the booking link `/booking/[bookingId]`, and keeps the same conversation; an unconfirmed draft is deleted after 24 hours. The guest reviews extracted details, optionally connects Google Calendar, finds times, chooses a candidate (a new proposal version) and agrees to it; the host's calendar is read again before the agreement is recorded. The host reviews the proposal in `/app?request={requestId}` or in the linked chat and approves, requests changes or declines. Approval reserves a booking and a job creates the Google Calendar event. A message after a decline, expiry or withdrawal creates a revised request (`requests.revised_from_request_id`, a chain of at most 10, with declined days in `details.excludedTimes`); a booked request's conversation stays open read-only. A requester can also start by email, and a personal agent can do the same steps through MCP or the CLI.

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

A host's request for changes returns the request to `negotiating` with a new version; a conflict found at agreement or at booking also returns it to `negotiating`; a stale decision or a rejected write spends the approval and returns it to `awaiting_host_approval`.

Interfaces and the operations they call:

| Interface | Entry points | Operations |
|---|---|---|
| Host web | `/api/setup/*` (including `schedule-image`), `/api/host/requests/*`, `/api/host/settings`, `/api/host/imessage*`, `/api/chat/*` (Supabase session) | `setup.update_draft`, `setup.save_calendar_roles`, `setup.confirm_settings`, `setup.suggest_image_windows`, `host.set_intake`; `request.approve`, `request.decline`, `request.suggest_changes`, `request.share_changes`, `request.waive_weekly_limit`, `request.allow_host_trip`, `booking.check`; `imessage.link.*`, `imessage.unlink` |
| Requester web | `/api/requests/start`, `/api/requests/[bookingId]/*` (booking link), including `imessage`, `calendar-screenshot`, `intake`, `email-link` | `request.start`, `request.identify`, `request.update_details`, `request.evaluate`, `request.choose_candidate`, `request.agree`, `request.withdraw`, `request.imessage_link.*`, `request.host_profile.decide`, `calendar.select`, `calendar.disconnect`, `contact.resend_confirmation` |
| Chat receivers | `/photon/webhook` (iMessage, WhatsApp), `/telegram/webhook`; `/api/imessage/start`, `/imessage/continue` | Link codes and confirmation, exact commands (`approve <ref>`, `stop`, Telegram buttons) before any model turn, then the host or guest conversation |
| eve tools | `agent/tools/` | Host setup: `read_setup_state`, `draft_settings`, `list_host_requests`, `confirm_settings` (linked chat only), `switch_conversation`, and, in progress for issue #166, `set_calendar_roles` and `preview_next_week` (linked chat only). Host review: `read_request`, `list_host_requests`, `evaluate_candidates`, `propose_shared_changes`, `approve_proposal`, `decline_request`, `share_changes`, `dismiss_changes`, `switch_conversation`, `read_booking_status`. Requester: `read_request`, `draft_request_review`, `apply_request_review`, `evaluate_candidates`, `choose_time`, `agree_to_proposal`, `change_agreement`, `withdraw_request`, `read_booking_status` |
| MCP | `/mcp` (host), `/{handle}/mcp` (requester of one ready host) | Host: `get_host_status`, `get_setup`, `update_setup_field`, `confirm_setup`, `list_requests`, `get_request`, `evaluate_request`, `suggest_changes`, `share_changes`, `dismiss_changes`, `allow_host_trip`, `waive_weekly_limit`, `check_booking`, `approve_proposal`, `decline_request`. Requester: `get_host`, `create_request`, `get_request`, `update_request_details`, `find_times`, `allow_trip`, `choose_time`, `agree_to_proposal`, `withdraw_request`, `check_booking` |
| OAuth | `/.well-known/*`, `/connect/authorize`, `/connect/consent`, `/connect/code`, `/oauth/token`, `/oauth/register`, `/oauth/revoke` | Discovery, consent, PKCE code exchange, refresh, revocation; scopes `host:read`, `host:write`, `host:decide`, `request:read`, `request:write`, `request:decide` |
| CLI | `fmat` (`cli/`) | A thin client of the MCP endpoints with JSON output, e.g. `fmat call approve_proposal` |
| Operator | `npm run admin -- <command>` (`scripts/admin.ts`) | `show`, `suspend`, `restore`, `email-receiver list|register|disable`, `diagnostics`, `recover job|booking`, `delete-host`, `delete-request`, under separate operator authority |

Every mutation carries a resource ID, an expected revision where relevant and a retry key. `runCommand` hashes the input, holds an advisory lock on the actor and retry key, and stores the outcome in `app.command_outcomes`: an exact retry returns the saved result, and the same key with different input fails with `retry_conflict`. Actor claims in the input are rejected; the actor comes only from verified credentials. Errors return stable categories, not provider messages or another user's data.

#### 2.2.2. Data model

All application tables (59 on `main`) live in the private `app` schema, which the Supabase Data API does not expose. RLS is enabled with no policies, so the `anon` and `authenticated` roles have no access; the server connects as the schema owner. The desired schema is in `supabase/schemas/app/` and is applied through the reviewed chain in `supabase/migrations/`.

| Area | Main tables |
|---|---|
| Hosts | `host_accounts` (active or suspended, `accepting_requests`, `deleted_at`), `google_identities`, `host_handles`, `handle_assignments`, `signup_attempts` |
| Setup | `setup_drafts`, `host_settings` (confirmed policy, the only source feasibility reads), `calendar_roles`, `calendar_analyses` (deleted after 24 hours), `provider_grants` (Google only, sealed refresh token) |
| Requests | `requests` (state, revision, details, contact, `revised_from_request_id`), `booking_links` (hash plus sealed copy, 30 days), `request_reviews`, `intakes`, `contact_confirmations`, `requester_grants`, `requester_oauth_transactions`, `requester_host_profiles` |
| Feasibility and decisions | `evaluations`, `route_estimates`, `travel_allowances`, `request_exceptions`, `shared_change_drafts`, `proposals` (immutable, unique per request and version), `agreements`, `approvals` |
| Booking | `bookings` (`reserved`, `dispatching`, `confirmed`, `failed`, `cancelled`; derived Google event ID; at most one live booking per request) |
| Conversations | `discussions` (one audience each), `agent_sessions`, `agent_session_events`, `conversation_inputs`, `model_reservations` |
| Messaging | `imessage_links`, `imessage_bindings`, `imessage_receipts`, `imessage_outbox` (each with `channel` = `imessage`, `whatsapp` or `telegram`), `requester_imessage_bindings` (guest iMessage or WhatsApp) |
| Email | `email_deliveries` (outbox), `email_threads`, `email_links`, `email_receivers`, `email_receipts`, `email_replies` |
| Agent access | `agent_clients`, `agent_grants`, `agent_authorization_codes`, `agent_authorization_transactions`, `agent_refresh_tokens`, `agent_protocol_attempts` |
| Platform | `jobs`, `command_outcomes`, `operator_actions`, `operator_operations`, `rejection_observations`, `admission_windows`, `request_creations`, `link_resend_*`, `resend_budget`, rate-limit tables |

How the version 1.0 logical records map to the implementation:

| 1.0 record | Implementation |
|---|---|
| `Host` | `host_accounts` plus `host_handles`; setup readiness is derived, not stored |
| `HostRules` | `setup_drafts` (draft) and `host_settings` (confirmed), with `calendar_roles` |
| `CalendarGrant` | `provider_grants` for hosts and `requester_grants` for requesters, both Google only |
| `Request` / `RequestGrant` | `requests` and `booking_links`; the booking link is the requester's only credential |
| `Conversation` | `discussions`, with eve sessions indexed in `agent_sessions`; chat-app bindings in `imessage_bindings` and `requester_imessage_bindings` |
| `Proposal`, `Agreement`, `HostDecision` | `proposals`, `agreements`, `approvals`; a decline is the request state `declined`. Decisions reference the proposal and the request revision instead of a detail digest |
| `Booking` / `BookingAttempt` | `bookings`, with an `attempts` count |
| `DeliveryOutbox` | `email_deliveries`, `imessage_outbox` and `jobs` |
| `AgentGrant` | `agent_grants` with scopes, resource and revocation |
| `ManualCalendarEntry`, `MemberPreference`, `PrivateNote` | Not in scope: calendars are Google only (a timetable image only suggests weekly windows), requesters have no accounts, and the host has no note feature |

Times are stored as `timestamptz` instants; the host's and requester's IANA time zones are kept for display and for evaluating local windows. Proposals are never updated, only inserted as the next version.

#### 2.2.3. Channels and the conversation runtime

One eve agent (`agent/agent.ts`) serves three audiences, each a separate session: host setup (`host:{hostId}`), host-private request review (one per host and request) and the shared requester discussion (`request:{requestId}`, starting as the draft). The audience comes from the authenticated session principal, never from message text. Base instructions in `agent/instructions/base.md` are always on; one fragment per audience is resolved per session. A linked host chat reaches the same host sessions; `switch_conversation` moves the host between setup and a request, and the input carries a channel prefix (`[iMessage]`, `[WhatsApp]`, `[Telegram]`) that only receivers can set.

Permissions are layered. Calendar and Routes are never tools, and every domain operation returns an audience projection; tools are registered per audience, so a requester session has no host tool to call; each tool derives the actor from the session and the domain operation rechecks authority and revision; decision tools also require a linked-chat receipt or an agent's `host:decide` grant. Only the last layer, the instructions, is soft. Evals check it: `evals/requester/` (ambiguous Korean times, natural-language assent, prompt injection, guest defenses; 23 of 25 cases passing three of three runs on 2026-11-04) and `evals/host-review/` (approval in words; no wrong decision on 2026-11-05).

Only application code creates eve sessions and sends messages. A browser message goes to an application route, which checks the caller, records the accepted input, and calls eve with a 60-second bearer signed with `EVE_INTERNAL_SIGNING_KEY`; `agent/channels/eve.ts` authenticates every `/eve/v1` route through `appAuth`, which fails closed. Chat webhooks are verified, stored as receipts and processed by jobs.

| Channel | Path | Status |
|---|---|---|
| Web | `/app` for hosts; `/{handle}` and `/booking/[bookingId]` for requesters | Deployed |
| Requester email | `agent/channels/agentmail.ts` receives signed AgentMail webhooks; a job forwards verified text into the request's discussion and sends one reply per message; status notices come from the same inbox | Built; local evidence only |
| Personal agents | MCP at `/mcp` and `/{handle}/mcp` with OAuth; `fmat` CLI over the same endpoints | Built; named-client checks pending |
| Host iMessage | `agent/channels/photon.ts`, `imessage_receipt` job; number registered with Photon before the link code; exact commands before any model turn; read marks, typing and tapbacks | Deployed; controlled-iPhone evidence pending |
| Host WhatsApp | Same `/photon/webhook`, parsed by `lib/server/whatsapp.ts`; free text inside the 24-hour window, template notices outside; **Approve**/**Decline** buttons | Deployed 2026-11-04; templates not registered |
| Host Telegram | `agent/channels/telegram.ts`, `X-Telegram-Bot-Api-Secret-Token` check; inline **Approve**, **Decline**, **Show details** buttons and a command menu | Merged; not deployed |
| Guest iMessage and WhatsApp updates | `requester-imessage-bindings.ts`; one request per binding; WhatsApp plain text inside the window only | Built |

#### 2.2.4. Scheduling algorithm

Evaluation runs as a durable job (`lib/server/evaluation.ts`) with one 18-second deadline across Calendar reads, Routes and ranking, at most 10 evaluations per request per rolling hour. The pure engine in `lib/server/feasibility.ts`:

1. Builds the host's weekly windows as instants in the host time zone; an ambiguous or nonexistent local boundary yields no window.
2. Intersects them with the requester's windows on a 15-minute start grid, keeping only full future intervals (up to 40 candidates).
3. Removes candidates that overlap host busy intervals widened by the host's buffers, requester busy intervals when the requester connected Google Calendar, and times a revised request excludes.
4. Orders weeks below the host's weekly meeting limit first. By default the limit counts only the host's Find Me a Time bookings (`weeklyLimitCounts: "bookings"`); `"all_meetings"` counts every meeting with guests. The limit is a preference: when every candidate falls in a full week, nothing is offered until the host waives it for the request or the requester widens the window.
5. With the host's `groupTrips` preference (off by default), for an in-person meeting more than 30 minutes from the host's usual area, ranks days the host is already within 15 minutes of that place first and days at home last. This only reorders.
6. For in-person candidates, checks both travel legs (from the nearest commitment before and to the nearest one after on the same local day) for the host and, with a requester calendar, for the requester. Each gap must cover the route estimate plus the buffer. A missing location, unsupported route or failed estimate leaves the candidate unresolved until clarified or covered by a manual allowance for that leg (5–240 minutes); it never means zero travel.

The model then reorders at most 20 valid candidates; it cannot add or relax one. Explanations shown to the requester are computed from the candidate's basis, without event titles, attendees or locations. A failed Calendar read is recorded as a failure, never as free time. Results are published only if the request and settings revisions are unchanged. When the requester agrees, the host's conflict calendars are read again; a now-busy slot records no agreement and returns `time_unavailable` with new times.

#### 2.2.5. Approval, booking and recovery

`request.approve` records the host's approval of the exact current, agreed version and reserves a booking under the request lock and a per-host advisory lock, then publishes the `booking` job. The approval may come from the button in `/app`, an exact `approve <ref>` command or a clear approval in words in the linked chat, a Telegram or WhatsApp button bound to the version, or an MCP `approve_proposal` call with the host's words; all run the same command. The job:

1. Revalidates the reservation: the request is still booking and unexpired, the agreement and approval name the latest version, the host is active, and the interval is still feasible with fresh Calendar reads and the host's other dispatching and confirmed bookings counted as busy.
2. Freezes the event payload and marks the booking `dispatching` before any network call.
3. Inserts the event with the host's own Google grant in the confirmed booking destination, under an ID derived from the booking ID, with a Google Meet link for online meetings.
4. Confirms the booking (the request becomes `booked`), or fails it definitively, or, when the outcome is unknown, retries as a reconciliation.

A dispatching booking is only reconciled: the job reads the event by its fixed ID and re-inserts the same frozen payload under that ID if Google has none, up to 8 attempts, after which the request shows **Booking in progress** with **Check booking status**. If the booking is still unconfirmed after 15 minutes, the requester gets one "still in progress" email. Google sends its own invitation, and both parties receive a confirmation email built from the confirmed event; linked chats get a notice through the `imessage_notice` and `imessage_send` jobs (the host hears about a request only once the guest has picked a time). The receipt at `/booking/[bookingId]` shows the same details. Delivery failure is tracked separately and never creates another event. The service sends no reminders; the event keeps the calendar's default reminders. Rescheduling and cancellation after booking happen in the calendar, outside the product.

A lost booking link is resent only to a confirmed contact address; status emails no longer carry the link. The link is stored as a hash and a sealed copy and lasts at most 30 days. A closed request keeps read-only access to its status and receipt and can continue as a revised request.

#### 2.2.6. Implementation decisions and security

| Concern | Design |
|---|---|
| Concurrency | Commands lock the request row, then the per-host advisory lock, then the booking row; they recheck authority and the expected revision inside the transaction. No transaction is held during provider calls. |
| Idempotency | `command_outcomes` stores each actor and retry key with an input hash; jobs deduplicate by kind and key; chat receipts deduplicate replayed events and button taps; the Google event ID is fixed before dispatch. |
| Availability caching | Calendar reads are never reused as booking authority; route estimates are reused for 24 hours during evaluation and refetched at booking when older than an hour. |
| Authorization | Hosts by verified Supabase session and host standing; requesters by the booking link; agent clients by Ed25519 JWT access tokens bound to one MCP resource with scoped, revocable grants; chat senders by a confirmed binding, with Photon webhooks signed and Telegram webhooks carrying a secret header. OAuth consent is distinct from Google consent and from host approval. The Google scope `calendar.events.freebusy` was dropped as unused. |
| Data access | Domain code reaches Postgres through the Supabase pooler with postgres.js as the `app` schema owner; RLS with no policies blocks direct client access. Host and requester projections are built on the server. |
| Secrets and privacy | Provider refresh tokens are sealed with AES-256-GCM (`TOKEN_ENCRYPTION_KEY`); booking links and link codes are stored hashed and sealed; chat senders are stored as keyed hashes with a sealed conversation ID. Credentials in conversation input are redacted before persistence. Requester calendar events are read only inside the travel check and never stored or shown. Calendar analysis evidence is deleted after 24 hours. |
| Retention and deletion | A retention job deletes closed requests 90 days after closure and operational records after 30 or 90 days; `pg_cron` history is pruned after 7 days; `delete-host` and `delete-request` serve deletion requests, leaving a suspended, nameless host row. |
| Model limits | Every model call passes `limitModel`: inputs over 128 KiB are rejected, output is capped at 4,096 tokens (2,048 for ranking), and USD 0.60 is reserved durably per attempt and settled to actual cost. An unconfirmed request without Google is capped at USD 3 per 24 hours within a USD 50 pool; OCR is limited to 5 attempts per request. |
| Abuse limits | At most 3 new host accounts per source and 100 service-wide per 24 hours; request creation limits per source and service-wide; at most 2 handle changes per 30 days; 10 evaluations per request per hour; Photon's shared line takes at most 10 registered users; operator suspension and bounded diagnostics. |
| Environments | Jobs record their producer environment and the worker runs only in production. Preview and staging deployments send no messages, and local runs send only to loopback stand-ins. |
| Accessible web UI | Responsive layouts for phone and desktop in one design system, keyboard access, labeled controls and status that does not rely on color; one open card at a time; English and Korean copy. |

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
- **Problem and choice:** The same mutation (for example `request.approve`) can arrive from the web, an eve tool acting on the host's words, a chat button, MCP or the CLI, and any of them may retry. Each operation is a `CommandDefinition` object with a name, an input schema and a `run` function; one runner applies the shared steps in order: reject actor claims, authenticate, check configuration, validate, then in one transaction take the retry-key lock, replay or reject a used key, run the command and save the outcome.
- **Benefit:** Authorization, validation and idempotency are written once, so a new interface (such as the Telegram channel added in Iteration 3) cannot skip them, and an exact retry returns the recorded result instead of acting twice.
- **Roles:** `CommandDefinition` is the command; `runCommand` is the invoker; `CommandDependencies.authenticate` supplies the actor; `app.command_outcomes` stores outcomes; routes, tools and chat receivers are clients.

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

- **Implementation:** `lib/server/jobs.ts` (`publishJob`), `lib/server/job-handlers.ts` (`JOB_HANDLERS`, `JOB_BATCH_LIMITS`), `lib/server/job-worker.ts` (`runWorkerBatch`).
- **Problem and choice:** Booking, evaluation, calendar analysis, email and chat messages must happen after a domain change commits, survive restarts and run at most once in effect. A command inserts a row into `app.jobs` inside its own transaction; the worker route, woken by a `pg_net` trigger and a once-a-minute `pg_cron` sweep, claims due jobs with a lease and fence and dispatches each by kind through a registry of handlers, with a per-kind batch limit (for example 3 bookings and 4 evaluations per batch).
- **Benefit:** A rolled-back change publishes nothing, a lost wake-up only delays work, and adding a job kind means registering one handler: the iMessage, WhatsApp and Telegram channels added five kinds (`imessage_notice`, `imessage_receipt`, `imessage_send`, `telegram_buttons`, `telegram_typing`) without changing the worker.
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
  [IMESSAGE_NOTICE_JOB]: createImessageNoticeHandler(),
  [IMESSAGE_RECEIPT_JOB]: createImessageReceiptHandler(),
  [IMESSAGE_SEND_JOB]: createImessageSendHandler(),
  [LINK_RESEND_JOB]: createLinkResendHandler(),
  [REQUEST_EXPIRY_JOB]: createRequestExpiryHandler(),
  [TELEGRAM_BUTTONS_JOB]: createTelegramButtonsHandler(),
  [TELEGRAM_TYPING_JOB]: createTelegramTypingHandler(),
};
```
