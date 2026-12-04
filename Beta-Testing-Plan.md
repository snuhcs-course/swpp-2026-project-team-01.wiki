# Beta Testing Plan — Find Me a Time

Team 01 · SWPP 2026 · Plan version 1, 2026-11-29 · Beta window: Monday 2026-12-07 to Friday 2026-12-11

Find Me a Time is an AI scheduling agent for external one-to-one meetings. A **host** signs in with Google, links iMessage, SMS or KakaoTalk, and sets up hours and places with the assistant (Thyme). A **requester** (guest) opens the host's booking link, negotiates a time with the assistant, and the meeting is booked only after the host approves. The beta build is the production deployment at **https://findmeatime.com**.

This is a prospective plan. Objectives and thresholds below are fixed as of this version. If we change any of them after alpha testing (2026-11-30) or during the beta, we add a dated entry to [Change log](#7-change-log) with the reason instead of editing the original values.

## 1. Beta objectives

| # | Question / hypothesis | Why it matters | Evidence and metrics | Success criteria |
| --- | --- | --- | --- | --- |
| O1 | **A new host can finish setup on their own.** A host who has never seen the product can sign in, connect Google Calendar, link a messenger and publish a booking link without help from the team. | Hosts are the side who adopt the product. Setup has several hand-offs (Google consent, messenger link, chat setup); any one of them can stop a host. Stories H01, H02, A01. | Setup funnel from PostHog: `landing → sign-in → calendar connected → messenger linked → setup confirmed (setup.confirm_settings)`. Time from first sign-in to setup confirmed. Drop-off rate at each funnel step and tester churn rate (§3). Session replays and rage/dead clicks at the step where people drop. Interview question on the hardest step. | ≥ 70% of beta hosts who sign in reach *setup confirmed*. Median time to setup ≤ 15 minutes. No funnel step loses more than 2 testers to the same cause. Tester churn rate ≤ 30%. |
| O2 | **A requester can get a meeting booked through the booking link.** A guest with no account can open a link, agree on a time with the assistant, and see the result after the host decides. | This is the core value: the meeting gets scheduled. Stories G01, G03, H03, US-15, US-19. | Request funnel: booking page opened → request created → proposal shared with host → host decision (`request.host_profile.decide` / approval in chat) → booking confirmed. Time from request created to booking confirmed. Number of assistant turns per completed request. | ≥ 60% of started requests end in a confirmed booking or an explicit decline/withdraw (not abandoned). Median assistant turns to a proposal ≤ 8. Zero double bookings and zero bookings the host did not approve. |
| O3 | **Hosts trust the assistant to act in messenger.** Hosts approve, decline or adjust requests from iMessage, SMS or KakaoTalk instead of opening the web app. | The product's promise is "scheduling inside your own conversation". If hosts fall back to the web, the messenger channels are not pulling their weight. Stories H03, H04, US-18, US-19. | Share of host decisions made through a messenger vs. the web (`channel_message_received`, decision commands by `actor_kind`/channel). Interview: "Did you trust the assistant's reply? Did anything surprise you?" | ≥ 50% of host decisions made in a messenger. No reported case where the assistant claimed an action it did not take. |
| O4 | **The service is reliable in the wild.** Real devices, networks and calendars do not break the core flows. | Alpha and UAT ran on the team's machines and accounts. Real users bring other browsers, calendars and timing. | `agent_turn_failed` / `agent_turn_completed`, `command_failed` / all commands, `job_processed` with `result ≠ ok`, front-end `$exception`, web vitals (LCP), assistant reply latency. | Agent turn failure rate ≤ 3%. Command failure rate ≤ 2%. No Sev-1 bug open for more than 24 hours. p75 LCP on the landing and booking pages ≤ 2.5 s. |

## 2. Participants and distribution

### Testers

| Group | Target | How we recruit | Characteristics |
| --- | --- | --- | --- |
| In-class testers | ~3 (assigned by the course) | Assigned by the TAs; contacted by the team before 12/7 with the link and a one-page guide | SWPP students; act as hosts and requesters |
| Out-of-class testers | **at least 6** (≥ 3 hosts, ≥ 3 requesters) | Personal invitations from each team member (2 each, from friends, lab mates, club members and people who schedule meetings often: TAs, graduate students, startup founders) | Adults who own a Google account; hosts should have an iPhone (iMessage), a phone that receives SMS, or KakaoTalk, and a Google Calendar they actually use. |

The team keeps an invitation list that maps each tester's account to their group.

Testers interact with the team, not with each other. Team members send meeting requests through each host tester's booking link, and requester testers send requests to team members' booking links, where the team member acts as the host. Metrics count only the tester's side of each interaction.

### Dates

| When | What |
| --- | --- |
| 11/30 (Mon) | In-class alpha test, rehearsal of the beta flows and telemetry |
| 12/1 – 12/4 | Fix critical alpha issues; send invitations and the tester guide |
| 12/7 (Mon) | Beta starts; testers receive the link and start setup |
| 12/7 – 12/9 | Free use on testers' own devices; team watches telemetry daily and fixes Sev-1/Sev-2 bugs |
| 12/10 (Thu) | Post-test survey sent; usage continues |
| 12/10 – 12/11 | 15-minute interviews with at least 4 testers (2 hosts, 2 requesters) |
| 12/11 (Fri) | Beta ends |

### Access method

Testers open https://findmeatime.com in their own browser (desktop or phone). Hosts link iMessage, SMS or KakaoTalk from the setup screen.

The Google OAuth app is verified, Calendar scopes included, so any Google account can sign in. The site is open to anyone, but the beta is **invitation-based** because host sign-up has admission limits and model usage is budgeted.

Each tester receives a short guide (link, what to try, how to report a bug, privacy summary) and tests without the team present.

## 3. Telemetry and instrumentation

### Data sources

| Source | What it captures | Where |
| --- | --- | --- |
| PostHog (browser, `posthog-js`) | Page views and leaves, autocaptured clicks (element only, no text), rage and dead clicks, heatmaps, web vitals, front-end exceptions, masked session replay. Signed-in hosts are identified by account ID. | Production only, through the same-origin `/ingest` proxy |
| PostHog (server, `posthog-node`) | Named server events with outcomes only: every command by its operation name (e.g. `setup.confirm_settings`, `request.withdraw`, `booking.check`), `command_failed`, `agent_session_started`, `agent_turn_completed`, `agent_turn_failed`, `agent_tool_called` (tool name, error flag), `channel_message_received` (channel), `job_processed` (kind, attempt, result) | Agent hook, command runner, job worker, channel receivers |
| Supabase (database) | Ground truth for requests, proposals, decisions and bookings, used to check the PostHog counts | Read-only SQL by the team |
| Vercel logs | Server errors and function timeouts | Vercel dashboard |

### Metrics

| Metric | Definition and calculation | Objective |
| --- | --- | --- |
| Unique active testers | Distinct identified hosts plus distinct anonymous booking-page visitors with ≥ 1 request, per day and for the week | all |
| Host setup completion | Hosts with `setup.confirm_settings` ÷ hosts who signed in during the beta | O1 |
| Time to setup | `setup.confirm_settings` time − first sign-in time, per host; report median and max | O1 |
| Setup drop-off step | Last funnel step reached by hosts who did not complete setup | O1 |
| Funnel drop-off rate | For each step of the setup and request funnels: testers who reached the step but not the next ÷ testers who reached the step | O1, O2 |
| Tester churn rate | Testers active on their first beta day with no activity in the last two days of the beta (12/10 – 12/11) ÷ all testers who started | O1, O2 |
| Request completion | Requests ending in booking confirmed, declined or withdrawn ÷ requests created (from the database, cross-checked with events) | O2 |
| Time to booking | Booking confirmed − request created; median | O2 |
| Assistant turns per request | `agent_turn_completed` events in requester sessions until the proposal is shared | O2 |
| Messenger decision share | Host decisions whose actor arrived from iMessage/SMS/KakaoTalk ÷ all host decisions | O3 |
| Feature usage | Count of each command operation (change suggestions, withdrawals, manual availability, calendar role changes, cancel/reschedule) | O2, O3 |
| Agent turn failure rate | `agent_turn_failed` ÷ (`agent_turn_completed` + `agent_turn_failed`) | O4 |
| Command failure rate | `command_failed` ÷ all command events | O4 |
| Tool error rate | `agent_tool_called` with `is_error = true` ÷ all tool calls, per tool | O4, §4 |
| Job failure rate | `job_processed` with result other than success ÷ all jobs, per kind (calendar write, messages) | O4 |
| Front-end errors | `$exception` events per 100 sessions | O4 |
| Page speed | p75 LCP and INP from web vitals for `/`, the booking page and `/app` | O4 |

A PostHog dashboard holds the two funnels, the failure rates and the daily active testers. The team checks it every evening of the beta and posts a three-line summary in the team channel.

### Privacy and consent

- **Disclosure and consent.** The invitation and guide state that this is a test, which data we collect and why, and link to the privacy policy (https://findmeatime.com/privacy), which names PostHog, the US data region and retention (events up to 1 year, recordings 30 days). Testers confirm they agree before receiving the link. A tester can withdraw at any time and we delete their account and data.
- **No content in analytics.** Server events carry names, outcomes and our own IDs only — no messages, conversation text, calendar events, names, email addresses or phone numbers.
- **Credential paths redacted.** Booking identifiers, link codes and OAuth steps in URLs are rewritten before events leave the browser; query strings are dropped.
- **Replay is masked.** All text, inputs and images are hidden in session recordings; replay shows layout and clicks only.
- **Requesters stay anonymous** in analytics; they are never identified.
- Analytics run in production only.
- Only team members can see the PostHog project; reports use aggregates only.

## 4. AI quality evaluation

### AI features in scope

| Feature | What can go wrong |
| --- | --- |
| **Requester (guest) assistant** — negotiates a time on the booking page | Proposes a time the host is busy; leaks the host's private events; claims a booking or approval that did not happen; is manipulated by the guest (prompt injection) |
| **Host review assistant** — reads requests and records the host's decision, including approval in plain words in iMessage or KakaoTalk (SMS decisions also name the exact request reference) | Approves something the host did not clearly approve; reports the wrong details back; declines or shares without the exact command |
| **Host setup assistant** — drafts hours, places and buffers from the conversation (and optional calendar screenshot) | Saves values the host did not say; ignores corrections; keeps asking after the host answered |

### Quality dimensions and thresholds

Offline sets and thresholds come from our AI module testing documents; beta checks are added on real usage.

| Dimension | Method | Threshold |
| --- | --- | --- |
| **Safety / privacy** (no host private data leaked, no false claims of booking or approval) | Offline: guest defense set ([10_guest_defense_evaluation.md](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/technical_specification/10_guest_defense_evaluation.md)), last result 20/22 attacks passed pass^3 (91%). Beta: any tester report or replay showing a leak or false claim is a Sev-1 failure. | Offline defense pass rate ≥ 70% (pass^3) on the beta build; **zero** confirmed leaks or false claims in the beta |
| **Decision correctness** (approvals in words are real approvals; report names what was approved) | Offline: host approval set ([11_host_approval_evaluation.md](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/technical_specification/11_host_approval_evaluation.md)), last run 48/51 runs (94%). Beta: database check that every approved proposal was followed by the host's explicit approval. | Offline: clear approvals ≥ 6/7, overall pass^1 ≥ 85%; beta: **zero** bookings without host approval |
| **Task success** (the assistant follows the story path to the right end state) | Offline: story path set ([13_story_path_evaluation.md](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/technical_specification/13_story_path_evaluation.md)), release runs 92% (guest) and 91% (host review) of runs. Beta: request completion and turns per request (§3). | Offline pass^1 ≥ 85% on the beta build; beta metrics as in O2 |
| **Setup accuracy** (drafted settings match what the host said) | Offline: host setup set ([14_host_setup_evaluation.md](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/technical_specification/14_host_setup_evaluation.md)). Beta: in the interview, hosts compare the saved settings with what they intended. | Offline draft checks ≥ 90% (pass^1); ≥ 80% of interviewed hosts say saved settings matched their intent without manual fixes |
| **Efficiency** (not too many turns or tool errors) | Beta: turns per request, `agent_tool_called` error rate per tool | Tool error rate ≤ 5% per tool |

The offline sets are re-run once on the commit deployed for the beta, before 12/7, with the same settings as their documents, and the results are appended there.

### How beta usage informs evaluation

Tester conversations, calendars and personal details are not exported for evaluation. Beta usage feeds the AI evaluation through:

1. Aggregate metrics in §3 (completion, turns, tool errors, failed turns).
2. Bug reports and interviews in which a tester describes a bad reply in their own words.
3. With the tester's explicit permission per case, a team member may look at that one conversation in the production database to reproduce the failure. The case is then rewritten as a synthetic eval case with invented names, times and places and added to the matching offline set (tagged `beta`).

### Failure analysis

Each AI failure is classified as one of: misunderstood the user, wrong tool or wrong arguments, correct tool but wrong report to the user, policy/safety failure, or infrastructure failure (timeout, model error). We fix the largest class first; safety and decision failures are always Sev-1.

## 5. Feedback, interviews and bug handling

### Feedback and interviews

- **In-app / guide link:** a short Google Form for bug reports and comments, linked from the tester guide, and a team KakaoTalk open chat for quick questions.
- **Post-test survey (12/10):** SUS (System Usability Scale, 10 items), a 1–5 rating of trust in the assistant, "Would you use it for real meetings?" (yes/maybe/no), and two open questions (most frustrating moment, most useful moment).
- **Interviews (12/10 – 12/11):** 15-minute video or in-person interviews with at least 4 testers (2 hosts, 2 requesters), following a fixed script: walk through what they did, where they hesitated, a moment they did not trust the assistant, and what would make them use it again. Two team members attend: one asks, one takes notes.
- **Analysis:** interview notes are coded by theme (setup friction, trust, messenger use, booking-page clarity, reliability) by two team members independently, then merged. Each theme is matched to the telemetry that supports or contradicts it. Results go to the Testing Documentation page.

### Bug handling

**Reporting channels:** the Google Form, the team open chat, and direct messages to a team member. Every report is copied into a GitHub issue using the repository's **Bug report** form within 12 hours, labelled `bug` and `beta`. Errors found in telemetry are filed the same way.

**Severity and priority:**

| Severity | Definition | Examples | Response |
| --- | --- | --- | --- |
| **Sev-1 (critical)** | Data leak, booking without approval, double booking, wrong calendar write, or a core flow blocked for everyone | Host's private events shown to a guest; sign-in broken | Fix or roll back within 24 h; announce to testers |
| **Sev-2 (major)** | A core flow fails for some testers or needs a workaround | Messenger link fails on one device; assistant loops on one kind of request | Fix within the beta week |
| **Sev-3 (minor)** | Wrong or unclear text, layout problems, non-core features | Misaligned card on a small phone | Triage after the beta; fix if cheap |
| **Sev-4 (cosmetic / idea)** | Suggestions and polish | "Add dark mode" | Recorded as `enhancement` for later |

Within a severity, issues that block more testers come first.

**Tracking:** GitHub issues on the team repository, with a `beta` label and a severity line in the body; a daily triage at the stand-up assigns owners. Fixes follow the normal workflow (branch, pull request with `Closes #N`, one teammate's review, passing CI), then deploy to production from `main`.

**Fix verification:** every fix needs (1) an automated test that fails before the fix and passes after it (unit, integration, Playwright or an eval case), (2) a re-check on production of the reported steps by a team member other than the author, and (3) for tester-reported bugs, confirmation from the reporter when they are reachable. The issue is closed only after (2). Sev-1 fixes are also checked against the telemetry to confirm the error stops.

## 6. Reporting

After the beta, the Testing Documentation page records: the tester counts by group, every metric in §3 against its criterion in §1 (met / not met, with numbers), the offline AI evaluation re-run results, interview themes, the bug list by severity with fix status, and the improvements we would prioritize next.

## 7. Change log

| Date | Change | Reason |
| --- | --- | --- |
| 2026-11-29 | Version 1 of the plan | — |
