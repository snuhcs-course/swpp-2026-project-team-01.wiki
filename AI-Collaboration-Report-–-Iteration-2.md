# AI Collaboration Report – Iteration 2

2026-10-09 ~ 2026-10-23

Written by: Choi Haeseong | Contributors: Park Dohyeon, Lee Eunwoo, Cho Yujin

Tools used: Claude Code (`claude-opus-5-5`, `claude-opus-5`, `claude-fable-5-1`; subagents `claude-sonnet-5-5`, `claude-haiku-5-5`) and OpenAI Codex (`gpt-6-sol`, `gpt-6.1-sol`, `gpt-6-astra`, `gpt-5.6-sol`).

## 1. Where AI Was Used

- **Documentation and backend:** Claude Code reset the docs and wrote the implementation plan ([PR #16](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/16)), then built Phases 1–8 ([PR #19](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/19), [#22](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/22), [#26](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/26)–[#35](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/35)). Codex was used for the Photon iMessage backend ([PR #15](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/15)).
- **Web front end:** Claude Code built the onboarding and one-consent Google sign-in ([PR #12](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/12)), the design system ([PR #13](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/13)), the guest greeting bubble ([commit](https://github.com/snuhcs-course/swpp-2026-project-team-01/commit/a42abfd5)) and the guest Google-consent fix ([PR #37](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/37)).
- **Tooling and course work:** Windows dev fixes ([PR #38](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/38)), the AI-usage tracker ([PR #8](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/8)), Slack bots, the demo video and midterm slides.
- **Not AI-generated:** production secrets and logins (the agents refused to copy secrets between services), and the midterm AI Reflection text.

## 2. Prompt History

Full team-member prompt records: [Iteration 2 Prompt Log](https://github.com/snuhcs-course/swpp-2026-project-team-01/wiki/Iteration-2-Prompt-Log).

- [Choi Haeseong P092](https://github.com/snuhcs-course/swpp-2026-project-team-01/wiki/Iteration-2-Prompt-Log-Choi-Haeseong): “vitest alias가 Windows에서 실패하는 원인을 조사하고, 고칠 방법을 제안해줘. 아직 커밋은 하지 마.”
- [Park Dohyeon P240](https://github.com/snuhcs-course/swpp-2026-project-team-01/wiki/Iteration-2-Prompt-Log-Park-Dohyeon): “Guest-side experience should be 1) chat-native 2) continuous as well.”
- [Lee Eunwoo P252](https://github.com/snuhcs-course/swpp-2026-project-team-01/wiki/Iteration-2-Prompt-Log-Lee-Eunwoo): “supabase 로그인 새로 해볼게. dodo의 워크스페이스에 접근해야하는걸로 알아.”
- [Cho Yujin](https://github.com/snuhcs-course/swpp-2026-project-team-01/wiki/Iteration-2-Prompt-Log-Cho-Yujin): not entered yet.

## 3. What AI Did Well

- Choi Haeseong: AI traced Windows test failures to backslashed `vitest.config.ts` aliases. All 470 unit tests pass on Windows ([commit](https://github.com/snuhcs-course/swpp-2026-project-team-01/commit/baa6a5d8)). It also found that CSP `form-action` was blocking the guest Google buttons ([PR #37](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/37)).
- Park Dohyeon: AI answered "Not completely" when asked whether Phase 3 was done, corrected its own "35 Playwright tests passed" to 34/35 ([PR #30](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/30)), and found 4 broken Mermaid diagrams with a parser.
- Lee Eunwoo: AI verified the 16 remote migrations with `supabase migration list` and admitted the new phone-check screens had no tests.

## 4. Hallucinations / Errors

- Choi Haeseong: AI blamed the app's browser panel for the dead Google buttons; the real cause was CSP. Caught when the user insisted on a fix (about 25 minutes). Codex also published the Iteration 1 Wiki report without the promised review and reversed the Wiki link order; the user caught both.
- Park Dohyeon: AI added a Google-grant revocation rule to Phase 3 that no product document required. Caught when the user asked why ([P234](https://github.com/snuhcs-course/swpp-2026-project-team-01/wiki/Iteration-2-Prompt-Log-Park-Dohyeon)); removed in [PR #27](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/27) (about 1 hour). Its assumption that the AgentMail webhook URL was editable cost about 2.7 hours at release.
- Lee Eunwoo: AI called deployment impossible without checking the saved deploy notes ([P006](https://github.com/snuhcs-course/swpp-2026-project-team-01/wiki/Iteration-2-Prompt-Log-Lee-Eunwoo)), delaying it about 3 hours. An untested routing fix later misread a lunch break in 13 of 54 runs (two more commits).

## 5. Prompt Revisions

- **Before (Park):** “이거 docs들 검토하려고 하는데, 영어라서 보기가 좀 어렵네. (저렴한 모델의) 서브에이전트 소환해서 한글문서로 번역해줘.” **After:** “번역할때 sonnet 써” **Why it worked:** Naming the model replaced the haiku subagents with sonnet ones for the Korean mirror ([commit](https://github.com/snuhcs-course/swpp-2026-project-team-01/commit/079078a6)).
- **Before (Park):** “Implement phase 3 then” **After:** “Guest-side experience should be 1) chat-native 2) continuous as well.” **Why it worked:** It stated a product decision instead of only a task, which produced [PR #28](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/28).
- **Before (Lee):** “supabase 로그인 새로 해볼게.” **After:** “supabase 로그인 새로 해볼게. dodo의 워크스페이스에 접근해야하는걸로 알아.” **Why it worked:** The added context made AI explain the org invite and then verify the shared project's migrations.

## 6. Manual Fixes and Why

No direct manual edits to AI-generated code were confirmed. Direct edits to AI-produced documents:

- Choi Haeseong hand-edited the AI-published Iteration 1 Wiki pages: the sidebar links were broken, and fixing them directly was faster than re-prompting. He also reworked the AI architecture slide and rewrote the AI Reflection himself.
- Park Dohyeon copied the AI-translated docs into the repository himself, because subagents had written them outside the checkout.
- Lee Eunwoo rejected three AI options and wrote the final landing copy himself.

## 7. Takeaway for Iteration 3

- Ask AI for the command and output that prove a claim before accepting "done" or a root cause.
- Keep teammate review on every merge, use one worktree per agent session, and export sessions on every machine.
