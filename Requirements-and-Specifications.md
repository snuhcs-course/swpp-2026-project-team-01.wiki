
# Requirements and Specifications

**Service Name:** Find Me a Time ([findmeatime.com](https://findmeatime.com))

**Version:** 2.0  
**Last updated on:** 2026-10-23

## Contents

- [1. Document revision history](#1-document-revision-history)
- [2. Project abstract](#2-project-abstract)
- [3. Customers and product direction](#3-customers-and-product-direction)
- [4. Competitive landscape](#4-competitive-landscape)
- [5. Functional requirements as user stories](#5-functional-requirements-as-user-stories)
- [6. Non-functional requirements](#6-non-functional-requirements)
- [7. User interface requirements and wireframes](#7-user-interface-requirements-and-wireframes)

This page summarizes the team's product documents for course review. The [one-pager](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/01_one_pager.md), [PRD](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/02_product_requirements.md), [user stories](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/user_experience/02_user_stories.md) and [capability specifications](https://github.com/snuhcs-course/swpp-2026-project-team-01/tree/main/openspec/specs) are authoritative; FR, AC, US and D identifiers below refer to them. Implementation status comes from the [acceptance record](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/technical_specification/07_acceptance_record.md) and the [decision log](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/technical_specification/08_decision_log.md).

## 1. Document revision history

| Version | Date | Key changes |
| --- | --- | --- |
| 1.0 | 2026-10-09 | Initial version |
| 2.0 | 2026-10-23 | Aligned with the current product documents: product name, Google-only calendar, channels, stories U01–U09, competitor matrix, measurable requirements and current screens |

## 2. Project abstract

Hosts such as investors, founders and professors receive many requests for external one-to-one meetings. A free calendar slot is not enough to answer them: focus time, priorities, location and the trip to the next commitment all matter, and booking pages leave the host to gather details and negotiate alternatives by hand. Requesters, in turn, guess at a busy person's availability, exchange several messages to converge on a time and re-enter the same details on every booking page.

Find Me a Time is an AI scheduling agent for external one-to-one meetings. Its assistant, **Thyme**, gathers the meeting details, finds times that pass the host's Google Calendar, rules and travel checks, negotiates with the requester, and books only after the host explicitly approves the current proposal.

A host signs in with Google, connects Google Calendar and confirms scheduling rules that Thyme suggests from their calendar. They then share a booking link such as `findmeatime.com/dodo`. A requester needs no account: they talk to Thyme on that page, write to the product's email inbox, or hand the link to their own personal agent. Every channel works on the same request, the same current proposal and the same decision record. Private calendar details, preferences and host discussions never reach the requester.

## 3. Customers and product direction

### 3.1 Initial users

Every meeting has one **host**, who owns the calendar and the final decision, and one **requester** (guest), who asks for the host's time.

| User | Typical situation | Need |
| --- | --- | --- |
| Host: VC investor, founder or professor | Frequent external one-to-one meetings across locations and time zones. | Delegate repetitive coordination while keeping the final decision and protecting focus and travel time. |
| Requester | A founder pitching an investor, a student asking a professor, a partner or candidate meeting a founder; often a one-time contact in another city or time zone. | Explain the meeting, agree on a time and receive a confirmed invitation without registering or exposing their own calendar. |
| Host's personal agent | An authenticated agent the host connects. | Read authorized request details and prepare the host's decision; the host's own click approves. |
| Requester's personal agent | An agent the requester hands the booking link to. | Submit and negotiate one request within the requester's delegated authority. |

The MVP targets hosts who use an iPhone and iMessage (decided 2026-10-07): a linked private iMessage conversation is the intended everyday host channel, and the responsive web app at `/app` remains available for setup and review throughout. Android-specific onboarding and testing are deferred. This is a host audience focus; anyone can open a requester link on any device.

Internal team scheduling and group meetings are out of scope.

### 3.2 Long-term goal

The longer-term direction follows the one-pager's principle that chat, email, mobile and agent clients share one request state: a host or requester can use the web, email, iMessage or their own personal agent and still reach one request, one current proposal and one decision record.

Two design principles shape that direction. First, Thyme and connected agents should be able to do everything a user can do in the product, except documented human-only actions such as Google consent, granting an agent access and the host's approval of a proposal. Second, Thyme suggests preferences from evidence first and asks only for what it cannot safely suggest. Human control, privacy boundaries and accurate booking status remain fixed as channels expand.

## 4. Competitive landscape

### 4.1 Competitor comparison

The matrix below follows the team's [competitor research](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/business/competitor_research.md) (research 2026-09-29, matrix updated 2026-10-19). It is a public-documentation review, not hands-on testing. The Find Me a Time column describes the **planned** release scope, not tested compatibility. For competitors, O means public documentation establishes at least part of the capability, △ means only part of the workflow is documented, and X means unsupported **or not established by the reviewed sources**; an X is not proof that a product lacks the feature.

| Capability | Find Me a Time (planned) | Howie | Skej | CalendarBridge | Calendly Callie | Cal.com | SavvyCal | Fyxer |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Multi-turn email coordination | O | O | O | O | O | X | X | X |
| Personal-agent integration | O | X | X | O | O | O | X | X |
| Guest chat booking | O | X | O | X | X | X | X | X |
| Host setup through a personal AI agent | O | X | X | △ | △ | X | X | X |
| Host approval before booking | O | X | X | X | X | O | O | X |
| iMessage host channel | O | O | X | X | X | X | X | X |
| Location, travel, or preference context | O | O | O | O | X | X | O | X |

"Guest chat booking" means the guest converses with the service's assistant on the host's booking page, which differs from the guest using their own agent. Cal.com and SavvyCal offer approval as an option; Find Me a Time requires the host's approval of the exact current proposal for every booking.

Openavail and SkipUp are left out of the current matrix because the team reports that they no longer operate (not independently verified); Reclaim 2.0 is left out at the team's request. Version 1 of this page also compared Google Calendar and Morgen, which were raised in the TA proposal feedback; the current research does not review them.

The research weakens any claim that one feature is unique: email coordination, human review and agent interfaces each exist elsewhere. The hypothesis to test is the combination: a focused external-meeting workflow that applies host-specific preferences and hard feasibility constraints, including travel, consistently across chat, email and agents while keeping the host's explicit approval.

## 5. Functional requirements as user stories

The first release covers one host and one external requester per meeting, Google Calendar only, with a booking-link conversation, requester email, personal agents through MCP and a CLI, and an opt-in host iMessage channel. Excluded from the first release: group meetings, calendars other than Google, booking without host approval, moving existing events, a native mobile app, automated rescheduling or cancellation after booking, and service reminder emails.

The nine stories below group the 32 user stories in the product documents. Each one lists the identifiers it traces to and its status on 2026-10-23.

### U01 Host sign-in, calendar setup and workspace

**Story:** As a host, I want to sign in with Google and confirm scheduling rules that Thyme suggests from my calendar, so that my booking link works only with settings I have approved.

- **Acceptance 1:** Given a person with a Google account, when they sign in with Google, then one active host account is created without an invitation or approval step, and signing in again creates no second account. There is no email/password, one-time code or magic-link login. New host accounts are limited to 3 per source address and 100 service-wide in any rolling 24 hours.
- **Acceptance 2:** Given a signed-in host in `/app`, when they connect Google Calendar, then Thyme recommends which calendars to check for conflicts and which writable calendar receives bookings, explains why, and the host confirms or changes each choice.
- **Acceptance 3:** Given saved calendars, when the first scan of the past and next four weeks completes, then Thyme suggests meeting windows, a weekly meeting limit, note-like entries to exclude and preferred places, each with its evidence and sample size, or clearly labeled starter defaults when evidence covers fewer than 5 meetings. Meeting mode and place, and for in-person meetings the travel mode and extra travel buffer, are asked explicitly. Only **Confirm and save proposed settings** saves policy.
- **Acceptance 4:** Given setup is incomplete or the host is suspended, when anyone opens the host's `/{handle}` or tries to publish through the web, MCP, CLI or API, then no booking link works. The link appears only after confirmed rules, a timezone, a unique handle and a writable booking destination.
- **Acceptance 5:** Given Calendar access is revoked or a read fails, when an action needs Calendar data, then it stops with a reconnect action; unavailable data is never treated as free time.

**Traces to:** US-01–US-04, US-31; FR-01–FR-04, FR-35; AC-09, AC-26, AC-28.  
**Status:** Built and deployed (Phases 1–2, production check 2026-10-20). The Google OAuth app is still in testing mode, so only listed test users can sign in until Google verifies it. iMessage linking during setup belongs to U09.

### U02 Account-free request and protected continuation

**Story:** As a requester with a host's booking link, I want to explain my meeting in a conversation without creating an account, so that I can return to the same request safely.

- **Acceptance 1:** Given a ready host's `/{handle}`, when the requester sends a first message, then a draft request starts that the host cannot see; it is deleted after 24 hours unless the requester identifies themselves. Thyme asks for the purpose first, then for a name and email through the identity card.
- **Acceptance 2:** Given the identity card, when the requester chooses **Continue with Google** or **Continue without Google** with a name and email, then the draft becomes a request, the address bar changes to `/booking/[bookingId]` in place, and one email carries the booking link and an optional confirmation link. No account is created.
- **Acceptance 3:** Given missing or ambiguous details such as "next Friday afternoon", an unclear place or a missing timezone, when Thyme reviews them, then it asks one focused question in English or Korean and shows the extracted details with **Apply these details** before using them. The browser's timezone is shown as an editable suggestion.
- **Acceptance 4:** Given a booking link, then it is the only credential for that request: it opens no other request, lasts at most 30 days and shows only the receipt after closure. **Resend my booking link** sends the current link only to a confirmed address and answers every input with the same generic message.
- **Acceptance 5:** Given the requester optionally connects Google Calendar, when times are evaluated, then their busy times and their own travel are checked privately and never shown to the host or any agent. Skipping, declining or a failed read leaves manual availability, never assumed free time.

**Traces to:** US-05–US-07, US-32; FR-05–FR-08, FR-36; AC-01, AC-11, AC-12, AC-27; decisions D3, D8, D10 and D13 (Phase 3).  
**Status:** Built and deployed (Phase 3, 2026-10-22). Production acceptance evidence, controlled delivery of the creation email and requester Google consent with a test user are pending.

### U03 Email conversation with the host's assistant

**Story:** As a requester who prefers email, I want to arrange the meeting by writing to Thyme, so that I can coordinate from my inbox without an account.

- **Acceptance 1:** Given a ready host, when the requester writes to `findmeatime@agentmail.to` with the host's `@handle` in the subject (the host page offers a prefilled link), then an authenticated first message creates the request with the sender as an unconfirmed contact, Thyme replies in the same thread, and the creation email sends the booking link to that address.
- **Acceptance 2:** Given an email thread, when the requester replies, then the text joins the same requester conversation as the web. Browser steps such as Calendar consent, choosing a time and agreeing continue at the booking link, which the email thread never contains.
- **Acceptance 3:** Given a request started on the web with a confirmed address, when the requester chooses **Continue by email** and sends the one-time `FMAT-` code as the first message of a new thread within 30 minutes, then that thread is bound to the request. A forwarded or late copy voids the code, and **Unlink email** ends the binding.
- **Acceptance 4:** Given an unauthenticated sender, a reply that selects a superseded option, or a closed request, when a message arrives, then it grants no access and cannot book; the requester is pointed to the current proposal or receives one fixed reply.

**Traces to:** US-05, US-07; FR-05, FR-08; AC-05, AC-11; decisions D1–D11 (Phase 7).  
**Status:** Built with local evidence (Phase 7, 2026-10-23). The product inbox, its webhook and production deployment are pending.

### U04 Feasible-time search and negotiation

**Story:** As a requester, I want options that fit the host's calendar, rules and travel, so that I can choose a real meeting time without seeing the host's private events.

- **Acceptance 1:** Given a complete request, when Thyme evaluates times, then every candidate passes busy times on the selected host calendars, the duration, meeting windows, focus rules and buffers before AI ranking. The model cannot add an infeasible candidate or relax a rule.
- **Acceptance 2:** Given an in-person meeting, when a slot is free, then it is offered only if map-estimated travel from the previous commitment and to the next one, each plus the host's buffer, both fit. The requester's own trips are checked the same way when they connected Calendar. A missing place, unsupported route or failed estimate stays unresolved until clarified or until the host confirms a manual allowance of 5–240 minutes for that one trip; it never counts as zero travel.
- **Acceptance 3:** Given no candidate satisfies a preference such as the weekly meeting limit, when evaluation ends, then the host privately sees the reason and can choose **Allow this request beyond my weekly limit**, change a rule or decline. The requester sees a neutral message without event titles, places or rules. Hard constraints cannot be waived.
- **Acceptance 4:** Given parties in different time zones, when a candidate is shown, then each sees the same instant as an explicit date, local time and named timezone; an ambiguous or nonexistent local time around a daylight-saving change is resolved before selection.

**Traces to:** US-10–US-13; FR-10–FR-15; AC-02, AC-03, AC-12; decisions D1, D2 and D8 (Phase 3), D8 (Phase 4).  
**Status:** Built and deployed (Phases 3–4). The live Google Routes check has not run.

### U05 Requester agreement and host decision

**Story:** As a host, I want my approval to apply only to the exact proposal the requester agreed to, so that edits or stale replies cannot create a meeting nobody accepted.

- **Acceptance 1:** Given the requester chooses a time, when they review the people, purpose, date and time with timezone, duration, mode and place or meeting link and press **Agree to this proposal**, then version V is agreed and the status becomes Awaiting host approval, not booked.
- **Acceptance 2:** Given an agreed V, when the host opens the request at `/app?request={requestId}`, then they see the complete proposal and private explanations under **Private with Thyme**, the requester conversation read-only under **Shared with {requester}**, and the actions **Approve this proposal**, **Request changes** and **Decline**. Nothing is preselected.
- **Acceptance 3:** Given **Request changes**, when the host shares revised details, then the time is checked again, a new version is created and the requester must agree to it before the host can approve.
- **Acceptance 4:** Given a superseded, declined, withdrawn or expired proposal, when an old link, email reply or retried action tries to agree or approve, then nothing is booked and the current proposal or status is shown.

**Traces to:** US-14, US-15, US-17; FR-16, FR-17, FR-19; AC-04, AC-05, AC-13; decisions D6, D7 and D12 (Phase 4).  
**Status:** Built and deployed (Phase 4); checked with one production booking on 2026-10-22.

### U06 Rechecked, idempotent booking

**Story:** As a host, I want booking to follow a fresh check and create at most one event, so that conflicts, retries and lost responses cannot produce a wrong or duplicate meeting.

- **Acceptance 1:** Given current agreement and host approval for the same version, when booking starts, then agreement, approval and feasibility are checked again; a new busy event, changed rule or missing agreement stops booking and returns the request for revision.
- **Acceptance 2:** Given repeated approvals, simultaneous web and agent actions, or two requests competing for one slot, when they are processed, then one consistent result is recorded and at most one calendar event is created. An offered candidate does not reserve time; competing requests are coordinated and rechecked at booking time.
- **Acceptance 3:** Given Google's response to the event creation is lost, when the service retries, then the request shows **Booking in progress** while it reads the event by the identifier stored before dispatch, and it never creates a second event. **Check booking status** starts another check, and the requester receives one "still in progress" email if the booking is unconfirmed after 15 minutes.
- **Acceptance 4:** Given a definitively rejected write, then the failure and a retry or reconnect action are shown, and a retry checks agreement, approval and feasibility again.

**Traces to:** US-20–US-22; FR-20–FR-22; AC-06–AC-08; decisions D2, D4 and D9 (Phase 4).  
**Status:** Built and deployed (Phase 4).

### U07 Outcome and closure

**Story:** As a participant, I want an accurate final status and matching meeting details, so that I can rely on the booking or know that the request has ended.

- **Acceptance 1:** Given a confirmed event, when booking completes, then the request is Booked, the event sits in the host's booking-destination calendar with the requester as attendee and a Google Meet link for online meetings, and both parties receive a confirmation email. The requester's booking link shows the receipt with **Join meeting**.
- **Acceptance 2:** Given a confirmation email that fails after booking, then the request stays Booked, the email is retried without creating another event and the delivery failure is shown separately.
- **Acceptance 3:** Given an open request, when the requester chooses **Withdraw request** before booking begins or the host declines, then the request closes and late replies cannot book it. A request expires 7 days after creation or at the end of the requested window, whichever comes first. Withdrawal during an uncertain write does not claim the event was prevented.
- **Acceptance 4:** Given a booked meeting, when either person needs to move or cancel it, then the product directs them to their calendar. Automated rescheduling, cancellation and service reminder emails are not part of the first release; the event keeps the calendar's default reminders.

**Traces to:** US-23, US-24; FR-09, FR-23; AC-09, AC-13; decisions D6 (Phase 3), D1, D3, D5 and D10 (Phase 4).  
**Status:** Built and deployed (Phase 4). Reading the requester's copy of the confirmation and Google's invitation in a real inbox is pending.

### U08 Personal agents and permissions

**Story:** As a host or requester who uses a personal AI agent, I want to hand scheduling to it with one pasted prompt, so that it works on the same request as the web without gaining broader permissions.

- **Acceptance 1:** Given a requester pastes `Let me schedule a meeting with findmeatime.com/dodo`, when the agent reads `/dodo/SKILL.md` and the requester allows a one-request grant on the consent page, then the agent creates exactly one request (an exact retry returns the same one), the booking link goes only to the requester's email, and the agent asks only for missing details.
- **Acceptance 2:** Given a requester's agent with the `request:decide` permission, when it selects a time within its delegation, then it may agree and withdraw for the requester but never supplies host approval, and it reports a meeting only after booking is confirmed.
- **Acceptance 3:** Given a host pastes `Let me use findmeatime.com for my scheduling` or runs `fmat login --host`, when they sign in, review and optionally narrow the requested permissions and choose **Allow**, then the client can use only those host operations. **Revoke** under **Connected agents** ends its access, and expired, revoked, wrong-resource or Google tokens are rejected.
- **Acceptance 4:** Given a host's agent is asked to approve or decline, then it returns the review link and the host's click in `/app` makes the decision; connecting an agent or reading a skill document never approves a meeting.
- **Acceptance 5:** Given a client that cannot fetch the skill document, connect or show the current proposal, then the flow names the actual limitation and offers web continuation, never an invented connection or booking.

**Traces to:** US-08, US-09, US-16, US-25–US-30; FR-18, FR-24, FR-25, FR-29–FR-34; AC-10, AC-14, AC-15, AC-19–AC-25; decisions D3, D9, D10 and D12 (Phase 5).  
**Status:** MCP endpoints, OAuth consent and the `fmat` CLI are built with local evidence (Phase 5). Production deployment and the per-client checks for Dots, Muse, Instinct, ChatGPT, Codex, Claude and Claude Code are pending; an unresolved client blocks release.

### U09 Host conversation through iMessage

**Story:** As a host with an iPhone, I want request summaries and decisions in a private iMessage conversation, so that I can handle requests from my phone without opening the website.

- **Acceptance 1:** Given a signed-in host, when they choose **Connect iMessage**, send the one-time code from their own iMessage and press **Confirm and link** for the masked sender, then that conversation is linked. **Send me a code instead** is the fallback, and unlinking stops notifications and host actions through that identity.
- **Acceptance 2:** Given a linked host, when a request needs attention, then a private summary goes only to that conversation; the host can ask questions and suggest changes such as "Make it next week", and changed details need the requester's agreement again.
- **Acceptance 3:** Given an ambiguous "yes", a reply to an old proposal, an unlinked sender or a group conversation, then nothing is approved and the host gets a clarification or an authenticated web review link.
- **Acceptance 4:** Given a replayed message after a service restart or a failed notification, then at most one booking results and the delivery failure stays visible in the web workspace.

**Traces to:** US-18, US-19; FR-26–FR-28; AC-16–AC-18.  
**Status:** Specified; Photon Spectrum is the selected transport. Not built (Phase 6 has no decisions yet).

**UAT selection status:** U02, U04, U05, U06, U07 and U08 are the proposed UAT candidates, matching the [Testing Documentation](Testing-Documentation). The final selection and its acceptance criteria will be frozen by the end of Iteration 3.

## 6. Non-functional requirements

Release acceptance in the PRD requires recorded evidence for each scenario (AC-01–AC-28); passing tests does not guarantee zero production incidents. The rows below are measurable requirements taken from the product documents, except the two rows marked as team-proposed.

| Property | Minimum quality requirement |
| --- | --- |
| Trust release gate | Zero unauthorized bookings, zero duplicate events for one request and zero disclosures of private host information in the agreed acceptance suite. |
| Booking reliability | Retries, simultaneous channel actions, restarts and lost provider responses keep one current request state and produce at most one calendar event per request. An uncertain write is reported as in progress until reconciled, never as booked or failed. |
| Authorization independent of AI | Every read, stream and action is authorized on the server by actor, resource and audience. Messages, emails and agent text are untrusted input: embedded instructions cannot change permissions, reveal private data, waive rules or approve a meeting. Capabilities an audience must never have, such as a requester reading host calendars, are not registered in that audience's conversation. |
| Scoped, expiring access | Requester access covers one request; the booking link lasts at most 30 days and is receipt-only after closure. Agent access tokens last 10 minutes and refresh tokens 30 days, and the host can revoke a client at any time. Tokens never appear in user-visible logs or messages. |
| Data minimization and retention | Collect only what scheduling needs. Calendar analysis evidence is deleted after 24 hours, unidentified draft requests after 24 hours, and requester Google grants at closure, link expiry or **Disconnect**. Email receipts are kept 30 days with locators and a hash only. Other retention, deletion and AI-provider data rules are set before launch to real users. |
| Bounded evaluation time | One scheduling evaluation shares an 18-second budget across Calendar reads, travel estimates and ranking. The evaluation tool waits up to 20 seconds (15 seconds for the MCP `find_times` tool) and otherwise reports that the evaluation is still running; longer work shows a pending state. |
| Abuse limits | 3 new host accounts per source address and 100 service-wide per rolling 24 hours; at most 2 handle changes per 30 days; 5 drafts or requests per source per hour, 20 per day and 500 per day service-wide; link and confirmation emails at least 60 seconds apart. Operators suspend and restore hosts with the administrator CLI. |
| Cross-channel consistency | Web, email, MCP and CLI clients act on the same request state. After a change, each reads the same status and proposal version. Notification failure never changes booking status. |
| Accessibility | Intake and approval work on a phone, at 200% zoom and by keyboard alone, with labeled controls, readable validation errors, restored focus and status that does not depend on color alone. |
| Language and time | English and Korean intake and clarification; emails in each recipient's language. Times show an explicit date, local time and named timezone with date-specific daylight-saving offsets. |
| Response latency (team-proposed pilot target, not yet in the PRD) | With 100 active scheduling requests, at least 95% of ordinary web actions show feedback within 2 seconds. The PRD leaves numeric speed targets open. |
| Pilot capacity (team-proposed pilot target, not yet in the PRD) | 100 simultaneous active requests while meeting the latency target, keeping users' data separate and avoiding duplicate bookings. |

## 7. User interface requirements and wireframes

The web app is one responsive, conversation-first page per audience: a centered conversation with cards for the current step and a composer, with no dashboard or persistent sidebar. Cards carry validated server data; text from the model cannot create an authorized button. On the requester's pages at most one card is actionable at a time, and earlier cards stay in the thread as one-line receipts.

### 7.1 Navigation flow

```mermaid
flowchart TD
    Home["/ : product page"] -->|"Sign in with Google"| SignIn["/auth/sign-in"]
    SignIn --> Callback["/auth/callback"]
    Callback --> App["/app : host chat with Thyme"]
    App -->|"setup incomplete"| Setup["Setup cards: Calendar, suggestions, Confirm settings"]
    Setup -->|"ready"| Links["Booking link and skill link"]
    App -->|"ready"| Review["/app?request={requestId}: Private with Thyme or Shared"]

    Handle["/{handle} : public host page"] -->|"first message"| Draft["Draft request in the guest thread"]
    Draft -->|"identity card"| Booking["/booking/[bookingId] : guest thread"]
    Booking <-->|"Continue with Google, Connect Google Calendar"| Google["/connections/google/start and callback"]
    Booking -->|"Agree to this proposal"| Review
    Review -->|"Approve this proposal"| Receipt["Booked: receipt and confirmation emails"]
    Receipt --> Booking

    Mail["Email to findmeatime@agentmail.to"] --> Booking
    Agent["Personal agent or fmat CLI"] -->|"/SKILL.md or /{handle}/SKILL.md"| Consent["/connect/consent"]
    Consent --> MCP["/mcp or /{handle}/mcp"]
    MCP --> Review
    MCP --> Booking
```

### 7.2 Screen wireframes and behavior

| Screen | Route | Main controls | Failure and recovery paths |
| --- | --- | --- | --- |
| Product page | `/` | **Sign in with Google**; an agent section that links `/SKILL.md` | Shows no booking links that do not exist. |
| Host sign-in | `/auth/sign-in` | Google sign-in only, returning to `/app` or to an agent's consent page | Pending, invalid or expired sign-in shows a readable error and retry; no email-login form. |
| Host chat, setup | `/app` | **Connect Google Calendar**; calendar selection with reasons; suggestion cards with **Use this**, **Adjust** or **Choose my own**; **Confirm and save proposed settings** or **Edit** | Calendar denial or a failed read shows reconnect and keeps the saved draft; booking links appear only after server-confirmed readiness; a suspended host sees a neutral unavailable state. |
| Host chat, requests | `/app?request={requestId}` | Request cards; **Private with Thyme** and **Shared with {requester}** switch; **Approve this proposal**, **Request changes**, **Decline**; **Allow N minutes for this trip**; **Allow this request beyond my weekly limit**; **Connected agents** with **Revoke** | Stale proposals refresh before a decision; duplicate clicks reuse one action; **Booking in progress** offers **Check booking status**; delivery failure is shown apart from booking status. |
| Public host page | `/{handle}` | Conversation with Thyme; timezone chip with **Change time zone**; identity card with **Continue with Google** or **Continue without Google**; collapsed agent section and **Resend my booking link** | An unknown, unready or suspended host shows a neutral unavailable view with no private information. |
| Guest thread | `/booking/[bookingId]` | **Apply these details**; **Connect Google Calendar** or **Skip for now**; **Choose this time**; **Agree to this proposal**; menu with **Edit details** and **Withdraw request**; **Continue by email**; after booking, the receipt with **Join meeting** | No match leads to clarification or alternatives; an unavailable Calendar is never free time; an unknown or expired link shows the generic unavailable view with **Resend my booking link**; a model failure keeps the draft text and offers **Recover conversation**. |
| Agent consent | `/connect/consent` | Client and redirect host, permission checkboxes the person can narrow, **Allow** and **Deny**; for requesters, **Start a new request with {host}** or connect an existing booking link | Denying creates no connection; a signed-out host gets **Sign in with Google** and returns to the same consent. Consent never grants Calendar access or approves a meeting. |

Requester email and the host's iMessage conversation use the same request records and link to these pages when a browser step is needed, such as Google consent, choosing a time or reviewing a proposal. The screens follow the team's [visual design guide](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/DESIGN.md) and show one decision at a time.
