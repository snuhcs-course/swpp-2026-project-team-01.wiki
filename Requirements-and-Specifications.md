# Requirements and Specifications

**Service:** Find Me a Time ([findmeatime.com](https://findmeatime.com)) · **Team 01** · **Version 6.0** · 2026-12-12

This is the final version of the product requirements, checked against the code on `main` (`d118c9e0`, 2026-12-12) and the public pages of the production site on the same day. Verification results are in the Testing Documentation. Earlier plans that were dropped are listed once, in [section 5.1](#51-scope).

## 1. Document revision history

| Version | Date | Changes |
|---|---|---|
| 1.0 | 2026-10-09 | Initial version |
| 2.0 | 2026-10-23 | Product name, Google-only calendar, stories U01–U09, competitor matrix, measurable requirements |
| 3.0 | 2026-11-06 | Host decisions in a messenger and through personal agents; conversational guest flow |
| 3.1 | 2026-11-10 | Host onboarding moved into the messenger |
| 4.0 | 2026-11-20 | Stories revised to H01–H04, G01–G03, M01, A01, R01; cancelling, rescheduling and account deletion added |
| 5.0 | 2026-12-04 | Host web chat removed; SMS and KakaoTalk added; group meetings entered the scope |
| 6.0 | 2026-12-12 | Final scope. Telegram removed; guests start in iMessage, KakaoTalk, SMS or their own agent instead of web chat; group meetings settled on one form, the KakaoTalk group room (GM03); wireframes redrawn from the current screens; document shortened |

## 2. Project abstract

Investors, founders, professors and other busy people receive many requests for external meetings. A free calendar slot is not enough to answer them: preferred hours, place and the trip to the next commitment matter too, and today the two sides settle these by exchanging messages. Find Me a Time is an AI scheduling agent that does this work. A host signs in with Google, links one messenger (iMessage, SMS or KakaoTalk), answers two questions and receives a booking link. A guest opens the link and talks to the assistant, **Thyme**, in their own messenger without creating an account, or sends their own AI agent. Thyme collects the missing details, offers times that pass the host's calendar, rules and travel checks, and records what the guest agrees to. Nothing is booked until the host approves that exact proposal, by a button or in their own words. The service then writes one Google Calendar event and informs both sides. Either side can cancel or change the meeting later through the same conversation. Friends and teams can also invite Thyme to a KakaoTalk group room, where it collects everyone's free times through one link and the organizer confirms an option in the room.

## 3. Customer

**General customers.** Professionals who often meet people outside their organization and whose time is constrained by place, focus time and other commitments; the people who ask them for a meeting; and KakaoTalk groups that need one common time.

| Specific customer | Situation | Need |
|---|---|---|
| **Host**: a VC investor, startup founder or professor | Receives many one-to-one requests while moving between places | Delegate the back-and-forth, keep the final decision, keep calendar details private |
| **Guest**: a founder pitching an investor, a student asking a professor | Contacts the host once, often from another time zone | Explain the meeting and settle a time without registering or sharing a calendar |
| **KakaoTalk group member**: a club, lab or group of friends | Plans dinners and meetings in a group room | Find a common time inside the room where they already talk |
| **Personal agent** of a host or guest | Acts for its user through MCP | Reach the same requests with limited, revocable permission |

## 4. Competitive landscape

O = documented, △ = partly or only in some products, X = not offered, – = not established by the sources. The table condenses the team's [competitor research](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/business/competitor_research.md) (updated 2026-11-23), which reviewed public documentation and did not test the products. "–" does not mean that a product lacks the feature.

| Capability | Booking links (Calendly, Cal.com, SavvyCal) | Email assistants (Howie, Skej, CalendarBridge, Callie and others) | Agent-mediated (Openavail) | **Find Me a Time** |
|---|:-:|:-:|:-:|:-:|
| Assistant asks only for the missing details | X | O | – | **O** |
| The trip from the previous and to the next meeting place can block a time | X (fixed buffer) | △ (Howie advertises travel protection) | X (lowers the rank) | **O** |
| Host approval before booking | △ (optional) | – (Sarra for exceptions) | O (default) | **O** (always, for the exact version) |
| Booked meeting stands until a change is approved | X (Calendly cancels first) | – | – | **O** |
| Host's private reasons kept out of the guest's conversation | O (no negotiation) | – | – | **O** |
| Guest can send their own AI agent | – | – | O | **O** |
| Conversation in a messenger | X | △ (Howie: iMessage, SMS) | X | **O** (iMessage, SMS, KakaoTalk) |
| Group time settled inside a KakaoTalk room | X | – | – | **O** |
| Host calendars other than Google | O | O | X (planned) | X |
| Different rules per relationship | △ (one link per audience) | – | – | X |

No single row is unique in the market. The product's position is the combination: travel-aware times, negotiation in the messenger people already use, and a booking only after the host's explicit approval.

## 5. Functional requirements

### 5.1 Scope

| In scope | Out of scope |
|---|---|
| One-to-one meetings between one host and one external guest | **Telegram**: removed from the code on 2026-12-08 |
| Host conversation in one linked messenger: iMessage, SMS or KakaoTalk | **Guest web chat**: retired by team decision in December 2026. The code checked here still contains it, so it must be removed before release. **Changing the meeting time zone in Settings**: removed on 2026-12-12; the zone is set during setup |
| Guest conversation in iMessage, KakaoTalk or SMS, by email, or through the guest's own agent | **WhatsApp**: code exists but has been hidden since 2026-11-16 |
| Web pages for decisions, schedule, settings, Google consent, status and receipt | **Group links sent by a host from a private chat**: replaced by the KakaoTalk group room |
| Group meetings in a KakaoTalk group room | **Copying Thyme on an email thread**, **iMessage groups**: experimental, switched off |
| Google Calendar | Outlook and Apple calendars, payments, native apps, internal team scheduling |

The scenarios used for user acceptance testing are H01, G01, G02, H03, G03 and H04; their story sentences are unchanged since they were selected.

### 5.2 Host stories

**H01. Sign-up and onboarding**

As a prospective host, I want to sign up and complete onboarding that sets up my calendar and booking conditions, so that I get a booking link to share.

- Given a visitor with a Google account, when they sign in and allow Calendar access, then they are asked to link one messenger by sending a one-time code from their own device.
- Given a linked messenger, when Thyme has asked for meeting hours and place, then it sends an image of the open times and saves nothing until the host says yes.
- Given the host says yes, when the settings are saved, then the link `findmeatime.com/{handle}` starts accepting requests.

**H02. Booking settings**

As a host, I want to view and change my available times and meeting conditions and control whether new requests are accepted, so that I take bookings that fit my situation.

- Given a ready host, when they change hours, places, weekly limit or notes for Thyme in **Settings**, or most of these in the messenger, then the change is saved at once and applies to the next search.
- Given a host who pauses new requests, when a guest opens the link, then the page says it is not taking requests, and existing requests continue.

**H03. Review, negotiation and decision**

As a host, I want to receive new meeting requests, review them, ask what I need or adjust conditions, and then approve or decline them.

- Given a guest agreed to one to three times, when the request is ready, then the host receives a summary in the messenger and sees it under **Needs your decision** in `/app`.
- Given the summary, when the host approves one time by button or in clear words, then the calendar is checked again and exactly one event is created.
- Given a conditional or unclear reply such as "yes, but at 11", when Thyme reads it, then nothing is booked and Thyme offers to send the change to the guest.
- Given only an exception would make a time possible, when the host allows it, then the weekly limit or trip rule is waived for that request alone. Busy time and meeting hours can never be waived.

**H04. Schedule and status**

As a host, I want to see my current schedule, the requests I received and sent, and confirmed bookings, so that I know what is coming and what needs my action.

- Given a ready host, when they open the **Dashboard**, then a week or month calendar shows Google events, bookings, requests and the times open to guests.
- Given a linked messenger, when the host asks about their week, then Thyme answers from the same data and can send the week as an image.

### 5.3 Guest stories

**G01. Request and time selection**

As a guest, I want to request a new meeting with a host, give my conditions, explore feasible times and places, and agree to a suitable proposal.

- Given the host's page, when the guest chooses iMessage, KakaoTalk or text and sends the one-time code, then Thyme continues in that messenger and asks one question at a time for what is missing. No account is needed.
- Given the details, when times are searched, then at most three times are offered at once, each passing the host's calendar, hours, buffers and travel checks, and the guest's calendar too if they connected it.
- Given offered times, when the guest accepts one to three of them, then the proposal goes to the host and the guest is told that nothing is booked yet.
- Given no time fits, when the search ends, then the nearest open times before and after are offered instead.
- Given a guest's own agent, when it connects to `/{handle}/mcp`, then it can create and negotiate that one request without an account.

**G02. Change or withdrawal**

As a guest, I want to change or withdraw a meeting request that is not yet booked.

- Given a request waiting for the host, when the guest changes it, then the earlier agreement no longer counts and a new version must be agreed.
- Given an unbooked request, when the guest confirms the withdrawal, then it closes and the host can no longer approve it.

**G03. Status, follow-up and result**

As a guest, I want to see the progress of my request and the host's responses, continue the conversation when needed, and receive the final booking result.

- Given an open request, when the guest opens the private booking page or asks in the messenger, then both show the same status.
- Given the host approves, when the event is written, then the guest receives a confirmation email and the Google Calendar invitation with date, time zone and place or Meet link.
- Given a lost link, when the guest asks for it again, then it is sent only to the confirmed email address.

### 5.4 Shared stories

**M01. Cancel or change a booked meeting**

As a participant in a booked meeting, I want to cancel it or change its time, place or other conditions and coordinate again with the other side.

- Given a booked meeting that has not started, when either side confirms the cancellation, then the event is removed and the other side is told.
- Given a change request, when the new version is not yet agreed and approved, then the original meeting stays booked; when it is approved, the same event is updated.

**A01. Account and connections**

As a user, I want to manage my account and the connections and permissions of external services, contact channels and personal agents, and leave the service when needed.

- Given **Settings**, when the host disconnects Google Calendar, a messenger or an agent, then that access ends immediately; without Calendar, new requests are paused.
- Given the host types `@handle` to delete the account, when seven days pass without a new sign-in, then the account and its data are deleted.

**R01. One account as host and guest**

As a host who also needs meetings with other hosts, I want to book with another host by sending their booking link or `@handle` in the messenger conversation or the one MCP connection I already use, so that the request runs on the calendar and contact details my host account already has, my host and guest notices arrive in that same place, and each message I send reaches the role it is about.

- Given a linked host, when they send another host's link or `@handle`, then a request starts with their own name, email and calendar, and it is listed under **Sent**, apart from received requests.

### 5.5 Group story

**GM03. Settle a group meeting in the KakaoTalk group**

As a member of a KakaoTalk group, I want to ask the product's account in the room for a meeting and confirm a time there, so that the group finds a time where it already talks, without anyone collecting free times.

- Given Thyme was invited to an ordinary group room, when a member writes for example `Thyme, 다음 주 금요일 저녁 2시간 회식 잡아줘`, then the caller becomes the organizer and Thyme posts one link. Only the dates are required; a missing length becomes 60 minutes.
- Given the link, when a member imports busy times from Google Calendar or paints free times by hand, then the answer is saved and can be changed until answers close. The room sees only how many answered, not who.
- Given everyone has answered or the organizer writes `Thyme 마감`, when answers close, then Thyme posts numbered options with a reason for each.
- Given the options, when the organizer writes `1번으로 확정` or says it in other words, then that time is confirmed. Nobody else can close, cancel or confirm.
- Given the organizer is a ready host, when the time is confirmed, then one event is created on that host's calendar. Otherwise no event is created; members receive an invitation email if they left an address, and a page for adding the time to their own calendar.

Limits: at most 20 participants, a range of at most 30 days that starts within 60 days; KakaoTalk open chats are not supported.

## 6. Non-functional requirements

| Property | Requirement |
|---|---|
| Trust | Zero bookings, cancellations or saved settings without the person's clear instruction; zero duplicate events per request; zero disclosure of private calendar details; zero violations of hard scheduling constraints |
| Authorization | Every action is authorized by the server from verified credentials. Text in messages, emails or agent output never grants permission |
| Reliability | Retries, simultaneous actions and lost provider replies leave one request state and at most one event. An unknown outcome is shown as in progress, never as booked or failed |
| Search time | One time search finishes within 18 seconds; at most 10 searches per request per hour |
| Response time | Public pages: p50 ≤ 800 ms, p95 ≤ 2 s. Approval to calendar event: ≤ 2 minutes. First reply: p95 ≤ 10 s; page load: p75 LCP ≤ 2.5 s |
| Failure rates | Command failures ≤ 2%; assistant turn failures ≤ 3% |
| Access lifetime | A private request link covers one request and lasts at most 30 days; agent access tokens last 10 minutes and can be revoked |
| Data retention | Calendar analysis evidence and unidentified drafts are deleted after 24 hours, closed requests after 90 days (kept while the account exists if a signed-in account sent them), deleted accounts after a 7-day wait |
| Abuse limits | 40 texts per SMS recipient per day; 30 answered KakaoTalk calls per room and 300 in total per day; model cost reserved and capped per call |
| Accessibility | Usable on a phone, at 200% zoom and by keyboard alone; status never depends on color alone |
| Language and time | Thyme replies in the person's language, with English and Korean supported. Times always show the date and time zone |

Measured results for these targets, and the ones not measured, are in the Testing Documentation.

## 7. User interface requirements

The schematic wireframes in sections 7.2–7.4 were revised against code commit `fcdf68c3` on 2026-12-13. They summarize the implemented flows and use example conversations. They are not screenshots or evidence of a live integration test. The requirements above retain their 2026-12-12 baseline.

Section 7.1 lists what each screen does and accepts. In the wireframes after it, arrows show how the user moves between screens and grey notes show how a failure is handled. Names and places are examples.

### 7.1 Features and permitted input per screen

| Screen | Features | Permitted input | On failure |
|---|---|---|---|
| Landing `/` | Sign in, start from KakaoTalk, instructions for AI agents | Google account | Cancelled sign-in changes nothing and can be repeated |
| Connect a messenger `/app` | Choose one messenger, send a code, unlink | The one-time code, sent from the person's own device; a ticked consent box for SMS | Expired code: ask for a new one |
| Host messenger | Setup, decisions, schedule, settings, sending requests to other hosts | Free text in any language | Unclear decision: Thyme asks and does nothing. Duplicate message: handled once |
| Dashboard and Requests `/app` | Week and month view; approve, decline, request changes, allow an exception, cancel, change | Buttons; date, time, place and length in the change form | Outdated proposal: the current one is shown and nothing is booked |
| Settings `/app` | Hours, intake, places, weekly limit, notes, connections, deletion | Hours per weekday; weekly limit 1–50; notes up to 1,000 characters; `@handle` to delete | Invalid value: message beside the field, nothing saved |
| Host page `/{handle}` | Start in iMessage, KakaoTalk, SMS or with an agent; recover a link | One-time code; email address for recovery | Paused or unknown host: no request can start |
| Guest messenger | Details, time selection, change, withdrawal, status | Free text or option numbers | No fitting time: nearest times or a wider range |
| Booking page `/booking/{id}` | Google consent, status, receipt; Cancel meeting opens withdrawal confirmation before booking or cancellation confirmation after booking. For another time after booking, cancel and make a new request | Buttons and the fields of the request | Expired link: no data is shown. Unknown outcome: check before trying again |
| Group answer `/g/{token}` | Import from Google Calendar or paint free times | 30-minute cells, 08:00–24:00; name up to 60 characters; optional email | Calendar unreadable: try again later or paint by hand |
| KakaoTalk group room | Start, close, more options, confirm, cancel, help, stop, leave | A message that calls Thyme, or a fixed command | No dates given: Thyme asks for them. Not the organizer: the command has no effect |

### 7.2 Host: onboarding and workspace

![Host wireframes](images/wireframe-host.png)

### 7.3 Guest: request, status and receipt

![Guest wireframes](images/wireframe-guest.png)

### 7.4 KakaoTalk group room

![KakaoTalk room wireframes](images/wireframe-kakaotalk-room.png)
