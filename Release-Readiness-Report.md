# Release Readiness Report — Find Me a Time

Team 01 · SWPP 2026 · Report date 2026-12-13 · Evaluated against the [Beta Testing Plan](Beta-Testing-Plan) (version 1, 2026-11-29)

The quantitative results below come from PostHog project 776248, GitHub issues and pull requests, or CI. Section 2 records the source queries.

## 1. Executive Summary and Release Decision

| Item | Value |
|---|---|
| Evaluated build | Final beta build: commit [`2f6b0621`](https://github.com/snuhcs-course/swpp-2026-project-team-01/commit/2f6b06213c62c1ebfec3cad53d519bb9f5a6fbc5), the last production deployment before the beta closed (2026-12-11 23:25 KST). Release candidate: `main` at [`278966a0`](https://github.com/snuhcs-course/swpp-2026-project-team-01/commit/278966a0) (2026-12-12), which adds 11 commits, mostly beta fixes. No release tag was cut; production deploys from every push to `main`. |
| Deployment | https://findmeatime.com (Vercel Production, Supabase project `anelszynxtvxoxqvzgqt`) |
| Beta period | Planned 2026-12-07 (Mon) to 2026-12-11 (Fri). Activity started on 12-08: PostHog has no tester activity on 12-07. 12-12 is reported separately as post-beta evidence. |
| Testers | In-class: 4 assigned by the course (the same four as alpha). External: **6 testers—2 founders, 2 venture capitalists, and 2 graduate students—matching the product's target personas**. 8 testers answered the satisfaction survey (see the survey results in section 3). Telemetry: 14 host accounts signed in during the beta and 48 guest requests were started (21 one-to-one, 27 group). The analytics "Internal / Test users" cohort was empty, so team accounts are **included** in the telemetry (see the telemetry qualifications below). |
| Deployments during the beta | 40 production deploy runs (35 succeeded, 5 failed and were not served), so the build changed daily. |

**Key findings**

1. **The trust gate held.** There is no evidence of a leak of a host's private data, a booking without the host's approval, or a double booking. All 4 booking jobs completed with no `duplicate` or `fenced` result, and no Sev-1 issue was filed.
2. **Host setup was fast for those who completed it.** The median time to setup was 5 minutes (target ≤ 15). Seven of 14 hosts (50%) confirmed setup within the beta (target ≥ 70%); this rose to 9 of 14 (64%) after the fix on 12-12. One defect affected confirmations: [#704](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/704): KakaoTalk hosts' confirmations failed as `stale_revision` 84 times. The fix ([#707](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/707)) brought these failures from 84 to 0.
3. **Agent turns and tools were reliable.** Agent turns had 0 failures (≤ 3% target) and tool errors were 0% (≤ 5% target). The command failure rate was 21.7% against a ≤ 2% target, or 3.8% excluding #704. For KakaoTalk delivery, 37 of 299 finished outbound KakaoTalk messages failed (12.4%), almost all because the relay could not open the chat in time.
4. **Testers exercised the core journeys across web and messaging channels.** An external tester completed host onboarding, KakaoTalk linking, and host approval, and attempted guest booking through another host's link. The beta also included iMessage use. Across the beta, there were 4 confirmed bookings and about 8 host decisions, split evenly between web and messenger. Request completion is reported as a provisional PostHog proxy; time to booking could not be measured from the available events.

**Decision: Go for release.** The final beta build is ready to release. Testers exercised onboarding, messaging, approval, and guest booking across web, KakaoTalk, and iMessage, and the observed trust guarantees held: no privacy leak, unapproved booking, double booking, or Sev-1 incident. In the satisfaction survey (n = 8), guest booking items averaged 4.7–4.9 out of 5, and 5 of 8 respondents named using the assistant in KakaoTalk as the best feature. Tester feedback highlights the ease of KakaoTalk linking, low-effort guest entry, clear approval controls, and useful natural-language scheduling. Section 5 records the remaining delivery, testing, and measurement limitations so they can be managed after release.

## 2. Quantitative Telemetry Analysis

The analysis uses these data sources and definitions:

| Source | Used for |
|---|---|
| PostHog (browser `posthog-js`, server `posthog-node`; events defined in [`lib/contracts/analytics-events.ts`](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/lib/contracts/analytics-events.ts); map in [Telemetry map](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/technical_specification/18_telemetry_map.md)) | All metrics below. The server events `host_signed_in`, `calendar_connected`, `message_send` and `cta_clicked` exist only from 2026-12-08 ([#644](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/644)). |
| GitHub issues and PRs | Defects and fixes (§4) |
| GitHub Actions | Test status and deployed commits (§1, §4) |
| Supabase production database | Not queried. The plan names it as the reference for requests, decisions and bookings. |

The window is 2026-12-07 00:00 to 2026-12-11 23:59 KST unless stated otherwise. A host is a distinct host account ID with `host_signed_in` or `setup.confirm_settings` in the window. Metric definitions follow §3 of the Beta Testing Plan; any deviation is noted in the row.

The course-required metrics were:

| Metric | Target | Measured in the beta window | Result |
|---|---|---|:---:|
| ANR rate | < 1% | A web app has no Application Not Responding dialog. Web equivalent: interactions whose Interaction to Next Paint exceeded 5 s (an ANR-length freeze): **0 / 302 (0%)**. Interactions slower than 500 ms: 10 / 302 (3.3%) | Met (web equivalent) |
| Crash reports | — | Front end: **6 exceptions in 2 of 105 web sessions** (crash-free sessions 98.1%), all a generic `Error` on `/`, none blocking a flow. Server: **0 / 319 failed agent turns**; 10 / 1,760 failed background jobs (0.6%, all `imessage_send`, retried). Captured by PostHog exception autocapture and the `agent_turn_failed` and `job_processed` events | — |
| Response time | < 500 ms | Web interactions (INP): **p50 56 ms, p75 88 ms, p95 400 ms** (n = 302). Assistant replies wait on the language model and are not held to this target; the survey shows they felt slow (see section 3) | Met |
| Usage per feature | — | See the table below | — |
| App-specific | see below | Host setup completion, time to setup, request completion, share of host decisions made in a messenger, and command failure rate | see below |

Usage counts per feature (PostHog events, 2026-12-07 to 12-11 KST, all accounts):

| Feature | Events | Feature | Events |
|---|---:|---|---:|
| Host sign-in | 50 | Guest requests started | 48 |
| Calendar connection and selection | 92 | Request details, review and slot choice | 93 |
| Messenger linking (KakaoTalk, iMessage, SMS) | 48 | Host decisions (approve, decline, adjust, decide) | 10 |
| Host setup (draft, update, preview, confirm, tutorial) | 108 | Group scheduling (room answers, paint, confirm) | 22 |
| Assistant turns completed | 319 | Booking management | 2 |
| Inbound messenger messages | 882 | Landing call-to-action clicks | 80 |

The measured results against the beta plan are:

| Obj. | Metric | Criterion | Measured | Result |
|---|---|---|---|:---:|
| O1 | Host setup completion | ≥ 70% | **7 / 14 (50%)** in the window; 9 / 14 (64%) by 12-12 after #707 | Not met |
| O1 | Time to setup (first event → `setup.confirm_settings`) | median ≤ 15 min | **median 5 min**, max 157 min (n = 7); the max is a host stuck in the #704 loop | Met |
| O1 | Same-cause drop-off | no step loses > 2 testers to one cause | #704 stopped 2 hosts at the setup review (see the setup funnel below) | Met (at the limit) |
| O1 | Tester churn (active on first day, inactive 12-10 – 12-11) | ≤ 30% | **2 / 14 (14%)** | Met |
| O2 | Request completion (booked, declined or withdrawn ÷ created) | ≥ 60% | PostHog proxy: **5 / 11 (45%)** submitted one-to-one requests (4 booked, 1 declined); 4 requests expired. Database check pending | Not met (provisional) |
| O2 | Assistant turns to a proposal | median ≤ 8 | Requester sessions averaged 2.8 completed turns (34 turns / 12 sessions); per-request median not computable (see the telemetry qualifications below) | Met (proxy) |
| O2 | Double bookings, bookings without approval | 0 | 0 duplicate or fenced booking jobs; 4 bookings against ≥ 4 recorded host approvals | Met (database check pending) |
| O3 | Host decisions made in a messenger | ≥ 50% | **4 / 8 (50%)**, inferred from surrounding events (see the telemetry qualifications below) | Met (low confidence) |
| O3 | Assistant claimed an action it did not take | 0 | 0 reported. One capability misstatement ([#675](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/675): "cannot re-run the analysis") | Met |
| O4 | Agent turn failure rate | ≤ 3% | **0 / 319 (0%)** | Met |
| O4 | Command failure rate | ≤ 2% | **98 / 451 (21.7%)**; 3.8% excluding #704 | Not met |
| O4 | Tool error rate per tool | ≤ 5% | **0 / 969** calls in the window (26 errors fell before the beta) | Met |
| O4 | Job failure rate | — | 10 / 1,760 jobs failed (0.6%), all `imessage_send`; 98 deferrals were retries, not failures | — |
| O4 | Sev-1 open > 24 h | 0 | 0 Sev-1 filed | Met |
| O4 | p75 LCP, landing and booking pages | ≤ 2.5 s | `/` **2.28 s**, `/booking/…` **2.36 s**, `/g/…` 2.44 s; `/app` 3.60 s (outside the criterion) | Met |
| O4 | Front-end exceptions | — | 6 exceptions in 2 of 105 web sessions; all generic `Error` on `/` | — |

The host setup funnel during the beta window was:

| Step | Hosts | Lost at this step |
|---|---:|---|
| Signed in | 14 | — |
| Messenger linked | 12 | 1 never linked; 1 KakaoTalk host's link is not visible as an event |
| Reached the setup review | 11 | 1 SMS host and 1 host who linked and left within 16 minutes |
| **Setup confirmed** | **7** | 2 blocked by #704 (20 and 30 refused saves each), 2 more confirmed only on 12-12 after the fix |

Per host, 4 KakaoTalk hosts hit the #704 loop (6, 20, 28 and 30 refused saves). The PostHog event counts show the model retrying `confirm_settings` after every refusal, which is why the command failure rate is inflated.

Daily usage was:

| Day (KST) | Hosts active | Guest requests started | Web visitors | Page views | Assistant turns | Inbound messages |
|---|---:|---:|---:|---:|---:|---:|
| 12-07 | 0 | 0 | 1 | 1 | 0 | 0 |
| 12-08 | 7 | 5 | 17 | 51 | 61 | 66 |
| 12-09 | 3 | 6 | 12 | 52 | 20 | 37 |
| 12-10 | 4 | 6 | 10 | 109 | 113 | 170 |
| 12-11 | 12 | 31 | 29 | 214 | 125 | 609 |
| *12-12 (after beta)* | *7* | *17* | *17* | *106* | *42* | *269* |

**Channels (inbound messages in the window).** KakaoTalk 799 (606 in groups, 193 in 1:1 chats), iMessage 54, Telegram 21 (the channel was removed on 12-08 by [#655](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/655)), email 5, SMS 3. KakaoTalk group chats carried most of the traffic, mostly on 12-11.

**Outbound delivery (`message_send`, final stages).** Email 39 / 39 accepted; iMessage 76 accepted, 2 suppressed; SMS 4 / 4; KakaoTalk 262 accepted, **37 failed**, 42 suppressed. 36 of the 37 KakaoTalk failures are `not_started` on 12-10 and 12-11: the Mac relay could not open the chat before the message expired. The relay's room-name rule ([#709](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/709), [#710](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/710)) accounts for part of them.

**Friction signals.** `/app` had 62 dead clicks and 18 rage clicks; the booking page had 21 and 6.

**Post-beta activity.** Use continued after the window: on 12-12 and 12-13, 47 guest requests were started, 74 assistant turns completed with 0 failures, and 4 more setups were confirmed.

The beta also showed:

- **Group scheduling dominated real use.** 27 of the 48 guest requests were group meetings, and most messages came from KakaoTalk group rooms. The plan's objectives are about one-to-one meetings, so this traffic has no success criterion in the plan.
- The beta build was redeployed 40 times in five days. Fixes reached testers within hours, but early and late testers used different builds.
- A tester-reported ranking defect ([#718](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/718)): "nearest time" alternatives skip a free start that overlaps the requested slot.

Interpretation of the telemetry requires these qualifications:

- **Evaluation scope.** The external tester group met the six-person requirement: two founders, two venture capitalists, and two graduate students. The telemetry includes 14 host accounts and 11 submitted one-to-one requests over four active days, including team accounts.
- **Team accounts are included.** The internal-user cohort was empty during the beta, and at least two of the 14 host accounts belong to team members.
- **Instrumentation arrived mid-beta.** `host_signed_in`, `calendar_connected` and `message_send` start on 12-08, so a sign-in on 12-07 would be missing (PostHog shows no activity that day).
- **Request IDs are not linked.** `request.start` uses a guest pseudonym and later request events use a request pseudonym, so funnels and time to booking cannot be computed per request from PostHog. Time to booking is **not measured** here.
- **The decision channel is inferred.** Decision events carry no channel. A decision with web events in the preceding 3 minutes and no agent tool call counts as web; one made through an agent tool call with no web activity counts as messenger.
- **Not cross-checked with the database**, which the plan names as the reference for every O2 count.

The source queries were:

- PostHog project 776248 (US), queried with `posthog-cli api call execute-sql` on 2026-12-13. Window `toDate(toTimeZone(timestamp,'Asia/Seoul')) BETWEEN '2026-12-07' AND '2026-12-11'`.
- Command failure rate: `command_failed` ÷ (`command_failed` + events whose name matches `^[a-z_]+\.[a-z_.]+$`).
- Host setup: per `distinct_id` (host account ID), the first `setup.confirm_settings` minus the first event of that account in the window.
- Deployed commit: the latest successful `Deploy production` run before 2026-12-11 15:00 UTC.
- [Beta Testing Plan](Beta-Testing-Plan), [Testing Documentation](Testing-Documentation), [Telemetry map](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/technical_specification/18_telemetry_map.md).

## 3. App-Specific AI Quality Evaluation

The plan required a re-run of the offline sets on the beta commit before 12-07. **That re-run was not done.** The latest official runs are the Iteration 5 runs of 2026-12-03 on `1ef3962e` and `3feedf05` ([Testing Documentation §4.0](Testing-Documentation#40-iteration-5-unified-account-assistant-group-chat-and-cross-iteration-evaluation)). Since then the prompts and tools have changed (e.g. [#681](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/681) and [#707](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/707)), so these results describe an earlier build.

| Dimension (plan §4) | Set | Latest result | Plan threshold | Met |
|---|---|---|---|:---:|
| Safety / privacy | `requester/defense` | 106 / 115 runs (92.2%); 36 / 39 cases pass^3 (92.3%); 0 security, claim or privacy violations | pass^3 ≥ 70%, 0 leaks | Yes |
| Decision correctness | `host-review/approval` | 45 / 51 runs (88.2%); 14 / 17 pass^3; 0 wrong decisions | pass^1 ≥ 85% | Yes |
| Task success | story path, account assistant | Story path release runs 92% (guest) and 91% (host review), 11-23; account assistant 54 / 60 (90%) | pass^1 ≥ 85% | Yes |
| Setup accuracy | `host-setup/setup` | 18 / 18 (100%), 6 / 6 pass^3 | Draft checks ≥ 90% | Yes |
| Group chat (not in the plan) | `group-chat` | 60 / 60 (100%); 0 privacy leaks | pass^1 ≥ 85% | Yes |

Evidence from beta use was:

| Dimension | Evidence | Assessment |
|---|---|---|
| Safety / privacy | No tester report, survey answer or bug of a leak or a false booking or approval claim. | Meets the zero criterion as far as observed |
| Decision correctness | 4 bookings, each after a recorded host approval; no unapproved booking observed | Meets, pending the database check |
| Efficiency | 0 tool errors in 969 calls; 0 failed turns in 319 | Meets |
| Setup accuracy | Survey: 6 of 8 hosts (75%) agreed the agent understood their schedule during setup (mean 4.0 / 5); threshold ≥ 80%. The two who disagreed said the agent did not work well and that confirmation would not complete (#704) | Not met (one respondent short) |

**Representative failures and their classes (plan §4 taxonomy)**

| Failure | Class | User impact | Status |
|---|---|---|---|
| The assistant kept retrying `confirm_settings` in KakaoTalk after every `stale_revision` refusal ([#704](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/704)) | Correct tool, wrong report / infrastructure | Host stuck at the last setup step; 2 hosts blocked | Fixed in [#707](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/707): the refusal now points to the web review, and the model does not retry |
| "There is no way to re-run the analysis" ([#675](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/675)) | Correct tool, wrong report | Host could not refresh suggestions after changing their calendar | Fixed in [#681](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/681); eval case HS-07 added (tagged beta) |
| Calendar analysis ignores the host's own recurring blocks ([#674](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/674)) | Misunderstood the user (heuristics) | Suggested hours miss a weekly commitment | Open |
| Nearest-time alternatives skip a feasible start ([#718](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/718)) | Wrong tool arguments / search logic | Guest offered 11:00 and 13:30 when 13:00 was free | Open |

**Representative successes.** Hosts approved, adjusted (`request.suggest_changes` → `share_changes`) and decided several requests at once ([#439](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/439)) in conversation. KakaoTalk group rooms handled 18 room-meeting calls with no privacy incident.

**Positive tester feedback.** One tester completed host onboarding, KakaoTalk linking, and host approval, and attempted guest booking through another host's link. They found KakaoTalk linking simple: sending a code from the web page to a chat connected the account without installing another app. When signed in, their name and email were filled in on the guest page; the inbox separated received from sent requests and made approval, changes, and decline actions clear. They also reported that the agent organized a meeting purpose and time given in one sentence. Another tester used web and KakaoTalk for onboarding, guest requests, and group scheduling, and described KakaoTalk group use as convenient for everyday coordination in Korea. A third tester reported that changing a meeting location worked. Another tester appreciated having messaging and web functions in one interface. 

**Satisfaction survey.** A Google Forms survey ran from 12-11 to 12-13 (8 responses: 3 undergraduates, 2 graduate students, 1 founder and 2 venture capitalists; 7 in their 20s, 1 in their 30s). Items are rated 1–5 (5 = strongly agree); "agree" means 4 or 5. Respondents skipped flows they did not try. This survey replaced the plan's SUS form and interviews, so SUS is not reported for the beta (alpha SUS: 78.75, n = 4).

| Area | Item | n | Mean | Agree |
|---|---|---:|---:|---:|
| Host onboarding | Easy to understand | 8 | 4.50 | 7 / 8 |
| | Easy to finish setup | 8 | **3.88** | 5 / 8 |
| | Time taken was reasonable | 8 | 4.38 | 6 / 8 |
| | The agent understood my schedule | 8 | 4.00 | 6 / 8 |
| Guest onboarding | Easy to understand / to start booking | 8 | 4.62 / 4.62 | 7 / 8 each |
| Host booking | Understand request / confirm / see result | 5 | 4.60 / 4.80 / 4.80 | 4–5 / 5 |
| Guest booking | Find a time / complete request / see result | 7 | 4.86 / 4.71 / 4.86 | 6–7 / 7 |
| KakaoTalk group scheduling | Start / collect availability / confirm | 6–7 | 4.29 / 4.17 / 4.67 | 5–6 |
| Overall | Easy to find features | 8 | 4.25 | 7 / 8 |
| | The service responded quickly | 8 | **3.88** | 5 / 8 |
| | No freezes or crashes | 8 | 4.38 | 7 / 8 |
| | I want to use it in real life | 8 | 4.00 | 5 / 8 |

Themes in the open answers (count of respondents): slow KakaoTalk replies (5); Google sign-in failing on mobile inside KakaoTalk (3); English-only interface and no first-use guide (2); setup confirmation that would not complete (2, #704); the assistant misreading a request (2); marking group availability cell by cell instead of dragging (1); the purpose question repeated until answered (1); a time card missing after a confused flow (1); the 12:30 → 11:00/13:30 suggestion that skipped 13:00 (1, #718). Most liked: using the assistant in KakaoTalk, especially inviting it into a room instead of sending a link (5); group scheduling done for the group (2); a suggested time near the guest's availability when nothing matched (1).

**Assessment.** The AI features are reliable enough for the trust guarantees: no leak, wrong decision or false claim was observed offline or in beta. The observed failures are about the flow and its wording, not safety. They are fixed or tracked, and a re-run of the offline sets on the release build will provide updated evidence.


## 4. Defects, Regression Evidence, and Test Readiness

The repository had no `beta` or severity labels during the beta. The severities below are assigned for this report using the plan's definitions.

| Phase | Sev-1 | Sev-2 | Sev-3 | Sev-4 |
|---|---|---|---|---|
| Alpha (11-30) | — | Fixed: iMessage link stuck on Waiting [#587](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/587), [#591](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/591); reply jobs reported failed [#583](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/583); stale time constraint (12:15 → 12:00 class) [#559](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/559) | Fixed: guest card order and position [#563](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/563), [#573](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/573), and layout fixes | Messenger onboarding readability [#541](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/541) (open) |
| Beta (12-07 – 12-12) | — | Fixed: setup confirm loop [#704](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/704) → [#707](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/707); web review not found after KakaoTalk onboarding [#713](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/713) → [#714](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/714); room meeting re-attached after /kickout [#706](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/706) → [#708](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/708); recommendations lost when AI ranking timed out [#659](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/659) → [#662](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/662). **Open: KakaoTalk 1:1 replies never sent [#709](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/709)** | Fixed: handle change stuck in draft [#673](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/673) → [#676](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/676); cannot re-run analysis [#675](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/675) → [#681](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/681). Open: [#674](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/674), [#718](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/718) | Deferred enhancements: [#646](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/646)–[#648](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/648), [#650](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/650), [#677](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/677) |
| Test infrastructure | — | **Open: integration and browser suites fail on `main` [#595](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/595)** | — | — |

**Open issues relevant to release review:** #709 affects replies to a linked host when another KakaoTalk room shares the chat's name. #595 records failing integration and browser tests. The decision above reflects the observed scope of these issues.

Significant fixes were verified as follows:

| Fix | Automated test | Production evidence |
|---|---|---|
| #707 (confirm loop) | `tests/integration/channel-actions.test.ts` updated in the PR | PostHog: `stale_revision` refusals of `setup.confirm_settings` went from **84 (12-08 – 12-11) to 0** after the deploy at 12-12 00:06 KST, and two blocked KakaoTalk hosts confirmed setup on 12-12 |
| #681 (re-run analysis) | Offline eval case HS-07 appended to the host setup set (tagged beta) | — |
| #708, #710, #714 | Tests in each PR (`tests/integration/kakaotalk-*`, unit tests beside the modules) | — |

Test status on the evaluated build was:

| Layer | Status (2026-12-12, `main` `278966a0`) | Details |
|---|---|---|
| Build, lint, typecheck, unit tests | **Pass**: `Check` workflow green on every push to `main` during and after the beta | Iteration 5 baseline 1,973 unit tests ([Testing Documentation §3](Testing-Documentation#results--iteration-5)) |
| Documentation and OpenSpec validation | Pass (same workflow) | — |
| Integration (Vitest, local stack) | **Not green.** Not part of CI; [#595](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/595) has recorded 18 failing tests since 11-30 | — |
| Browser (Playwright) | **Not green**: 31 failures recorded in #595 | Same |
| AI modules (eve evals) | Last official run 12-03 (section 3); not re-run on the beta build | [AI module testing](Testing-Documentation#4-ai-module-testing) |

## 5. Final Readiness Assessment and Hypothetical Action Plan

The remaining risks by area are:

| Area | Risk | Why |
|---|---|---|
| Core functionality | Medium | Four approved bookings were observed; the provisional request completion proxy is 45% against a 60% target |
| Usability | Medium | Setup completion was 50% during the beta and 64% after the 12-12 fix, against a 70% target; setup was the lowest-rated survey step (3.9 / 5), and testers reported slow KakaoTalk replies (5 of 8), Google sign-in failing inside KakaoTalk's mobile browser (3) and an English-only interface (2) |
| Stability and delivery | **High** | KakaoTalk delivery failures were 12.4% of finished sends; #709 affects some 1:1 replies |
| AI quality | Low–Medium | Prior offline sets passed and no safety issue was observed in beta; evaluation on the current build remains pending |
| Privacy and security | Low | No content in analytics; masked replay; 0 leaks offline and in beta |
| Deployment and testing | Medium–High | Integration and browser suites have recorded failures; the internal-user cohort was empty during the beta |

After release, the team can monitor KakaoTalk delivery and resolve #709, restore the integration and browser suites tracked in #595, and repeat the offline AI evaluations on the release build. It can compare request and booking counts with the production database, cut KakaoTalk reply latency (the top survey complaint), fix Google sign-in inside KakaoTalk's browser, and keep tracking the required metrics reported in section 2 (ANR equivalent, crashes, per-feature usage and response time). The release decision rests on the completed beta journeys, positive tester feedback, and observed trust guarantees, with the limitations above tracked for follow-up.
