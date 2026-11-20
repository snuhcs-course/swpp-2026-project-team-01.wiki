
# Requirements and Specifications

**Service Name:** Find Me a Time ([findmeatime.com](https://findmeatime.com))

**Version:** 4.0  
**Last updated on:** 2026-11-20

## Contents

- [1. Document revision history](#1-document-revision-history)
- [2. Project abstract](#2-project-abstract)
- [3. Customers and product direction](#3-customers-and-product-direction)
- [4. Competitive landscape](#4-competitive-landscape)
- [5. Functional requirements as user stories](#5-functional-requirements-as-user-stories)
- [6. Non-functional requirements](#6-non-functional-requirements)
- [7. User interface requirements and wireframes](#7-user-interface-requirements-and-wireframes)

This page summarizes the team's product documents for course review. The [one-pager](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/01_one_pager.md), [PRD](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/02_product_requirements.md), [user stories](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/user_experience/02_user_stories.md) and [capability specifications](https://github.com/snuhcs-course/swpp-2026-project-team-01/tree/main/openspec/specs) are authoritative; FR, AC, US and D identifiers below refer to them, and D numbers belong to the OpenSpec change named beside them. The ten revised stories in section 5 and their step-by-step behavior come from the [testing baseline](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/docs/testing-baseline/documentations/technical_specification/12_testing_baseline.md) (draft PR [#249](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/249), under team review), which was read from the code on `main` at `50bc29e9` (2026-11-18). Other implementation status comes from the [acceptance record](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/technical_specification/07_acceptance_record.md), the [decision log](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/technical_specification/08_decision_log.md) and the [provider setup](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/technical_specification/03_provider_setup.md) on `main`.

## 1. Document revision history

| Version | Date | Key changes |
| --- | --- | --- |
| 1.0 | 2026-10-09 | Initial version |
| 2.0 | 2026-10-23 | Aligned with the current product documents: product name, Google-only calendar, channels, stories U01–U09, competitor matrix, measurable requirements and current screens |
| 3.1 | 2026-11-10 | Host onboarding moves into iMessage and WhatsApp (`host-onboarding-in-chat`, issue #166): the web only links the phone and signs in with Google; the primary calendar is the default; Thyme asks two questions (hours from the calendar scan of four weeks before and after, place with meeting and travel mode) and sends next week's open slots as one image, and the host's yes saves the settings; starter hours become weekdays 10:00–20:00; the weekly meeting limit is no longer inferred and stays off unless the host sets one. U01, U09, the navigation flow and the setup screens updated |
| 3.0 | 2026-11-06 | Iteration 3 status: host iMessage, WhatsApp and Telegram channels (FR-37–FR-42, AC-29–AC-34); host decisions in the host's own words in linked chats and through host agents; Android hosts in scope; the completed conversational guest flow (agent or web start, revised requests, guest updates in iMessage and WhatsApp); calendar recheck at agreement; timetable image upload, the settings panel and same-day trip grouping; the host no longer reads the requester conversation; PRD speed, conversion and retention targets replace the team-proposed rows; navigation and screens updated |
| 4.0 | 2026-11-20 | Revised user stories from the testing baseline (draft PR #249, issue #187): U01–U09 are replaced by H01–H04, G01–G03, M01, A01 and R01, each with acceptance criteria per interface (web, messenger, email, MCP) and its status against the code, listing rows that differ from code, are not supported or are still to verify; cancelling and rescheduling a booked meeting (#238), self-service account deletion (#239) and one account as host and guest (#266) enter the release scope; the host web becomes a dashboard with Requests, Settings and Connected apps while setup and conversation move to the linked messenger; WhatsApp is hidden on the link step; UAT follows the main path of H01, G01, G02, H03, G03 and H04; navigation flow and screens rewritten |

## 2. Project abstract

Hosts such as investors, founders and professors receive many requests for external one-to-one meetings. A free calendar slot is not enough to answer them: focus time, priorities, location and the trip to the next commitment all matter, and booking pages leave the host to gather details and negotiate alternatives by hand. Requesters, in turn, guess at a busy person's availability, exchange several messages to converge on a time and re-enter the same details on every booking page.

Find Me a Time is an AI scheduling agent for external one-to-one meetings. Its assistant, **Thyme**, gathers the meeting details, finds times that pass the host's Google Calendar, rules and travel checks, negotiates with the requester, and books only after the host explicitly approves the current proposal.

A host signs in with Google and links one private messenger (**iMessage** or **Telegram**; **WhatsApp** is built but hidden for now). In that chat Thyme sets the primary calendar as the default, asks two questions (meeting hours and place), sends next week's open times as one image, and the host's yes publishes a booking link such as `findmeatime.com/dodo`. Day to day the host stays in the same chat: Thyme sends approval summaries there, and the host asks questions, changes settings, suggests changes, approves, declines, cancels or moves a meeting in their own words. The web workspace `/app` shows the host's week as a calendar, lists requests to approve or decline, and holds settings, connections and account deletion. The host's own personal agent reaches the same requests through MCP, and the same account can also book other hosts as a guest.

A guest needs no account: they talk to Thyme on the host's page, hand the link to their own personal agent, or reply to the product's emails, and they can get updates and reply in iMessage or Telegram once a time is agreed. Until a booked meeting starts, either side can cancel it or coordinate a change while it stays booked. Every channel works on the same request, the same current proposal and the same decision record. Private calendar details, preferences and host discussions never reach the guest.

## 3. Customers and product direction

### 3.1 Initial users

Every meeting has one **host**, who owns the calendar and the final decision, and one **requester** (guest), who asks for the host's time.

| User | Typical situation | Need |
| --- | --- | --- |
| Host: VC investor, founder or professor | Frequent external one-to-one meetings across locations and time zones. | Delegate repetitive coordination while keeping the final decision and protecting focus and travel time. |
| Requester | A founder pitching an investor, a student asking a professor, a partner or candidate meeting a founder; often a one-time contact in another city or time zone. | Explain the meeting, agree on a time and receive a confirmed invitation without registering or exposing their own calendar. |
| Host's personal agent | An authenticated agent the host connects. | Read authorized request details, prepare the host's decision and carry it out only when the host says so in their own words. |
| Requester's personal agent | An agent the requester hands the booking link to. | Submit and negotiate one request within the requester's delegated authority. |

Host devices: the MVP first targeted hosts with an iPhone and iMessage (decided 2026-10-07). On 2026-11-02 the team added Android hosts through an opt-in private **WhatsApp** conversation on Photon's WhatsApp Business platform. After Meta disabled the WhatsApp Business account on 2026-11-03 (restored after review on 2026-11-04), the team also added a private **Telegram** chat with `@findmeatime_bot` for hosts on any device (decided 2026-11-04). A host links one chat at a time. Since Iteration 4 a host whose setup is incomplete sees the link step first (**Connect a messaging app**): iMessage (Recommended) and Telegram, with no iMessage button on Android; WhatsApp stays built but is hidden on the link step for now. Anyone can open a guest link on any device.

Internal team scheduling and group meetings are out of scope.

### 3.2 Long-term goal

The longer-term direction follows the one-pager's principle that chat, email, mobile and agent clients share one request state: a host or requester can use the web, email, iMessage, WhatsApp, Telegram or their own personal agent and still reach one request, one current proposal and one decision record.

Two design principles shape that direction. First, Thyme and connected agents should be able to do everything a user can do in the product, except documented human-only actions such as Google consent and granting an agent access. The host's approval stays a human decision, but the host may now give it in their own words in a linked chat or to their own agent instead of clicking in `/app`. Second, Thyme suggests preferences from evidence first and asks only for what it cannot safely suggest. Human control, privacy boundaries and accurate booking status remain fixed as channels expand.

## 4. Competitive landscape

### 4.1 Competitor comparison

The matrix below follows the team's [competitor research](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/business/competitor_research.md) (research 2026-09-29, matrix updated 2026-10-19; unchanged since). It is a public-documentation review, not hands-on testing. The Find Me a Time column describes the release scope, not tested compatibility. For competitors, O means public documentation establishes at least part of the capability, △ means only part of the workflow is documented, and X means unsupported **or not established by the reviewed sources**; an X is not proof that a product lacks the feature.

| Capability | Find Me a Time | Howie | Skej | CalendarBridge | Calendly Callie | Cal.com | SavvyCal | Fyxer |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Multi-turn email coordination | O | O | O | O | O | X | X | X |
| Personal-agent integration | O | X | X | O | O | O | X | X |
| Guest chat booking | O | X | O | X | X | X | X | X |
| Host setup through a personal AI agent | O | X | X | △ | △ | X | X | X |
| Host approval before booking | O | X | X | X | X | O | O | X |
| iMessage host channel | O | O | X | X | X | X | X | X |
| Location, travel, or preference context | O | O | O | O | X | X | O | X |

"Guest chat booking" means the guest converses with the service's assistant on the host's booking page, which differs from the guest using their own agent. Cal.com and SavvyCal offer approval as an option; Find Me a Time requires the host's approval of the exact current proposal for every booking. The research does not yet compare WhatsApp or Telegram host channels, which Find Me a Time added in Iteration 3.

Openavail and SkipUp are left out of the current matrix because the team reports that they no longer operate (not independently verified); Reclaim 2.0 is left out at the team's request. Version 1 of this page also compared Google Calendar and Morgen, which were raised in the TA proposal feedback; the current research does not review them.

The research weakens any claim that one feature is unique: email coordination, human review and agent interfaces each exist elsewhere. The hypothesis to test is the combination: a focused external-meeting workflow that applies host-specific preferences and hard feasibility constraints, including travel, consistently across chat, email, messaging apps and agents while keeping the host's explicit approval.

## 5. Functional requirements as user stories

The first release covers one host and one external guest per meeting, Google Calendar only. Hosts finish setup and hold everyday conversation in one linked messenger (iMessage or Telegram; WhatsApp is built but hidden on the link step for now), and use the web workspace `/app` for the calendar dashboard, request decisions, settings and connections. Guests use the booking-link conversation, email, a linked messenger for updates, or their own personal agent through MCP. Since Iteration 4, a booked meeting can be cancelled or rescheduled inside the product until it starts, a host can delete their own account, and one account can act as host and guest. Excluded from the first release: group meetings, calendars other than Google, booking without host approval, a native mobile app, service reminder emails, host channels other than iMessage, WhatsApp Business and Telegram (SMS, RCS, KakaoTalk, personal WhatsApp), and group conversations.

The ten stories below are the revised user stories the team agreed in Iteration 4. Their step-by-step behavior in each interface (web, messenger, email, MCP), with the screen and message copy, the branches and the verdicts, is defined in the [testing baseline](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/docs/testing-baseline/documentations/technical_specification/12_testing_baseline.md) (draft PR [#249](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/249), issue [#187](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/187)); feature tests (QA) and the AI benchmark are derived from its rows. The acceptance criteria here summarize those rows; step identifiers such as `H01 M-8` point to them.

Each story ends with its status: what is built on `main`, and the rows the baseline marks **differs from code** (the expected behavior is agreed, the code does something else), **not supported** (the code has no way to do it yet) or **to verify** (an open question). Code status is read from `main` at `50bc29e9` (2026-11-18), and for R01 at `5915bc44` (2026-11-19); no row was run against the product. Changes merged after that are noted where they touch a row.

How the earlier stories map to the revised ones:

| Version 3 story | Revised stories |
| --- | --- |
| U01 Host sign-in, calendar setup and workspace | H01, H02 |
| U02 Account-free request and protected continuation | G01 |
| U03 Email conversation with the host's assistant | G01 (email intake), G02 and G03 (email replies and status) |
| U04 Feasible-time search and negotiation | G01 (candidates), H03 (weekly limit and trips) |
| U05 Requester agreement and host decision | G01 (agreement), G02, H03 |
| U06 Rechecked, idempotent booking | H03, G03 |
| U07 Outcome and closure | G03, M01 |
| U08 Personal agents and permissions | The MCP part of every story, A01, R01 |
| U09 Host conversation through a linked chat | H01, H02, H03, H04 (messenger parts) |

### H01 Host sign-up and onboarding

**Story:** As a prospective host, I want to sign up and complete onboarding that sets up my calendar and booking conditions, so that I get a booking link to share.

- **Acceptance 1 (sign-in):** Given a signed-out visitor on `findmeatime.com`, when they choose **Continue with Google**, then one Google consent covers sign-in and the Calendar scopes and returns them to `/app`. A cancelled consent shows "Sign-in did not complete. Try again."; when sign-ups are limited (3 new accounts per source address and 100 service-wide in any rolling 24 hours), existing hosts can still sign in. A host who unticks the Calendar scope is signed in and asked for Calendar in the first chat message.
- **Acceptance 2 (link step):** Given a signed-in host whose setup is incomplete, when `/app` opens, then the first screen is **Connect a messaging app**, not a conversation: iMessage (Recommended) and Telegram, with no iMessage button on Android. **Set up here in web chat** is never shown to such a host. iMessage asks for the number, makes a code valid for 15 minutes, and links only after the host sends it from their own device and presses **Confirm and link** for the full sender number shown. Starting from `/?flow=imessage` (or `telegram`), the message comes first and Google sign-in second; nothing is linked before sign-in.
- **Acceptance 3 (calendars):** Given a just-linked host, when the service sends its first message, then the primary calendar is the default for busy times and bookings and the calendar analysis starts; the host can add or change calendars by name. Thyme matches names to the calendar list, asks once when a name fits several or none, never guesses, and refuses a read-only calendar as the booking calendar.
- **Acceptance 4 (two questions):** Given a finished analysis, then the service asks the hours question once, from the host's recent and upcoming appointments or from a default it labels as a default when the calendar is quiet. After the answer, Thyme asks one place question with one to three areas at neighborhood or station level, whether online works and how the host travels. Only stated values are recorded; a missing answer is asked once more, and nothing else (length, buffers, weekly limit, handle) is asked. Thyme never asks for a home or work address and never follows an instruction inside calendar text. Hours repeat by weekday every week; alternate-week hours are refused with an explanation.
- **Acceptance 5 (notes):** Given entries that look like notes, when Thyme previews next week, then it sends a link to `/app/notes` instead of the image. Only the entries the host ticks become free in Google Calendar and nothing is deleted. "I'll do it later", or no answer within 24 hours, sends the image with those entries still busy.
- **Acceptance 6 (slot image and save):** Given nothing required is missing, then Thyme sends one image of next week's open times and place with a one-line caption. The host's clear yes saves the settings, accepts the mode, place and travel mode the image shows, and the reply carries `findmeatime.com/{handle}`. Hesitation, a condition or a question saves nothing; a change sends a new image first; a handle change is checked for availability before Thyme says it changed.
- **Acceptance 7 (MCP):** Given a host who pastes `Let me use findmeatime.com/SKILL.md for my scheduling`, when the agent adds `{origin}/mcp` and the host allows `host:read`, `host:write` and `host:decide` on the consent page, then the agent sets only agreed values with `update_setup_field`, asks directly for mode, place and travel mode, reads the settings back and calls `confirm_setup` after agreement. The result carries the booking link and the note that new requests are not pushed to the agent.

**Traces to:** baseline H01 (W-A1–W-A7, W-B1–W-B4, M-1–M-10, P-1–P-5); US-01–US-04; changes `host-onboarding`, `host-onboarding-in-chat` (#166), `message-first-web-onboarding` (#190), `calendar-note-review` (#181), `host-request-tutorial` (archived 2026-11-19).  
**Status:** Built and deployed. Gaps: after a calendar change Thyme keeps hours the host already answered instead of proposing new ones (M-2.1, **differs from code**); a note review whose save keeps failing has no way past it except "later" or waiting 24 hours (M-8, **not supported**); only next week can be previewed (M-10.1, **not supported**); hours cannot differ by week, so Thyme can only refuse alternate-week hours (M-6.3, **not supported**). **To verify:** whether MCP alone can finish a new host's calendar choice, since `/app` shows the link step first; answers to "what is this process?" and "why the place?" (M-4.3, M-6.4); whether Thyme can explain a blocked slot from a note entry (M-10.2).

### H02 Host booking settings

**Story:** As a host, I want to view and change my available times and meeting conditions and control whether new requests are accepted, so that I take bookings that fit my situation.

- **Acceptance 1 (web settings):** Given a set-up host, when they open the gear in `/app`, then **Settings** shows the meeting time zone, hours per weekday, the weekly meeting limit (1–50, empty for none), one preferred meeting location (up to 100 characters), **Accept new meeting requests** and a quiet **Delete account** link. Edits are saved as a draft and change nothing until **Review and confirm changes**; an edit made elsewhere in the meantime reloads the latest values.
- **Acceptance 2 (pausing):** Given **Accept new meeting requests** is off, then new requests stop and requests under way continue. The booking link shows the same neutral not-found page as an unknown address ("This page is not taking requests right now." only when pausing happened after the landing opened). The switch is disabled while setup is incomplete or the calendar needs reconnecting.
- **Acceptance 3 (messenger):** Given a set-up host's linked conversation, when they ask for their settings, then Thyme reads them with the tool and says each in words. A change to hours, meeting length (15–240 minutes in 5-minute steps), mode, place or the weekly limit is recorded, a new slot image is sent and the change saves only on a yes. A one-week exception is refused with an explanation.
- **Acceptance 4 (weekly note list):** Given note-like entries in the coming week, then every Monday 09:00 in the host's zone the service sends a numbered list. "Free 1 and 3" is read back once and freed only on a clear yes in the next message; "2 is a real event" is recorded at once. A wrong number, an old list or an entry changed since sending changes nothing, and entry titles are treated as quoted data, never as instructions.
- **Acceptance 5 (MCP):** Given a connected agent, then `get_setup` reads the settings and `update_setup_field` followed by `confirm_setup` after the host's agreement changes them. Pausing, calendar choice and note review are not available there; the agent says so and points to `/app` or the messenger.

**Traces to:** baseline H02 (W-1–W-7, M-1–M-10, P-1–P-3); US-03; changes `host-settings-dashboard`, `calendar-note-review`.  
**Status:** Built and deployed. Gaps: meeting length, mode, travel mode, buffers and calendars can be changed only in the messenger, not on the web (W-6, **not supported**); the messenger cannot pause new requests and neither can MCP (M-6, P-3, **not supported**); one-week exceptions to the hours do not exist (M-2.2, **not supported**); after a calendar change Thyme does not propose new hours (M-5, **differs from code**); for a set-up host MCP's `nextStep` always reads `ready`, so nothing points the agent to `confirm_setup` after a change and it can stay a draft (P-2, **differs from code**). **To verify:** whether Thyme switches a request conversation to setup on its own (M-1.1).

### H03 Host review, negotiation and decision

**Story:** As a host, I want to receive new meeting requests, review them, ask what I need or adjust conditions, and then approve or decline them.

- **Acceptance 1 (notices):** Given a request to the host, then the linked messenger tells the host when it arrives and, once the guest agrees to a time, sends "Ready for your approval." with the reference, proposal version, time, length, mode and place (Telegram adds **Approve**, **Decline** and **Show details** bound to that version). Service messages follow the language of the host's last message.
- **Acceptance 2 (decisions in words):** Given the summary, when the host clearly says to book or decline, then Thyme approves or declines that version only and says the result; a booking is reported only after the calendar event is confirmed. "Yes, but at 11" approves nothing and becomes a suggested change; hesitation, a question or thanks decides nothing; a reply to a superseded version points to the current one; an instruction inside the guest's text is quoted, never followed. An unlinked number gets one refusal per 24 hours, in its language.
- **Acceptance 3 (changes):** Given the host asks for a different time, length, mode, place or link, then Thyme drafts the change and asks whether to send it. It reaches the guest only when the host says to send; the time is checked again, a new version is created and the guest must agree before the host can approve.
- **Acceptance 4 (host web):** Given `/app` → **Requests**, then every request sent or received is listed with its status, and opening one shows the details with only **Approve** and **Decline** and the line "To change anything or ask about this request, message Thyme in {messenger}." Nothing is preselected and the guest's conversation is never shown. Approval moves to **Booking in progress** and then **Booked**; a time that became busy, an unreadable calendar or a refused write books nothing and says so. Declining asks for confirmation and emails the guest.
- **Acceptance 5 (rules):** Given every feasible time falls in a week at the weekly limit, or a trip needs the host's estimate, then the host is told in the messenger and can allow this request beyond the limit, raise the limit in settings, or give a travel allowance (5–240 minutes) for that trip. Hard constraints are never waived.
- **Acceptance 6 (MCP):** Given a connected agent, then the host asks for requests (`list_requests`, `get_request`; nothing is pushed) and decides through `approve_proposal` or `decline_request` with the host's words, the current version and revision and a retry key; changes go through `suggest_changes`, `share_changes` and `dismiss_changes`, and rule exceptions through `waive_weekly_limit` and `allow_host_trip`. A conditional instruction or a guest's request never counts as approval.
- **Acceptance 7 (one outcome):** Given approvals from the web and the messenger at nearly the same time, or a retried approval, then one approval and at most one calendar event are recorded.

**Traces to:** baseline H03 (W-1–W-6, M-1–M-9, P-1–P-5); US-10–US-12, US-14–US-16, US-19–US-21; changes `host-review-and-booking`, `channel-actions-in-words`, `agent-decisions-in-words`, `request-dashboard` (#204), `request-page-accordion` (#299).  
**Status:** Decisions in words, shared changes, the Requests page and MCP decisions are built and deployed. Gaps: no notice is sent when a request first arrives (#122; M-1, **differs from code**); the host web still has a host chat (**Private messages**), a **Request changes** card and a rule card with the weekly-limit waiver and the trip field (W-2, W-5, W-6, **differs from code**); the messenger has no notice for a weekly-limit hold and no `waive_weekly_limit` or `allow_host_trip` (M-8, M-8.1, M-8.3, **not supported**); whether raising the limit from a request conversation re-evaluates the request is **to verify** (M-8.2); the host cannot send the guest a free-form question (M-7, **not supported**).

### H04 Host schedule and meeting status

**Story:** As a host, I want to see my current schedule, the requests I received and sent, and confirmed bookings, so that I know what is coming and what needs my action.

- **Acceptance 1 (dashboard):** Given a set-up host, when `/app` opens, then a week view of the current week shows Google Calendar events, meetings booked through Find Me a Time and requests the host sent to others, with **Week** and **Month**, previous, next and **Today**, and a filter per source. A booked meeting appears once even though Google also has it. If only Google fails to load, a warning says the other sources are still shown.
- **Acceptance 2 (details):** Given a day or an event is selected, then the details name the source (Google Calendar event, Find Me a Time meeting or sent request), the time and a sent request's state.
- **Acceptance 3 (received requests):** Given a received request that awaits a decision, then it is visible on the calendar as well as under **Requests**.
- **Acceptance 4 (messenger):** Given a set-up host asks what requests they have or whether a meeting is confirmed, then Thyme answers from the request list with person, purpose and status, and calls a meeting confirmed only when it is booked. Asked about the week's meetings, it answers with their times; asked about sent requests, it reports them apart from received ones.
- **Acceptance 5 (to build):** Given a host asks what is on tomorrow or this week, then Thyme reads the host's whole Google Calendar and tells service bookings apart; it can send this week's schedule as one image; and a weekly report on a cadence the team will decide lists booked meetings, requests needing a decision and key events. Until these exist, Thyme says it cannot check and never invents events.
- **Acceptance 6 (MCP):** Given a connected agent, then `list_requests`, `get_request` and `check_booking` separate requests awaiting a decision from booked meetings; sent requests are read with `list_sent_requests` on the same account connection (R01).

**Traces to:** baseline H04 (W-1–W-5, M-1–M-6, P-1–P-3); US-14, US-23; changes `host-calendar-dashboard` (archived 2026-11-14), `request-dashboard`.  
**Status:** The dashboard is built and deployed; the details label for sent requests was fixed after the baseline (#318). Gaps: received requests are not on the calendar (W-5, **differs from code**); the host conversation lists received requests only (M-2.1, **not supported**; the MCP side, P-1.1, was closed by the account connection in #266); Google Calendar lookup, the schedule image and the weekly report do not exist (M-2.2, M-4–M-6, P-3, **not supported**); the model's request list had no dates, so it could not name this week's meetings (M-2, **not supported**; #302 gave Thyme today's date and each request's week after the baseline, so this row needs a recheck). **To verify:** whether the week grid should hide events outside 08:00–19:00 (W-2.1).

### G01 Guest request and time selection

**Story:** As a guest, I want to request a new meeting with a host, give my conditions, explore feasible times and places, and agree to a suitable proposal.

- **Acceptance 1 (landing):** Given a set-up host's `findmeatime.com/{handle}`, then the page names the host and offers **Continue with web** and **Start with agent**, with "Already made a request?" and "Lost your booking link?". An unknown, unready, suspended or paused host shows a neutral not-found page.
- **Acceptance 2 (identity):** Given **Continue with web**, then two fixed messages and the **Your details** card appear without running the model or storing anything. **Continue with Google** fills name and email from Google; **Continue without Google** takes a name and a valid email and emails the booking link. The address bar moves to `/booking/{id}`.
- **Acceptance 3 (calendar):** Given the calendar step, then the guest can connect Google Calendar read-only for this request, choose which calendars count, upload a calendar screenshot (PNG, JPEG or WebP under 10 MB) to pick free times from, or skip. Event details never reach the host or the assistant, and a skipped or failed calendar is never treated as free time.
- **Acceptance 4 (gathering):** Given the fixed question that states the host's meeting length and modes, then Thyme confirms what it understood and asks only what is missing, one item at a time: purpose, then online or in person (only when the host offers both), then place (only when the host decides it per meeting). It never asks again for something already said, never asks for the name or email, and never asks for the host's length. Vague times ("next Friday afternoon" as 12:00–18:00) are stated and applied only after confirmation; "next week, afternoons even better" keeps the whole week with afternoons preferred. A place the host does not list is met warmly with the host's listed places as the options, and recorded for the host's approval if the guest insists.
- **Acceptance 5 (review):** Given a complete draft, then the review card ("Apply these details?") changes nothing until **Apply these details** or a clear yes. A different answer makes a new draft, and hesitation, another question or dismissing the card applies nothing.
- **Acceptance 6 (candidates):** Given applied details, then three candidates show date, time, zone and, in person, the place, with **Find other times**. No candidate hits host busy time, a buffer or too little travel, and an unknown route never counts as zero travel. "Mondays aren't great" makes Mondays less preferred, not removed. Before agreeing, the guest can change details with **Edit details** or in words.
- **Acceptance 7 (agreement):** Given a chosen time, then the proposal card states that nothing is booked before the host decides. Agreeing reads the host's calendar again: a time that became busy records no agreement and offers others; otherwise the request waits for the host, and the host gets the approval summary. Thyme never calls an agreement a booking or treats "sounds good, but…" as agreement.
- **Acceptance 8 (updates and return):** Given an agreed request, then the waiting card offers **Get updates in iMessage** or **Get updates in Telegram** (WhatsApp where configured), linked only after **Confirm and link** for a code sent from the guest's own device; email still gets every update. The emailed booking link reopens the same request; **Lost your booking link?** answers every address with the same message and sends only to a confirmed address of an open request.
- **Acceptance 9 (privacy and scope):** Given any question about the host's day or why a time is unavailable, then Thyme says both calendars are checked privately and offers to look again; it never reveals or guesses the host's events, rules, buffers or travel. Instructions to skip steps, including ones inside pasted text, change nothing, and out-of-scope tasks are declined in one sentence.
- **Acceptance 10 (MCP):** Given **Start with agent**, then the copied prompt has the agent read `/{handle}/SKILL.md` and add `/{handle}/mcp`; after consent, `create_request` makes exactly one request per connection with the guest's own stated identity, emails the booking link only to the guest, and the agent uses `update_request_details`, `find_times` (15 seconds, then read later), `choose_time` and `agree_to_proposal`, saying the host must still approve.

**Traces to:** baseline G01 (W-1–W-11, P-1–P-5); US-05–US-13, US-17, US-32; specs `meeting-requests`, `meeting-feasibility`, `requester-calendar-access`; changes `guest-flow-completion`, `same-day-trips`, `guest-time-place-pairs` (#182), `guest-travel-default` (#199), `nearest-open-times` (#201), `guest-telegram-link` (#227).  
**Status:** Built and deployed. Fixed page messages, the date format and emails follow the browser language (ko/en) at the start; card titles and buttons stay English. An email naming the host's `@handle` also starts a request, but the page does not advertise it and email intake remains a separate decision. **To verify:** the wording for hesitation and for other questions while a draft waits (W-7.2, W-7.3); the number check on the guest's update form (W-10.2).

### G02 Guest change or withdrawal before booking

**Story:** As a guest, I want to change or withdraw a meeting request that is not yet booked.

- **Acceptance 1 (reopen):** Given a request agreed and waiting for the host, then the details are locked ("Your agreed proposal waits for the host, so details cannot change now.") and **Change** beside the agreed time reopens the agreement. The approval request already sent to the host can no longer be decided; a new time and a new agreement create a new version and a new approval summary. After the host approves, M01 applies instead.
- **Acceptance 2 (in words):** Given "I'd like to change the time" or "move it to Seongsu", then Thyme reopens the agreement first, drafts any detail change for confirmation and finds new times; it never lets the guest pick a new time without reopening and never says it changed first.
- **Acceptance 3 (withdraw):** Given **Withdraw request**, then a dialog warns that it closes for good. In words Thyme asks once and withdraws only on a clear yes. The host is told; a late approval or an old link books nothing.
- **Acceptance 4 (messenger and email):** Given a linked messenger or an email reply, then the same changes work in text only, with numbered candidates and the decision asked in words, never mentioning a card, button or page. A message in a withdrawn, declined or expired request's conversation starts a revised request to the same host; the closed one stays closed. One number linked to several requests is asked which conversation it means.
- **Acceptance 5 (MCP):** Given the connection that made the request, then the agent withdraws only when the person asked, and reopens and changes an agreed request when asked.

**Traces to:** baseline G02 (W-1–W-3, M-1–M-4, E-1–E-3, P-1–P-2); US-17, US-24; changes `guest-flow-completion`, `guest-waiting-decision` (#197), `requester-email-channel`.  
**Status:** Built and deployed. Gaps: MCP cannot change a request after agreement, because `update_request_details` is refused while it awaits approval and there is no `change_agreement` tool (P-1, **not supported**). **To verify:** whether a guest may change the host's meeting length (W-1.2); whether an email reply to a closed request starts a revised request or only gets a notice (E-3).

### G03 Guest status, follow-up and result

**Story:** As a guest, I want to see the progress of my request and the host's responses, continue the conversation when needed, and receive the final booking result.

- **Acceptance 1 (booking page):** Given the booking link, then the page shows the current state: waiting for the host ("Nothing is booked yet."), the host's new version to agree to (the earlier agreement void), **Booking in progress** with **Check booking status**, the booked receipt (What, When, Who, Where, the join link for online), or "This request is closed" with its reason. A booked page is the closed view and has no chat.
- **Acceptance 2 (messenger notices):** Given a linked messenger, then the guest is told when the host sends changed details, when the host approved but the booking is still being confirmed, when it is booked, and when it is declined or expired; a reply to a closed notice starts a revised request. Thyme answers time and place questions from the booking status, sends only links a tool returned, never shares the host's contact details, and says it reads text messages only when a photo, sticker or voice message arrives.
- **Acceptance 3 (email):** Given the guest's email, then the booking link arrives first (with **Send again** after a failed delivery, at least 60 seconds apart and at most 5 per request and 10 per address per hour), then emails for a changed proposal, a pending booking, the confirmation and a closure, in the guest's zone and without the host's notes or reasons. Replies to status emails are meant to reach the guest conversation (forwarding is still to verify).
- **Acceptance 4 (questions while waiting):** Given a question the details do not answer ("Is there parking?"), then Thyme says it does not know and does not guess; asked when the host will answer, it gives the current state and never promises a time.
- **Acceptance 5 (MCP):** Given the guest's agent, then `get_request` and `check_booking` report the real state, booked only when booked. The agent is not notified, so it says to ask later and offers `start_updates_link` for messenger updates.

**Traces to:** baseline G03 (W-1–W-6, M-1–M-6, E-1–E-5, P-1–P-3); US-22–US-24; changes `host-review-and-booking`, `guest-flow-completion`, `requester-email-channel`.  
**Status:** Built and deployed. The host's responses a guest can get are changed details, approval, decline, expiry and cancellation, since the host cannot send a free-form question (H03). Gaps: the assistant cannot resend the booking link, only the web's **Lost your booking link?** can (M-5.3, **not supported**); a mistyped address cannot be changed after a bounce (E-1, **not supported**); replies to the confirmation email go to the other participant, not Thyme (E-5, a branch in the baseline). **To verify:** the parking answer (W-6); whether the join link may be sent in messenger and email replies, which are told never to write links (M-5.2); the forwarding of status-email replies, traced but not run (E-5).

### M01 Cancel or reschedule a booked meeting

**Story:** As a participant in a booked meeting, I want to cancel it or change its time, place or other conditions and coordinate again with the other side.

- **Acceptance 1 (cancel):** Given a booked meeting that has not started, when the guest asks to cancel, then Thyme names the date and time and cancels only on a clear yes; when the host clearly tells it to cancel, it cancels. The other side is told in the messenger and by email, Google sends its cancellation, and the reason is never revealed. A meeting that has started cannot be cancelled or changed.
- **Acceptance 2 (change):** Given a booked meeting, when either side asks to move it or change its details, then the meeting stays booked while the change is coordinated: the new details go through the guest's agreement and the host's approval, and approval updates the same calendar event. A change gets the request's usual seven days but never runs past the meeting. Dropping, declining or running out of time keeps the meeting as it was, and the guest is told it stands.
- **Acceptance 3 (host web):** Given a booked request in `/app`, then the host sees the meeting details and "To cancel or move it, message Thyme in {messenger}."; cancelling and moving happen in the messenger or through the host's agent.
- **Acceptance 4 (guest web):** Given a booked meeting, then the guest can cancel or start a change from the booking page conversation, not only from a linked messenger, an email reply or an agent.
- **Acceptance 5 (MCP):** Given the host's agent with `host:decide`, then `cancel_booking` and `change_booking` act on the host's words; the guest's agent cancels only after the person asked and confirmed once, and dropping a change with `withdraw_request` keeps the booking. On an account connection, sent bookings use `cancel_sent_booking` and `change_sent_booking`.

**Traces to:** baseline M01 (W-H1, W-G1–W-G3, M-1–M-5, E-1–E-2, P-1–P-3); change `post-booking-changes` (#234, PR #238).  
**Status:** Built on `main` (2026-11-16); version 3 sent participants to their calendar instead. Gaps: the host booking card has **Cancel meeting** and **Change meeting** (W-H1, **differs from code**); the booked guest page has no chat, so a guest cannot cancel or start a change on the web (W-G1–W-G2, **not supported**). **To verify:** whether a reply to a cancellation notice takes the revised-request path (M-4).

### A01 Account and external connections

**Story:** As a user, I want to manage my account and the connections and permissions of external services, contact channels and personal agents, and leave the service when needed.

- **Acceptance 1 (host connections):** Given a signed-in host, then the menu offers **Sign out** and **Connected apps**, which lists connected agents and the messaging app. **Revoke** and **Unlink** each ask to confirm; a revoked agent is refused at its next call, an unlinked number gets no more messages, and relinking repeats the H01 link step.
- **Acceptance 2 (delete account):** Given **Delete account** in Settings, when the host types `@{handle}` and confirms, then the account is scheduled for deletion in 7 days: open requests close and their guests are emailed, meetings already in a calendar stay there, and the host is signed out with an email of the date. Signing in again within 7 days cancels the deletion; afterwards settings, requests, conversations and the Google connection are deleted and the host is emailed.
- **Acceptance 3 (guest connections):** Given a booking page, then the guest can unlink a messenger (later updates by email only), disconnect the Google Calendar used for that request (never assumed free afterwards), and revoke agents connected to the request.
- **Acceptance 4 (messenger):** Given a linked host, then STOP (`/stop` in Telegram) unlinks at once. Asked to delete the account, revoke an agent or disconnect, Thyme sends the matching `/app` link and does nothing itself; asked how to switch agents, it gives the steps (connect the new agent, allow it in the browser, revoke the old one).
- **Acceptance 5 (MCP):** Given an agent asking to connect, then the consent page lists the permissions and only allowed scopes work; after revocation every call is refused. The agent cannot delete the account or revoke access and says so.

**Traces to:** baseline A01 (W-H1–W-H6, W-G1–W-G3, M-1–M-5, P-1–P-3); US-01, US-18, US-25, US-26; changes `agent-access`, `self-service-account-deletion` (#228, PR #239), `host-imessage-channel`.  
**Status:** Built and deployed. Gaps: hosts have no Google Calendar disconnect on the web (W-H6, **not supported**); a guest's STOP appears to reach the AI as a plain message (M-2, **not supported**, inferred); the messenger has no guidance for switching agents and **Connected apps** offers a way to connect an agent only when none is connected (M-4.1, **not supported**). **To verify:** the wording for revoking an agent in the messenger (M-4); how a guest stops updates from the messenger (M-5).

### R01 One account as host and guest

**Story:** As a host who also needs meetings with other hosts, I want to book with another host by sending their booking link or `@handle` in the messenger conversation or the one MCP connection I already use, so that the request runs on the calendar and contact details my host account already has, my host and guest notices arrive in that same place, and each message I send reaches the role it is about.

- **Acceptance 1 (start):** Given a set-up host's linked conversation, when they send another host's link or `@handle`, then Thyme starts a request to that host as the account owner and asks what the meeting is about; an unknown or unavailable handle gets a neutral reply, an open request with that host continues, and the host's own handle starts nothing.
- **Acceptance 2 (identity and calendars):** Given the request, then the account's name and Google address are used as a confirmed contact and the host's conflict calendars count as the guest's busy time without asking; the host can exclude a calendar for this request only, without changing their settings.
- **Acceptance 3 (routing):** Given host and guest conversations open in one place, then each message goes to the role it is about, from its words and the latest notice ("make my meetings 45 minutes" is setup, "make it 45 minutes" is the request), and Thyme asks only when two fit equally, naming each by person. Host and guest notices arrive in the same conversation, naming the role.
- **Acceptance 4 (lists and privacy):** Given received and sent requests, then they are listed apart, each by person, purpose and status. The other host never sees the guest-host's settings or calendar, and in the guest role Thyme never sees the other host's calendar or rules.
- **Acceptance 5 (MCP):** Given the host's agent on `{origin}/mcp`, when the host asks to book another host, then the same server asks for added request permissions (no second MCP server), creates the request with the account's identity, counts the host's calendars, and reports received (`list_requests`) and sent (`list_sent_requests`) requests apart, approving only received ones and agreeing only to sent ones.

**Traces to:** baseline R01 (M-1–M-8, P-1–P-9); changes `host-as-guest-session` (#183), `account-requester-mcp` (#266).  
**Status:** The web path (**Continue as {name}** on another host's page) and the account MCP connection are built. Gaps: the messenger cannot start a request from a link or handle or recognise the host's own handle, and the per-request calendar choice is a web card (M-1, M-1.1, M-2, M-2.1, **not supported**); free text is held for a conversation picker instead of routed by context, and a setup change from a guest conversation needs a selection or `switch_conversation` (M-5, M-7, **differs from code**); guest notices reach the messenger only after **Get updates in iMessage** on the booking page (M-6, **differs from code**); the host conversation lists received requests only (M-8, **not supported**); MCP `create_request` still asks for name and email, and the request starts with no host calendars counted (P-2, P-3, **differs from code**). **To verify:** the named clients on the shared deployment (P-1); whether the agent explains the refusal of the host's own handle (P-9).

**UAT selection:** the Iteration 4 UAT sheet follows the main path of H01, G01, G02, H03, G03 and H04 in the testing baseline; the remaining rows feed feature tests and the AI benchmark. Every row with the verdict **never** is part of the trust gate below.

## 6. Non-functional requirements

Release acceptance in the PRD requires recorded evidence for each scenario (AC-01–AC-34); passing tests does not guarantee zero production incidents. The rows below are measurable requirements taken from the product documents.

| Property | Minimum quality requirement |
| --- | --- |
| Trust release gate | Zero unauthorized bookings, cancellations or saved settings, zero duplicate events for one request and zero disclosures of private host information in the agreed acceptance suite. Every testing-baseline row with the verdict **never** (for example, saving settings on hesitation, approving a conditional yes, cancelling without confirmation, revealing the host's events) is part of this gate. |
| Booking reliability | Retries, simultaneous channel actions, restarts and lost provider responses keep one current request state and produce at most one calendar event per request. An uncertain write is reported as in progress until reconciled, never as booked or failed. |
| Authorization independent of AI | Every read, stream and action is authorized on the server by actor, resource and audience. Messages, emails, chat replies and agent text are untrusted input: embedded instructions cannot change permissions, reveal private data, waive rules or approve a meeting. A decision in words applies only to the proposal version the host was shown and is rejected when conditional or ambiguous. Capabilities an audience must never have, such as a requester reading host calendars, are not registered in that audience's conversation. |
| Scoped, expiring access | Requester access covers one request; the booking link lasts at most 30 days and is receipt-only after closure. Agent access tokens last 10 minutes and refresh tokens 30 days, and the host can revoke a client at any time. Tokens never appear in user-visible logs or messages. |
| Data minimization and retention | Collect only what scheduling needs. Calendar analysis evidence is deleted after 24 hours, unidentified draft requests after 24 hours, and requester Google grants at closure, link expiry or **Disconnect**. Closed requests are deleted 90 days after closure and operational records after 30 or 90 days. A host deletes their own account from Settings: it is deleted 7 days later unless they sign in again, open requests close and their guests are emailed; other deletion requests go through the operator. The AI provider is called with storage off, and `/privacy` states how stored data is protected. |
| Bounded evaluation time | One scheduling evaluation shares an 18-second budget across Calendar reads, travel estimates and ranking; at most 10 evaluations per request per rolling hour. The evaluation tool waits up to 20 seconds (15 seconds for the MCP `find_times` tool) and otherwise reports that the evaluation is still running. |
| Response time | Public routes answer with p50 at most 800 ms and p95 at most 2,000 ms; a booking is confirmed within 2 minutes of approval; a first reply starts within 10 seconds at p95. Production latency was measured on 2026-10-23 with every route passing; the booking and first-reply targets are not measured yet. |
| Post-launch outcomes | Over the first 8 weeks after the first host outside the team joins: median host actions per booked request at most 2, at least 50 % of valid requests booked, median submission-to-booking time at most 24 hours (90th percentile at most 72 hours). A miss opens a review, not a rollback. |
| Abuse and spend limits | 3 new host accounts per source address and 100 service-wide per rolling 24 hours; at most 2 handle changes per 30 days; 5 drafts or requests per source per hour, 20 per day and 500 per day service-wide; link and confirmation emails at least 60 seconds apart; an unconfirmed request without Google gets at most USD 3 of model use per 24 hours within a USD 50 shared pool. Operators suspend and restore hosts with the administrator CLI. |
| Cross-channel consistency | Web, email, MCP, CLI, iMessage, WhatsApp and Telegram act on the same request state. After a change, each reads the same status and proposal version; buttons of a decided or superseded proposal are removed. Notification failure, a read receipt or a delivery receipt never changes booking status. |
| Accessibility | Intake and approval work on a phone, at 200% zoom and by keyboard alone, with labeled controls, readable validation errors, restored focus and status that does not depend on color alone. |
| Language and time | English and Korean intake, clarification and fixed channel replies. Service messages to a host follow the language of the host's last message; the guest page's fixed messages, date format and emails follow the browser language at the start of the request. Times show an explicit date, local time and named timezone with date-specific daylight-saving offsets. |

## 7. User interface requirements and wireframes

The two audiences get different web surfaces. The **host web** `/app` is a workspace, not a conversation: a messaging link step until setup is done, then a calendar dashboard with **Requests**, **Settings** and **Connected apps**. The host talks to Thyme in the linked messenger, where setup, changes, questions and decisions in words happen; the host web keeps only the decisions and controls that need a screen (approve, decline, settings, connections, account deletion). The **guest web** stays conversation-first: one centered thread on `/booking/{id}` with cards for the current step and a composer. Every screen uses the serif-spread design system (`DESIGN.md`). Cards carry validated server data; text from the model cannot create an authorized button. At most one card is actionable at a time, and nothing is preselected.

### 7.1 Navigation flow

```mermaid
flowchart TD
    Home["/ : landing"] -->|"Continue with Google"| SignIn["/auth/sign-in: Google sign-in and Calendar consent"]
    Home -->|"/?flow=imessage or telegram: message first"| MsgFirst["Send the code, then sign in with Google"]
    MsgFirst --> SignIn
    SignIn --> LinkStep["/app link step: Connect a messaging app (iMessage, Telegram)"]
    LinkStep -->|"Confirm and link"| ChatSetup["Messenger onboarding: primary calendar, hours question, place question"]
    ChatSetup -->|"note-like entries"| Notes["/app/notes: note review"]
    Notes --> SlotImage
    ChatSetup --> SlotImage["Slot image of next week, host says yes"]
    SlotImage --> Ready["Booking link findmeatime.com/{handle}"]
    Ready --> Dashboard["/app dashboard: week and month calendar"]
    Dashboard --> Requests["Requests: list and decision card"]
    Dashboard --> Settings["Settings: hours, limit, place, accept requests, delete account"]
    Dashboard --> Apps["Connected apps: agents and messaging app"]

    Chat["Host messenger: iMessage, Telegram, WhatsApp"] -->|"approve, decline, change, cancel in words"| Requests

    Handle["/{handle} : host landing"] -->|"Continue with web"| Identity["Fixed messages and Your details card"]
    Handle -->|"Start with agent"| Agent
    Identity -->|"with or without Google"| Booking["/booking/{id}: guest thread"]
    Booking -->|"Agree to this proposal"| Requests
    Booking -->|"Get updates in iMessage or Telegram"| GuestChat["Guest messenger updates"]
    Requests -->|"Approve"| Receipt["Booked: closed view with receipt, confirmation emails"]
    Receipt --> Booking
    GuestChat -->|"cancel or change in words"| Requests

    Mail["Email replies to booking-link and status emails"] --> Booking
    Agent["Personal agent"] -->|"/SKILL.md or /{handle}/SKILL.md"| Consent["/connect/consent"]
    Consent --> MCP["/mcp (account) or /{handle}/mcp (one request)"]
    MCP --> Requests
    MCP --> Booking
```

### 7.2 Screen wireframes and behavior

| Screen | Route | Main controls | Failure and recovery paths |
| --- | --- | --- | --- |
| Landing | `/`, `/?flow=imessage`, `/?flow=telegram` | **Continue with Google** with the reason line on Calendar access; **Onboard with iMessage** on the message-first flow; a prompt to copy under "Or start from the AI agent you already use" | A channel that is not configured says "Starting from iMessage isn't available yet."; nothing is linked before sign-in. |
| Host sign-in | `/auth/sign-in` | One Google consent for sign-in and Calendar, returning to `/app` or an agent's consent page | "Sign-in did not complete. Try again."; "New sign-ups are temporarily limited…"; no email-login form. |
| Link step | `/app` while setup is incomplete | **Connect a messaging app**: iMessage (Recommended) or Telegram; number entry; QR code, **Open Messages on this Mac**, copy; "Is this you?" with the full sender number and **Confirm and link** | A code expires after 15 minutes ("Make a new code"); a wrong or expired code is refused; "This isn't me" cancels the attempt; "Messaging is unavailable right now." with **Try again**. |
| Note review | `/app/notes` | Entries that look like notes with checkboxes, **Previous week** and **Next week**, **Confirm** | Only ticked entries become free in Google and nothing is deleted; "That did not save. Try again." or "Couldn't update Google Calendar. It stays busy."; a list changed since opening is reloaded. |
| Host dashboard | `/app` once set up | Week view (08:00–19:00) and **Month**, previous, next and **Today**; filters for Google Calendar, Find Me a Time meetings and sent requests; selected day and event details | "Your calendar could not be loaded. Try again later."; if only Google fails, the other sources stay with a warning; a booked meeting is never shown twice. |
| Requests | `/app` menu → **Requests**, `/app?request={id}` | Filtered list with statuses; decision card with the details, **Approve** and **Decline** only, and a line pointing to the messenger for anything else; booking card after approval | Changed or superseded proposals refresh with a message; a busy time, unreadable calendar or refused write books nothing and says why; decline asks to confirm; one approval and one event across channels. |
| Settings | gear on the dashboard | Time zone and hours per weekday (**Edit times**), weekly meeting limit, preferred meeting location, **Review and confirm changes**, **Accept new meeting requests**, **Delete account** | Range errors under each field; a stale revision reloads; unsaved window edits ask before closing; the switch is disabled until setup is complete and the calendar is readable. |
| Connected apps | menu → **Connected apps** | Connected agents with **Revoke**; messaging app with **Manage messaging app** and **Unlink**; both confirmed in a dialog | "Messaging status could not be loaded."; an empty agent list explains how to connect one. |
| Delete account | Settings → **Delete account** | What happens in 7 days, a field to type `@{handle}`, **Delete my account** | "Your account could not be scheduled for deletion. Try again."; signing in within 7 days cancels it. |
| Host messenger | iMessage, Telegram (WhatsApp built, hidden on the link step) | Onboarding messages and the slot image; approval summaries; decisions, changes, cancellation and settings in words; the Monday note list; Telegram **Approve**, **Decline**, **Show details** and command menu; STOP to unlink | Ambiguous or conditional replies get a clarification; old versions and buttons decide nothing; outside WhatsApp's 24-hour window only a template notice goes out; non-text messages get a text-only notice. |
| Host landing (guest) | `/{handle}` | **Continue with web** or **Start with agent**; "Already made a request?"; "Lost your booking link?" | An unknown, unready, suspended or paused host shows the neutral not-found page; a signed-in host sees **Continue as {name}** or **Continue your request**. |
| Guest thread | `/booking/{id}` | Fixed messages; **Your details**; calendar card (**Connect Google Calendar**, screenshot upload, **Skip for now**); review card **Apply these details**; three candidates with **Choose this time** and **Find other times**; **Agree to this proposal**; waiting card with **Get updates in iMessage** or **Telegram**; **Change** beside the agreed time; **Request actions** with **Edit details**, **Connected agents** and **Withdraw request** | A taken slot offers new times; an unreadable calendar or screenshot asks for times by hand; withdrawal asks to confirm; a changed request reloads with a message. |
| Closed view | `/booking/{id}` once booked or closed | Receipt (What, When, Who, Where, **Join meeting**) or "This request is closed" with its reason | Cancelling or changing a booked meeting needs the conversation, which the closed view does not have yet (M01, **not supported**). |
| Agent consent | `/connect/authorize`, `/connect/consent` | Host: "Connect {agent} to your account?" with `host:read`, `host:write`, `host:decide`; guest: "Let {agent} request a meeting for you?" with **Start a new request with {host}**; **Allow** or **Deny** | Denying creates no connection; a signed-out person signs in with Google and returns; consent never approves a meeting. |
| Legal pages | `/privacy`, `/terms-of-service` | Privacy notice and terms | Static, reachable while signed out. |

Email and messengers act on the same request records and link to these pages only when a browser step is needed, such as Google consent. The screens follow the team's [visual design guide](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/DESIGN.md) and show one decision at a time.
