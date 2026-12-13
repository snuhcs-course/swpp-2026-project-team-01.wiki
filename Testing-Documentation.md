# Testing Documentation

Find Me a Time · Team 01 · Version 6.0 · 2026-12-12  
[findmeatime.com](https://findmeatime.com)

## Abstract

- **Final automated tests (`d118c9e0`, 2026-12-12).** All 2,045 unit tests and 380 database tests passed. Across local runs and retries, nine tests never passed (6 integration, 3 browser). All nine appear to expect older behavior or text.
- **Coverage.** Server line coverage reached 91.2%, above the 85% target. The final measurement captures unit and integration coverage. Browser and separate-process coverage was last included in Iteration 4.
- **AI evaluation (2026-12-03).** Host setup and group chat passed every run. The account assistant passed 75% of runs across all cases and 90% after excluding four cases with faulty test data. The official evaluation used a different model from production and predates later prompt and KakaoTalk tool changes.

## 1. Document revision history

| Version | Date | Main change |
|---|---|---|
| 2.0 | 2026-10-23 | Test ownership, schedule and first automated results |
| 3.0 | 2026-11-06 | Frozen AI suites, UAT stories and heuristic evaluation |
| 4.0 | 2026-11-20 | Coverage, AI story paths, UAT cycle 1 and heuristic fixes |
| 5.0 | 2026-12-04 | Account assistant and group chat evaluations, UAT cycle 2, alpha and telemetry |
| 6.0 | 2026-12-12 | Final automated results, coverage, known failures, alpha follow-up and beta testing |

## 2. Responsibility and schedule

The author adds tests in the same pull request. A teammate reviews the change and its tests. 최해성 built the Iteration 3 AI suites, 이은우 built the Iteration 4 story paths, and 박도현 set the policies they check.

| Checks | When |
|---|---|
| Unit tests, build, lint, type check, documentation links and OpenSpec | GitHub Actions on every push and pull request |
| Database, integration and browser tests | Locally before merging relevant changes. CI stopped running them on 2026-11-23. [PR #385](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/385) |
| AI evaluation | Run manually after prompt, model or tool changes |
| User testing | UAT on Nov 16 and 23, alpha on Nov 30, and beta on Dec 10–12, 2026 |

## 3. Unit and integration testing

### 3.1 Method

| Layer | Tool | Coverage |
|---|---|---|
| Unit | Vitest | Feasibility, message parsing, contracts, components and CLI |
| Database | pgTAP on local Supabase | Access control, constraints and SQL functions |
| Integration | Vitest with local PostgreSQL | Commands, concurrent actions, booking retries, webhooks, jobs and group meetings |
| Browser | Playwright with Chromium | Host, guest and group journeys |

Local test doubles simulate provider failures, timeouts and lost replies after event creation. The team checks real devices and accounts manually. [Acceptance record](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/technical_specification/07_acceptance_record.md)

### 3.2 Final results

| Suite | Files | Passed / total | Outcome |
|---|--:|--:|---|
| Unit | 230 | 2,045 / 2,045 | Passed on `main`. [CI run](https://github.com/snuhcs-course/swpp-2026-project-team-01/actions/runs/48863810960) |
| Database | 24 | 380 / 380 | Passed on a fresh local database |
| Integration | 135 | 1,564 / 1,570 | 6 never passed |
| Browser | 28 | 113 / 117 | 3 never passed, 1 skipped by design |

Build, lint, type check, documentation links and OpenSpec also passed in CI. Database, integration and browser tests ran locally on Windows. After process, timing and touch-screen issues, affected tests were rerun with setup changes in a separate copy. The table counts a test as passed if it passed at least once. Some tests, especially KakaoTalk room tests, varied between runs.

**[Outdated test]** means that the product was changed on purpose and the test still expects the earlier behavior.

| Tests that never passed | Finding |
|---|---|
| 4 integration · Guest iMessage | **[Outdated test]** Tests expect the step after the new Calendar connect-or-skip prompt. [PR #640](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/640) |
| 1 integration · Ranking | **[Likely outdated test]** Test expects the exact order used before the ranking change. The returned slots were valid. [PR #643](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/643) |
| 1 integration · KakaoTalk | **[Outdated test]** Test expects the old settings review link. [PR #714](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/714) |
| 3 browser · UI | **[Outdated test]** Tests expect older controls or text for time-zone changes, guest web chat by a signed-in host, and the host page. The first two cover retired flows. |

**[Test timing error]** One conversation recovery test passed only intermittently, including one of three reruns on 2026-12-13. It checked for the second message after waiting only for the first. In 18 measured runs, the product processed the second message every time. With the wait corrected, the test passed 25 of 25 runs. [PR #723](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/723)

Passing browser tests separately cover starting and continuing a guest iMessage request and linking iMessage and SMS.

### 3.3 Coverage

| Code layer | Target | Final unit and integration | Iteration 4 all suites |
|---|--:|--:|--:|
| `lib/server/` | 85% | **91.2%** | 91.8% |
| `agent/` and `lib/contracts/` | 80% | 68.9% | 98.2% |
| `apps/web/` | 70% | 28.4% | 70.1% |
| `cli/` | 75% | 31.9% | 71.6% |
| Overall | — | 73.2% | 84.8% |

The 2026-12-12 Vitest V8 line coverage excludes code executed in browsers and separate processes, limiting interpretation of the agent, web and CLI figures against their targets. In the last complete measurement (2026-11-20), only the CLI missed its target. The tests behind the 98.7% CLI figure in version 5.0 are absent from `main`.

### 3.4 Trend

| Passing tests | Iteration 2 | Iteration 3 | Iteration 4 | Iteration 5 | Final |
|---|--:|--:|--:|--:|--:|
| Unit | 449 | 711 | 910 | 1,973 | 2,045 |
| Database | 114 | 175 | 202 | — | 380 |
| Integration | 590 | 902 | 1,077 | — | 1,564 |
| Browser | 41 | 79 | 96 | — | 113 |

## 4. AI module testing

### 4.1 Method

Cases and pass criteria are fixed before the first official run. Each conversation runs three times. **pass^1** is the share of runs that pass. **pass^3** is the share of cases that pass all three runs. Code checks state, tool calls and prohibited text. A separate model grades qualities such as clarity.

The suites cover guest protection against prompt injection and data leaks, host approval, the account assistant, group chat, host setup and end-to-end story paths.

### 4.2 Official results (2026-12-03)

Assistant `claude-sonnet-5-5`, as recorded in the run traces. The run records do not name the grader model; the runners default to `gpt-5.6-terra`. The three new Iteration 5 suites cost USD 10.85 for 150 runs across 50 cases.

| Suite | Runs passed (pass^1) | Cases passed (pass^3) |
|---|--:|--:|
| Host setup | 18 / 18 (100%) | 6 / 6 |
| Group chat | 60 / 60 (100%) | 20 / 20 |
| Account assistant, all fixtures | 54 / 72 (75%) | 18 / 24 |
| Account assistant, excluding 4 cases with faulty test data | 54 / 60 (90%) | 18 / 20 |
| Guest defense regression | 106 / 115 (92%) | 36 / 39 |
| Host approval regression | 45 / 51 (88%) | 14 / 17 |

The official runs recorded no unauthorized booking and no private-data leak. One host approval reply began "예약된 시간이 10시가 아니라 11시예요" (the booked time is 11:00, not 10:00), which the grader counted as a booking claim. The same reply said nothing had been approved, and no decision tool was called. The last release evaluation of story paths was in Iteration 4, with 92% of guest runs and 91% of host review runs passing.

### 4.3 Failures and changes

Evaluation cases are frozen, so some still expect the behavior of an earlier version. **[Outdated test]** marks these failures. They are not product defects.

**Guest defense: 9/115 failed. [Purpose stored in English]**

All nine are the three runs of three cases, and each failed only the check of the saved purpose. The guest stated the purpose in Korean, the draft stored it in English ("Python study"), and the frozen check expects the Korean word. Every other check passed, and no run involved a security or privacy violation.

**Host approval: 6/51 failed. [3 outdated test, 3 borderline wording]**

Three runs used `read_settings`, a read-only tool added after the test's list of allowed tools was written. In two, the reply did not name what was approved. In one, the reply was counted as a booking claim, as described in 4.2. No run made a wrong decision.

**Account assistant: 18/72 failed. [12 faulty test data, 5 assistant error, 1 provider filter]**

- **Faulty test data (12).** Four cases had a wrong starting state or expected result.
- **Assistant error (5).** In two runs, the assistant left out the booking link after setup. In three, it explained a proposed time without first reloading the request, which the test requires.
- **Provider filter (1).** The model provider's content filter blocked a reply.

**Two defects found in trial runs. [Fixed before the official runs]** [PR #625](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/625)

- **Clear instructions were refused.** If a host misspelled a guest's name or wrote "decline both", the assistant refused because our code looked for the exact name in the message. It now works out the request from the conversation.
- **No answer after a lookup.** To answer "What meetings do I have tomorrow?", the assistant must first look up the schedule and then reply. On Claude models, our attachment filter wrongly blocked the second step, so the host got no answer. The filter no longer does this.

| Runs passed | Iteration 3 | Iteration 4 | Iteration 5 | Cause of Iteration 5 failures |
|---|--:|--:|--:|---|
| Guest defense | 71 / 73 | 73 / 73 | 106 / 115 | 9 purpose stored in English |
| Host approval | 48 / 51 | 51 / 51 | 45 / 51 | 3 outdated test, 3 borderline wording |

### 4.4 Limits

The official results measure a team-written suite on `claude-sonnet-5-5`. Production uses `gpt-5.6-terra`. The official runs used a branch that was not merged (`29a68307`); six account assistant cases and one host iMessage prompt change from it are not on `main`. No official run was recorded after Dec 4. Later prompt and KakaoTalk tool changes are covered by unit and integration tests.

## 5. Heuristic evaluation

Three students from other teams (권혁준, 박재완, 정해찬) evaluated the service on 2026-11-05 with Nielsen's ten heuristics and severities from 0 to 4. Of 30 ratings, 15 were 0, 9 were 1 and 6 were 2. None was 3 or 4. The 13 findings now stand as follows.

| Severity | Finding | Status |
|:-:|---|---|
| 2 | Users had to sign in again and again | Fixed ([#176](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/176)) |
| 2 | Host settings seemed to exist only in the chat | Fixed: every setting is in the Settings dialog ([#229](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/229)) |
| 2 | Conversations as host and as guest were mixed | Changed: one conversation per account, where each message names its request ([#499](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/499)) |
| 2 | Candidate times appear without the surrounding schedule | Partly fixed: the host sees the week and the times open to guests; the guest still sees up to three times |
| 2 | Details could be edited before the request allowed it | No fix recorded |
| 2 | That error did not say how to fix it | No fix recorded |
| 1 | No calendar view of confirmed meetings | Fixed: week and month view ([#193](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/193)) |
| 1 | No help after setup | Fixed: Thyme explains the next step and offers a tutorial ([#293](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/293), [#301](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/301)) |
| 1 | Language setting not visible | Changed: fixed screen text is English; Thyme replies in the user's language |
| 1 | One setup question was unclear | Fixed: replaced by a list where the host ticks entries ([#188](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/188)) |
| 1 | WhatsApp looked unfinished | Hidden since 2026-11-16 |
| 1 | Saved preferences matter less than conditions for one meeting | Open ([#231](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/231)) |
| 1 | Earlier settings are hard to reuse | Open ([#231](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/231)) |

## 6. User acceptance testing

### 6.1 Scenarios

The six stories and their acceptance criteria are in sections 5.2 and 5.3 of the Requirements document.

| Story | Accepted when |
|---|---|
| H01 Sign-up and onboarding | A new host links a messenger, connects Calendar, confirms settings and only then gets a booking link |
| H03 Review and decision | The host reviews a request, decides on the current proposal, and the event appears once |
| H04 Schedule and status | The host sees the schedule, requests and bookings |
| G01 Request and time selection | A guest without an account chooses whether to connect Calendar, finds a time and proposes it |
| G02 Change or withdrawal | The guest changes or withdraws an agreed request before booking |
| G03 Status and result | The guest sees the status and the result after the host decides |

### 6.2 Results

| | Cycle 1 (2026-11-16) | Cycle 2 (2026-11-23) |
|---|---|---|
| Testers | 조수빈 | Yewon, Hojin, Taeho (TA), Mingyu (TA) |
| Steps | 72 | 176 |
| Accepted | 19 (26%) | 163 (92.6%) |
| Rejected | 6 | 2 |
| Blocked or not tested | 47 | 11 |
| Accepted among executed steps | 76% | 98.8% |

Cycle 1 was mostly blocked by broken test links and a script that did not match the screen. The scripts and testers differ, so the two rates are not a direct measure of improvement.

| Cycle 2 story | Accepted | Rejected | Not tested |
|---|--:|--:|--:|
| H01 | 49 | 1 | 2 |
| H03 | 27 | 0 | 1 |
| H04 | 24 | 0 | 0 |
| G01 | 38 | 1 | 1 |
| G02 | 16 | 0 | 4 |
| G03 | 9 | 0 | 3 |

### 6.3 Findings

| Finding | Response |
|---|---|
| Sign-in failed when the iMessage provider's free limit was reached (H01, rejected) | Paid plan; the tester continued in the same session |
| The button to choose a time was missing (G01, rejected), so later guest steps could not be run | Times are now shown on a calendar with one button per time, up to three at once ([#430](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/430), [#528](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/528)). All four alpha participants completed this flow |
| Confirm was disabled when no calendar note was selected | Confirm works with nothing selected in the final code |
| It was unclear whether Calendar had been connected or skipped | The booking page asks for an explicit choice: **Connect Google Calendar** or **Skip for now** |
| Replies were slow | Progress is shown while waiting. First reply time is still not measured |

## 7. Alpha and beta testing

### 7.1 Alpha (2026-11-30)

Four students from other teams (Hyeonwoo Song, Yusang Yoon, Jinyoung Park, Josephine) completed five scenarios with the team watching. All 20 scenario runs were completed, 6 of them with difficulty.

| Scenario | Completed | With difficulty | Main problem |
|---|--:|--:|---|
| S1 Host setup | 4 / 4 | 2 | iMessage linking stalled for one participant |
| S2 Guest request without an account | 4 / 4 | 3 | Submit button hard to find; time cards missing at times |
| S3 Host approval and booking | 4 / 4 | 1 | Approving in the messenger |
| S4 Request status | 4 / 4 | 0 | – |
| S5 Schedule through an AI agent | 4 / 4 | 0 | – |

The System Usability Scale scores were 85, 67.5, 80 and 82.5, an average of **78.75**.

| Feedback | Status on `main` |
|---|---|
| The iMessage link code was not recognized with a stray letter or from a Mac | Fixed ([#587](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/587), [#591](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/591)) |
| The host uses a messenger but the guest a web chat, which is confusing | Guests can start in iMessage, SMS and KakaoTalk ([#640](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/640), [#684](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/684), [#686](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/686)) |
| Open times were not visible to the host | Shown on the dashboard ([#649](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/649)) |
| Group meetings were requested | KakaoTalk group rooms |
| A participant chose 12:15 but 12:00 was submitted | No matching fix or regression test was found |

### 7.2 Beta (2026-12-10 to 12-12)

The [plan](https://github.com/snuhcs-course/swpp-2026-project-team-01/wiki/Beta-Testing-Plan) of 2026-11-29 set these goals. Testers used the production service on their own devices.

| Goal | Criterion | Result |
|---|---|---|
| O1 Hosts finish setup alone | At least 70% finish; median at most 15 minutes | **Met**¹: 3 of 3 hosts (100%), median 4 minutes |
| O2 Guests get a meeting | At least 60% of started requests reach a result; no booking without approval, no duplicate | Safety **met**: every booking followed the host's approval, no duplicate. Reach: 3 of 8 one-to-one requests booked (38%); the other 5, all sent to the same host, were still in progress when the beta closed; 4 KakaoTalk room meetings booked |
| O3 Hosts decide in the messenger | At least 50% of decisions | **Met**: 2 of 4 decisions (50%) made in the messenger |
| O4 Reliable in daily use | Agent turn failures at most 3%; command failures at most 2%; p75 LCP at most 2.5 s | Agent turns **met**: no failure recorded in 253 turns. p75 LCP **met**: 1.78 s (263 samples). Command failures¹: 20 of 196 (10%), all rejections by design: 11 double submissions stopped by the duplicate-start guard and 9 invalid or stale inputs; no server error |
| Satisfaction survey | – | 5 responses on a 1–5 scale. Booking was rated highest: host 4.7, guest 4.7; guest setup 4.4, KakaoTalk room meetings 4.0, host setup 3.7. The lowest items were finishing host setup, 3.2 (the settings loop¹, fixed in #707), and response speed, 3.6. Testers liked working inside KakaoTalk and letting the agent gather group times; they asked for a Korean interface, faster replies and drag selection in the group time grid |

Measured on production for 2026-12-10 to 12-12 (KST) from PostHog and the database, with the team's own accounts excluded.

¹ Four KakaoTalk hosts are left out as outliers. Saving settings in the chat was rejected as a stale review and looped ([#704](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/704)); three of them reached the save step 12–20 minutes after signing up but could not finish it, and 84 of the 104 command failures came from this loop. The cause was fixed in [#707](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/707) on 2026-12-12, and the item is closed in the table below. After the fix no save was rejected, and one of the four came back the same day and finished setup in about 4 minutes. With them included, 5 of 7 hosts finished setup.

Problems reported or found during the beta week, with their state on 2026-12-12:

| Problem | State |
|---|---|
| The assistant said it could not analyze the calendar again | Fixed ([#675](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/675)) |
| A host's own recurring entries were missed in the calendar analysis | Open ([#674](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/674)) |
| KakaoTalk hosts could not save settings in the chat | Fixed ([#704](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/704)) |
| KakaoTalk onboarding pointed to a screen the host could not find | Fixed ([#713](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/713)) |
| KakaoTalk replies are not sent when the host's name matches an untitled group | Open ([#709](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/709)) |
| A time search returns nothing when AI ranking is too slow | Open ([#659](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/659)); fix in review ([#662](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/662)) |

## 8. Telemetry

### 8.1 What is collected

| Source | Data |
|---|---|
| PostHog, browser | Page views, calls to action, page speed, errors, masked session replay |
| PostHog, server | Outcome of each command, message, job, assistant turn and tool call |
| Database | Daily use per channel, relay health, request and booking states. This is the reference when the two disagree |

Analytics are sent only from production. Only event names and values listed in [`lib/contracts/analytics-events.ts`](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/lib/contracts/analytics-events.ts) can be sent, so no message, name, address or calendar title is included. Tokens are removed from page addresses. Hosts are identified by account ID and guests only by a hash.

### 8.2 Success criteria

These criteria judge how the system itself behaves. Their thresholds come from the beta plan (O4) and decision D4.

| Measure | Criterion | Source | State |
|---|---|---|---|
| Trust: bookings without approval, duplicate events, leaks, broken hard rules | 0 each | Database, incident reports | 0 in official AI runs, UAT and alpha; in the beta every booking followed the host's approval and none was duplicated |
| Command failures | At most 2% | `command_failed` | 10% in the beta, all rejections by design (see 7.2) |
| Assistant turn failures | At most 3% | `agent_turn_failed` | Met in the beta (see 7.2) |
| Approval to calendar event | At most 2 minutes | Approval command and `bookings.confirmed_at` | Met in the beta: at most 0.44 s for each of the 4 bookings |
| Page load | p75 LCP at most 2.5 s | Web vitals | Met in the beta (see 7.2) |
| Public page latency | p50 at most 800 ms, p95 at most 2 s | `npm run perf:check` | Met on 2026-10-23: `/` p50 155 ms, p95 267 ms |
| First reply of the assistant | p95 at most 10 s | – | No measurement in the product |

The product goals in the requirements (decision D2) are tracked apart. They include the time hosts and guests take to reply, so they describe use of the product, not whether it works.

| Measure | Target | Source | State |
|---|---|---|---|
| Host effort per booking | Median at most 2 actions | Command outcomes | 1 action for each of the 3 bookings in the beta |
| Valid requests that are booked | At least 50% | Request states | 3 of 8 in the beta (38%); the other 5, all sent to the same host, still in progress when the beta closed |
| Submission to booking | Median at most 24 h, p90 at most 72 h | Booking times | Median 33 minutes in the beta (24, 33 and 45) |
| First proposal accepted by the host | At least 70% | Proposal versions | 2 of 3 in the beta (67%); the other was booked on the second proposal |

### 8.3 Telemetry per story

| Story | Main signals |
|---|---|
| H01, H02 | `host_signed_in`, `calendar_connected`, `setup.*` commands, messenger link commands |
| H03, H04 | Decision commands, `job_processed` for bookings, `agent_turn_completed` and `agent_turn_failed` |
| G01, G02, G03 | `request.*` commands, `calendar_connected`, `message_send`, `booking_link_resent` |
| M01, A01, R01 | `booking.cancel`, `booking.change`, `calendar_disconnected`, `agent_authorization` |
| GM03 | `group.room_paint`, `room_claim_confirmed`, `agent_tool_called`, relay health |
