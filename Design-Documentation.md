# Design Documentation

**Version:** 6.0

**Last updated on:** 2026-12-12

Find Me a Time ([findmeatime.com](https://findmeatime.com)) · Code baseline `d118c9e0` · File paths are relative to the repository root.

## Table of contents

- [Abstract](#abstract)
- [1. Document revision history](#1-document-revision-history)
- [2. System architecture](#2-system-architecture)
- [3. Design details](#3-design-details)
  - [3.1 Main flow](#31-main-flow)
  - [3.2 Request states](#32-request-states)
  - [3.3 APIs](#33-apis)
  - [3.4 Modules](#34-modules)
  - [3.5 Data model](#35-data-model)
  - [3.6 Scheduling algorithm](#36-scheduling-algorithm)
  - [3.7 AI model and tools](#37-ai-model-and-tools)
  - [3.8 Booking and recovery](#38-booking-and-recovery)
  - [3.9 Security and privacy](#39-security-and-privacy)
- [4. Design patterns](#4-design-patterns)
  - [4.1 Command](#41-command)
  - [4.2 Adapter](#42-adapter)
  - [4.3 Strategy with a handler registry](#43-strategy-with-a-handler-registry)

## Abstract

Find Me a Time coordinates meetings through Thyme, a scheduling assistant. For a one-to-one meeting, the guest supplies details and accepts one or more proposed times. The host then approves a specific time. The scheduling assistant rechecks availability and creates the Google Calendar event.
For group meetings, the host invites Thyme to a KakaoTalk chat room and supplies details about the group meeting. The other members in the KakaoTalk chat room submit availability through a link, and Thyme offers times that work for everyone when possible, or that fit the most members otherwise.

- **Scheduling.** Code filters candidates using availability, buffers and travel rules. The model can reorder feasible times and offer the guest available times. The guest sees up to three options.
- **Architecture.** The web and agent services share one command pipeline for permissions, version checks and retries. PostgreSQL stores request state and queues background jobs in the same transaction as the changes that require them.
- **Booking recovery.** Each booking has a fixed Calendar event ID. If Google’s response is lost, the worker checks that ID before retrying.

## 1. Document revision history

| Version | Date | Main change |
|---|---|---|
| 1.0 | 2026-10-09 | Initial design |
| 2.0 | 2026-10-23 | Web and agent services, private schema, job queue and feasibility engine |
| 3.0 | 2026-11-06 | Messenger decisions, MCP and OAuth |
| 3.1 | 2026-11-10 | Messenger onboarding |
| 4.0 | 2026-11-20 | Booking changes, account deletion and calendar dashboard |
| 5.0 | 2026-12-04 | One assistant conversation per host, SMS, KakaoTalk relays and group meetings |
| 6.0 | 2026-12-12 | Guest messenger flow, KakaoTalk room-only groups and preference tiers. Telegram, follow-up lists and history removed. |

## 2. System architecture

One Vercel project runs two stateless TypeScript services. The **Next.js web service** serves pages, APIs, MCP and OAuth and runs the job worker. The **eve agent service** runs Thyme and receives messenger and email events. Both use the domain code in `lib/server` and `lib/contracts`. PostgreSQL holds durable state.

```mermaid
flowchart TD
  Clients[Browser, personal agent or CLI] --> Web
  Channels[Messenger and email gateways] --> Agent
  subgraph Vercel [One Vercel project]
    Web[Next.js web service and job worker] --> Domain[Shared domain code]
    Agent[eve agent service] --> Domain
  end
  Domain --> Data[(Private PostgreSQL schema)]
  Domain --> Providers[Google Calendar, Routes and other providers]
```

| Integration | Role |
|---|---|
| Supabase Auth and PostgreSQL | Google sign-in and durable state. `pg_cron` and `pg_net` wake the worker. |
| Google Calendar and Routes | Busy times, event creation with Meet links and travel estimates |
| Photon, SMS Gate, KakaoTalk Mac relay | iMessage, SMS and KakaoTalk. SMS and KakaoTalk availability depends on relay health. |
| AgentMail and Cloudflare Email Service | Email conversations and booking notifications |
| AI SDK and OpenAI | `gpt-5.6-terra` for conversation and ranking by default. Model settings also support Anthropic and OpenRouter. |

The shared command pipeline applies the same permissions and revision checks across clients. A host has one assistant conversation, and decisions refer to a specific request. An ambiguous reply leaves the request unchanged.

## 3. Design details

### 3.1 Main flow

#### One-to-one meetings

1. The host finishes setup with Thyme and gets a private booking link.
2. The guest uses the host's booking link. The guest connects a messenger with a one-time code. The guest gives Thyme the meeting details.
3. An evaluation job reads calendar availability, filters and ranks times, and offers up to three options.
4. The guest accepts one to three options. The system rechecks the host’s calendar and sends the host a summary.
5. The host approves a time from that proposal version. The worker rechecks availability, books the event and sends confirmation to both parties.

#### KakaoTalk group meetings

1. A member asks Thyme to schedule a meeting in a KakaoTalk group chat. That member becomes the organizer, and Thyme posts an availability link in the chat.
2. Members open the link and import busy times from Google Calendar or mark free times by hand. They can update their answers until collection closes.
3. Once everyone has answered or the organizer closes collection, the scheduling engine looks for times that fit the most members. Thyme posts numbered options with a short reason for each.
4. The organizer confirms one option in the chat. For a meeting linked to a host account, the worker rechecks the host's availability and creates one event on that calendar. For meetings without a host account, the worker records the chosen time and emails invitations to members who provided an address.
5. Thyme posts the confirmed time and a calendar file link in the chat.

### 3.2 Request states

`draft` → `gathering` → `negotiating` → `awaiting_host_approval` → `booking` → `booked`

- A change or a slot that becomes unavailable sends the request back to `negotiating`. If Google rejects the event, the request returns to `awaiting_host_approval`.
- A change after booking reopens negotiation. If the change is dropped or declined, the request returns to `booked`. A booked meeting can be `cancelled`.
- Open requests can be `declined`, `withdrawn` or `expired`. Drafts are deleted after 24 hours. Open requests expire after seven days or at the end of the requested dates, whichever comes first.
- Group meetings track `collecting`, `closed`, `booking`, `booked` and `cancelled` separately.

### 3.3 APIs

| Interface | Entry points and purpose |
|---|---|
| Host web | `/api/setup/*`, `/api/host/*`, `/api/agent-grants/*` for setup, settings, decisions and account management |
| Guest web | `/api/requests/*`, `/connections/google/start` for request management and Calendar consent |
| Group room | `/g/{token}`, `/g/{token}/answer`, `/g/{token}/calendar` for availability and calendar files |
| Messaging and email | `/photon/webhook`, `/sms/webhook`, `/kakaotalk/webhook`, `/agentmail/*` for incoming messages. KakaoTalk also exposes relay outbox and heartbeat routes. |
| MCP and CLI | `/mcp` serves host tools. `/{handle}/mcp` serves tools scoped to one guest request. `fmat` is a CLI client for both. |
| OAuth | `/.well-known/*`, `/connect/*`, `/oauth/*` for discovery, consent, PKCE, token refresh and revocation |
| Worker | `/api/internal/jobs` runs due jobs and requires the shared worker secret |

Mutations carry a resource ID, a retry key and an expected revision where needed. Errors use stable categories that omit provider messages and other users’ data.

### 3.4 Modules

| Module | Responsibility |
|---|---|
| `apps/web/app/` | Host dashboard, requests and settings. Guest linking, request status and booking management. Group availability grid. |
| `lib/server/commands.ts` | Authenticate the actor, validate input, check revisions and record outcomes for retries |
| `lib/server/evaluation.ts`, `lib/server/feasibility.ts` | Run time searches and calculate feasible slots |
| `lib/server/bookings.ts`, `lib/server/job-worker.ts` | Record approvals and run booking and other background jobs |
| `lib/server/messaging.ts`, `lib/server/imessage-outbox.ts` | Share messaging contracts and dispatch outgoing messages |

### 3.5 Data model

The core records are `host_accounts`, `host_settings`, `requests`, `evaluations`, `proposals`, `agreements`, `approvals` and `bookings`. Each request can accumulate evaluations and proposal versions. Guest agreements and host approvals refer to a specific proposal, and a booking records the approval that authorized it.

- Editing a proposal creates a new version. Timestamps are stored as instants alongside the person’s IANA time zone.
- Each group member’s answer is stored as a `requests` record tied to its `group_meetings` record. `group_meeting_options` stores the resulting times and places.
- `jobs` stores pending work, and `command_outcomes` stores results for safe replay. The private `app` schema has row-level security enabled with no policies and is outside the public Supabase API.

### 3.6 Scheduling algorithm

1. Resolve the host’s weekly hours and the guest’s stated times to exact intervals. Generate up to 40 future candidates on a 15-minute grid that fit the meeting length.
2. Remove times that conflict with the host’s calendar and buffers or with the guest’s calendar when connected. For in-person meetings, check travel before and after the meeting. An unresolved trip requires a host allowance.
3. Prefer weeks below the host’s meeting limit. If only capped weeks remain, wait for the host to allow an exception.
4. Group candidates by guest preference. The model may reorder the first 20 within a tier, and the final selection spreads the three options across days or parts of a day. If ranking fails, use the computed order.
5. If no slot fits, look up to seven days before and after the requested dates for the nearest openings.

Calendar reads, route estimates and ranking share an 18-second deadline. A failed Calendar read stops the search. Results are published only if the request and host settings are still current.

**Group rooms.** On close, the engine evaluates the host’s constraints when a host exists, then checks each submitted answer. The app revokes its access to a member’s Google Calendar after submission. For a hosted group, it tries the host’s configured places, then members’ usual places, then a station between them. In a group without a host, a named place is used to check the trips of members who answered with Google. Unresolved trips in that case leave the candidate eligible. The room sees attendance counts once three answers are in. Member names stay private.

### 3.7 AI model and tools

| Session | Tool access |
|---|---|
| Host account | Setup, settings, schedule and request decisions |
| Guest request | Details, search, agreement, change and withdrawal for that request |
| KakaoTalk group | Start a room meeting, read its status and post its link |

Commands verify authority using the actor from the session. Code handles KakaoTalk close, confirm and cancel actions before the model sees the message and verifies the organizer by hashed user ID. Guest sessions receive server-filtered data with calendar event titles removed.

### 3.8 Booking and recovery

1. `request.approve` checks the state and proposal version, then records the approval, reserves the time and queues the job in one transaction.
2. The worker checks the calendar and the host’s other bookings. It fixes the event body and marks the booking `dispatching` before using an event ID derived from the booking ID to call Google.
3. If the response is lost, the worker looks up that ID. It retries with the same event body only if the event is missing. The job allows up to eight attempts.
4. To reschedule, the host approves a new proposal and the worker updates the same Calendar event. The original booking stands until the update succeeds.

### 3.9 Security and privacy

| Concern | Control |
|---|---|
| Concurrent changes | Lock the request, host and booking in that order. Recheck revisions in the transaction and release request and host locks before calling Google. |
| Credentials | Seal Google refresh tokens with AES-256-GCM. Store booking links and codes as hashes and sealed copies. |
| Incoming messages | Verify provider signatures. The KakaoTalk relay also requires a timestamp and a single-use nonce. |
| SMS | Require opt-in and an exact request reference for decisions. Handle `STOP` before messages reach the model. |
| MCP access | Use revocable, endpoint-bound access tokens with a 10-minute lifetime. |
| Retention | Delete drafts and analysis evidence after 24 hours and closed requests after 90 days. Account deletion runs after seven days. |
| Deployments | Production runs live jobs and sends messages. Local runs use stand-ins. |

## 4. Design patterns

### 4.1 Command

Routes and assistant tools pass a `CommandDefinition`, such as `approveCommand`, to `runCommand`. Each definition specifies the operation, input schema and transaction logic. The invoker handles authentication, validation and replay, so a repeated approval returns the saved outcome.

### 4.2 Adapter

`MessagingTransport` gives the outbox a common `send` interface for Photon and SMS Gate. The outbox can switch providers without changing notice or command logic. The KakaoTalk relay collects messages directly from the shared outbox.

### 4.3 Strategy with a handler registry

The worker selects a `JobHandler` from `JOB_HANDLERS` in `lib/server/job-handlers.ts` by job kind. Booking, evaluation and group close each supply their own logic. The worker handles claiming, retries and failure consistently, and commits job completion with the handler’s writes.
