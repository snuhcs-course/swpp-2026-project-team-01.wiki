
# Requirements and Specifications

**Service Name:** Find Me a Time ([findmeatime.com](https://findmeatime.com))

**Version:** 3.0  
**Last updated on:** 2026-11-06

## Contents

- [1. Document revision history](#1-document-revision-history)
- [2. Project abstract](#2-project-abstract)
- [3. Customers and product direction](#3-customers-and-product-direction)
- [4. Competitive landscape](#4-competitive-landscape)
- [5. Functional requirements as user stories](#5-functional-requirements-as-user-stories)
- [6. Non-functional requirements](#6-non-functional-requirements)
- [7. User interface requirements and wireframes](#7-user-interface-requirements-and-wireframes)

This page summarizes the team's product documents for course review. The [one-pager](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/01_one_pager.md), [PRD](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/02_product_requirements.md), [user stories](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/user_experience/02_user_stories.md) and [capability specifications](https://github.com/snuhcs-course/swpp-2026-project-team-01/tree/main/openspec/specs) are authoritative; FR, AC, US and D identifiers below refer to them, and D numbers belong to the OpenSpec change named beside them. Implementation status comes from the [acceptance record](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/technical_specification/07_acceptance_record.md), the [decision log](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/technical_specification/08_decision_log.md) and the [provider setup](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/technical_specification/03_provider_setup.md) on `main` as of 2026-11-06. Work that is still in an open pull request is marked as such.

## 1. Document revision history

| Version | Date | Key changes |
| --- | --- | --- |
| 1.0 | 2026-10-09 | Initial version |
| 2.0 | 2026-10-23 | Aligned with the current product documents: product name, Google-only calendar, channels, stories U01–U09, competitor matrix, measurable requirements and current screens |
| 3.1 | 2026-11-10 | Host onboarding moves into iMessage and WhatsApp (`host-onboarding-in-chat`, issue #166): the web only links the phone and signs in with Google; the primary calendar is the default; Thyme asks two questions (hours from the calendar scan of four weeks before and after, place with meeting and travel mode) and sends next week's open slots as one image, and the host's yes saves the settings; starter hours become weekdays 10:00–20:00; the weekly meeting limit is no longer inferred and stays off unless the host sets one. U01, U09, the navigation flow and the setup screens updated |
| 3.0 | 2026-11-06 | Iteration 3 status: host iMessage, WhatsApp and Telegram channels (FR-37–FR-42, AC-29–AC-34); host decisions in the host's own words in linked chats and through host agents; Android hosts in scope; the completed conversational guest flow (agent or web start, revised requests, guest updates in iMessage and WhatsApp); calendar recheck at agreement; timetable image upload, the settings panel and same-day trip grouping; the host no longer reads the requester conversation; PRD speed, conversion and retention targets replace the team-proposed rows; navigation and screens updated |

## 2. Project abstract

Hosts such as investors, founders and professors receive many requests for external one-to-one meetings. A free calendar slot is not enough to answer them: focus time, priorities, location and the trip to the next commitment all matter, and booking pages leave the host to gather details and negotiate alternatives by hand. Requesters, in turn, guess at a busy person's availability, exchange several messages to converge on a time and re-enter the same details on every booking page.

Find Me a Time is an AI scheduling agent for external one-to-one meetings. Its assistant, **Thyme**, gathers the meeting details, finds times that pass the host's Google Calendar, rules and travel checks, negotiates with the requester, and books only after the host explicitly approves the current proposal.

A host signs in with Google, connects Google Calendar and confirms scheduling rules that Thyme suggests from their calendar. They then share a booking link such as `findmeatime.com/dodo`. Day to day the host can stay in one private chat they link: **iMessage**, **WhatsApp** or **Telegram**. Thyme sends request summaries there, and the host asks questions, suggests changes and approves or declines in their own words. The web workspace `/app` and the host's own personal agent reach the same requests.

A requester needs no account: they talk to Thyme on the host's page, hand the link to their own personal agent, or write to the product's email inbox, and they can get updates and reply in iMessage or WhatsApp once a time is agreed. Every channel works on the same request, the same current proposal and the same decision record. Private calendar details, preferences and host discussions never reach the requester.

## 3. Customers and product direction

### 3.1 Initial users

Every meeting has one **host**, who owns the calendar and the final decision, and one **requester** (guest), who asks for the host's time.

| User | Typical situation | Need |
| --- | --- | --- |
| Host: VC investor, founder or professor | Frequent external one-to-one meetings across locations and time zones. | Delegate repetitive coordination while keeping the final decision and protecting focus and travel time. |
| Requester | A founder pitching an investor, a student asking a professor, a partner or candidate meeting a founder; often a one-time contact in another city or time zone. | Explain the meeting, agree on a time and receive a confirmed invitation without registering or exposing their own calendar. |
| Host's personal agent | An authenticated agent the host connects. | Read authorized request details, prepare the host's decision and carry it out only when the host says so in their own words. |
| Requester's personal agent | An agent the requester hands the booking link to. | Submit and negotiate one request within the requester's delegated authority. |

Host devices: the MVP first targeted hosts with an iPhone and iMessage (decided 2026-10-07). On 2026-11-02 the team added Android hosts through an opt-in private **WhatsApp** conversation on Photon's WhatsApp Business platform. After Meta disabled the WhatsApp Business account on 2026-11-03 (restored after review on 2026-11-04), the team also added a private **Telegram** chat with `@findmeatime_bot` for hosts on any device (decided 2026-11-04). A host links one chat at a time, and the responsive web app at `/app` stays available without any of them. The link card follows the device: an Android phone gets **Connect WhatsApp** (or Telegram when WhatsApp is not configured); an iPhone, iPad or Mac gets iMessage with **Use WhatsApp instead** and **Use Telegram instead**; other computers are asked which app the host uses. Anyone can open a requester link on any device.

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

The first release covers one host and one external requester per meeting, Google Calendar only, with a booking-link conversation, requester email, personal agents through MCP and a CLI, one opt-in host messaging channel (iMessage, WhatsApp added 2026-11-02, or Telegram added 2026-11-04), and requester updates in iMessage or WhatsApp. Excluded from the first release: group meetings, calendars other than Google, booking without host approval, moving existing events, a native mobile app, automated rescheduling or cancellation after booking, service reminder emails, host channels other than iMessage, WhatsApp Business and Telegram (SMS, RCS, KakaoTalk, personal WhatsApp, host proposal email), requester chat apps other than iMessage and WhatsApp, WhatsApp templates for requesters, and group conversations.

The nine stories below group the 32 user stories in the product documents (US-01–US-32, unchanged). The WhatsApp and Telegram channels added FR-37–FR-42 and AC-29–AC-34 under U09. Each story lists the identifiers it traces to and its status on 2026-11-06.

### U01 Host sign-in, calendar setup and workspace

**Story:** As a host, I want to sign in with Google and confirm scheduling rules that Thyme suggests from my calendar, in my linked chat or on the web, so that my booking link works only with settings I have approved.

- **Acceptance 1:** Given a person with a Google account, when they sign in with Google, then one active host account is created without an invitation or approval step, and signing in again creates no second account. There is no email/password, one-time code or magic-link login. New host accounts are limited to 3 per source address and 100 service-wide in any rolling 24 hours.
- **Acceptance 2:** Given a signed-in host in `/app`, when they connect Google Calendar, then Thyme recommends which calendars to check for conflicts and which writable calendar receives bookings, explains why, and the host confirms or changes each choice. Given a host with a linked iMessage or WhatsApp chat, a usable Calendar grant and no saved calendars, then the primary calendar is saved as the conflict calendar and the booking destination, the chat says which calendar is used, and the host adds or changes calendars in words; a read-only calendar is refused as the destination.
- **Acceptance 3:** Given saved calendars, when the first scan of the past and next four weeks completes, then Thyme suggests meeting windows, note-like entries to exclude and preferred places, each with its evidence and sample size, or clearly labeled starter defaults when evidence covers fewer than 5 meetings. Meeting windows count meetings with guests and located appointments: one weekday range from the second-earliest start to the second-latest end, rounded to the hour, a weekend day only with two events, and Monday–Friday 10:00–20:00 as the starter default. No weekly meeting limit is inferred: it stays off unless the host sets one, and the chat setup does not mention it unless the host brings it up. A limit the host sets counts only meetings booked through Find Me a Time by default; the host can choose to count every meeting with guests. Meeting mode and place, and for in-person meetings the travel mode and extra travel buffer, are asked explicitly. Only **Confirm and save proposed settings** on the web, or the host's yes to the slot image in the linked chat (Acceptance 7), saves policy.
- **Acceptance 4:** Given a host who does not keep their regular schedule in Google Calendar, when they choose **Upload a timetable** and pick a PNG, JPEG or WebP image of up to 10 MB, then Thyme reads it into editable weekly hours that the host reviews before saving; nothing from the image is used until confirmed.
- **Acceptance 5:** Given setup is incomplete or the host is suspended, when anyone opens the host's `/{handle}` or tries to publish through the web, MCP, CLI or API, then no booking link works. The link appears only after confirmed rules, a timezone, a unique handle and a writable booking destination. After setup, the settings panel (gear in `/app`) edits weekly windows and the **Accept new meeting requests** switch.
- **Acceptance 6:** Given Calendar access is revoked or a read fails, when an action needs Calendar data, then it stops with a reconnect action; unavailable data is never treated as free time.
- **Acceptance 7 (setup in the chat):** Given a host who linked iMessage or WhatsApp and signed in with Google from Thyme's link, when the analysis settles, then the chat asks the hours question once ("캘린더를 보니 평일엔 9시부터 저녁 10시까지 보통 약속이 있으시네요. 미팅 가능 시간을 평일 9시~22시로 잡아둘까요?"), and after the host's answer Thyme asks one place question that suggests areas from the host's calendar locations at the level of a neighborhood or a station and also asks whether online works and how the host travels; only a missing answer is asked again. Every other setting keeps its inferred value or starter default. Thyme then sends next week's open slots and their place as one image with a one-line caption; the host's yes saves the settings, accepting the meeting mode, place and travel mode the image shows, and the reply carries the booking link. A change after the image needs a new image before saving, and a location written as an instruction changes nothing.

**Traces to:** US-01–US-04, US-31; FR-01–FR-04, FR-35; AC-09, AC-26, AC-28; changes `host-onboarding`, `host-settings-dashboard`, `host-schedule-image`, [`host-onboarding-in-chat`](https://github.com/snuhcs-course/swpp-2026-project-team-01/tree/feat/host-onboarding-in-chat/openspec/changes/host-onboarding-in-chat) (issue [#166](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/166)).  
**Status:** Sign-in, setup and the workspace are built and deployed (Phases 1–2). Timetable upload (PR #121) and the settings panel are built; the remote OCR provider check and the settings change's task list are still open. The Google OAuth app is still in testing mode, so only listed test users can sign in until Google verifies it. Setup in iMessage and WhatsApp (Acceptance 2's default calendar, the hours rule of Acceptance 3, and Acceptance 7) is in open PR #175 on branch `feat/host-onboarding-in-chat` (issue #166, 2026-11-10); delivery of the image on a real iPhone and WhatsApp account is not yet checked.

### U02 Account-free request and protected continuation

**Story:** As a requester with a host's booking link, I want to explain my meeting in a conversation without creating an account, so that I can return to the same request safely.

- **Acceptance 1:** Given a ready host's `/{handle}`, when the requester opens it, then they choose **Start with agent** (a prompt to paste into their own agent) or **Continue with web**. The web start shows two fixed messages and the identity card; nothing is stored until the requester continues.
- **Acceptance 2:** Given the identity card, when the requester chooses **Continue with Google** or **Continue without Google** with a name and email, then a request starts that the host cannot see until details are complete, the address bar changes to `/booking/[bookingId]` in place, and one email carries the booking link and an optional confirmation link. No account is created. Thyme then asks for the purpose.
- **Acceptance 3:** Given missing or ambiguous details such as "next Friday afternoon", an unclear place or a missing timezone, when Thyme reviews them, then it asks one focused question in English or Korean and shows the extracted details before using them. Each answered card becomes the requester's own reply with **Change**, and the current details stay in the **Request details** panel. The requester may answer cards in words instead of tapping them.
- **Acceptance 4:** Given a booking link, then it is the only credential for that request: it opens no other request, lasts at most 30 days and shows only the receipt after closure. **Resend my booking link** sends the current link only to a confirmed address and answers every input with the same generic message.
- **Acceptance 5:** Given the requester optionally connects Google Calendar, when times are evaluated, then their busy times and their own travel are checked privately and never shown to the host or any agent. Skipping, declining or a failed read leaves manual availability, never assumed free time.

**Traces to:** US-05–US-07, US-32; FR-05–FR-08, FR-36; AC-01, AC-11, AC-12, AC-27; specs `meeting-requests` and `requester-calendar-access`; change `guest-flow-completion`.  
**Status:** Built and deployed (Phase 3, archived 2026-11-02; the conversational guest flow completed in PR #75). An unconfirmed request without Google has at most USD 3 of model allowance per 24 hours inside a USD 50 shared pool. Production acceptance evidence and requester Google consent with a test user are pending.

### U03 Email conversation with the host's assistant

**Story:** As a requester who prefers email, I want to arrange the meeting by writing to Thyme, so that I can coordinate from my inbox without an account.

- **Acceptance 1:** Given a ready host, when the requester writes to `findmeatime@agentmail.to` with the host's `@handle` in the subject, then an authenticated first message creates the request with the sender as an unconfirmed contact, Thyme replies in the same thread, and the creation email sends the booking link to that address.
- **Acceptance 2:** Given an email thread, when the requester replies, then the text joins the same requester conversation as the web. Status notices come from the product inbox without the booking link and can be answered by reply. Browser steps such as Calendar consent, choosing a time and agreeing continue at the booking link.
- **Acceptance 3:** Given a request started on the web with a confirmed address, when the requester chooses **Continue by email** and sends the one-time `FMAT-` code as the first message of a new thread within 30 minutes, then that thread is bound to the request. A forwarded or late copy voids the code, and **Unlink email** ends the binding.
- **Acceptance 4:** Given an unauthenticated sender, a reply that selects a superseded option, or a closed request, when a message arrives, then it grants no access and cannot book. A reply after a decline, expiry or withdrawal starts a revised request to the same host instead.

**Traces to:** US-05, US-07; FR-05, FR-08; AC-05, AC-11; change `requester-email-channel` D1–D11 (Phase 7).  
**Status:** Built with local evidence (Phase 7). The product inbox is blocked by AgentMail's three-inbox limit, so the webhook and production evidence are pending; the landing no longer advertises the email start.

### U04 Feasible-time search and negotiation

**Story:** As a requester, I want options that fit the host's calendar, rules and travel, so that I can choose a real meeting time without seeing the host's private events.

- **Acceptance 1:** Given a complete request, when Thyme evaluates times, then every candidate passes busy times on the selected host calendars, the duration, meeting windows, focus rules and buffers before AI ranking. The model cannot add an infeasible candidate or relax a rule. Candidates are shown three at a time with **Find other times**.
- **Acceptance 2:** Given an in-person meeting, when a slot is free, then it is offered only if Google Routes travel from the nearest commitment before it and to the nearest one after it on the same day, each plus the host's buffer, both fit. The requester's own trips are checked the same way when they connected Calendar. A missing place, unsupported route or failed estimate stays unresolved until clarified or until the host confirms a manual allowance of 5–240 minutes (in 5-minute steps) for that one leg; it never counts as zero travel.
- **Acceptance 3:** Given a far in-person meeting and a host who turned on **group trips by day**, when candidates are ranked, then days the host is already out that way come first; the preference never removes a feasible candidate.
- **Acceptance 4:** Given no candidate satisfies a preference such as the weekly meeting limit, when evaluation ends, then the host privately sees the reason and can choose **Allow this request beyond my weekly limit**, change a rule or decline. The requester sees a neutral message without event titles, places or rules. Hard constraints cannot be waived.
- **Acceptance 5:** Given parties in different time zones, when a candidate is shown, then each sees the same instant as an explicit date, local time and named timezone; an ambiguous or nonexistent local time around a daylight-saving change is resolved before selection.

**Traces to:** US-10–US-13; FR-10–FR-15; AC-02, AC-03, AC-12; spec `meeting-feasibility`; change `same-day-trips`.  
**Status:** Built and deployed (Phases 3–4). Bookings made outside Find Me a Time no longer count toward the weekly limit by default (PR #78). The same-day trip ranking is built in the engine (PR #106), but its setup field is not, so no host can turn it on yet. The live Google Routes check has not run.

### U05 Requester agreement and host decision

**Story:** As a host, I want my approval to apply only to the exact proposal the requester agreed to, so that edits or stale replies cannot create a meeting nobody accepted.

- **Acceptance 1:** Given the requester chooses a time, when they review the people, purpose, date and time with timezone, duration, mode and place or meeting link and agree (with **Agree to this proposal** or in words), then the host's conflict calendars are read again. If the slot is still free, version V is agreed and the status becomes Awaiting host approval, not booked; if it is now busy, no agreement is recorded and new times are offered.
- **Acceptance 2:** Given an agreed V, when the host opens the request at `/app?request={requestId}`, then they see the complete proposal and Thyme's private explanations under **Private with Thyme**, and **Approve this proposal**, **Request changes** and **Decline**. Nothing is preselected. The host does not read the requester's conversation with Thyme.
- **Acceptance 3:** Given a linked chat or a connected host agent, when the host clearly approves or declines V in their own words (or with a decision button in Telegram or WhatsApp), then the same decision is recorded for V only. A conditional reply such as "yes, but at 11" approves nothing.
- **Acceptance 4:** Given **Request changes**, when the host shares revised details, then the time is checked again, a new version is created and the requester must agree to it before the host can approve. A decline may name days that no longer work, which a revised request leaves out.
- **Acceptance 5:** Given a superseded, declined, withdrawn or expired proposal, when an old link, email reply, chat reply, button or retried action tries to agree or approve, then nothing is booked and the current proposal or status is shown.

**Traces to:** US-14, US-15, US-17; FR-16, FR-17, FR-19, FR-27; AC-04, AC-05, AC-13; changes `host-review-and-booking` (Phase 4), `agreement-calendar-recheck`, `channel-actions-in-words`.  
**Status:** Built and deployed (Phase 4; one production booking checked on 2026-10-22). The calendar recheck at agreement (PR #99) and the removal of the requester conversation from the host view (PR #98) are merged. Open PR #102 adds a read-only **In iMessage** or **WhatsApp** tab beside **Private with Thyme** for the host's own forwarded channel messages.

### U06 Rechecked, idempotent booking

**Story:** As a host, I want booking to follow a fresh check and create at most one event, so that conflicts, retries and lost responses cannot produce a wrong or duplicate meeting.

- **Acceptance 1:** Given current agreement and host approval for the same version, when booking starts, then agreement, approval and feasibility are checked again; a new busy event, changed rule or missing agreement stops booking and returns the request for revision.
- **Acceptance 2:** Given repeated approvals, simultaneous web, chat and agent actions, or two requests competing for one slot, when they are processed, then one consistent result is recorded and at most one calendar event is created. An offered candidate does not reserve time; competing requests are coordinated and rechecked at booking time.
- **Acceptance 3:** Given Google's response to the event creation is lost, when the service retries, then the request shows **Booking in progress** while it reads the event by the identifier stored before dispatch, and it never creates a second event. **Check booking status** starts another check, and the requester receives one "still in progress" email if the booking is unconfirmed after 15 minutes.
- **Acceptance 4:** Given a definitively rejected write, then the failure and a retry or reconnect action are shown, and a retry checks agreement, approval and feasibility again.

**Traces to:** US-20–US-22; FR-20–FR-22; AC-06–AC-08; change `host-review-and-booking` D2, D4, D9 (Phase 4).  
**Status:** Built and deployed (Phase 4).

### U07 Outcome and closure

**Story:** As a participant, I want an accurate final status and matching meeting details, so that I can rely on the booking or know that the request has ended.

- **Acceptance 1:** Given a confirmed event, when booking completes, then the request is Booked, the event sits in the host's booking-destination calendar with the requester as attendee and a Google Meet link for online meetings, and both parties receive a confirmation email (and a notice in a linked chat). The requester's booking link shows the receipt with **Join meeting**, and the conversation stays open read-only for questions.
- **Acceptance 2:** Given a confirmation email that fails after booking, then the request stays Booked, the email is retried without creating another event and the delivery failure is shown separately.
- **Acceptance 3:** Given an open request, when the requester withdraws before booking begins or the host declines, then the request closes and late replies cannot book it. A request expires 7 days after creation or at the end of the requested window, whichever comes first. A closed request can continue as a revised request to the same host, up to 10 in one chain. Withdrawal during an uncertain write does not claim the event was prevented.
- **Acceptance 4:** Given a booked meeting, when either person needs to move or cancel it, then the product directs them to their calendar. Automated rescheduling, cancellation and service reminder emails are not part of the first release; the event keeps the calendar's default reminders.

**Traces to:** US-23, US-24; FR-09, FR-23; AC-09, AC-13; changes `host-review-and-booking`, `guest-flow-completion`.  
**Status:** Built and deployed (Phase 4); revised requests and the read-only conversation after booking are merged (PR #75). Reading the requester's copy of the confirmation and Google's invitation in a real inbox is pending.

### U08 Personal agents and permissions

**Story:** As a host or requester who uses a personal AI agent, I want to hand scheduling to it with one pasted prompt, so that it works on the same request as the web without gaining broader permissions.

- **Acceptance 1:** Given a requester pastes `Let me schedule a meeting with findmeatime.com/dodo` (or chooses **Start with agent**), when the agent reads `/dodo/SKILL.md` and the requester allows a one-request grant on the consent page, then the agent creates exactly one request (an exact retry returns the same one), the booking link goes only to the requester's email, and the agent asks only for missing details.
- **Acceptance 2:** Given a requester's agent with the `request:decide` permission, when it selects a time within its delegation, then it may agree and withdraw for the requester but never supplies host approval, and it reports a meeting only after booking is confirmed.
- **Acceptance 3:** Given a host pastes `Let me use findmeatime.com for my scheduling` or runs `fmat login --host`, when they sign in, review and optionally narrow the requested permissions and choose **Allow**, then the client can use only those host operations. **Revoke** under **Connected agents** ends its access, and expired, revoked, wrong-resource or Google tokens are rejected.
- **Acceptance 4:** Given a host's agent with `host:decide` ("Approve and decline requests when you tell the agent to"), when the host clearly tells it to approve or decline, then it calls `approve_proposal` or `decline_request` with the host's words (`hostInstruction`, 1–500 characters, not stored), the expected revision and a retry key. It never decides on its own judgment, because a requester asked, or on a conditional instruction; connecting an agent or reading a skill document never approves a meeting.
- **Acceptance 5:** Given a client that cannot fetch the skill document, connect or show the current proposal, then the flow names the actual limitation and offers web continuation, never an invented connection or booking.

**Traces to:** US-08, US-09, US-16, US-25–US-30; FR-18, FR-24, FR-25, FR-29–FR-34; AC-10, AC-14, AC-15, AC-19–AC-25; changes `agent-access` (Phase 5), `agent-decisions-in-words`.  
**Status:** MCP endpoints, OAuth consent and the `fmat` CLI are built with local evidence (Phase 5). Host-agent decisions in words replaced the old `request_host_decision` review link (PR #156); the host-approval evaluation (2026-11-05) recorded no wrong decision. Production checks for the named clients (Dots, Muse, Instinct, ChatGPT, Codex, Claude, Claude Code) are pending; an unresolved client blocks release.

### U09 Host conversation through a linked chat

**Story:** As a host, I want request summaries and decisions in one private chat on my phone (iMessage, WhatsApp or Telegram), so that I can handle requests without opening the website.

- **Acceptance 1 (iMessage):** Given a signed-in host, when they choose **Connect iMessage**, enter their number (registered with Photon's shared line), send the one-time code from their own iMessage and press **Confirm and link** for the sender shown in full, then that conversation is linked. After sign-in a full-screen link step offers **Open Messages**, a QR code, **Copy**, **Open Messages on this Mac** and **Set up here in web chat**. The contact card is shared after linking; read marks, typing and a ❤️ tapback acknowledge messages.
- **Acceptance 2 (WhatsApp, Telegram):** Given a signed-in host, when they choose **Connect WhatsApp** (number, then `wa.me`) or **Connect Telegram** (`t.me/findmeatime_bot?start=<code>`, then **Start**), and press **Confirm and link**, then that chat is linked and any earlier channel link ends after confirmation. WhatsApp sends only a template notice outside Meta's 24-hour window. Telegram and WhatsApp add **Approve** and **Decline** buttons (and **Show details** in Telegram) bound to one proposal version.
- **Acceptance 3:** Given a linked host, when a request needs attention, then a private summary goes only to that chat. The host asks questions, switches requests, suggests changes such as "Make it next week", shares or dismisses suggested changes, finishes setup (two questions, then a yes to the image of next week's open slots, as in U01 Acceptance 7), and approves or declines in their own words; changed details need the requester's agreement again. Replies never ask the host to type a command, and fixed replies follow English or Korean.
- **Acceptance 4:** Given an ambiguous or conditional "yes", a reply or button for an old proposal, an unlinked sender, a group conversation, another platform's event or a Telegram request without the webhook secret, then nothing is approved and the host gets a clarification or the current proposal.
- **Acceptance 5:** Given a replayed message or button after a service restart, a rate limit, a blocked bot or a failed notification, then at most one booking results, nothing is resent as a duplicate and the delivery failure stays visible in `/app`.
- **Acceptance 6 (requester side):** Given an agreed proposal, when the requester chooses **Get updates in iMessage** or **Get updates in WhatsApp** and enters their number, then status notices and replies for that one request continue there (no WhatsApp templates for requesters; outside the window the notice is suppressed and email carries it).

**Traces to:** US-18, US-19; FR-26–FR-28, FR-37–FR-42; AC-16–AC-18, AC-29–AC-34; changes `host-imessage-channel` D1–D28, `imessage-number-registration`, `host-whatsapp-channel`, `host-telegram-channel`, `channel-actions-in-words`, `guest-whatsapp-link`, [`host-onboarding-in-chat`](https://github.com/snuhcs-course/swpp-2026-project-team-01/tree/feat/host-onboarding-in-chat/openspec/changes/host-onboarding-in-chat) (issue [#166](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/166)).  
**Status:**
- **iMessage (Phase 6):** built; the production number on Photon's shared Free-plan line has been live since 2026-11-04 (up to 10 registered users). The controlled-iPhone run of AC-16–AC-18 is pending. D27–D28 are in open PR #102.
- **WhatsApp (Phase 9):** deployed to production on 2026-11-04 on +1 555-701-1140 after the account was restored. Templates are not yet approved, and no real WhatsApp event or Android acceptance run has been recorded.
- **Telegram (Phase 10):** linking, buttons and channel behavior are built on `main` (PRs #113, #127, #130); production deployment waits on the bot token, webhook registration and migration.
- **Requester updates:** iMessage and WhatsApp updates are built (PRs #75, #92, #139).
- **Setup in the chat:** in open PR #175 on branch `feat/host-onboarding-in-chat` (issue #166, 2026-11-10); on Telegram the slot preview is sent as text.

**UAT selection status:** U02, U04, U05, U06, U07 and U08 are the proposed UAT candidates, matching the [Testing Documentation](Testing-Documentation); with U09 now built, the team will decide whether a linked-chat scenario joins them. Two model evaluations add evidence for the trust gate: the guest defense evaluation (2026-11-04, 23 of 25 cases passing three of three runs, all six criteria met) and the host approval evaluation (2026-11-05, no wrong decisions, 48 of 51 cases passing on the first run).

## 6. Non-functional requirements

Release acceptance in the PRD requires recorded evidence for each scenario (AC-01–AC-34); passing tests does not guarantee zero production incidents. The rows below are measurable requirements taken from the product documents.

| Property | Minimum quality requirement |
| --- | --- |
| Trust release gate | Zero unauthorized bookings, zero duplicate events for one request and zero disclosures of private host information in the agreed acceptance suite. |
| Booking reliability | Retries, simultaneous channel actions, restarts and lost provider responses keep one current request state and produce at most one calendar event per request. An uncertain write is reported as in progress until reconciled, never as booked or failed. |
| Authorization independent of AI | Every read, stream and action is authorized on the server by actor, resource and audience. Messages, emails, chat replies and agent text are untrusted input: embedded instructions cannot change permissions, reveal private data, waive rules or approve a meeting. A decision in words applies only to the proposal version the host was shown and is rejected when conditional or ambiguous. Capabilities an audience must never have, such as a requester reading host calendars, are not registered in that audience's conversation. |
| Scoped, expiring access | Requester access covers one request; the booking link lasts at most 30 days and is receipt-only after closure. Agent access tokens last 10 minutes and refresh tokens 30 days, and the host can revoke a client at any time. Tokens never appear in user-visible logs or messages. |
| Data minimization and retention | Collect only what scheduling needs. Calendar analysis evidence is deleted after 24 hours, unidentified draft requests after 24 hours, and requester Google grants at closure, link expiry or **Disconnect**. Closed requests are deleted 90 days after closure and operational records after 30 or 90 days; deletion on request goes through the operator. The AI provider is called with storage off, and `/privacy` states how stored data is protected. |
| Bounded evaluation time | One scheduling evaluation shares an 18-second budget across Calendar reads, travel estimates and ranking; at most 10 evaluations per request per rolling hour. The evaluation tool waits up to 20 seconds (15 seconds for the MCP `find_times` tool) and otherwise reports that the evaluation is still running. |
| Response time | Public routes answer with p50 at most 800 ms and p95 at most 2,000 ms; a booking is confirmed within 2 minutes of approval; a first reply starts within 10 seconds at p95. Production latency was measured on 2026-10-23 with every route passing; the booking and first-reply targets are not measured yet. |
| Post-launch outcomes | Over the first 8 weeks after the first host outside the team joins: median host actions per booked request at most 2, at least 50 % of valid requests booked, median submission-to-booking time at most 24 hours (90th percentile at most 72 hours). A miss opens a review, not a rollback. |
| Abuse and spend limits | 3 new host accounts per source address and 100 service-wide per rolling 24 hours; at most 2 handle changes per 30 days; 5 drafts or requests per source per hour, 20 per day and 500 per day service-wide; link and confirmation emails at least 60 seconds apart; an unconfirmed request without Google gets at most USD 3 of model use per 24 hours within a USD 50 shared pool. Operators suspend and restore hosts with the administrator CLI. |
| Cross-channel consistency | Web, email, MCP, CLI, iMessage, WhatsApp and Telegram act on the same request state. After a change, each reads the same status and proposal version; buttons of a decided or superseded proposal are removed. Notification failure, a read receipt or a delivery receipt never changes booking status. |
| Accessibility | Intake and approval work on a phone, at 200% zoom and by keyboard alone, with labeled controls, readable validation errors, restored focus and status that does not depend on color alone. |
| Language and time | English and Korean intake, clarification and fixed channel replies; emails in each recipient's language. Times show an explicit date, local time and named timezone with date-specific daylight-saving offsets. |

## 7. User interface requirements and wireframes

The web app is one responsive, conversation-first page per audience: a centered conversation with cards for the current step and a composer, with no dashboard or persistent sidebar. Every screen uses the serif-spread design system adopted on 2026-11-04 (`DESIGN.md`). Cards carry validated server data; text from the model cannot create an authorized button. At most one card is actionable at a time; answered cards fold into the person's own reply with **Change**, and finished steps such as a linked channel or **Ready** fold into small rows.

### 7.1 Navigation flow

```mermaid
flowchart TD
    Home["/ : product page"] -->|"Sign in with Google"| SignIn["/auth/sign-in"]
    Home -->|"/?flow=imessage, whatsapp or telegram"| SignIn
    SignIn --> Callback["/auth/callback"]
    Callback --> LinkStep["Link step: iMessage, WhatsApp or Telegram, or set up here"]
    LinkStep -->|"linked"| ChatSetup["Setup in iMessage or WhatsApp: default calendar, hours question, place question, slot image, yes"]
    ChatSetup -->|"ready"| Links["Booking link and skill link"]
    LinkStep -->|"Set up here in web chat"| App["/app : host chat with Thyme"]
    App -->|"setup incomplete"| Setup["Web setup cards: Calendar or timetable, suggestions, Confirm settings"]
    Setup -->|"ready"| Links
    App -->|"ready"| Review["/app?request={requestId}: Private with Thyme"]

    Chat["Host chat: iMessage, WhatsApp, Telegram"] -->|"/photon/webhook, /telegram/webhook"| Review

    Handle["/{handle} : public host page"] -->|"Continue with web"| Identity["Fixed messages and identity card"]
    Handle -->|"Start with agent"| Agent
    Identity -->|"Continue with or without Google"| Booking["/booking/[bookingId] : guest thread"]
    Booking <-->|"Continue with Google, Connect Google Calendar"| Google["/connections/google/start and callback"]
    Booking -->|"Agree to this proposal"| Review
    Booking -->|"Get updates in iMessage or WhatsApp"| GuestChat["Guest chat updates"]
    Review -->|"Approve: click, words or button"| Receipt["Booked: receipt and confirmation emails"]
    Receipt --> Booking

    Mail["Email to findmeatime@agentmail.to"] --> Booking
    Agent["Personal agent or fmat CLI"] -->|"/SKILL.md or /{handle}/SKILL.md"| Consent["/connect/authorize, /connect/consent"]
    Consent --> MCP["/mcp or /{handle}/mcp"]
    MCP --> Review
    MCP --> Booking
```

### 7.2 Screen wireframes and behavior

| Screen | Route | Main controls | Failure and recovery paths |
| --- | --- | --- | --- |
| Product page | `/`, `/?flow=imessage`, `/?flow=whatsapp`, `/?flow=telegram` | **Continue with Google**; channel start links; an agent section that links `/SKILL.md` | Shows no booking links that do not exist; a channel that is not configured is not offered. |
| Host sign-in | `/auth/sign-in` | Google sign-in only, returning to `/app`, the link step or an agent's consent page | Pending, invalid or expired sign-in shows a readable error and retry; no email-login form. |
| Link step | after `/auth/callback` | Number entry; **Open Messages**, QR code, **Copy**, **Open Messages on this Mac**; **Use WhatsApp instead**, **Use Telegram instead**; **Set up here in web chat** | A code sent from another sender or posted in a group voids the attempt; the host can always continue in the web. |
| Host chat, web setup | `/app` | **Connect Google Calendar**; calendar selection with reasons; **Upload a timetable**; suggestion cards with **Use this**, **Adjust** or **Choose my own**; **Confirm and save proposed settings** or **Edit** | Calendar denial or a failed read shows reconnect and keeps the saved draft; booking links appear only after server-confirmed readiness; a suspended host sees a neutral unavailable state. |
| Host chat, requests | `/app?request={requestId}` | Request cards under **Private with Thyme**; **Approve this proposal**, **Request changes**, **Decline**; **Allow N minutes for this trip**; **Allow this request beyond my weekly limit**; channel cards (**Connect iMessage/WhatsApp/Telegram**, **Confirm and link**); settings gear with weekly windows, **Accept new meeting requests**, **Connected agents** with **Revoke**, and **Sign out** | Stale proposals refresh before a decision; duplicate clicks reuse one action; **Booking in progress** offers **Check booking status**; delivery failure, including a refused or uncertain chat send, is shown apart from booking status. |
| Host chat apps | iMessage, WhatsApp, Telegram | Setup in words: the default-calendar notice, the hours question, one place question (place, meeting mode, travel), the image of next week's open slots with a one-line caption, and the booking link after the host's yes; summaries and replies in words; WhatsApp **Approve**/**Decline** buttons; Telegram **Approve**, **Decline**, **Show details** and the `/requests`, `/review`, `/help`, `/stop` menu | Ambiguous or conditional replies get a clarification; stale buttons or replies decide nothing; a yes to an image of an older review saves nothing until a new image is sent; outside WhatsApp's window only a template notice goes out. |
| Public host page | `/{handle}` | **Start with agent** or **Continue with web**; fixed messages; identity card with **Continue with Google** or **Continue without Google**; timezone chip with **Change time zone**; **Resend my booking link** | An unknown, unready, paused or suspended host shows a neutral unavailable view with no private information. |
| Guest thread | `/booking/[bookingId]` | **Request details** panel; answered cards with **Change**; **Connect Google Calendar** or **Skip for now**; candidates three at a time with **Choose this time** and **Find other times**; **Agree to this proposal**; **Get updates in iMessage** or **Get updates in WhatsApp**; **Request actions** with **Edit details** and **Withdraw request**; **Continue by email**; after booking, the receipt with **Join meeting** | No match leads to clarification or alternatives; a slot taken before agreement offers new times; an unavailable Calendar is never free time; a closed request can continue as a revised request; an unknown or expired link shows the generic unavailable view with **Resend my booking link**; a model failure keeps the draft text and offers **Recover conversation**. |
| Agent consent | `/connect/authorize`, `/connect/consent`, `/connect/code` (CLI) | Client and redirect host, permission checkboxes the person can narrow, **Allow** and **Deny**; for requesters, **Start a new request with {host}** or connect an existing booking link | Denying creates no connection; a signed-out host gets **Sign in with Google** and returns to the same consent. Consent never grants Calendar access or approves a meeting. |
| Legal pages | `/privacy`, `/terms-of-service` | Privacy notice (stored data, retention, Google data use) and terms | Static pages, reachable while signed out. |

Requester email and the chat apps use the same request records and link to these pages when a browser step is needed, such as Google consent or choosing a time. The screens follow the team's [visual design guide](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/DESIGN.md) and show one decision at a time.
