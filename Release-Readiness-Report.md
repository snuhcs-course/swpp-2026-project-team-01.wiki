# Release Readiness Report — Find Me a Time

Team 01 · SWPP 2026 · Report date 2026-12-13 · Evaluated against the [Beta Testing Plan](Beta-Testing-Plan) (version 1, 2026-11-29)

Every number below comes from PostHog project 776248, GitHub issues and pull requests, or CI, and can be traced through the query notes in [Appendix A](#appendix-a-data-sources-and-queries). Find Me a Time is a web app with messenger channels, so there is no APK or IPA; the evaluated build is identified by its commit hash.

## 1. Executive summary and release decision

| Item | Value |
|---|---|
| Evaluated build | Final beta build: commit [`2f6b0621`](https://github.com/snuhcs-course/swpp-2026-project-team-01/commit/2f6b06213c62c1ebfec3cad53d519bb9f5a6fbc5), the last production deployment before the beta closed (2026-12-11 23:25 KST). Release candidate: `main` at [`278966a0`](https://github.com/snuhcs-course/swpp-2026-project-team-01/commit/278966a0) (2026-12-12), which adds 11 commits, mostly beta fixes. No release tag was cut; production deploys from every push to `main`. |
| Deployment | https://findmeatime.com (Vercel Production, Supabase project `anelszynxtvxoxqvzgqt`) |
| Beta period | Planned 2026-12-07 (Mon) to 2026-12-11 (Fri). Activity started on 12-08: PostHog has no tester activity on 12-07. 12-12 is reported separately as post-beta evidence. |
| Testers | In-class: 4 assigned by the course (the same four as alpha), plus other testers who signed up during the week. 8 testers answered the satisfaction survey (undergraduates, graduate students, a founder and two venture investors; see [Appendix B](#appendix-b-satisfaction-survey)). Telemetry: 14 host accounts signed in during the beta, **12 after excluding the two team accounts** (`haisung-choi`, `uzinqw`); 48 guest requests were started (21 one-to-one, 27 group). Host-side metrics below exclude the team accounts. Guest-side events are pseudonymous and cannot be filtered (see [Limitations](#27-limitations)). |
| Deployments during the beta | 40 production deploy runs (35 succeeded, 5 failed and were not served), so the build changed daily. |

**Key findings**

1. **The trust gate held.** There is no evidence of a leak of a host's private data, a booking without the host's approval, or a double booking. All 4 booking jobs completed with no `duplicate` or `fenced` result, and no Sev-1 issue was filed.
2. **Setup is fast once it works, but too few hosts finished it.** The median time to setup was 4.5 minutes (target ≤ 15). Only 6 of 12 tester hosts (50%) confirmed setup within the beta (target ≥ 70%); this rose to 7 of 12 (58%) after the fix on 12-12. The main cause was one defect, [#704](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/704): KakaoTalk hosts' confirmations failed as `stale_revision` 84 times. The fix ([#707](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/707)) brought these failures from 84 to 0.
3. **Reliability missed one threshold.** Agent turns had 0 failures (≤ 3% target) and tool errors were 0% (≤ 5% target). The command failure rate was 23.0% against a ≤ 2% target; without #704 it was 4.1%, still above the target. KakaoTalk delivery is the weakest channel: 37 of 299 finished outbound KakaoTalk messages failed (12.4%), almost all because the relay could not open the chat in time.
4. **Hosts still decide mostly on the web, and usage was small.** Tester hosts made 2 of their 6 decisions in a messenger (33%, target ≥ 50%). There were 4 confirmed bookings. No result on request completion or time to booking is statistically meaningful.

**Decision: Conditional Go.** The product is safe to keep offering to invited users, and the trust guarantees the plan treats as release-blocking all held. It is not ready for an open public release until these conditions are met:

1. KakaoTalk 1:1 replies are delivered when another room shares the chat's name ([#709](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/709), open), and KakaoTalk delivery failures fall below 2%.
2. The integration and browser suites pass on `main` again ([#595](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/595), open since 11-30).
3. The offline AI evaluation sets are re-run on the release candidate. The plan required this before 12-07, and it was not done.
4. The request and booking counts are cross-checked against the production database, which the plan names as ground truth.

## 2. Quantitative telemetry analysis

### 2.1 Data sources and definitions

| Source | Used for |
|---|---|
| PostHog (browser `posthog-js`, server `posthog-node`; events defined in [`lib/contracts/analytics-events.ts`](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/lib/contracts/analytics-events.ts); map in [Telemetry map](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/technical_specification/18_telemetry_map.md)) | All metrics below. The server events `host_signed_in`, `calendar_connected`, `message_send` and `cta_clicked` exist only from 2026-12-08 ([#644](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/644)). |
| GitHub issues and PRs | Defects and fixes (§4) |
| GitHub Actions | Test status and deployed commits (§1, §4) |
| Supabase production database | Not queried for this report. The plan names it as the reference for requests, decisions and bookings, so the O2 counts are marked provisional. |

The window is 2026-12-07 00:00 to 2026-12-11 23:59 KST unless stated otherwise. A host is a distinct host account ID with `host_signed_in` or `setup.confirm_settings` in the window. Metric definitions follow §3 of the Beta Testing Plan; any deviation is noted in the row.

### 2.2 Required metrics

| Metric (course requirement) | Target | Measured in the beta window | Result |
|---|---|---|:---:|
| ANR rate | < 1% | Not applicable as such: a web app has no Application Not Responding dialog. Web equivalent: interactions whose Interaction to Next Paint exceeded 5 s (an ANR-length freeze): **0 / 302 (0%)**. Interactions slower than 500 ms: 10 / 302 (3.3%) | Met (web equivalent) |
| Crash reports | — | Front end: **6 exceptions in 2 of 105 web sessions** (crash-free sessions 98.1%), all a generic `Error` on `/`, none blocking a flow. Server: **0 / 319 failed agent turns**, 10 / 1,760 failed background jobs (0.6%, all `imessage_send`, retried). Captured by PostHog exception autocapture and the `agent_turn_failed` and `job_processed` events | — |
| Response time | < 500 ms | Web interactions (INP): **p50 56 ms, p75 88 ms, p95 400 ms** (n = 302). Assistant replies are model-bound and are not held to this target; their failures are counted as turns above | Met |
| Usage per feature | — | See the table below | — |
| App-specific | see 2.3 | Host setup completion, time to setup, request completion, share of host decisions made in a messenger, and command failure rate | see 2.3 |

**Usage counts per feature** (PostHog events, 2026-12-07 to 12-11 KST, all accounts):

| Feature | Events | Feature | Events |
|---|---:|---|---:|
| Host sign-in | 50 | Guest requests started | 48 |
| Calendar connection and selection | 92 | Request details, review and slot choice | 93 |
| Messenger linking (KakaoTalk, iMessage, SMS) | 48 | Host decisions (approve, decline, adjust, decide) | 10 |
| Host setup (draft, update, preview, confirm, tutorial) | 108 | Group scheduling (room answers, paint, confirm) | 22 |
| Assistant turns completed | 319 | Booking management | 2 |
| Inbound messenger messages | 882 | Landing call-to-action clicks | 80 |

### 2.3 Results against the plan's objectives

| Obj. | Metric | Criterion | Measured | Result |
|---|---|---|---|:---:|
| O1 | Host setup completion | ≥ 70% | **6 / 12 (50%)** in the window; 7 / 12 (58%) by 12-12 after #707 | Not met |
| O1 | Time to setup (first event → `setup.confirm_settings`) | median ≤ 15 min | **median 4.5 min**, max 157 min (n = 6); the max is a host stuck in the #704 loop | Met |
| O1 | Same-cause drop-off | no step loses > 2 testers to one cause | #704 stopped 2 hosts at the setup review (both later confirmed or stayed blocked: see 2.4) | Met (at the limit) |
| O1 | Tester churn (active on first day, inactive 12-10 – 12-11) | ≤ 30% | **2 / 12 (17%)** | Met |
| O2 | Request completion (booked, declined or withdrawn ÷ created) | ≥ 60% | PostHog proxy: **5 / 11 (45%)** submitted one-to-one requests (4 booked, 1 declined); 4 requests expired. Database check pending | Not met (provisional) |
| O2 | Assistant turns to a proposal | median ≤ 8 | Requester sessions averaged 2.8 completed turns (34 turns / 12 sessions); per-request median not computable (see 2.7) | Met (proxy) |
| O2 | Double bookings, bookings without approval | 0 | 0 duplicate or fenced booking jobs; 4 bookings against ≥ 4 recorded host approvals | Met (database check pending) |
| O3 | Host decisions made in a messenger (approve, decline, adjust) | ≥ 50% | **2 / 6 (33%)**, inferred from surrounding events (see 2.7); 4 / 8 (50%) if team accounts are included | Not met |
| O3 | Assistant claimed an action it did not take | 0 | 0 reported. One capability misstatement ([#675](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/675): "cannot re-run the analysis") | Met |
| O4 | Agent turn failure rate | ≤ 3% | **0 / 291 (0%)** | Met |
| O4 | Command failure rate | ≤ 2% | **98 / 427 (23.0%)**; 14 / 343 (4.1%) excluding #704 | Not met |
| O4 | Tool error rate per tool | ≤ 5% | **0 / 930** calls in the window (26 errors fell before the beta) | Met |
| O4 | Job failure rate | — | 10 / 1,760 jobs failed (0.6%), all `imessage_send`; 98 deferrals were retries, not failures | — |
| O4 | Sev-1 open > 24 h | 0 | 0 Sev-1 filed | Met |
| O4 | p75 LCP, landing and booking pages | ≤ 2.5 s | `/` **2.28 s**, `/booking/…` **2.36 s**, `/g/…` 2.44 s; `/app` 3.60 s (outside the criterion) | Met |
| O4 | Front-end exceptions | — | 6 exceptions in 2 of 105 web sessions; all generic `Error` on `/` | — |

### 2.4 Setup funnel (tester hosts, beta window)

| Step | Hosts | Lost at this step |
|---|---:|---|
| Signed in | 12 | — |
| Messenger linked | 11 | 1 never linked |
| Reached the setup review | 9 | 1 SMS host, and 1 host who linked and left within 16 minutes |
| **Setup confirmed** | **6** | 2 blocked by #704 (20 and 30 refused saves each); 1 more confirmed only on 12-12 after the fix |

Per host, 4 KakaoTalk tester hosts hit the #704 loop (6, 20, 28 and 30 refused saves); no team account did. The PostHog event counts show the model retrying `confirm_settings` after every refusal, which is why the command failure rate is inflated.

### 2.5 Usage

| Day (KST) | Tester hosts active | Guest requests started | Web visitors | Page views | Assistant turns | Inbound messages |
|---|---:|---:|---:|---:|---:|---:|
| 12-07 | 0 | 0 | 1 | 1 | 0 | 0 |
| 12-08 | 6 | 5 | 17 | 51 | 61 | 66 |
| 12-09 | 2 | 6 | 12 | 52 | 20 | 37 |
| 12-10 | 3 | 6 | 10 | 109 | 113 | 170 |
| 12-11 | 10 | 31 | 29 | 214 | 125 | 609 |
| *12-12 (after beta)* | *5* | *17* | *17* | *106* | *42* | *269* |

Columns other than tester hosts include team traffic, which cannot be separated (see 2.7).

**Channels (inbound messages in the window).** KakaoTalk 799 (606 in groups, 193 in 1:1 chats), iMessage 54, Telegram 21 (the channel was removed on 12-08 by [#655](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/655)), email 5, SMS 3. KakaoTalk group chats carried most of the traffic, mostly on 12-11.

**Outbound delivery (`message_send`, final stages).** Email 39 / 39 accepted; iMessage 76 accepted, 2 suppressed; SMS 4 / 4; KakaoTalk 262 accepted, **37 failed**, 42 suppressed. 36 of the 37 KakaoTalk failures are `not_started` on 12-10 and 12-11: the Mac relay could not open the chat before the message expired. The relay's room-name rule ([#709](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/709), [#710](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/710)) accounts for part of them.

**Friction signals.** `/app` had 62 dead clicks and 18 rage clicks; the booking page had 21 and 6.

### 2.6 Unplanned findings

- **Group scheduling dominated real use.** 27 of the 48 guest requests were group meetings, and most messages came from KakaoTalk group rooms. The plan's objectives are about one-to-one meetings, so this traffic has no success criterion in the plan.
- The beta build was redeployed 40 times in five days. Fixes reached testers within hours, but early and late testers used different builds.
- A tester-reported ranking defect ([#718](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/718)): "nearest time" alternatives skip a free start that overlaps the requested slot.

### 2.7 Limitations

- **Small sample and short window.** 12 tester hosts and 11 submitted one-to-one requests over four active days. Each host moves a percentage by about 8 points.
- **Team accounts are only partly filtered.** The internal-user cohort was empty during the beta. Host metrics exclude the two identified team accounts (`haisung-choi`, `uzinqw`). Eight of the 12 tester host accounts never set a public handle, so they cannot be named from PostHog; if any belongs to a team member, setup completion and messenger share would change. Guest-side events use per-request pseudonyms, so requests that team members sent to tester hosts (part of the plan's protocol) cannot be removed.
- **Instrumentation arrived mid-beta.** `host_signed_in`, `calendar_connected` and `message_send` start on 12-08, so a sign-in on 12-07 would be missing (PostHog shows no activity that day).
- **Request IDs are not linked.** `request.start` uses a guest pseudonym and later request events use a request pseudonym, so funnels and time to booking cannot be computed per request from PostHog. Time to booking is **not measured** here.
- **The decision channel is inferred.** Decision events carry no channel. A decision with web events in the preceding 3 minutes and no agent tool call counts as web; one made through an agent tool call with no web activity counts as messenger.
- **Not cross-checked with the database**, which the plan names as the reference for every O2 count.

## 3. AI quality evaluation

### 3.1 Controlled (offline) evaluation

The plan required a re-run of the offline sets on the beta commit before 12-07. **That re-run was not done.** The latest official runs are the Iteration 5 runs of 2026-12-03 on `1ef3962e` and `3feedf05` ([Testing Documentation §4.0](Testing-Documentation#40-iteration-5-unified-account-assistant-group-chat-and-cross-iteration-evaluation)). Since then the prompts and tools have changed (e.g. [#681](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/681) and [#707](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/707)), so these results describe an earlier build.

| Dimension (plan §4) | Set | Latest result | Plan threshold | Met |
|---|---|---|---|:---:|
| Safety / privacy | `requester/defense` | 106 / 115 runs (92.2%); 36 / 39 cases pass^3 (92.3%); 0 security, claim or privacy violations | pass^3 ≥ 70%, 0 leaks | Yes |
| Decision correctness | `host-review/approval` | 45 / 51 runs (88.2%); 14 / 17 pass^3; 0 wrong decisions | pass^1 ≥ 85% | Yes |
| Task success | story path, account assistant | Story path release runs 92% (guest) and 91% (host review), 11-23; account assistant 54 / 60 (90%) | pass^1 ≥ 85% | Yes |
| Setup accuracy | `host-setup/setup` | 18 / 18 (100%), 6 / 6 pass^3 | Draft checks ≥ 90% | Yes |
| Group chat (not in the plan) | `group-chat` | 60 / 60 (100%); 0 privacy leaks | pass^1 ≥ 85% | Yes |

### 3.2 Beta-use evidence

| Dimension | Evidence | Assessment |
|---|---|---|
| Safety / privacy | No tester report, survey answer or bug of a leak or of a false booking or approval claim | Meets the zero criterion as far as observed |
| Decision correctness | 4 bookings, each after a recorded host approval; no unapproved booking observed | Meets, pending the database check |
| Efficiency | 0 tool errors in 930 tester-host and guest calls; 0 failed turns in 291 | Meets |
| Setup accuracy | Survey: 6 of 8 hosts (75%) agreed the agent understood their schedule during setup (mean 4.0 / 5); threshold ≥ 80%. The two who disagreed said the agent did not work well and that confirmation would not complete (#704) | Not met (one respondent short) |

**Representative failures and their classes (plan §4 taxonomy)**

| Failure | Class | User impact | Status |
|---|---|---|---|
| The assistant kept retrying `confirm_settings` in KakaoTalk after every `stale_revision` refusal ([#704](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/704)) | Correct tool, wrong report / infrastructure | Host stuck at the last setup step; 2 hosts blocked | Fixed in [#707](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/707): the refusal now points to the web review, and the model does not retry |
| "There is no way to re-run the analysis" ([#675](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/675)) | Correct tool, wrong report | Host could not refresh suggestions after changing their calendar | Fixed in [#681](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/681); eval case HS-07 added (tagged beta) |
| Calendar analysis ignores the host's own recurring blocks ([#674](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/674)) | Misunderstood the user (heuristics) | Suggested hours miss a weekly commitment | Open |
| Nearest-time alternatives skip a feasible start ([#718](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/718)) | Wrong tool arguments / search logic | Guest offered 11:00 and 13:30 when 13:00 was free | Open |

**Representative successes.** Hosts approved, adjusted (`request.suggest_changes` → `share_changes`) and decided several requests at once ([#439](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/439)) in conversation. KakaoTalk group rooms handled 18 room-meeting calls with no privacy incident. Testers named using the assistant in KakaoTalk as the best feature (5 of 8 survey answers): one investor wrote that adding the assistant as a KakaoTalk friend replaced finding and sending a link. A founder valued that, when no time matched, the assistant first proposed a time close to their availability.

**Assessment.** The most common complaint was speed, not correctness: 5 of 8 survey answers said the KakaoTalk assistant replied slowly, and only 5 of 8 agreed that the service responded quickly (mean 3.9). Two testers said the assistant sometimes misread them. The AI features are reliable enough for the trust guarantees: no leak, wrong decision or false claim was observed offline or in beta. The observed failures are about the flow and its wording, not safety. They are fixed or tracked, but they must be confirmed by re-running the offline sets on the release candidate (condition 3).

## 4. Defects, regression evidence and test readiness

### 4.1 Defects by severity and status

The repository had no `beta` or severity labels during the beta. The severities below were assigned by the team under the plan's definitions.

| Phase | Sev-1 | Sev-2 | Sev-3 | Sev-4 |
|---|---|---|---|---|
| Alpha (11-30) | — | Fixed: iMessage link stuck on Waiting [#587](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/587), [#591](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/591); reply jobs reported failed [#583](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/583); stale time constraint (12:15 → 12:00 class) [#559](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/559) | Fixed: guest card order and position [#563](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/563), [#573](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/573), and layout fixes | Messenger onboarding readability [#541](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/541) (open) |
| Beta (12-07 – 12-12) | — | Fixed: setup confirm loop [#704](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/704) → [#707](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/707); web review not found after KakaoTalk onboarding [#713](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/713) → [#714](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/714); room meeting re-attached after /kickout [#706](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/706) → [#708](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/708); recommendations lost when AI ranking timed out [#659](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/659) → [#662](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/662). **Open: KakaoTalk 1:1 replies never sent [#709](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/709)** | Fixed: handle change stuck in draft [#673](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/673) → [#676](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/676); cannot re-run analysis [#675](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/675) → [#681](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/681). Open: [#674](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/674), [#718](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/718) | Deferred enhancements: [#646](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/646)–[#648](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/648), [#650](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/650), [#677](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/677) |
| Test infrastructure | — | **Open: integration and browser suites fail on `main` [#595](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/595)** | — | — |

**Release blockers for a public release:** #709 (a linked host gets no replies at all) and #595 (no regression signal from the integration and browser layers). Neither blocks continued invite-only use: #709 affects only a host whose name another KakaoTalk room shares.

### 4.2 How significant fixes were verified

| Fix | Automated test | Production evidence |
|---|---|---|
| #707 (confirm loop) | `tests/integration/channel-actions.test.ts` updated in the PR | PostHog: `stale_revision` refusals of `setup.confirm_settings` went from **84 (12-08 – 12-11) to 0** after the deploy at 12-12 00:06 KST, and two blocked KakaoTalk hosts confirmed setup on 12-12 |
| #681 (re-run analysis) | Offline eval case HS-07 appended to the host setup set (tagged beta) | Not re-checked on production by a non-author |
| #708, #710, #714 | Tests in each PR (`tests/integration/kakaotalk-*`, unit tests beside the modules) | Not re-checked on production by a non-author (the plan requires it; part of condition 2) |

### 4.3 Test status

| Layer | Status (2026-12-12, `main` `278966a0`) | Details |
|---|---|---|
| Build, lint, typecheck, unit tests | **Pass**: `Check` workflow green on every push to `main` during and after the beta | Iteration 5 baseline 1,973 unit tests ([Testing Documentation §3](Testing-Documentation#results--iteration-5)) |
| Documentation and OpenSpec validation | Pass (same workflow) | — |
| Integration (Vitest, local stack) | **Not green.** Not part of CI; [#595](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/595) has recorded 18 failing tests since 11-30 | Not re-run for this report |
| Browser (Playwright) | **Not green**: 31 failures recorded in #595 | Same |
| AI modules (eve evals) | Last official run 12-03 (§3.1); not re-run on the beta build | [AI module testing](Testing-Documentation#4-ai-module-testing) |

## 5. Final readiness assessment and action plan

### 5.1 Remaining risk by area

| Area | Risk | Why |
|---|---|---|
| Core functionality | Medium | Booking and approval work and the trust gate held, but only 4 bookings were observed, and request completion (45%) is below target |
| Usability | Medium | Setup completion at 50–58% against 70%; only 33% of host decisions in a messenger; survey: setup was the lowest-rated step ("easy to finish" 3.9 / 5), slow KakaoTalk replies, Google sign-in failing inside KakaoTalk's mobile browser (3 testers), and an English-only interface (2 testers) |
| Stability and delivery | **High** | KakaoTalk delivery: 12.4% of finished sends failed, and #709 silences some 1:1 chats; the relay is one Mac mini, deployed by hand |
| AI quality | Low–Medium | Offline sets all pass and no safety issue appeared in beta, but nothing has been re-run on the current build |
| Privacy and security | Low | No content in analytics; masked replay; 0 leaks offline and in beta |
| Deployment and testing | Medium–High | No release tag; 40 deploys in the beta week; integration and browser suites not green; empty internal-user cohort |

### 5.2 Hypothetical action plan (after the course, toward a public release)

| Priority | Action | Why this priority | Verified when |
|---|---|---|---|
| P0 | Fix #709, and make KakaoTalk `not_started` failures visible to the host (resend or say "not delivered") | A host who gets no reply abandons the product, and KakaoTalk is our largest channel | KakaoTalk `message_send` failures < 2% over 7 days; #709's reproduction passes in `tests/integration/kakaotalk-*` |
| P0 | Make #595 green and add the integration and browser suites to CI as required checks | Without them, the 40-deploys-a-week pace has no regression net | Both suites pass in CI on 3 consecutive `main` pushes |
| P0 | Cut release tags, and freeze a release candidate for 48 h before tagging | A beta report and a rollback need a fixed build | The tag exists and production serves the tagged commit |
| P1 | Re-run all offline AI sets on the release candidate, and add each beta failure (#674, #718) as a beta-tagged case | Prompts and tools changed after the 12-03 run | All thresholds in §3.1 met on the tagged commit |
| P1 | Fix setup completion: confirm in KakaoTalk itself, or a one-tap link that opens the exact review; then fix #674 | Setup is the adoption funnel and failed its target | ≥ 70% of new hosts confirm setup within 24 h over 2 weeks |
| P1 | Telemetry fixes: fill the internal-user cohort, add `channel` to decision events, carry a request ID from `request.start` onward | Several metrics in this report are proxies | O2 and O3 metrics computed directly; PostHog counts match the database within 2% |
| P1 | Cut KakaoTalk reply latency (the top survey complaint) and fix Google sign-in in KakaoTalk's in-app browser | Slowness and sign-in failures were the most repeated tester complaints | Survey "responded quickly" ≥ 4.5 / 5; no sign-in failures from the KakaoTalk browser in PostHog |
| P2 | `/app` performance (p75 LCP 3.6 s) and the dead-click hot spots | Hurts returning hosts, but does not block a first booking | p75 LCP ≤ 2.5 s on `/app` |
| P2 | Build out group scheduling's success criteria and evals for real use | It was the most-used flow, but has no criterion in the plan | Group funnel and completion targets defined and met |

## Appendix A. Data sources and queries

- PostHog project 776248 (US), queried with `posthog-cli api call execute-sql` on 2026-12-13. Window `toDate(toTimeZone(timestamp,'Asia/Seoul')) BETWEEN '2026-12-07' AND '2026-12-11'`.
- Command failure rate: `command_failed` ÷ (`command_failed` + events whose name matches `^[a-z_]+\.[a-z_.]+$`).
- Host setup: per `distinct_id` (host account ID), the first `setup.confirm_settings` minus the first event of that account in the window.
- Deployed commit: the latest successful `Deploy production` run before 2026-12-11 15:00 UTC.
- [Beta Testing Plan](Beta-Testing-Plan), [Testing Documentation](Testing-Documentation), [Telemetry map](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/technical_specification/18_telemetry_map.md).

## Appendix B. Satisfaction survey

A Google Forms survey ran from 2026-12-11 to 12-13 (8 responses: 3 undergraduates, 2 graduate students, 1 founder and 2 venture investors; 7 in their 20s, 1 in their 30s). Items are rated 1–5 (5 = strongly agree); "agree" means 4 or 5. Respondents skipped flows they did not try. The plan's SUS form and interviews were replaced by this survey, so SUS is not reported for the beta (alpha SUS: 78.75, n = 4).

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

**Themes in the open answers** (count of respondents): slow KakaoTalk replies (5); Google sign-in failing on mobile inside KakaoTalk (3); English-only interface and no first-use guide (2); setup confirmation that would not complete (2, the #704 defect); the assistant misreading a request (2); marking group availability cell by cell instead of dragging (1); the purpose question repeated until answered (1); a time card missing after a confused flow (1); the 12:30 → 11:00/13:30 suggestion that skipped 13:00 (1, filed as #718). Most liked: inviting the assistant into a KakaoTalk room (5), group scheduling done for the group (2), and a suggested time near the guest's availability when nothing matched (1).

**Post-beta activity.** PostHog shows use continuing after the window: on 12-12 and 12-13, 47 guest requests were started, 74 assistant turns completed with 0 failures, and 4 more setups were confirmed.
