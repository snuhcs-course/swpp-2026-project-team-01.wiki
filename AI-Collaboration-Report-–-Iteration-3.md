# AI Collaboration Report – Iteration 3

**Period:** October 24–November 6, 2026. **Contributors:** Yujin Cho, Dohyeon Park, Eunwoo Lee, Haeseong Choi.

## 1. Where AI Was Used

The team used Claude Code (`claude-opus-5-5`, `claude-fable-5-1`; recorded subagents used `claude-sonnet-5-5`) and Codex Desktop (`gpt-6-luna`, `gpt-6-sol`, `gpt-6.1-sol`, `gpt-6.1-terra`). Dohyeon worked with AI on MCP access, OAuth, messaging channels, privacy, and releases. Eunwoo used it for guest booking, calendar checks, iMessage onboarding, and interface fixes. Yujin used it for onboarding QA, merge repair, and timetable OCR. Haeseong used it for guest-defense and host-approval evaluations ([PR #87](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/87), [#140](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/140)). Humans handled secrets, purchases, real-device checks, and the classification of heuristic-evaluation feedback.

## 2. Prompt History

The separate [Iteration 3 Prompt Log](https://github.com/snuhcs-course/swpp-2026-project-team-01/wiki/Iteration-3-Prompt-Log) links 858 inputs. The course Session Exporter was used to collect local Claude Code and Codex histories.

## 3. What AI Did Well

Dohyeon's agent reproduced the MCP redirect failure: `localhost:<port>` returned 400 while `127.0.0.1:<port>` returned 303. The targeted fix merged in [PR #40](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/40). Eunwoo's pre-PR audit found that an iMessage reply could enter the wrong conversation; the issue was fixed before [PR #75](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/75) merged. Haeseong committed guest-evaluation cases and criteria before changing shared rules. Passing criteria rose from 2/6 to 6/6 and passing runs from 56/73 to 71/73 ([PR #87](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/87)). His revised host evaluation then recorded 48/51 passing runs, including zero wrong decisions in the graded runs ([PR #140](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/140)). Yujin's merge repair preserved actual-cost accounting; seven checks passed on [PR #70](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/70).

## 4. Hallucinations / Errors

Haeseong's agent claimed a development-only tool appeared in every evaluation run. A source check showed that `eve eval` calls `noDevelopmentExtensions()`; correcting the claim took about 45 minutes ([Haeseong log](https://github.com/snuhcs-course/swpp-2026-project-team-01/wiki/Iteration-3-Prompt-Log-Choi-Haeseong), P029–P037). Eunwoo's agent labeled its own “ranking model is not needed” sentence as a user decision. Eunwoo challenged it, and the sentence was removed. The agent also silently disabled ranking for both audiences before conditional ranking was restored. Dohyeon's batch merge, after a request to skip tests, left `main` failing checks for about four hours and required [PRs #133–#135](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/133). This was an integration failure. Yujin's agent initially advised retaining a removed `attemptCap` reference; whole-file review caught it, and [commit `03154a73`](https://github.com/snuhcs-course/swpp-2026-project-team-01/commit/03154a73) corrected it.

## 5. Prompt Revisions

**Dohyeon. Before:** “지금 requests에서 requester의 대화를 호스트가 볼 수 있는데, 이게 맞아?” **After:** “아니, 호스트가 요청자 대화를 볼 수 없게 해줘” The question elicited a defense of existing behavior; the direct instruction led to merged [PR #98](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/98).

**Eunwoo. Before:** “한도 늘려. 적어도 20은 되어야할듯. 오히려 최대 횟수대신 하루 한도만 두면 될 것 같고, 실제 비용으로 측정하는게 맞다고봄.” **After:** “USD 20으로 올리는것보다, 횟수 상한을 없애고 실측부터 하는게 순서 아니야?” The agent reversed the USD 20 change and measured actual cost first in [PR #55](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/55).

**Yujin. Before:** “Google 없이도 예약 가능하게 (권장)” **After:** “구글 캘린더엔 일정이 추가되어야지 이 기능의 목적은 구글캘린더에 본인 일정을 안 적어놓고 고정된 근무표나 시간표를 이미지로 가진 사람이 본인 고정일정을 빠르게 업로드하게 하는거야” This correction kept Google Calendar event creation in [PR #121](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/121).

## 6. Manual Adjustments and Why

Human review changed AI results. Dohyeon's real MCP connection attempt exposed the redirect error that prompted [PR #40](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/40). Eunwoo challenged the unannounced removal of ranking, leading to its restoration. Haeseong reviewed AI-written host evaluation cases and rejected checks tied to button and command behavior that had changed after PRs #156 and #157. He directed the removal of three such checks, a new set version, and a rerun ([PR #140](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/140)). Yujin clarified that timetable OCR must still create Google Calendar events, correcting the agent's product interpretation in [PR #121](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/121).

## 7. Takeaway for Iteration 4

Check AI completion claims against source code, test results, and actual service behavior. Test external connections through the real integration path. Review AI-written evaluation cases and criteria before official runs, and revisit them when product behavior changes. State product decisions and scope clearly when revising prompts. After merging PRs, run type checks and affected tests on the merged result.
