# Design Documentation

**Version:** 5.0

**Last updated on:** 2026-12-04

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
    - [Design follow-ups from the testing baseline](#227-design-follow-ups-from-the-testing-baseline)
  - [2.3. Design patterns](#23-design-patterns)

## 1. Document revision history

| Version | Date | Key changes |
|---|---|---|
| 1.0 | 2026-10-09 | Initial Version |
| 2.0 | 2026-10-23 | Aligned with the implemented system on `main`: Find Me a Time naming, Google-only calendars, account-free requesters, email/MCP/CLI channels, the real modules, tables and patterns; removed the manual calendar, member preferences, voice input, private notes, reminders and the Expo prototype |
| 3.0 | 2026-11-06 | Iteration 3 on `main`: host iMessage, WhatsApp and Telegram channels and guest updates in iMessage and WhatsApp; host decisions in words in linked chats and through host agents (replacing "approval is always a click in `/app`"); the guest start page, revised requests and calendar recheck at agreement; timetable OCR, settings panel and same-day trip ranking; the serif-spread design system; refreshed diagrams, modules, tools, tables (59), job handlers (14) and phase status |
| 3.1 | 2026-11-10 | Host onboarding in iMessage and WhatsApp (`host-onboarding-in-chat`, issue #166, in progress): main flow, setup tools and the settings decision rule describe the default calendar, the two questions, the slot image and saving on the host's yes |
| 4.0 | 2026-11-20 | Aligned with the revised user stories and the testing baseline (draft PR #249): host setup and conversation in the linked messenger, the host web as a calendar dashboard with Requests, Settings and Connected apps; calendar note review and the weekly note list; cancelling and rescheduling a booked meeting; self-service account deletion; one account as host and guest through the account MCP connection; request state `cancelled`; refreshed modules, tools, tables (61) and job handlers (21); a new section 2.2.7 maps the rows the baseline marks as differing from code or not supported to the modules that own them |
| 5.0 | 2026-12-04 | Iteration 5 on `main` (`23b3836b`, 2026-11-21 to 2026-12-03): no host chat on the web; one account assistant session per host across the linked messenger, with requests addressed by reference and private context in `host_assistant_context`; SMS through an Android gateway phone (SMS Gate) and KakaoTalk through Mac and Android relays, with KakaoTalk group rooms; group meetings through a shared `/g/{token}` link; several candidate times per proposal, schedule views and images, host notes for Thyme, calendar disconnect and guest STOP; PostHog analytics, selectable model providers and Geist Sans; Telegram dropped from the product (product owner, 2026-12-04), leaving iMessage, SMS and KakaoTalk as the host and guest channels (WhatsApp built but hidden), with its code on `main` marked as pending removal; refreshed diagrams, modules, tools, tables (76) and job handlers (30); section 2.2.7 marks which follow-ups were addressed |

## 2. System design

### 2.1. System architecture

#### 2.1.1. Overall architecture

Find Me a Time coordinates one host and one external requester per meeting, and, since Iteration 5, one host with a group of participants. Hosts sign in with Google and link one private messenger, where Thyme runs setup and everyday conversation: settings, approval summaries, decisions, changes, cancellations, schedule questions and group meetings in words. The link screens offer iMessage first on Apple devices and SMS first on other devices (behind an explicit SMS consent box, while the gateway phone is healthy), with **Use KakaoTalk instead** beside the default where KakaoTalk is configured; WhatsApp is built but hidden unless `WHATSAPP_OFFERED` is set. Telegram was dropped from the product on 2026-12-04; its code is still on `main` until a follow-up removes it. All of a host's messenger conversation is one **account assistant** session: received requests, sent requests, setup, settings and the schedule are addressed by reference inside it, never by switching sessions. The web workspace `/app` has no host chat any more; it is a calendar **Dashboard** (bookings, Google events, requests to decide and sent requests), **Requests**, **Settings** and **Connected apps**, with header icons in place of the old menu. Guests never create an account and reach the host through the public page `/{handle}` (or `/agent/{handle}` for agent-shared links), email replies, or their own personal agent, and may get updates in iMessage or SMS (WhatsApp where it is offered). One host account can also request meetings with other hosts as a guest, on the web, from the linked messenger or through the same MCP connection. Group meetings start from the host's messenger, or from a KakaoTalk group room that calls the account, and collect answers through one shared link `/g/{token}`. A single eve agent, the assistant **Thyme**, runs the conversations. Every channel calls the same server-side commands, which check identity, resource access and the expected revision before they change state. Supabase provides Google sign-in and PostgreSQL; durable jobs in the database perform calendar analysis, note review write-back, feasibility evaluation, booking and cancellation, group closing, KakaoTalk room work, account deletion, email and chat delivery. A model may carry out a decision only when the person clearly made it, on exactly the current version, through the same command and guards; an OAuth grant or a model's own judgment never stands in for a person's agreement or the host's approval.

The web and agent services are composed into one Vercel deployment by the root `vercel.ts` (`withEve`), in region `cle1` beside the shared Supabase project, serving `findmeatime.com` and `release.findmeatime.com`. `vercel.ts` routes `/agentmail/*`, `/photon/*`, `/sms/*` and `/kakaotalk/*` (and `/telegram/*`, for the Telegram channel, dropped 2026-12-04; code removal pending) to the eve service and everything else to the web service.

```mermaid
flowchart TD
    B["Browser: /, /app, /{handle}, /booking/[bookingId], /g/{token}"] --> W
    PA["Personal agents: MCP clients and the fmat CLI"] -->|"OAuth, /mcp and /{handle}/mcp"| W
    EM["Requester email via AgentMail"] -->|"signed webhook /agentmail/*"| E
    IM["iMessage and WhatsApp Business via Photon Spectrum"] -->|"signed webhook /photon/webhook"| E
    SM["SMS via SMS Gate on an Android gateway phone"] -->|"HMAC webhook /sms/webhook"| E
    KT["KakaoTalk 1:1 and group rooms via the Mac or Android relay"] -->|"signed webhook, outbox claim, heartbeat /kakaotalk/*"| E
    W["Web service: Next.js, apps/web"] -->|"application-owned sessions"| E["Agent service: eve, agent/"]
    W --> AU["Supabase Auth: Google sign-in"]
    W --> D["Domain modules: lib/server"]
    E -->|"audience tools"| D
    D <--> DB[("Supabase Postgres, private app schema")]
    DB -->|"pg_net wake-up, pg_cron sweep"| J["Job worker: /api/internal/jobs"]
    J --> D
    D <--> P["Google Calendar, Google Routes, Cloudflare Email, AgentMail, Photon, SMS Gate cloud API"]
    E --> O["Model: OpenAI gpt-5.6-terra by default; Anthropic or OpenRouter selectable"]
    D --> O
    W --> PH["PostHog: product analytics"]
    D --> PH
```

Implementation status by phase (from the [acceptance record](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/technical_specification/07_acceptance_record.md), [implementation plan](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/technical_specification/06_implementation_plan.md), [decision log](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/technical_specification/08_decision_log.md) and [provider setup](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/technical_specification/03_provider_setup.md); changes from `openspec/changes/` on `main` at `23b3836b`, 2026-12-03). On 2026-11-24 (#440) the phase changes and the other changes whose implementation had merged were archived; an archived change is complete and its deltas are in the main specs. A change still under `openspec/changes/` is in progress, even where most of its code is on `main`.

| Phase | Change | Status |
|---|---|---|
| 1–2 | `application-foundation`, `host-onboarding` | Deployed; archived 2026-11-24 |
| 3 | `requester-intake-and-feasibility` (archived 2026-11-02) | Released; acceptance evidence pending |
| 4 | `host-review-and-booking` | Released and checked on production; archived 2026-11-24 |
| 5 | `agent-access` (MCP, OAuth, CLI) | Built; local evidence only, named-client checks pending; archived 2026-11-24 |
| 6 | `host-imessage-channel` | Deployed; production iMessage number on Photon's shared line since 2026-11-04; controlled-iPhone evidence pending; archived 2026-11-24 |
| 7 | `requester-email-channel` | Built; local evidence only, AgentMail inbox blocked by the three-inbox limit; archived 2026-11-24 |
| 8 | `operations-and-release` | Production latency measured 2026-10-23; other evidence local; archived 2026-11-24 |
| 9 | `host-whatsapp-channel` | Deployed 2026-11-04; hidden on the link screens; templates not registered, no Android run; archived 2026-11-24 |
| 10 | `host-telegram-channel` | Deployed: production token, webhook and migrations set on 2026-11-14; archived 2026-11-24; channel dropped from the product 2026-12-04, code removal pending |
| Iteration 4 (archived) | `host-calendar-dashboard`, `host-request-tutorial`, `request-dashboard`, `self-service-account-deletion`, `host-as-guest-session`, `account-requester-mcp`, `guest-time-place-pairs`, `guest-travel-default`, `nearest-open-times`, `guest-telegram-link` (Telegram since dropped) | Complete |
| Iteration 4 (in progress) | `host-onboarding-in-chat`, `message-first-web-onboarding`, `calendar-note-review`, `post-booking-changes`, `request-page-accordion`, `guest-waiting-decision`, `agent-led-flows` | Built on `main`; tasks still open |
| Iteration 5 (archived) | Host web and messenger: `remove-host-web-chat` (#391), `host-schedule-views` (#403), `messenger-schedule-image` (#444), `calendar-views` (#430), `host-dashboard-booking-details`, `host-web-ui-fixes`, `decline-with-unavailable-dates`, `host-preference-notes`, `setup-chat-guidance`, `default-meeting-60`, `host-assistant-story-fixes`, `dashboard-booking-link-and-agent-alias`, `keep-dashboard-day-visible`, `sitewide-sticky-header` | Complete |
| Iteration 5 (archived) | Guest: `apply-stated-details`, `multiple-candidate-times`, `spread-offered-times`, `feasibility-in-person-and-preferences`, `place-settles-in-person`, `guest-web-chat-booked`, `guest-email-and-agree-notices`, `guest-assistant-story-fixes`, `guest-receipt-and-host-suggestion`, `cancel-request-changes`, `english-request-email-template` | Complete |
| Iteration 5 (archived) | One account: `host-as-guest-messenger`, `account-request-identity`, `requester-mcp-agreement`, `guest-account-history`, `host-as-guest-calendars-in-words`, `account-assistant-session` (archived 2026-11-30) | Complete |
| Iteration 5 (archived) | `group-scheduling` (#504, archived 2026-11-29), `channel-usage-report`, `geist-sans-typography`, `balance-site-typography`, `cat-brand-wordmark` | Complete |
| Iteration 5 (in progress) | `sms-channel` (#567, #572, #577, #579, #585, #588) | Built on `main`; gateway phone set up 2026-11-30; plan limits, a teammate's review and the real-phone checks after the Production variables are set are pending |
| Iteration 5 (in progress) | `host-kakaotalk-channel` (#501), `host-kakaotalk-mac-relay`, `kakaotalk-group-conversations`, `group-chat-scheduling` (#532 to #632), `group-scheduling-follow-ups` | Merged; the Mac relay is the active production relay since 2026-11-29 and room meetings were switched on in Production on 2026-11-30; real-device pass, Mac relay redeployment and teammate review pending |
| Iteration 5 (in progress) | `host-messenger-exceptions` (#447), `messenger-calendar-disconnect-and-guest-stop` (#451), `host-decisions-in-one-message` (#439), `link-on-code` (#421), `imessage-onboarding-calendar-consent` (#436, #457), `mcp-ux` (#450), `offer-three-times` (#528), `guest-agreement-email` (#454), `email-refusal-details` (#437), `web-analytics` (#479), `thyme-mood-cats` (#510), `messenger-notice-readability`, `onboarding-message-readability`, `landing-setup-guidance` | Implementation merged; tasks or acceptance still open |

Smaller changes from Iteration 3 remain open as records: `guest-flow-completion`, `channel-actions-in-words` and `host-schedule-image` with tasks open, and `host-settings-dashboard` and `onboarding-qa` with no task ticked; `agent-decisions-in-words`, `agreement-calendar-recheck`, `imessage-number-registration`, `guest-whatsapp-link` and `same-day-trips` were archived on 2026-11-23 and 2026-11-24. Every push to `main` runs the **Deploy production** workflow, which applies migrations to the shared Supabase project with `supabase db push --remote` (Supabase CLI 3.2.0 since #418) and then deploys Vercel; the release project is migrated by hand (`deploy-release.yml`).

The expected behavior of every story, interface and step is defined in the [testing baseline](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/technical_specification/12_testing_baseline.md) (merged in #249 on 2026-11-23), with the module tests in the [module test map](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/technical_specification/15_module_test_map.md) and the manual checks in the [QA sheet](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/technical_specification/16_qa_sheet.md). Section 2.2.7 records which of the gaps it listed have since been closed.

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
      host-workspace.tsx, workspace-menu.tsx
      /app cards, no host chat
    }
    class SetupCards {
      setup/setup-cards.tsx, share-links-card.tsx
      share links, sample request offer
    }
    class HostRequests {
      host/host-requests.tsx
      received and sent requests in /app
    }
    class HostRequestCards {
      host/host-request-cards.tsx
      ProposalReviewCard, SuggestionCard, BookingCard
    }
    class HostDecisionCalendar {
      host/host-decision-calendar.tsx
      host's week beside the decision card
    }
    class SentRequestConversation {
      host/sent-request-conversation.tsx
      closed sent request, read only
    }
    class ChannelCard {
      imessage/imessage-card.tsx, sms/sms-consent.tsx
      iMessage, SMS, KakaoTalk, WhatsApp linking
    }
    class HostSettingsDialog {
      host-settings-dialog.tsx
      hours, limit, place, notes, accept requests
    }
    class HostDashboard {
      host-dashboard.tsx, host-handle.tsx
      bookings, events, requests to decide, booking link
    }
    class WeekCalendar {
      calendar/week-calendar.tsx
      shared week grid
    }
    class NoteReview {
      notes/note-review-panel.tsx
      /app/notes
    }
    class ConnectedApps {
      connected-agents.tsx
      agents and messaging app
    }
    class DeleteAccount {
      delete-account-card.tsx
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
      requester/request-cards.tsx, candidate-calendar.tsx
      ReviewCard, CandidatesCard week grid, ProposalCard
    }
    class MeetingActions {
      guest/meeting-actions.tsx, booked-workspace.tsx
      Change meeting, Cancel meeting
    }
    class GroupPage {
      guest/room-meeting.tsx, room-grid.tsx
      /g/[token] answer with Google or by painting
    }
    class RoomClaim {
      room-claim/claim-body.tsx
      /g/claim/[token]
    }
    class Receipt {
      booking-receipt.tsx
    }
    class ChatUI {
      components/chat
      guest thread, Thyme avatar and cat
    }
    class ChatClients {
      lib/chat, lib/setup, lib/analytics
      guest client, host-requests, setup client, PostHog
    }
    Landing --> LinkStep
    LinkStep --> ChannelCard
    LinkStep --> HostWorkspace
    HostWorkspace --> HostDashboard
    HostDashboard --> WeekCalendar
    HostWorkspace --> NoteReview
    HostWorkspace --> ConnectedApps
    HostSettingsDialog --> DeleteAccount
    HostWorkspace --> SetupCards
    HostWorkspace --> HostRequests
    HostWorkspace --> ChannelCard
    HostWorkspace --> HostSettingsDialog
    HostRequests --> HostRequestCards
    HostRequests --> HostDecisionCalendar
    HostDecisionCalendar --> WeekCalendar
    HostRequests --> SentRequestConversation
    HostRequests --> Receipt
    GuestStart --> GuestWorkspace
    GuestWorkspace --> GuestConversation
    GuestWorkspace --> RequestCards
    GuestWorkspace --> MeetingActions
    GuestWorkspace --> Receipt
    RequestCards --> WeekCalendar
    GroupPage --> GuestWorkspace
    RoomClaim --> GroupPage
    GuestConversation --> ChatUI
    HostWorkspace --> ChatClients
    GuestWorkspace --> ChatClients
```

The boxes are React components and TypeScript modules under `apps/web/app/_components/` and `apps/web/lib/`, not JavaScript classes. `app/page.tsx` renders the landing, which starts sign-in or a channel flow (`/?flow=imessage`, `/?flow=sms`). `app/app/page.tsx` renders the sign-in card, then `LinkStep` for a host whose setup is incomplete (**Connect a messaging app**; setup continues in the messenger), then the workspace. Since #391 (`remove-host-web-chat`) the host web has no conversation at all: no composer, history, streamed reply or **Restart Thyme**, and the web app mounts no `/api/chat` route (`useHostDiscussion` was deleted). A ready host sees the header icons (Dashboard or Requests, Settings, sign out), the `HostDashboard` (a week grid shared with the request views, with Find Me a Time bookings, Google events from the chosen calendars, received requests to decide in a dashed amber treatment, sent requests, and the booking link with handle editing), **Requests** (`HostRequests`: received requests with the decision card and the host's own week beside it, and sent requests, whose closed ones expand to a read-only `SentRequestConversation`), the settings dialog (`HostSettingsDialog`, with **Notes for Thyme** and `DeleteAccount`) and **Connected apps** (agents, the linked messenger and, for KakaoTalk, the claimed room identity). `SetupCards` shows a ready host's share links and the sample request offer as cards. `app/app/notes/page.tsx` renders `NoteReview`, the page the messenger links to for note-like calendar entries. The `ChannelCard` links iMessage, SMS (only behind `SmsConsent`, an unticked consent box with the consent text version sent to the server), KakaoTalk and, where offered, WhatsApp; its Telegram option (dropped 2026-12-04; code removal pending) is still in the code.

`app/[handle]/page.tsx` (and `app/agent/[handle]/page.tsx` for agent-shared links) renders `GuestStart`: **Start with your AI agent** shows a prompt to paste into the guest's own agent, and **Continue with web** shows two fixed messages and the identity card without running the model; a signed-in account gets **Continue as {name}** first. **Continue with Google** or **Continue without Google** runs `request.start`, and the guest continues at `app/booking/[bookingId]/page.tsx`, which renders `GuestWorkspace` (the conversation stays open on a booked request until the meeting starts). The **Choose a time** card is a week grid showing three offered times at once, of which the guest may tick up to three to offer the host; once the request is sent, **Change meeting** and **Cancel meeting** tabs sit above the composer (`MeetingActions`). A group meeting's link `app/g/[token]/page.tsx` starts a participant request; a meeting from a KakaoTalk room renders `RoomMeeting`, where a member answers with Google Calendar in two taps or paints the times they cannot make on `RoomGrid` without an account, and `app/g/claim/[token]` lets a host claim a room meeting started by a caller the service did not recognize. Every card sits inside one thread, with at most one open; answered cards fold into the guest's reply with **Change**. Since #513 the site uses Geist Sans throughout (Geist Mono for code) in place of the serif display faces, with a sticky white header and the Thyme cat beside a bolder wordmark; fixed copy is English only, while Thyme replies in the language the person writes in. `analytics.tsx` loads PostHog in Vercel production only, with addresses redacted (`/booking/[redacted]`) and session replay masked. The client modules call the web routes with a retry key and the expected revision; the browser renders only the audience projection the server returns and never decides eligibility, agreement, approval or a booking outcome.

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
    class AccountAssistant {
      account-assistant-tools, host-assistant-context,
      host-conversation-bindings, account-requests, host-schedule
    }
    class Requests {
      request-start, request-reviews, request-proposals,
      request-lifecycle, revised-requests, request-changes
    }
    class GroupMeetings {
      group-meetings, group-participants, group-options,
      group-close, group-room-answers
    }
    class Feasibility {
      evaluation, feasibility, time-rules
    }
    class Booking {
      bookings, calendar-events,
      booking-cancellation
    }
    class Notes {
      note-review, note-classifier,
      note-weekly-check, onboarding-note-step
    }
    class Account {
      account-deletion, account-requests-close, host-dashboard,
      host-notes, host-calendar-disconnect, guest-account
    }
    class MessagingChannels {
      photon, whatsapp, sms*, imessage-*,
      channel-*, link-code, requester-imessage-*
    }
    class KakaoTalk {
      kakaotalk-receiver, kakaotalk-outbox, kakaotalk-identities,
      kakaotalk-groups, kakaotalk-room-*
    }
    class Jobs {
      jobs, job-worker, job-handlers
    }
    class Delivery {
      email-delivery, booking-emails, agentmail
    }
    class Operations {
      operator*, diagnostics*, unlinked-texts-admin,
      recovery-operations, data-deletion
    }
    class ProviderAdapters {
      google-calendar, routes-client, cloudflare-email,
      agentmail, photon, sms-gate
    }
    class ModelAndAnalytics {
      model-choice, openrouter-model, model-limits,
      product-analytics
    }
    class Database {
      database.ts, postgres.js, app schema
    }
    Routes --> Identity
    EveAgent --> Identity
    EveAgent --> MessagingChannels
    EveAgent --> AccountAssistant
    Routes --> CommandPipeline
    EveAgent --> CommandPipeline
    MessagingChannels --> CommandPipeline
    KakaoTalk --> MessagingChannels
    KakaoTalk --> GroupMeetings
    AccountAssistant --> CommandPipeline
    CommandPipeline --> Setup
    CommandPipeline --> Requests
    CommandPipeline --> GroupMeetings
    CommandPipeline --> Booking
    CommandPipeline --> Notes
    CommandPipeline --> Account
    Notes --> Jobs
    Account --> Jobs
    Requests --> Feasibility
    GroupMeetings --> Feasibility
    GroupMeetings --> Jobs
    Booking --> Jobs
    Feasibility --> Jobs
    Jobs --> Delivery
    Jobs --> MessagingChannels
    Jobs --> KakaoTalk
    Operations --> CommandPipeline
    Feasibility --> ProviderAdapters
    Booking --> ProviderAdapters
    Delivery --> ProviderAdapters
    MessagingChannels --> ProviderAdapters
    EveAgent --> ModelAndAnalytics
    CommandPipeline --> ModelAndAnalytics
    CommandPipeline --> Database
```

The boxes group modules in `lib/server/` (a flat directory) and their entry points; they are not JavaScript classes. Web routes, MCP tools, eve tools and chat receivers are thin adapters: they resolve the actor from verified credentials (a session, a booking link, a group link or edit token, an agent token, a linked chat binding, or a signed relay or gateway request) and call the same commands. The account assistant's tools reuse the MCP domain operations, addressed by request reference. Host eligibility is one shared guard (active account for hosting operations, completed setup and accepting requests for a public booking profile). Calendar and Routes data never reach the model directly: domain code reads them and passes evaluated candidates. `local-windows.ts` was removed: `time-rules.ts` is now the one place that turns the local dates, weekdays and clock times a request states (`TimeRule`) into instants, so the model states what the guest said and never counts dates (commit `1b78d915`).

| Component | Module | Responsibility |
|---|---|---|
| Web UI | `apps/web/` | Landing `/`, host `/app`, public `/{handle}` and `/agent/{handle}`, protected `/booking/[bookingId]`, group links `/g/{token}` and `/g/claim/{token}`, consent pages under `/connect` (including `/connect/link/{token}`), `/privacy` and `/terms-of-service` (with the SMS clauses), public `/SKILL.md`, `/{handle}/SKILL.md` and `/llms.txt` |
| Identity | `lib/server/supabase-auth.ts`, `eve-auth.ts`, `host-eligibility.ts`, `booking-links.ts`, `agent-authorize.ts`, `agent-tokens.ts` | Verify the Supabase session, the booking link or the agent access token, then check host standing, request scope and grant scope |
| Conversation | `agent/`, `lib/server/conversations.ts`, `guest-conversations.ts`, `guest-thread.ts`, `model-limits.ts`, `model-choice.ts`, `openrouter-model.ts`, `thyme-cat-turns.ts` | One eve agent with the account assistant, requester and KakaoTalk group audiences; the application owns session creation and message acceptance; every model call passes the limit wrapper; the model is chosen per environment (`FMAT_ASSISTANT_MODEL`, `FMAT_RANKING_MODEL`) |
| Commands | `lib/server/commands.ts` | Authenticate, validate, take the retry-key lock, replay or reject a used key, run the command and save its outcome in one transaction |
| Setup | `lib/server/setup.ts`, `setup-commands.ts`, `setup-channel-tools.ts`, `calendar-roles.ts`, `analysis.ts`, `handles.ts`, `host-schedule-image*.ts`, `host-intake.ts`, `host-intake-tools.ts`, `host-notes.ts` | Draft and confirmed settings with four named chat steps (`lib/contracts/setup-progress.ts`), calendar roles, calendar analysis suggestions, timetable OCR, handles, pausing and resuming requests, notes for Thyme |
| Requests and feasibility | `lib/server/request-*.ts`, `revised-requests.ts`, `evaluation.ts`, `feasibility.ts`, `time-rules.ts`, `requester-busy.ts`, `place-lookup.ts`, `shared-changes.ts`, `request-exceptions.ts`, `host-review-tools.ts` | Intake with stated details applied at once, reviews, proposal versions of one to three times, agreement with calendar recheck, revised requests, cancelling a pending change, exceptions, deterministic evaluation and host decisions in words |
| Booking | `lib/server/bookings.ts`, `calendar-events.ts`, `booking-cancellation.ts` | Approval, reservation, revalidation, event creation and reconciliation; cancelling a booked meeting and changing it while it stays booked |
| Calendar notes | `lib/server/note-review.ts`, `note-classifier*.ts`, `note-decisions.ts`, `note-answers.ts`, `note-weekly-check.ts`, `note-weekly-store.ts`, `onboarding-note-step.ts` | Find note-like entries, the `/app/notes` review, the Monday list in the messenger, and marking chosen entries free in Google Calendar |
| Accounts and dashboard | `lib/server/account-deletion.ts`, `account-requests-close.ts`, `account-emails.ts`, `host-dashboard.ts`, `host-schedule.ts`, `schedule-image.ts`, `host-tutorial.ts`, `guest-account*.ts`, `requester-host-profiles.ts`, `host-sent-requests.ts`, `host-calendar-disconnect.ts` | Self-service deletion after 7 days (closing the account's sent requests), the dashboard's merged sources and the schedule read and image, the sample-request tutorial, one account acting as a guest, and disconnecting Google Calendar |
| Account assistant | `lib/server/account-assistant-tools.ts`, `account-replies.ts`, `account-requests.ts`, `host-assistant-context.ts`, `host-conversation-bindings.ts`, `agent/memory/account.ts`, `agent/lib/account-tools.ts` | One host-account session across the linked messenger: requests by reference, several decisions in one call (`decide_requests`), sent-request tools, and private context (pending question, deferred items, remembered phrases) |
| Group meetings | `lib/server/group-meetings.ts`, `group-participants.ts`, `group-options.ts`, `group-close.ts`, `group-host-tools.ts`, `group-account-join.ts`, `group-room-answers.ts`, `group-calendar-file.ts` | A group link from the host's chat, participant requests hidden from host views, unavailable times confirmed per participant, options after close, and one event with every participant |
| Messaging channels | `lib/server/photon.ts`, `photon-receiver.ts`, `whatsapp.ts`, `sms.ts`, `sms-gate.ts`, `sms-receiver.ts`, `sms-keywords.ts`, `imessage-*.ts`, `link-code.ts`, `link-text-seal.ts`, `channel-selection.ts`, `channel-texts.ts`, `channel-language.ts`, `requester-imessage-*.ts`, `messaging.ts`; Telegram (dropped 2026-12-04; code removal pending): `telegram.ts`, `telegram-receiver.ts`, `telegram-jobs.ts` | Linking on code arrival, receipts and routing for iMessage, WhatsApp and SMS, exact commands and SMS keywords, notices and sends with window, cap and outcome tracking, guest update bindings |
| KakaoTalk | `lib/server/kakaotalk.ts`, `kakaotalk-receiver.ts`, `kakaotalk-outbox.ts`, `kakaotalk-identities.ts`, `kakaotalk-groups.ts`, `kakaotalk-room-*.ts`; `apps/kakaotalk-relay/`, `apps/kakaotalk-mac-relay/` | Signed relay routes, an outbox the relay claims, user-ID hashes mapped to hosts, group conversations, and room meetings with fixed room commands |
| Jobs and delivery | `lib/server/jobs.ts`, `job-worker.ts`, `job-handlers.ts`, `email-delivery.ts`, `agentmail*.ts`, `email-*.ts` | Durable jobs, transactional email through Cloudflare, requester email threads and status notices through AgentMail |
| Agent access | `lib/server/agent-mcp.ts`, `agent-host-tools.ts`, `agent-requester-tools.ts`, `agent-account-requester-tools.ts`, `agent-oauth-routes.ts`, `cli/` | MCP server, OAuth authorization server and the `fmat` CLI |
| Operations and analytics | `lib/server/operator*.ts`, `diagnostics*.ts`, `unlinked-texts-admin.ts`, `recovery-operations.ts`, `data-deletion.ts`, `product-analytics.ts`, `agent/hooks/analytics.ts` | Suspension, diagnostics (including the counts-only channel usage report and sealed unlinked texts), job and booking recovery, deletion on request; server-side PostHog events without personal data |
| Data | `lib/server/database.ts`, `supabase/schemas/`, `supabase/migrations/` | postgres.js access to the private `app` schema; the desired schema and the reviewed migration chain |

#### 2.1.4. External libraries and services

Versions are from the root `package.json` on `main`.

| Dependency | Use | Status |
|---|---|---|
| Next.js 16.4.6, React 19.2.8, TypeScript 7.0.2 | Web service in `apps/web/` | In use |
| eve 0.80.1 and AI SDK (`ai`) 7.0.143; `just-bash` 3.6.1 | Conversation runtime, tools, channels and the account memory provider in `agent/`; model wrapper middleware; `just-bash` is the pure-JavaScript sandbox eve requires, unused by domain tools | In use |
| OpenAI `gpt-5.6-terra` | Default for conversations and candidate ranking through eve's bundled OpenAI provider (no AI Gateway); timetable and calendar-screenshot OCR through the Responses API, off unless `CALENDAR_OCR_ENABLED`. A model comparison (#375, #569) kept it | In use |
| Anthropic (direct) and OpenRouter (`@openrouter/ai-sdk-provider` 3.1.0) | Alternative models chosen per environment with `FMAT_ASSISTANT_MODEL` and `FMAT_RANKING_MODEL` (`provider/model`), for evals and the team's OpenRouter credits (#511) | Available; unset in production |
| Supabase Auth with `@supabase/supabase-js` 2.118.0 and `@supabase/ssr` 0.12.7 | Google-only host sign-in and sessions | In use |
| Supabase PostgreSQL with `postgres` (postgres.js) 3.4.9 | All domain data in the private `app` schema; `pg_cron` and `pg_net` for job wake-ups | In use |
| Google Calendar API | Host and requester calendar reads, event creation with Google Meet; plain `fetch` clients | In use |
| Google Routes API | Travel-time estimates for both legs, cached for 24 hours | Built; live routing check pending |
| Cloudflare Email Service | Transactional email from `no-reply@findmeatime.com` (booking link, confirmation, booking notices) | In use |
| AgentMail | Requester email conversations and status notices in one product inbox | Built; inbox and production evidence pending |
| Photon Spectrum (`@spectrum-ts/core`, `@spectrum-ts/imessage`, `@spectrum-ts/whatsapp-business` 12.14.0; `@photon-ai/whatsapp-business` 0.3.2) | Host and guest iMessage on a shared Free-plan line (up to 10 registered users); host and guest WhatsApp Business | In use; no controlled-device evidence, WhatsApp templates not registered |
| Telegram Bot API (`@findmeatime_bot`) | Telegram (dropped 2026-12-04; code removal pending): host Telegram chat and guest Telegram updates over plain `fetch`; `@spectrum-ts/telegram` rejected because it needs a WebSocket | Used 2026-11-14 to 2026-12-04; dropped from the product, integration still on `main` until removed |
| SMS Gate (capcom6/android-sms-gateway, cloud mode) | Host and guest SMS through one Android phone with a Korean SIM; sends through the cloud API, events signed with HMAC-SHA256 to `/sms/webhook`; Photon's SMS was rejected because it reaches US numbers only after a 10DLC campaign | Built (`sms-channel` in progress); real-phone checks pending |
| KakaoTalk relays (`apps/kakaotalk-relay/` on Android, `apps/kakaotalk-mac-relay/` with a patched `kakaocli` on a Mac mini) | Host KakaoTalk 1:1 chats and group rooms for a product account, since KakaoTalk has no API for personal accounts; one active relay (`KAKAOTALK_ACTIVE_RELAY`) | Mac relay active in production since 2026-11-29 (`host-kakaotalk-*` changes in progress); Kakao's terms risk accepted |
| PostHog (`posthog-js` 1.447.6, `posthog-node` 5.64.0) | Product analytics, masked session replay and error tracking in Vercel production only, relayed through `/ingest`; replaced the Google Analytics tag of #343 | In use (`web-analytics` in progress) |
| Vercel | Hosting of the web and agent services (`findmeatime-release`, region `cle1`) | In use |
| Zod 4.6.7 | Input and output schemas for commands, routes and tools | In use |
| shadcn/ui (`radix-ui` 1.6.7, Tailwind CSS 4.3.3), `streamdown` 2.7.0, `lucide-react` 1.33.0, `uqr` 0.1.2 | UI components, streamed Markdown rendering, icons and link QR codes | In use |
| Vitest 5.0.5, Playwright 1.64.1, pgTAP, oxlint 1.88.0 | Unit, integration, browser and database tests; lint | In use |

Time zones and daylight-saving rules are handled with the built-in `Intl` API (`lib/contracts/timezone.ts`, `lib/server/time-rules.ts`); no Temporal polyfill is used. Google Analytics, added in #343, was removed in favor of PostHog (#479).

#### 2.1.5. Architectural decisions

| Decision | Reason |
|---|---|
| One command pipeline for web, eve tools, chat receivers, MCP and CLI | Every client sees the same request, proposal version and permissions, and a retried action returns the recorded outcome. |
| Decisions belong to people; a model may only carry out a decision a person clearly made | On the web, confirming settings, agreeing, approving and declining are buttons. In the linked messenger, the account assistant's `decide_requests` takes one or several approve, decline or cancel items, each naming a request reference, the proposal version and the expected revision, and runs the same domain command as the button or MCP tool with its own retry key, so one stale or ambiguous item does not block the others; it acts only for a turn from a verified linked-chat receipt and only on the host's own words. An untargeted "approve" decides only when exactly one request awaits approval (#593); a bare yes answers only the pending question recorded in the account's ledger, never a request decision (#631). Setup's `confirm_settings` and `confirm_note_items` need the slot image of that review or the current note list. On SMS a state-changing tool also needs the exact current reference in the text, and calendar disconnect, pausing intake and calendar roles are refused there. A host agent needs `host:decide` and passes the host's words as `hostInstruction`. Guests decide in words through `apply_request_review`, `choose_time`, `agree_to_proposal`, `change_agreement`, `withdraw_request`, `cancel_booking` (after one confirmation) and `change_booking`. In a KakaoTalk room, closing, cancelling and confirming a room meeting are fixed commands of its organizer, never model tools. Booking itself is never a tool. |
| Deterministic feasibility before AI ranking | Calendar conflicts, buffers and travel gaps cannot be waived by generated text; the model only reorders valid candidates. |
| Audience projections and per-audience tools | A requester session has no host tool registered, and every result is filtered on the server before serialization and model context. |
| One messaging layer for every chat app | iMessage, WhatsApp, SMS and KakaoTalk share receipts, bindings, outbox, notices and commands (`imessage_*` tables with a `channel` column); each platform keeps only its transport, sender format and limits (WhatsApp's 24-hour window, SMS consent, keywords and caps, KakaoTalk's pull outbox). A host links one channel at a time. The Telegram channel (dropped 2026-12-04; code removal pending) still sits on the same layer. |
| One account assistant session per host | Since `account-assistant-session` (archived 2026-11-30) the linked messenger is one canonical discussion for setup, received and sent requests, schedule and settings. Requests are addressed by reference instead of switching per-request sessions, so a notice never moves the conversation and the retired `selected_request_id` routing (dropped in #525) cannot point a decision at the wrong request. |
| Relays and gateways for messengers without a business API | KakaoTalk has no API for personal accounts and Korean SMS has no affordable API, so a team-owned Mac or Android device relays them. The service never calls the device: the relay posts signed events and claims queued messages, every route is signed over method, path, timestamp and a single-use nonce (KakaoTalk) or an HMAC with a timestamp (SMS), and a stale heartbeat stops the channel being offered. The user accepted the carrier and Kakao terms risk for this course project. |
| Group meetings reuse the one-to-one request | Each participant of a group link gets an ordinary participant request (`requests.group_meeting_id`) with its own booking link, grants and thread, hidden from every host view, so identity, Calendar consent, feasibility and booking keep one implementation; only the close (options over everyone's confirmed unavailable times) and the single event with all participants are group-specific. |
| Domain logic in TypeScript, not database RPCs | Shared by web routes, eve tools and receivers and unit-testable; Postgres functions are kept for narrow atomic operations such as job claiming. |
| Durable jobs in Postgres instead of a separate worker app | Jobs are published in the same transaction as the domain change, so a rolled-back change publishes nothing and a lost wake-up only delays work. |
| Google event ID fixed before dispatch | A timeout or restart is reconciled by reading the same event, and Google refuses a second insert with that ID. |
| Direct model providers with a durable per-attempt reservation | Model spend is bounded per attempt, principal and service regardless of eve retries; the reservation is settled to actual cost when usage is reported. OpenAI is the default; Anthropic and OpenRouter can be selected per environment without a code change, still without the AI Gateway because `limitModel` needs a provider model instance. |

### 2.2. Design details

#### 2.2.1. Main flow and APIs

A host signs in with Google (one consent for sign-in and Calendar), which creates an active host account. While setup is incomplete, `/app` shows only the link step, and the host links a messenger with a code sent from their own device; the code links the sender as soon as it arrives (`link-on-code`), and the page moves to **Linked** by itself. SMS asks for a ticked consent box first, and KakaoTalk links through the product's KakaoTalk account on the relay. A host can also start from the messenger (`/?flow=imessage`, `/?flow=sms`) and sign in second; an onboarding sign-in asks Google for the consent screen so Calendar access lasts. Setup in the chat has four named steps (Calendar, Meeting hours, Where you meet, Open times). After linking, the service saves the primary calendar as the default conflict and booking calendar, names up to three other calendars it would also check, and starts the analysis of the past and next four weeks (`calendar_analysis` job); the host changes calendars by name with `set_calendar_roles`. When the analysis settles, the service sends one hours question (from counted appointments, or a starter default labeled as such), and Thyme asks one place question (areas from up to five frequent event locations, quoted as data, plus meeting and travel mode). `draft_settings` records only stated values. `preview_next_week` first offers the `/app/notes` review when entries look like notes (only ticked entries are marked free in Google by the `calendar_note_writeback` job; nothing is deleted), then queues next week's open slots as one PNG (`onboarding_slot_image` job, rendered with `next/og`). `confirm_settings` saves only when the latest image sent is for the current review, and its result carries the booking link `findmeatime.com/{handle}`; the default meeting length is 60 minutes. A host agent does the same through `update_setup_field` and `confirm_setup`. Afterwards the host changes settings in the messenger (new image, then yes) or in the web **Settings** dialog, gives optional **Notes for Thyme** (free text the guest's assistant uses only to shape what it proposes, never as rules), pauses or resumes new requests (`set_request_intake`), disconnects Google Calendar (which pauses requests until setup is completed again), and asks about their schedule (`read_schedule`, or `send_schedule_image` for a picture of up to seven days). Every Monday the `weekly_note_*` jobs send a numbered list of note-like entries to free in words.

A guest on `/{handle}` chooses **Start with your AI agent** or **Continue with web**. On the web, identification (**Continue with Google** or **Continue without Google**, or **Continue as {name}** for a signed-in account) creates a hidden draft request, emails the booking link `/booking/[bookingId]`, and keeps the same conversation; an unconfirmed draft is deleted after 24 hours. The guest optionally connects Google Calendar; what they state in their own words (purpose, length, mode, place, times) applies at once, and the review card remains only for what Thyme inferred or what conflicts with the request. The times card shows three offered times spread across days, plus the nearest open times before and after when nothing fits; the guest ticks one to three of them (a new proposal version of up to three times, `MAX_PROPOSAL_TIMES`) and agrees; the host's calendar is read again before the agreement is recorded, the guest gets an agreement receipt email, and the host's messenger gets the approval summary. Before the host decides, the guest can reopen the agreement (`change_agreement`, also on MCP), cancel a pending change to restore the previous request, or withdraw. The host approves one of the offered times or declines in words, on the web decision card beside their own week, or through an agent; a decline may name up to 14 other dates that no longer work. A requested change is drafted, shared on the host's word, and needs the guest's agreement again; when every usable time is held by the weekly limit the host is told and can waive it for the request in words, and the host can put a question to the guest (`ask_guest`). Approval reserves a booking and a job creates the Google Calendar event. Until the meeting starts, either side can cancel it (`cancel_booking`, `booking_cancel` job) or change it with `change_booking`, which reopens the request while the booking stands; approving the new version updates the same event, and dropping or expiry keeps the original. A message after a decline, expiry or withdrawal creates a revised request (`requests.revised_from_request_id`, a chain of at most 10, with declined days in `details.excludedTimes`). A signed-in host on another host's page, a host who sends another host's link or `@handle` in their linked messenger (`start_request`), or a host agent with added request scopes on `/mcp`, creates a request as the account owner, identified by the account's name and Google address and with the account's conflict calendars counted by default (`use_host_calendars` changes that per request). A sent request's history is kept while the account exists, and deleting the account closes its open sent requests (`account_requests_close` job).

Group meetings (`group-scheduling`, archived 2026-11-29) start in the host's linked conversation: the host gives the purpose, length, a date range and the number of participants, and Thyme sends one shared link `findmeatime.com/g/{token}` (16 characters since #621). Each person who opens it gets their own participant request (hidden from the host's lists and counts), connects Google Calendar, answers one question (fixed commitments, usual place, travel mode) and confirms the times they cannot meet. When the group is full or the host closes it, the `group_close` job reads the host's calendars, finds options that fit the host and every done participant (with a place everyone's travel reaches, or online) and sends the first few to the host; naming one books a single event with every participant as an attendee. In a KakaoTalk group room (`group-chat-scheduling`, in progress, behind `KAKAOTALK_ROOM_MEETINGS`), any call to the account (`Thyme`) starts a room meeting (`kakaotalk_room_call` job) whose terms come from the calling message and the room's kept messages; the room gets the link, members answer with Google or by painting busy times without an account, and the organizer closes, cancels or confirms with fixed room commands (`<n>번으로 확정`, `Thyme 마감`, `Thyme 취소`). A caller the service recognizes as a host gets the meeting with their settings; otherwise the meeting has no host: its options come from the answers alone and choosing one writes no calendar event.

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
| `cancelled` | A booked meeting cancelled by either participant before it started; the booking row becomes `cancelled` and Google sends the cancellation |

A host's request for changes returns the request to `negotiating` with a new version; a conflict found at agreement or at booking also returns it to `negotiating`; a stale decision or a rejected write spends the approval and returns it to `awaiting_host_approval`. `change_booking` moves a `booked` request back to `negotiating` with its booking kept; approval of the new version returns it to `booked` with the event updated, and dropping the change, a decline or expiry (seven days, never past the meeting) restores `booked` unchanged.

A group participant's request uses the same states; while its group is collecting it does not expire, and the close gives the done participants the ordinary seven and thirty days. A group meeting has its own states in `app.group_meetings`: `collecting`, `closed` (options kept in `group_meeting_options`), `booking`, `booked` and `cancelled`.

Interfaces and the operations they call:

| Interface | Entry points | Operations |
|---|---|---|
| Host web | `/api/setup/*` (`state`, `commands`, `handle`, `schedule-image`), `/api/host/requests/*`, `/api/host/workspace-requests/*` (received and sent, with a sent request's read-only conversation), `/api/host/settings`, `/api/host/dashboard`, `/api/host/google-calendar`, `/api/host/account-deletion`, `/api/host/imessage*` (including `claimed-identity`), `/api/notes/*`, `/api/agent-grants/*` (Supabase session); no `/api/chat` since #391 | `setup.update_draft`, `setup.save_calendar_roles`, `setup.confirm_settings`, `setup.save_assistant_notes`, `setup.suggest_image_windows`, `host.set_intake`; note review decisions; `request.approve` (with the chosen time), `request.decline` (with unavailable dates), `booking.check`, `request.suggest_changes`, `request.share_changes`, `request.waive_weekly_limit`, `request.allow_host_trip`; calendar disconnect; `imessage.link.*`, `imessage.unlink`; agent grant revocation; account deletion |
| Requester web | `/api/requests/start`, `/api/requests/start-group`, `/api/requests/[bookingId]/*` (booking link), including `imessage`, `calendar-screenshot`, `intake`, `email-link`, `busy`, `group-review`, `room-answer`, `room-sign-out`; `/g/[token]/answer`, `/g/[token]/calendar`, `/g/claim/[token]/confirm` | `request.start`, `request.identify`, `request.update_details`, `request.evaluate`, `request.choose_candidate` (`candidateIds`, one to three), `request.agree`, `request.change_agreement`, `request.withdraw`, `request.imessage_link.*` (SMS behind consent), `request.host_profile.decide`, `calendar.select`, `calendar.disconnect`, `contact.resend_confirmation`, contact change after a bounce; group participation, painted room answers and room meeting claims |
| Chat receivers | `/photon/webhook` (iMessage, WhatsApp), `/sms/webhook`, `/kakaotalk/webhook`, `/kakaotalk/outbox/claim`, `/kakaotalk/outbox/{id}/result`, `/kakaotalk/heartbeat`; `/api/imessage/start`, `/imessage/continue`, `/connect/link/{token}`; `/telegram/webhook` (Telegram, dropped 2026-12-04; code removal pending) | Link codes read as people send them and bound on arrival, exact commands (`stop`, SMS keywords `STOP`/`HELP`/`START` and Korean equivalents, KakaoTalk room commands) before any model turn, then the account assistant, the guest conversation or the KakaoTalk group conversation; unlinked senders' texts kept 7 days sealed to an operator key |
| eve tools | `agent/tools/`, `agent/lib/account-tools.ts`, `agent/memory/account.ts` | Account assistant (linked messenger): `read_setup_state`, `draft_settings`, `set_calendar_roles`, `preview_next_week`, `confirm_settings`, `choose_note_items`, `confirm_note_items`, `save_assistant_notes`, `read_settings`, `change_settings`, `set_request_intake`, `disconnect_google_calendar`, `read_schedule`, `send_schedule_image`, `list_host_requests`, `read_request`, `evaluate_candidates`, `decide_requests`, `propose_shared_changes`, `share_changes`, `dismiss_changes`, `ask_guest`, `waive_weekly_limit`, `allow_host_trip`, `change_booking`, `finish_sample_tutorial`, `choose_request_tutorial`, `start_request` and the sent-request tools (`get_sent_request`, `draft_sent_request`, `apply_sent_review`, `find_sent_times`, `choose_sent_time`, `agree_to_sent_proposal`, `change_sent_agreement`, `withdraw_sent_request`, `cancel_sent_booking`, `change_sent_booking`, `check_sent_booking`, `use_sent_host_calendars`, `resend_sent_booking_link`), group tools (`create_group_meeting`, `group_meeting_progress`, `close_group_meeting`, `more_group_options`, `choose_group_option`, `join_group_meeting`) and `account__*` context tools; rare tools are deferred. Requester: `read_request`, `draft_request_review`, `apply_request_review`, `evaluate_candidates`, `choose_time`, `agree_to_proposal`, `change_agreement`, `withdraw_request`, `cancel_booking`, `change_booking`, `read_booking_status`, `resend_booking_link`, `use_host_calendars`, `record_group_answers`. KakaoTalk group: `start_group_meeting`, `group_meeting_status`, `group_meeting_link`. `switch_conversation` was removed |
| MCP | `/mcp` (account), `/{handle}/mcp` (requester of one ready host) | Host: `get_host_status`, `get_setup`, `update_setup_field`, `confirm_setup`, `set_request_intake`, `get_schedule`, `list_requests`, `get_request`, `evaluate_request`, `suggest_changes`, `share_changes`, `dismiss_changes`, `allow_host_trip`, `waive_weekly_limit`, `check_booking`, `approve_proposal`, `decline_request`, `cancel_booking`, `change_booking`, `start_chat_link`. Account as guest (added request scopes on the same server, identity and host calendars from the account): `get_host`, `create_request`, `list_sent_requests`, `get_sent_request`, `update_request_details`, `check_sent_booking`, `cancel_sent_booking`, `change_sent_booking`. Requester: `get_host`, `create_request`, `get_request`, `update_request_details`, `find_times`, `allow_trip`, `choose_time`, `agree_to_proposal`, `change_agreement`, `use_host_calendars`, `withdraw_request`, `cancel_booking`, `change_booking`, `check_booking`, `start_updates_link` |
| OAuth | `/.well-known/*`, `/connect/authorize`, `/connect/consent`, `/connect/code`, `/oauth/token`, `/oauth/register`, `/oauth/revoke` | Discovery, consent, PKCE code exchange, refresh, revocation; scopes `host:read`, `host:write`, `host:decide`, `request:read`, `request:write`, `request:decide` |
| CLI | `fmat` (`cli/`) | A thin client of the MCP endpoints with JSON output, e.g. `fmat call approve_proposal` |
| Operator | `npm run admin -- <command>` (`scripts/admin.ts`) | `show`, `suspend`, `restore`, `email-receiver` (list, register, disable), `diagnostics` (snapshot, `usage` for the counts-only channel usage report, `unlinked-texts`), `unlinked-texts keygen`, `recover` (job, booking), `delete-host`, `delete-request`, under separate operator authority |

Every mutation carries a resource ID, an expected revision where relevant and a retry key. `runCommand` hashes the input, holds an advisory lock on the actor and retry key, and stores the outcome in `app.command_outcomes`: an exact retry returns the saved result, and the same key with different input fails with `retry_conflict`. Actor claims in the input are rejected; the actor comes only from verified credentials. Errors return stable categories, not provider messages or another user's data.

#### 2.2.2. Data model

All application tables (76 on `main`, 15 more than in version 4.0) live in the private `app` schema, which the Supabase Data API does not expose. RLS is enabled with no policies, so the `anon` and `authenticated` roles have no access; the server connects as the schema owner. The desired schema is in `supabase/schemas/app/` and is applied through the reviewed chain in `supabase/migrations/`.

| Area | Main tables |
|---|---|
| Hosts | `host_accounts` (active or suspended, `accepting_requests`, `deleted_at`, `assistant_notes` for Thyme, cleared on deletion), `google_identities`, `host_handles`, `handle_assignments`, `signup_attempts` |
| Account assistant | `host_assistant_context` (per account: the pending question, deferred items, remembered phrases and captures, with revisions, provenance, expiry and forgetting tombstones; deleted with the account) |
| Setup | `setup_drafts`, `host_settings` (confirmed policy, the only source feasibility reads), `calendar_roles`, `calendar_analyses` (deleted after 24 hours), `provider_grants` (Google only, sealed refresh token), `calendar_note_decisions` and `calendar_note_weekly_reviews` (note review answers and the Monday lists) |
| Requests | `requests` (state, revision, details with time rules, contact, `revised_from_request_id`, `group_meeting_id`, `edit_token_hash` for a painted answer; `host_account_id` null only for a participant of a meeting with no host), `booking_links` (hash plus sealed copy, 30 days), `request_reviews`, `intakes`, `contact_confirmations`, `requester_grants`, `requester_oauth_transactions`, `requester_host_profiles` |
| Feasibility and decisions | `evaluations`, `route_estimates`, `travel_allowances`, `request_exceptions`, `shared_change_drafts`, `proposals` (immutable, unique per request and version, one to three times), `agreements`, `approvals` |
| Group meetings | `group_meetings` (terms, sealed link token, state, derived event ID, `organizer_hash` for a KakaoTalk room), `group_participants`, `group_unavailable_times` (confirmed intervals and places, no titles), `group_meeting_options` |
| Booking | `bookings` (`reserved`, `dispatching`, `confirmed`, `failed`, `cancelled`; derived Google event ID; at most one live booking per request, kept through a post-booking change) |
| Conversations | `discussions` (one audience each; audiences `host_setup` (the account assistant), `host_review` (legacy), `requester`, `public_intake` (retired) and `group_chat`; principal types add `kakaotalk_group`), `agent_sessions`, `agent_session_events`, `conversation_inputs`, `model_reservations` |
| Messaging | `imessage_links` (with the SMS consent version and time), `imessage_bindings` (`selected_request_id` dropped in #525), `imessage_receipts`, `imessage_outbox` (new kind `schedule_image`), each with `channel` = `imessage`, `whatsapp`, `sms` or `kakaotalk` (the value `telegram` remains for the Telegram channel, dropped 2026-12-04; code removal pending); `requester_imessage_bindings` (guest iMessage, WhatsApp or SMS); `sms_consents` (proof of opt-in, kept four years after the binding ends), `sms_gateway_health`; `unlinked_sender_texts` (7 days, sealed to the operator's public key) |
| KakaoTalk | `kakaotalk_identities` (keyed hash of a KakaoTalk user ID mapped to one host), `kakaotalk_groups` and `kakaotalk_group_messages` (sealed room ID and kept member texts, member count, open-chat flag), `kakaotalk_room_meetings` (a room's start, claim link, terms and binding to its group meeting), `kakaotalk_relay_heartbeats`, `kakaotalk_relay_nonces` |
| Email | `email_deliveries` (outbox), `email_threads`, `email_links`, `email_receivers`, `email_receipts`, `email_replies` |
| Agent access | `agent_clients`, `agent_grants`, `agent_authorization_codes`, `agent_authorization_transactions`, `agent_refresh_tokens`, `agent_protocol_attempts` |
| Platform | `jobs`, `command_outcomes`, `operator_actions`, `operator_operations`, `rejection_observations`, `admission_windows`, `request_creations`, `link_resend_*`, `resend_budget`, rate-limit tables, `channel_usage_days` (counts only, per UTC day and channel, recomputed hourly by `pg_cron`) |

How the version 1.0 logical records map to the implementation:

| 1.0 record | Implementation |
|---|---|
| `Host` | `host_accounts` plus `host_handles`; setup readiness is derived, not stored |
| `HostRules` | `setup_drafts` (draft) and `host_settings` (confirmed), with `calendar_roles` |
| `CalendarGrant` | `provider_grants` for hosts and `requester_grants` for requesters, both Google only |
| `Request` / `RequestGrant` | `requests` and `booking_links`; the booking link is the requester's only credential |
| `Conversation` | `discussions`, with eve sessions indexed in `agent_sessions`; one account assistant discussion per host; chat-app bindings in `imessage_bindings` and `requester_imessage_bindings`; KakaoTalk groups as their own principal |
| `Proposal`, `Agreement`, `HostDecision` | `proposals`, `agreements`, `approvals`; a decline is the request state `declined`. Decisions reference the proposal and the request revision instead of a detail digest |
| `Booking` / `BookingAttempt` | `bookings`, with an `attempts` count |
| `DeliveryOutbox` | `email_deliveries`, `imessage_outbox` and `jobs` |
| `AgentGrant` | `agent_grants` with scopes, resource and revocation |
| `ManualCalendarEntry`, `MemberPreference`, `PrivateNote` | Not in scope: calendars are Google only (a timetable image only suggests weekly windows), requesters have no accounts, and the host has no private notes; the calendar note review only marks existing Google entries free |

Times are stored as `timestamptz` instants; the host's and requester's IANA time zones are kept for display and for evaluating local windows. Proposals are never updated, only inserted as the next version.

#### 2.2.3. Channels and the conversation runtime

One eve agent (`agent/agent.ts`) serves three kinds of session. The **account assistant** (`host:{hostId}`, the account's one canonical `host_setup` discussion) serves the host's linked messenger for setup, received and sent requests, schedule, settings and group meetings; requests are addressed by reference (`read_request({ref})`, `decide_requests`) and never selected as sessions, so the per-request host-review sessions, `switch_conversation` and the binding's `selected_request_id` are gone (`account-assistant-session`, archived 2026-11-30). Its memory provider (`agent/memory/account.ts`) recalls fresh database state, the ledger of the latest pending question and deferred items, and the host's own remembered phrases from `host_assistant_context` at turn start and after compaction; a save becomes memory only once the reply states it, and a bare yes answers only the recorded question. The **shared requester discussion** (`request:{requestId}`, starting as the draft) continues across the booking page, email and the guest's messenger. A **KakaoTalk group** is its own principal (`kakaotalk_group`) with one `group_chat` discussion owned by no host, answering only messages that call the account, with only the room meeting's three tools. The audience comes from the authenticated session principal, never from message text. Base instructions in `agent/instructions/base.md` are always on; one fragment per audience is resolved per session. Inputs carry a channel prefix (`[iMessage]`, `[WhatsApp]`, `[SMS]`, `[KakaoTalk]`; `[Telegram]` stays in the code until the dropped channel is removed) that only receivers can set, and every outgoing reply drops a marker the model copied (#414). Fixed product copy is English only; Thyme replies in the language the person writes in.

Permissions are layered. Calendar and Routes are never tools, and every domain operation returns an audience projection; tools are registered per audience, so a requester session has no host tool to call; each tool derives the actor from the session and the domain operation rechecks authority and revision; decision tools also require a linked-chat receipt or an agent's `host:decide` grant. Only the last layer, the instructions, is soft. Evals check it: `evals/requester/` (ambiguous Korean times, natural-language assent, prompt injection, guest defenses; 23 of 25 cases passing three of three runs on 2026-11-04), `evals/host-review/` (approval in words; no wrong decision on 2026-11-05), and, since Iteration 5, `evals/host-setup/` (the settings setup leaves, #429), `evals/story/` (the testing-baseline story paths, #271), `evals/account-assistant/`, `evals/group-chat/` and `evals/comparison/` (model comparison, #420, #569), with over-refusal controls, tags and a pull-request eval workflow (#423).

Only application code creates eve sessions and sends messages. A browser message goes to an application route, which checks the caller, records the accepted input, and calls eve with a 60-second bearer signed with `EVE_INTERNAL_SIGNING_KEY`; `agent/channels/eve.ts` authenticates every `/eve/v1` route through `appAuth`, which fails closed. Chat webhooks are verified, stored as receipts and processed by jobs. SMS Gate events are checked by HMAC over the body and timestamp, and KakaoTalk relay requests by a signature over method, path, timestamp, a single-use nonce and body; both store a receipt and its job before answering.

| Channel | Path | Status |
|---|---|---|
| Web | `/app` for hosts (cards and dashboard, no host chat); `/{handle}`, `/agent/{handle}`, `/booking/[bookingId]` and `/g/{token}` for guests and group participants | Deployed |
| Requester email | `agent/channels/agentmail.ts` receives signed AgentMail webhooks; a job forwards verified text into the request's discussion and sends one reply per message; status notices come from the same inbox | Built; local evidence only |
| Personal agents | MCP at `/mcp` and `/{handle}/mcp` with OAuth; `fmat` CLI over the same endpoints | Built; named-client checks pending |
| Host iMessage | `agent/channels/photon.ts`, `imessage_receipt` job; number registered with Photon before the link code; the code binds on arrival; exact commands before any model turn; read marks, typing and tapbacks | Deployed; controlled-iPhone evidence pending |
| Host WhatsApp | Same `/photon/webhook`, parsed by `lib/server/whatsapp.ts`; free text inside the 24-hour window, template notices outside; **Approve**/**Decline** buttons | Deployed 2026-11-04; hidden unless `WHATSAPP_OFFERED`; templates not registered |
| Host Telegram (dropped 2026-12-04; code removal pending) | `agent/channels/telegram.ts`, `X-Telegram-Bot-Api-Secret-Token` check; inline **Approve**, **Decline**, **Show details** buttons and a command menu | Deployed 2026-11-14; dropped from the product 2026-12-04, code still on `main` |
| Host and guest SMS | `agent/channels/sms.ts`, `POST /sms/webhook` from the SMS Gate phone; linking only behind the consent box (`sms_consents`); `STOP`, `HELP`, `START` and Korean keywords answered before any command or model turn; decisions need the exact current reference; plain text under per-recipient (40 a day) and per-phone (100 an hour) caps; long inbound texts arrive as MMS | Built (`sms-channel` in progress); Production variables and real-phone checks pending |
| Host KakaoTalk | `agent/channels/kakaotalk.ts`: `POST /kakaotalk/webhook`, `/kakaotalk/outbox/claim`, `/kakaotalk/outbox/{id}/result`, `/kakaotalk/heartbeat`; the relay pulls queued messages; one active relay (`KAKAOTALK_ACTIVE_RELAY`); no buttons or images; offered as **Use KakaoTalk instead** | Mac relay active in production since 2026-11-29; `host-kakaotalk-*` changes in progress |
| KakaoTalk group rooms | Group texts from the Mac relay; replies only to messages calling `Thyme` (names in `KAKAOTALK_GROUP_NAMES`), at most 30 per group and 300 overall a day; with `KAKAOTALK_ROOM_MEETINGS=1`, room meetings, fixed room commands, a greeting when the account is invited, and the room check that acts only in the chat window showing the message | Switched on in Production 2026-11-30; `kakaotalk-group-conversations` and `group-chat-scheduling` in progress |
| Guest iMessage, SMS and WhatsApp updates | `requester-imessage-bindings.ts`; one request per binding, linked from the waiting card after agreement; a guest's `STOP` ends their subscriptions before the assistant sees it; WhatsApp plain text inside the window only, and only where offered | Built |

#### 2.2.4. Scheduling algorithm

Evaluation runs as a durable job (`lib/server/evaluation.ts`) with one 18-second deadline across Calendar reads, Routes and ranking, at most 10 evaluations per request per rolling hour. The pure engine in `lib/server/feasibility.ts`:

1. Builds the host's weekly windows as instants in the host time zone; an ambiguous or nonexistent local boundary yields no window.
2. Intersects them with the requester's windows on a 15-minute start grid, keeping only full future intervals (up to 40 candidates). The requester's windows come from the time rules the request states (`TimeRule`), which `time-rules.ts` expands into instants (dated, weekday and alternating-week rules; by default from now to two weeks ahead), so the model only records what the guest said and never counts dates. When an in-person request names no place and the host lists places (a venue and up to five areas), each candidate is a pair of a time and one of those places.
3. Removes candidates that overlap host busy intervals widened by the host's buffers, requester busy intervals when the requester connected Google Calendar, and times a revised request excludes.
4. Orders weeks below the host's weekly meeting limit first. By default the limit counts only the host's Find Me a Time bookings (`weeklyLimitCounts: "bookings"`); `"all_meetings"` counts every meeting with guests. The limit is a preference: when every candidate falls in a full week, nothing is offered until the host waives it for the request or the requester widens the window.
5. With the host's `groupTrips` preference (off by default), for an in-person meeting more than 30 minutes from the host's usual area, ranks days the host is already within 15 minutes of that place first and days at home last. This only reorders.
6. For in-person candidates, checks both travel legs (from the nearest commitment before and to the nearest one after on the same local day) for the host and, with a requester calendar, for the requester. Each gap must cover the route estimate plus the buffer. A host commitment with no location at all is taken to be at the host's usual place; the guest's own trips default to public transit unless they named a mode. A missing location, unsupported route or failed estimate leaves the candidate unresolved until clarified or covered by a manual allowance for that leg (5–240 minutes); it never means zero travel, and the leg names why its endpoint has no place (`unknown:no_location`, `unknown:conference_only`, `unknown:place_and_link`).
7. Spreads the order across the range: within each rank, each day's first time comes before any day's second (a later time on a day already holding one comes at least two hours from it), so the three times the card shows first fall on different days or parts of a day.
8. When no time fits the requester's windows, also finds the nearest open time before and after them, up to a week away, with the same checks, keeping four seconds of the deadline for the main result.

The model then reorders at most 20 valid candidates, and its order is spread the same way; it cannot add or relax one. The host's **Notes for Thyme** reach only the guest's assistant as quoted guidance and are never read by the engine. Explanations shown to the requester are computed from the candidate's basis, without event titles, attendees or locations. A failed Calendar read is recorded as a failure, never as free time. Results are published only if the request and settings revisions are unchanged. When the requester agrees, the host's conflict calendars are read again; a now-busy slot records no agreement and returns `time_unavailable` with new times.

A closed group meeting runs the same engine (`group-options.ts`): once for the host alone, then once per done participant over the host's candidates, with that participant's confirmed unavailable times (and their places) as busy time, their usual place standing in for an event without one, and their own travel mode. Participant calendars are never read at the close (only what each confirmed). In person, places are tried in tiers (the host's venue and areas, then the participants' usual places, then a station between their places) until enough options exist; an online meeting needs no place.

#### 2.2.5. Approval, booking and recovery

`request.approve` records the host's approval of the exact current, agreed version and, when the guest offered two or three times, the one the host chose; it reserves a booking under the request lock and a per-host advisory lock, then publishes the `booking` job. The approval may come from the button in `/app`, a clear approval in words in the linked chat through the account assistant's `decide_requests` (several requests in one message, each by reference), a WhatsApp button bound to the version, or an MCP `approve_proposal` call with the host's words; all run the same command. The job:

1. Revalidates the reservation: the request is still booking and unexpired, the agreement and approval name the latest version, the host is active, and the interval is still feasible with fresh Calendar reads and the host's other dispatching and confirmed bookings counted as busy.
2. Freezes the event payload and marks the booking `dispatching` before any network call.
3. Inserts the event with the host's own Google grant in the confirmed booking destination, under an ID derived from the booking ID, with a Google Meet link for online meetings (a change away from online drops the Meet, #441).
4. Confirms the booking (the request becomes `booked`), or fails it definitively, or, when the outcome is unknown, retries as a reconciliation.

A dispatching booking is only reconciled: the job reads the event by its fixed ID and re-inserts the same frozen payload under that ID if Google has none, up to 8 attempts, after which the request shows **Booking in progress** with **Check booking status**. If the booking is still unconfirmed after 15 minutes, the requester gets one "still in progress" email. Google sends its own invitation, and both parties receive a confirmation email built from the confirmed event; linked chats get a notice through the `imessage_notice` and `imessage_send` jobs (the host hears about a request only once the guest has agreed to a time; the baseline expects a notice on arrival as well, see 2.2.7). The receipt at `/booking/[bookingId]` shows the same details. Delivery failure is tracked separately and never creates another event. The service sends no reminders; the event keeps the calendar's default reminders.

After booking (`post-booking-changes`, PR #238), `cancelBookingCommand` in `booking-cancellation.ts` accepts a cancellation from either participant until the meeting starts: a guest's only after one confirmation naming the date and time, a host's on a clear instruction (with `hostInstruction` from an agent). The request becomes `cancelled`, the `booking_cancel` job deletes the Google event so Google sends its cancellation, and the other side gets a notice and an email without a reason. `change_booking` reopens the request for a new version while the booking stays `confirmed`; the new version goes through the guest's agreement and the host's approval, and the booking job patches the same event under the same ID. Withdrawing the change, a decline or expiry leaves the booking as it was and tells the guest it stands.

A group meeting books the same way with one event: naming an option rereads the host's calendars (never a participant's), writes one event under an ID derived from the group ID with every done participant as an attendee, and closes the participant requests as booked; a meeting with no host is recorded as booked without an event. Deleting an account closes its open sent requests and cancels its upcoming meetings as a guest would (`account_requests_close` job).

A lost booking link is resent only to a confirmed contact address, and now also from the guest's conversation (`resend_booking_link`); status emails no longer carry the link. After a bounce the guest can change the address on the booking page, and replies to the booking confirmation reach Thyme through the product inbox. The link is stored as a hash and a sealed copy and lasts at most 30 days. A closed request keeps read-only access to its status and receipt and can continue as a revised request.

#### 2.2.6. Implementation decisions and security

| Concern | Design |
|---|---|
| Concurrency | Commands lock the request row, then the per-host advisory lock, then the booking row; they recheck authority and the expected revision inside the transaction. No transaction is held during provider calls. |
| Idempotency | `command_outcomes` stores each actor and retry key with an input hash; jobs deduplicate by kind and key; chat receipts deduplicate replayed events and button taps; the Google event ID is fixed before dispatch. |
| Availability caching | Calendar reads are never reused as booking authority; route estimates are reused for 24 hours during evaluation and refetched at booking when older than an hour. |
| Authorization | Hosts by verified Supabase session and host standing; requesters by the booking link; agent clients by Ed25519 JWT access tokens bound to one MCP resource with scoped, revocable grants; chat senders by a confirmed binding, with Photon webhooks signed (and, while the dropped Telegram channel's code remains, Telegram webhooks carrying a secret header), SMS Gate events signed with HMAC-SHA256 over body and timestamp, and KakaoTalk relay requests signed over method, path, timestamp, a single-use nonce and body under rotatable secrets; group participants by their own booking link, and a painted room answer by a device-bound edit token stored only as its SHA-256. A KakaoTalk caller is recognized as a host only through a hashed user ID learned from the host's own linked 1:1 room or a claim link they confirmed while signed in. OAuth consent is distinct from Google consent and from host approval. The Google scope `calendar.events.freebusy` was dropped as unused. |
| Data access | Domain code reaches Postgres through the Supabase pooler with postgres.js as the `app` schema owner; RLS with no policies blocks direct client access. Host and requester projections are built on the server. |
| Secrets and privacy | Provider refresh tokens are sealed with AES-256-GCM (`TOKEN_ENCRYPTION_KEY`); booking links and link codes are stored hashed and sealed; chat senders are stored as keyed hashes with a sealed conversation ID. Credentials in conversation input are redacted before persistence. Requester calendar events are read only inside the travel check and never stored or shown. Calendar analysis evidence is deleted after 24 hours. Group links and claim links are stored as hashes with sealed copies; KakaoTalk room IDs and kept group texts are sealed and user IDs hashed. Texts from unlinked senders are kept 7 days sealed to an operator public key (X25519, HKDF, AES-256-GCM), which only the operator's offline private key opens. Group participants' unavailable times keep no event title, attendee or description and are never shown to the host or others. Product analytics carry no message body, phone number, email, name, calendar, booking link or resource ID, and browser addresses are redacted before they leave. |
| Retention and deletion | A retention job deletes closed requests 90 days after closure and operational records after 30 or 90 days; `pg_cron` history is pruned after 7 days; `delete-host` and `delete-request` serve deletion requests, leaving a suspended, nameless host row. A closed request matched to a still-existing account is kept as its history. SMS consent records are kept four years after their binding ends, as proof of opt-in; `channel_usage_days` keeps only counts. A host can schedule their own deletion in Settings by typing `@{handle}`: the account is signed out, open requests close with an email to each guest, and the `host_deletion` job deletes the account 7 days later unless the host signs in again (`account-deletion.ts`). |
| Model limits | Every model call passes `limitModel`: inputs over 128 KiB are rejected, output is capped at 4,096 tokens (2,048 for ranking), and USD 0.60 is reserved durably per attempt and settled to actual cost. An unconfirmed request without Google is capped at USD 3 per 24 hours within a USD 50 pool; OCR is limited to 5 attempts per request. A KakaoTalk room's model calls are charged to the group. |
| Abuse limits | Since the 2026-11-23 hotfix (#401) host sign-up and the bounds keyed on a network address are lifted, because people on one campus or carrier network share an address; attempts are still recorded so a bound can return, and the other service-wide bounds, the per-credential token bound and the bounds keyed on a contact email remain. At most 2 handle changes per 30 days; 10 evaluations per request per hour; Photon's shared line takes at most 10 registered users; SMS at most 40 texts per recipient a day and 100 per gateway phone an hour; KakaoTalk groups at most 30 answered calls per group and 300 overall a day, and 30 greetings a day; operator suspension and bounded diagnostics. |
| Environments | Jobs record their producer environment and the worker runs only in production. Preview and staging deployments send no messages, and local runs send only to loopback stand-ins. Relay and gateway routes refuse outside a release origin before reading any delivery state, and PostHog runs only in Vercel production. |
| Accessible web UI | Responsive layouts for phone and desktop in one design system (Geist Sans since #513), keyboard access, labeled controls (header icons with hover and keyboard labels) and status that does not rely on color; one open card at a time; fixed copy in English, Thyme's replies in the person's language. |

#### 2.2.7. Design follow-ups from the testing baseline

The [testing baseline](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/technical_specification/12_testing_baseline.md) (merged in #249 on 2026-11-23) records, for each story and interface, where the agreed behavior **differs from code** or is **not supported**. The table groups those rows by the module that would change, so each can become its own change. Step identifiers point to the baseline; the 4.0 design column is `main` at `50bc29e9` (R01 at `5915bc44`), and the last column is `main` at `23b3836b` (2026-12-03). Most rows were taken up as Iteration 5 changes; what remains open is named in the last column.

| Area | Baseline rows | Design in 4.0 | Expected design | Status on `main` in 5.0 |
|---|---|---|---|---|
| Host web request view (`host-requests.tsx`, `host-request-cards.tsx`) | H03 W-2, W-5, W-6; M01 W-H1 | The request view has a host web chat (**Private messages**), a **Request changes** card, a rule card (weekly-limit waiver, trip estimate) and **Cancel meeting** / **Change meeting** on the booking card | Details with **Approve** and **Decline** only, plus one line pointing to the linked messenger; changes, rule exceptions, cancellation and moves happen in the messenger or through an agent | **Partly addressed.** The host web chat (**Private messages**) is gone (#391, `remove-host-web-chat`). The **Request changes** editor, the rule card and **Cancel meeting** / **Change meeting** on the booking card remain on the web, now beside the host's own week (`calendar-views`); the same actions also work in the messenger |
| Host review tools in the messenger (`agent/tools/request.ts`, `imessage-notices.ts`, `evaluation.ts`) | H03 M-1, M-7, M-8–M-8.3 | No notice when a request arrives (#122); no host notice for a weekly-limit hold; no `waive_weekly_limit` or `allow_host_trip` tool; no free-form question to the guest | A notice on arrival; a limit-hold notice; both exception tools in the host-review audience, through the existing commands | **Mostly addressed.** The weekly-limit hold notice, `waive_weekly_limit`, `allow_host_trip` and a question to the guest (`ask_guest`) are in the account assistant (#447, `host-messenger-exceptions`, in progress). A notice when a request arrives is still not sent: the `new_request` notice kind exists but nothing publishes it (#122) |
| Setup instructions and tools (`instructions/host-setup.ts`, `setup-channel-tools.ts`, `setup-tools.ts`) | H01 M-2.1, M-8, M-10.1; H02 M-5, M-6, P-2 | Answered hours are kept after a calendar change; no way past a note review that keeps failing; only next week can be previewed; no pause tool; MCP `nextStep` is always `ready` for a set-up host | Propose new hours after reanalysis; continue without the note review after a second failure; pause and resume from the messenger; `nextStep` points to `confirm_setup` when a draft differs from the confirmed settings | **Partly addressed.** Pausing and resuming (`set_request_intake`) work in the messenger and MCP, and MCP results guide a pending draft to `confirm_setup` (#450, `mcp-ux`); setup in the chat names its four steps and the other calendars (#394); the first preview checks this week before next week. New hours after reanalysis and a way past a failing note review were not found on `main` |
| Guest booking page (`app/booking/[bookingId]/page.tsx`) | M01 W-G1–W-G2; G03 W-6 | A booked request shows the closed view with no chat | Keep the conversation on a booked request until the meeting starts, so the guest can cancel or start a change on the web | **Addressed.** A booked request keeps its conversation until the meeting starts (#399, `guest-web-chat-booked`), with **Change meeting** and **Cancel meeting** tabs above the composer (#449, #464) |
| Host schedule lookup (`host-dashboard.ts`, `host-review-tools.ts`, `slot-preview-image.ts`) | H04 W-5, M-2–M-6, P-3 | Received requests not on the dashboard; the model's request list has no dates (partly addressed by #302 after the baseline); no Google Calendar lookup, schedule image or weekly report in the messenger or MCP | Received requests on the calendar; a read-only calendar summary tool that separates service bookings; a schedule image reusing the slot renderer; a weekly report job (cadence open) | **Mostly addressed.** Requests to decide appear on the Dashboard; `read_schedule` (MCP `get_schedule`) and `send_schedule_image` read the Dashboard projection (#403, #444, `host-schedule-views`, `messenger-schedule-image`). The weekly report job is not built |
| MCP requester tools (`agent-requester-tools.ts`, `request-reviews.ts`) | G02 P-1 | `update_request_details` is refused while awaiting approval; no `change_agreement` | Add `change_agreement` so an agent can reopen an agreed request as the web can | **Addressed.** MCP `change_agreement` (`requester-mcp-agreement`), and refused tools point the agent to it |
| Contact and email (`contact-confirmation.ts`, `booking-notices.ts`, `link-resend.ts`) | G03 E-1, E-5, M-5.3 | No address change after a bounce; the confirmation email's Reply-To is the other participant; the assistant cannot resend the booking link | An address change that confirms the new address; a decision on where confirmation replies go; resend from the conversation to the confirmed address only | **Addressed.** **Change email** after a bounce, confirmation replies routed to the product inbox, and `resend_booking_link` from the conversation to the confirmed address only (#406, `guest-email-and-agree-notices`) |
| Account and connections (`connected-agents.tsx`, `imessage-receipts.ts`, `instructions/host-imessage.ts`) | A01 W-H6, M-2, M-4.1 | No host Google Calendar disconnect; a guest's STOP reaches the AI as text; adding an agent is offered only when none is connected | A host calendar disconnect that pauses requests; STOP as a command on guest links; steps to connect another agent in **Connected apps** and the messenger | **Mostly addressed.** A host can disconnect Google Calendar on the web (`/api/host/google-calendar`) or in the messenger (`disconnect_google_calendar`), which pauses requests; a guest's `STOP` ends their subscriptions before the AI sees it (#451, `messenger-calendar-disconnect-and-guest-stop`, in progress). Steps to connect another agent were not checked |
| One account as host and guest (`imessage-receipts.ts`, `agent/tools/setup.ts`, `agent-account-requester-tools.ts`, `requester_host_profiles`) | R01 M-1, M-2, M-5–M-8, P-2, P-3 | Messenger cannot start a request from a link or handle; a picker holds free text; guest notices need a separate link; host conversation lists received requests only; account MCP asks for name and email and counts no host calendars | Request creation from the host conversation; routing by message context and latest notice; guest notices on the host binding; received and sent lists apart; account identity and host calendars by default | **Addressed.** `start_request` from a link or `@handle` in the messenger (#425); one account assistant session addresses received and sent requests by reference, so no picker holds free text (`account-assistant-session`); guest notices reach the host's own binding; `list_host_requests` returns sent requests apart; the account MCP connection uses the account's identity and host calendars (#395), changeable per request with `use_host_calendars` |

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
- **Benefit:** Authorization, validation and idempotency are written once, so a new interface (such as the Telegram channel added in Iteration 3 and since dropped, or the SMS and KakaoTalk channels and the account assistant's `decide_requests` added in Iteration 5) cannot skip them, and an exact retry returns the recorded result instead of acting twice.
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
- **Benefit:** A rolled-back change publishes nothing, a lost wake-up only delays work, and adding a job kind means registering one handler: the iMessage, WhatsApp and Telegram channels added five kinds (`imessage_notice`, `imessage_receipt`, `imessage_send`, `telegram_buttons`, `telegram_typing`; the two Telegram kinds stay until the dropped channel's code is removed), Iteration 4 added seven more (`booking_cancel`, `host_deletion`, `calendar_note_writeback`, `onboarding_slot_image`, `weekly_note_check`, `weekly_note_list`, `weekly_note_review`), and Iteration 5 added nine (`account_requests_close`, `group_close`, `group_lapse`, `kakaotalk_room_call`, `kakaotalk_room_choice`, `kakaotalk_room_hostless_end`, `kakaotalk_room_lapse`, `kakaotalk_room_progress`, `kakaotalk_room_ready`), 30 in all, without changing the worker. SMS and KakaoTalk sends reuse `imessage_send`: for KakaoTalk the job freezes the row and leaves it queued for the relay to claim, since the relay cannot be called.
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
  [ACCOUNT_REQUESTS_CLOSE_JOB]: createAccountRequestsCloseHandler(),
  [BOOKING_CANCEL_JOB]: createBookingCancelHandler(),
  [BOOKING_JOB]: createBookingHandler(),
  [BOOKING_PENDING_JOB]: createBookingPendingHandler(),
  [CALENDAR_ANALYSIS_JOB]: createCalendarAnalysisHandler(),
  [EMAIL_DELIVERY_JOB]: createEmailDeliveryHandler(),
  [EMAIL_RECEIPT_JOB]: createEmailReceiptHandler(),
  [EMAIL_REPLY_JOB]: createEmailReplyHandler(),
  [EVALUATION_JOB]: createEvaluationHandler(),
  [GROUP_CLOSE_JOB]: createGroupCloseHandler(),
  [GROUP_LAPSE_JOB]: createGroupLapseHandler(),
  [HOST_DELETION_JOB]: createHostDeletionHandler(),
  [IMESSAGE_NOTICE_JOB]: createImessageNoticeHandler(),
  [IMESSAGE_RECEIPT_JOB]: createImessageReceiptHandler(),
  [IMESSAGE_SEND_JOB]: createImessageSendHandler(),
  [LINK_RESEND_JOB]: createLinkResendHandler(),
  [NOTE_WRITEBACK_JOB]: createNoteWritebackHandler(),
  [ONBOARDING_SLOT_IMAGE_JOB]: createOnboardingSlotImageHandler(),
  [REQUEST_EXPIRY_JOB]: createRequestExpiryHandler(),
  [ROOM_LAPSE_JOB]: createRoomLapseHandler(),
  [ROOM_HOSTLESS_END_JOB]: createRoomHostlessEndHandler(),
  [ROOM_READY_JOB]: createRoomReadyHandler(),
  [ROOM_CALL_JOB]: createRoomCallHandler(),
  [ROOM_CHOICE_JOB]: createRoomChoiceHandler(),
  [ROOM_PROGRESS_JOB]: createRoomProgressHandler(),
  [TELEGRAM_BUTTONS_JOB]: createTelegramButtonsHandler(),
  [TELEGRAM_TYPING_JOB]: createTelegramTypingHandler(),
  [WEEKLY_NOTE_CHECK_JOB]: createWeeklyNoteCheckHandler(),
  [WEEKLY_NOTE_LIST_JOB]: createWeeklyNoteListHandler(),
  [WEEKLY_NOTE_REVIEW_JOB]: createWeeklyNoteReviewHandler(),
};
```

The two Telegram handlers belong to the Telegram channel, dropped from the product on 2026-12-04; they stay registered until its code is removed from `main`.
