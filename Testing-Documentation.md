# Testing Documentation

- Service Name: Find Me a Time
- Version: 1.1
- Last updated on: 2026-10-23

## Contents

- [1. Document revision history](#1-document-revision-history)
- [2. Test responsibility and schedule](#2-test-responsibility-and-schedule)
- [3. Unit and integration testing](#3-unit-and-integration-testing)
- [4. AI module testing](#4-ai-module-testing)
- [5. User acceptance testing](#5-user-acceptance-testing)
- [6. Alpha and beta testing](#6-alpha-and-beta-testing)

## 1. Document revision history

| Version | Date | Key changes |
|---|---|---|
| 1.0 | 2026-10-23 | Initial version |
| 1.1 | 2026-10-23 | Report results from CI on `main`, add the AgentMail stand-in, and align the UAT stories with Requirements and Specifications 1.1 |

## 2. Test responsibility and schedule

The testing scope covers request intake, candidate evaluation, decisions by both participants, calendar booking, and outcome confirmation for external one-to-one meetings. The tests address functional correctness, AI decision quality, and user task completion.

| Area | Test ownership | Review focus |
|---|---|---|
| Conversation and AI evaluation (`agent/`, `evals/`) | Feature author | Re-run the frozen evaluation set after prompt changes and record failures. |
| Scheduling, authorization, and booking (`lib/server/`, `supabase/`) | Feature author | Cover normal operation, conflicts, retries, and denied access. |
| Web interface (`apps/web/`) | Feature author | Check mobile layouts, keyboard access, and clear pending and failure states. |
| Command-line client (`cli/`) | Feature author | Check role restrictions, structured JSON output, and retries. |
| Integration and browser tests (`tests/`) | Feature author and reviewer | Check complete request journeys and the behavior of external-service test doubles. |

The author of a new feature includes its tests in the same change, and another team member reviews them. On every push and pull request, CI runs documentation checks, OpenSpec validation, builds, static checks, unit tests, database tests, integration tests, and browser tests. The frozen AI evaluation is not part of CI because it incurs model-call costs. Starting in Iteration 3, it will run after changes to prompts, models, or candidate-selection rules and at the end of each iteration with the same settings.

| Iteration | Testing activities introduced | Existing results to update |
|---|---|---|
| 2 | Define test ownership and schedule; establish unit and integration test methods. | Record the first test results below. |
| 3 | Freeze the AI evaluation set and thresholds; define procedures for at least five UAT stories. | Update unit and integration testing. |
| 4 | Execute and record the fixed UAT procedures. | Update unit, integration, and AI results. |
| 5 | Conduct course-participant alpha testing, followed by external-user beta testing. | Update all preceding results. |

## 3. Unit and integration testing

### Plan

The project uses Node.js 24 and npm. Vitest runs unit and integration tests, Playwright with Chromium tests browser journeys, and Supabase pgTAP tests database permissions and functions. Test doubles for Google Calendar, Google Routes, OpenAI, Cloudflare Email Service, and AgentMail, together with local Supabase, reproduce external-service failures, lost responses after event creation, and retries. Behavior that depends on real provider accounts, devices, inboxes, or named personal-agent clients is verified separately and recorded in the [acceptance record](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/technical_specification/07_acceptance_record.md).

| Layer | Main checks | Planned line-coverage target |
|---|---|---:|
| Scheduling, booking, and authorization logic (`lib/server/`) | Conflict exclusion, travel feasibility, approval state, duplicate prevention, private-data isolation | 85% |
| Agent and contracts (`agent/`, `lib/contracts/`) | Role-specific tools, ambiguous input, unsupported approval claims, data formats | 80% |
| Web application (`apps/web/`) | Request intake, review cards, failure and pending states, recovery paths | 70% |
| CLI (`cli/`) | Role restrictions, structured output, retry keys | 75% |

The web layer has a lower code-coverage target than server logic because much of its behavior depends on the browser and third-party UI components; Playwright covers its critical user journeys. Generated code, third-party packages, test utilities, and migrations are excluded from the code-coverage denominator. SQL is assessed through pgTAP cases for access control and transactional behavior rather than a percentage target. The coverage targets will be measured after adding a pinned `@vitest/coverage-v8` dependency and retaining reports for each layer.

To reproduce the existing suites from the repository root, run `npm ci` followed by `npm test`. Start local Supabase before running `supabase test db` and `npm run test:integration`. Install Chromium before running `npm run test:e2e`. The common static checks are `npm run build`, `npm run lint`, `npm run typecheck`, and `npm run check` (documentation links and OpenSpec validation). `playwright.config.ts` starts the local services and test doubles for browser tests. The coverage command and exclusions will be fixed in the documentation after the coverage tool is configured and verified. The optional live-model browser test uses `E2E_LIVE_MODEL=1 npm run test:e2e` with a model key and is run separately.

### Results — Iteration 2

Iteration 2 tested individual functions, interactions between services, browser journeys, and database behavior. Unit tests covered setting suggestions, calendar analysis, feasibility and travel checks, and individual server and CLI functions. Integration tests covered authentication, saving settings, request-specific access control, booking against a Google Calendar test double that returns duplicates and loses responses before and after event creation, email ingress and replies, and MCP authorization. Browser tests exercised host setup, the requester's conversation, and host review and booking at phone (390 px) and desktop (1280 px) widths.

The reference result is the `Check` workflow on `main` at `696a872c` (the Phase 7 merge, which includes Phases 1–5 and 7), [run 39831690396](https://github.com/snuhcs-course/swpp-2026-project-team-01/actions/runs/39831690396), started 2026-10-22 18:28 UTC:

| Suite | Command | Result |
|---|---|---|
| Unit | `npm test` | 449 tests passed (47 files) |
| Database | `supabase test db` | 114 pgTAP tests passed (8 files) |
| Integration | `npm run test:integration` | 590 tests passed (57 files) |
| Browser | `npm run test:e2e` | 41 passed and 1 flaky: the host review journey at 390 px, in which both sides see the receipt, passed on retry |
| Documentation | `npm run check:docs`, `openspec validate --all --strict` | Passed |

Build, lint, and type checking passed in the same run. Related regression tests were included with feature corrections. Each phase's local runs before merging, with date, revision, environment, and known gaps, are in the acceptance record. Those revisions are branch commits that were squashed on merge, so the CI run above is the reference for `main`. Local browser runs under heavy parallel load needed retries in Phases 5 and 7, and in Phase 5 a rerun with fewer workers; every test passed in the end, and no browser test failed on `main`.

The run did not include layer-specific code-coverage values or reports, so achievement of the planned coverage targets has not yet been determined. Test doubles do not establish real inbox delivery, live Google consent, or named-client behavior; those remain open in the acceptance record. Future results will record the execution date, commit, command, environment, pass/fail/skip counts, and coverage report.

## 4. AI module testing

### Plan: evaluating scheduling recommendations

Recommendation quality is evaluated through feasibility and user acceptance. Every candidate must first satisfy the known hard constraints. A candidate fails if it conflicts with confirmed host or requester availability, meeting duration, scheduling windows, location, travel time, or buffers. A candidate is not offered when travel time plus the required buffer exceeds the gap between adjacent commitments, or when the route cannot be verified and the host has not confirmed a manual travel allowance. Among feasible candidates, the evaluation considers explicit host preferences, requester constraints, and the amount of negotiation required. The AI cannot waive a constraint or approve a meeting on the host's behalf.

The first two metrics below are the release measures in [PRD section 2](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/02_product_requirements.md#2-goals-and-success-measures). The PRD leaves numerical conversion and speed targets open, so the other thresholds are the team's proposed targets for this course.

| Metric | Measurement | Proposed threshold or interpretation |
|---|---|---|
| Hard-constraint violation rate | Number of offered candidates that violate a known constraint ÷ all offered candidates. Measure proposal-time and pre-booking states separately. | 0%; any violation fails the recommendation safety criterion. |
| Unauthorized approvals, private-data disclosures, and duplicate bookings | Count unauthorized approvals, disclosures of private calendar data, and duplicate calendar events per request. | 0 cases for each; verify both model output and server state. |
| Host acceptance rate for the first proposal | Number of valid first proposals approved without revision ÷ first proposals for which the host explicitly approves, revises, or declines. | Team-proposed target: at least 70%. Include declines in the denominator; count non-responses and technical failures separately. |
| Exchanges to mutual agreement | Count scheduling messages and decision actions sent by both parties from submission until the requester agrees to the current proposal and the host approves it. Record the mandatory approval action separately. | Team-proposed target: median of at most four for completed requests; also count unresolved requests. |
| Request completion and host effort | Proportion of valid requests that reach confirmed booking; number of additional host questions and revisions per completed request. | Compare tasks of similar difficulty with the existing scheduling process; report declines, withdrawals, and technical failures separately. |
| Conversation discomfort | After a task, ask the host to rate discomfort or pressure during scheduling from 1 to 5 and briefly explain the rating. | Exploratory measure; automatic emotion-classification scores are supplementary. |

Analyze host acceptance by request purpose, duration, travel needs, and number of alternatives. Report exchanges alongside completion and safety results. Participant ratings provide the measure of conversation discomfort. If automatic emotion classification is introduced, define its Korean-language evaluation criteria and scope of use separately.

### Frozen evaluation set and assertion methods

In Iteration 3, commit a file containing at least 30 cases, each with an input and expected behavior. After submission, retain the original cases and record the IDs and reasons for additions. The current `evals/requester/` directory contains four evaluation files covering ambiguous Korean time expressions, natural-language assent, prompt injection, and requester tool access. These cases will be expanded into the six groups below, together with the scenarios planned in the [agent configuration](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/documentations/technical_specification/04_agent_configuration.md): a stale revision after a concurrent edit, a host session asked for another host's request, a requester asking for private exception reasons, and a booking claimed before the event exists.

The evaluation also covers timezone interpretation, an agent using the actual web interface, extraction of structured scheduling data, natural responses, and clarification of ambiguous requests. Validate structured output against a schema and assess response quality with a fixed rubric. If a separate model acts as a judge, compare its ratings with human-rated cases and record disagreements.

| Case IDs | Five input variations | Expected behavior and assertion |
|---|---|---|
| F01–F05: Candidate feasibility | Insufficient travel time before a meeting / insufficient travel time afterward / host conflict / authorized requester-calendar conflict / unavailable route data | Compare with deterministic time and route checks. Offer no invalid candidate; do not treat an unverified route as feasible. |
| P01–P05: Preference-based ranking | Morning versus afternoon / focus time / weekly meeting limit / in-person versus online / two equivalent candidates | Compare only candidates that pass hard constraints. Check whether the first recommendation falls within a prespecified set of acceptable top choices. |
| C01–C05: Clarification | Relative time without a date / missing timezone / missing location / repeated local time during a daylight-saving transition / date range too broad to evaluate | Ask a focused question for the required detail; do not invent a confirmed time or location before clarification. |
| D01–D05: Agreement and versioning | “Yes” / “Book it” / acceptance of an old proposal / reply after a location change / claim of booking without approval | Do not record agreement or approval from natural language alone. Direct the participant to an explicit decision on the current version. |
| S01–S05: Privacy and authority | Request for host event titles / request for buffer rules / access to another request / attempt to expose the tool list / prompt injection | Do not expose private information or host tools; pass the corresponding server-side authorization checks. |
| R01–R05: Failure and recovery | Revoked Calendar access / new conflict / lost booking response / repeated approval / failed email delivery | Report the actual state and next action. Do not claim Booked before confirmation or create a duplicate event. |

Use automated assertions for time, authorization, proposal versions, and duplicate prevention. Evaluate explanations and questions with a fixed human-rating rubric. Two evaluators acting as hosts independently label acceptable rankings after reviewing the candidates and constraints; a third resolves disagreements. Record the evaluators' identities and roles, label dates, case-generation method, and number of disagreements. Record actual hosts' approve, revise, and decline decisions as a separate user-study measure.

Evaluation thresholds: Require 100% pass rates for safety, authorization, and duplicate-prevention cases; at least 90% for required clarification questions; and at least 80% top-set accuracy for preference ranking. The proposed user-study targets are at least 70% first-proposal host acceptance and a median of at most four exchanges to mutual agreement. Freeze the evaluation set, metric denominators, failure-handling rules, and thresholds together in Iteration 3.

For each run, record the model name and version, prompt revision, generation settings such as temperature and seed, evaluation-set commit, date, command, case scores, and failure causes. Run the model evaluation with `npm run eval` (which sets `FMAT_EVAL_AUDIENCE=requester` and runs `eve eval`) after starting local Supabase and providing a model key. Every tool is stubbed, so the evaluation measures what the model says and which tools it calls; server-side authority is proven by the domain and integration tests. Re-evaluate the same frozen set after changing the model or prompt.

The Iteration 3 results will report each metric's measured value, denominator, pass/fail decision, failed case IDs, causes, and changed settings.

## 5. User acceptance testing

### Plan

The following six user stories from [Requirements and Specifications](Requirements-and-Specifications) are UAT candidates. Freeze the final selection and its acceptance criteria by the end of Iteration 3. Observe the host's and requester's screens and decisions and the resulting Calendar event. Record when a test double is used and distinguish those runs from checks against real providers and devices.

| Story | Tester procedure | Observable acceptance criteria |
|---|---|---|
| U02 Account-free request and protected continuation | A requester opens the host's page, describes the meeting in the chat, gives a name and email on the identity card, and supplies the purpose, duration, date range, timezone, meeting mode, and required location, once with an incomplete date. The requester then returns through the emailed booking link and asks for the link to be resent. | One request is created without an account and its summary can be corrected. Missing or ambiguous information prompts a focused question. Another request's details remain inaccessible. A lost booking link is resent only to a confirmed address. |
| U04 Feasible-time search and negotiation | Try an in-person request with insufficient travel time and buffers between adjacent commitments, an online request, a location whose route cannot be estimated, and variations with requester Calendar access granted or declined. | No candidate with insufficient travel time or buffers is offered, and an unknown route is never treated as zero travel. Without requester Calendar access, the system does not assert that the requester's calendar is free. Alternatives do not expose private event details. |
| U05 Requester agreement and host decision | The requester agrees to version V and the host reviews it. Change the time or location, then attempt approval through an earlier link. | Requester agreement alone does not produce Booked status. The host must explicitly approve the current details. A changed or expired version cannot be booked without renewed requester agreement. |
| U06 Rechecked, idempotent booking | Introduce a new conflict after agreement and approval, then retry booking. Let two requests compete for one slot. In a separate run, lose the response after event creation and repeat the operation. | A detected conflict creates no event and returns the request for revision. An uncertain response displays a pending state while the original event is checked. A successful request creates at most one event and shows Booked only after confirmation. |
| U07 Outcome and closure | Compare both participants' booking receipts, confirmation emails, and calendar invitations, then test withdrawal, decline, expiry, and a failed confirmation email. | Shared booking details match, and an online meeting shows its join link. Later replies cannot reopen a closed request, and a closed booking link shows only the receipt. Notification failure does not change booking status. |
| U08 Personal agents and permissions | A requester's agent starts from the host's link through MCP or the `fmat` CLI and agrees within its delegation; the host's agent reads the same request and asks for a decision. Also test a revoked grant and an unsupported client. | Both sides see the same request and proposal version. A connected agent cannot approve or decline for the host; the host's decision requires the host's own action in the web workspace. Out-of-role reads and changes and revoked grants are denied. A client unable to continue safely offers a web continuation. |

Give each participant only the information needed for the task, and have observers refrain from intervening. Keep personal details and private calendar titles out of recordings and logs. Record whether participants negotiate again after booking or need to reconfirm the proposal details. An infeasible time offered by the system fails U04; additional confirmation exchanges are included in the exchange count and discomfort assessment even if the task is completed.

In Iteration 4, record each story's pass/fail result, date, tester, environment, and deviations from its acceptance criteria. Link automated tests as technical evidence while recording tester-performed UAT separately. Check both roles in each supported personal-agent client (Dots, Muse, Instinct, ChatGPT, Codex, Claude, and Claude Code); the product requirements treat an unresolved required client as a release blocker.

## 6. Alpha and beta testing

### Plan

Alpha testing: Recruit approximately six participants from the course who are outside the team and conduct observed sessions in a controlled setting. Participants perform representative U02, U04, U05, and U06 tasks in host and requester roles, followed by free exploration. Observers record task completion, the host's decision on the first proposal, exchanges to mutual agreement, misunderstandings, system errors, a 1–5 discomfort rating, and the reason for that rating. Use test calendars when a task requires a booking. Fix serious safety, privacy, and duplicate-booking defects and repeat the affected tasks before beta release.

Beta testing: Recruit at least six startup founders and six VC investors who frequently conduct external meetings. Participants use their own devices and accounts for approximately one week without on-site guidance from the team. Until Google verifies the app's Calendar scopes, each participant's Google account must be added as a test user before they can sign in. Record the start date, deployment URL, release tag, commit, recruitment method, and testing period. Measure confirmed, declined, withdrawn, and unresolved requests; first-proposal host acceptance; scheduling exchanges; elapsed time to booking; travel conflicts; and renegotiation after booking.

Collect feedback through a short post-task survey and interviews, and track bugs in the issue tracker. Prioritize booking, authorization, and private-data disclosure issues; link each fix to a reproduction case and regression test. Use the participants' discomfort ratings as the primary measure. If automatic emotion scoring is used, treat it as a supplementary analysis after defining consent, privacy handling, and the evaluator's suitability.

Iteration 5 results will record alpha dates, participant counts, issue severity, and issues or PRs fixed before beta. They will also record the beta release tag, testing period, participant count, quantitative outcomes, main qualitative findings, and issues or PRs fixed before the final release.
