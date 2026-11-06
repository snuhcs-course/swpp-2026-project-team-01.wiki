# AI Collaboration Report – Iteration 3

2026-10-24 ~ 2026-11-06

Written by: Cho Yujin | Contributors so far: Park Dohyeon, Lee Eunwoo

*Interim report: three members' evidence has been reviewed. Choi Haeseong's source is pending and will be added to this page and the prompt log.*

Tools used: Claude Code (`claude-opus-5-5`; subagents `claude-sonnet-5-5`) and OpenAI Codex (`gpt-6-sol`, `gpt-6.1-sol`, `gpt-6.1-terra`).

## 1. Where AI Was Used

- Park used Claude Code across MCP access, OAuth, WhatsApp and Telegram channels, privacy, and release work ([PR #40](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/40), [#98](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/98)). His Codex sessions summarized team and TA meetings.
- Lee used Claude Code and Codex for the guest booking flow, calendar conflict checks, iMessage onboarding, and landing fixes ([PR #75](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/75), [#89](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/89), [#99](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/99)). Cho used Codex for onboarding QA, merge repair, and host timetable OCR recovery ([PR #70](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/70), [#121](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/121)).
- Secrets, purchases, real-device checks and some shared deployment steps remained with humans; Park's and Lee's records explicitly reserve these steps for them.

## 2. Prompt History

The available member input histories are on the separate [Iteration 3 Prompt Log](https://github.com/snuhcs-course/swpp-2026-project-team-01/wiki/Iteration-3-Prompt-Log), with source-specific coverage notes and privacy placeholders. The fourth member's log is pending. Cho's page is a requested selection, so the linked set is not an unfiltered history of every AI interaction.

## 3. What AI Did Well

- Park's agent reproduced the Claude Code MCP redirect error: `localhost:<port>` returned 400 while `127.0.0.1:<port>` returned 303. The targeted matcher fix reached [PR #40](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/40) and merged.
- Lee's pre-PR audit found that an iMessage reply could reach the wrong conversation; issue #74 and the fix in [PR #75](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/75) followed. Cho's agent recovered from an incorrect merge suggestion, kept `main`'s actual-cost accounting, and restricted only OCR attempts in [`lib/server/model-limits.ts`](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/main/lib/server/model-limits.ts) ([PR #70](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/70), seven checks passed).
- No defensible time-saved baseline was recorded.

## 4. Hallucinations / Errors

- Park's batch merge with tests skipped reintroduced a Telegram early return and left `main` failing type checks. The failure lasted about four hours and required [PR #133](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/133), [#134](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/134), and [#135](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/135). This was an integration failure following a user request to skip tests, not a hallucination.
- Lee's agent silently disabled ranking for both host and guest evaluation; the user challenged the reported completion, and the agent restored conditional ranking. Cho's agent first advised keeping a removed `attemptCap` reference during the `fix/onboarding` merge. Reviewing the entire file exposed the mismatch; commit [`03154a73`](https://github.com/snuhcs-course/swpp-2026-project-team-01/commit/03154a73) removed it. Costs beyond extra corrections are unverified.

## 5. Prompt Revisions

- **Park — before:** “지금 requests에서 requester의 대화를 호스트가 볼 수 있는데, 이게 맞아?” **After:** “아니, 호스트가 요청자 대화를 볼 수 없게 해줘” The question elicited a defense of the current spec; the direct instruction produced merged [PR #98](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/98).
- **Lee — before:** “한도 늘려. 적어도 20은 되어야할듯. 오히려 최대 횟수대신 하루 한도만 두면 될 것 같고, 실제 비용으로 측정하는게 맞다고봄.” **After:** “USD 20으로 올리는것보다, 횟수 상한을 없애고 실측부터 하는게 순서 아니야?” The agent reverted the USD 20 change; [PR #55](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/55) measured actual cost first.
- **Cho — before:** “Google 없이도 예약 가능하게 (권장)” **After:** “구글 캘린더엔 일정이 추가되어야지 이 기능의 목적은 구글캘린더에 본인 일정을 안 적어놓고 고정된 근무표나 시간표를 이미지로 가진 사람이 본인 고정일정을 빠르게 업로드하게 하는거야” The clarification kept Google Calendar event creation while using the uploaded timetable for availability ([PR #121](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/121)).

## 6. Manual Fixes and Why

No direct human edits to AI-produced code or repository documents are confirmed by the three sources reviewed so far. Cho's conflict edits were intermediate; the agent later produced and pushed the corrected file. Park and Lee report externally changed files or merge commits whose author cannot be established. These cases remain **Unverified**; reassess after the fourth source arrives.

## 7. Takeaway for Iteration 4

Run type checks and affected suites after merges, and keep product decisions explicit in prompts and specifications. Require a test result or repository diff before accepting an AI claim of completion.
