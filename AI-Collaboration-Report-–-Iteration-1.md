# AI Collaboration Report – Iteration 1

2026-09-25 ~ 2026-10-09

Written by: Choi Haeseong | Contributors: Park Dohyeon, Lee Eunwoo, Cho Yujin

Tools used: OpenAI Codex (`gpt-5.6-terra`, `gpt-5.6-sol`, `gpt-5.6-luna`, `gpt-6-luna`, `gpt-6-sol`, `gpt-6.1-sol`, `gpt-6-astra`) and Claude Code (`claude-sonnet-5-5`, `claude-opus-5-5`). Some generation-session models could not be confirmed.

Four MVPs were built on separate branches; links are commit-pinned.

## 1. Where AI Was Used

- **Planning:** AI expanded the manual one-pager into requirements and plans ([PRD](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/9daf71bdf562bf42009ad75dbea80c3465b62bf8/documentations/02_product_requirements.md#L1), [onboarding plan](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/82aac7380cbfd67b13f769f0b26ccf02d91b99d6/documentaions/availability_onboarding/implementation_plan.md#L260-L262)).
- **Interfaces and calendar connection:** AI generated the Expo mobile UI and Next.js OAuth, request-link, and onboarding flows ([mobile marker](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/851339ee2763f963c3bc6ae3017dff1418107a77/apps/mobile/app/index.tsx#L1), [web marker](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/98370a1a0bef076f13c0cd57d2534cd1ca956c10/apps/web/app/api/auth/google/start/route.ts#L1), [onboarding marker](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/82aac7380cbfd67b13f769f0b26ccf02d91b99d6/apps/web/src/components/onboarding/OnboardingChat.tsx#L1)).
- **Scheduling and infrastructure:** AI wrote candidate selection, booking and retry logic, Supabase SQL, the Photon bridge, and tests ([candidates](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/98370a1a0bef076f13c0cd57d2534cd1ca956c10/apps/web/lib/availability.ts#L1), [booking marker](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/9daf71bdf562bf42009ad75dbea80c3465b62bf8/supabase/functions/_shared/providers/booking.ts#L1), [SQL marker](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/851339ee2763f963c3bc6ae3017dff1418107a77/supabase/migrations/202610050001_initial_schema.sql#L1)).
- **Not AI-generated:** the original product-intent paragraph, Supabase organization setup, and Google Console configuration.

## 2. Prompt History

- [Choi Haeseong, 10-04] “그럼 일단 Next.js 를 쓰도록 하자. first-MVP.md에 그거 적어줘. 최종 확정여부는 아니지만 일단 first mvp는 그걸로 하겠다고.”
- [Lee Eunwoo, 10-05] “가져온 일정 확인 보정과 시간 프로필 설정하기가 어떻게 다른거지? 같은 동작인거같은데 아냐?”

Full team-member prompt records: [[Iteration-1-Prompt-Log]]. Cho Yujin's original MVP-generation conversation was deleted, so its prompts and exact model cannot be recovered.

## 3. What AI Did Well

- Lee Eunwoo continued implementation with Claude Code from a plan after Codex stopped; the PostgreSQL migration passed **434 tests in 49 files** ([record](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/82aac7380cbfd67b13f769f0b26ccf02d91b99d6/documentaions/availability_onboarding/implementation_plan.md#L260-L262)). The same record reports synthetic event classification improving from 30/110 to 110/110, with analysis time falling from 26.8s to 4.4s; we did not remeasure it.
- Choi Haeseong's more specific request-link requirements produced duration and candidate-selection controls and an approval API ([commit](https://github.com/snuhcs-course/swpp-2026-project-team-01/commit/76e495d258e79209e0355b6b61d1d7612091d590)).
- Park Dohyeon's AI-written [tests](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/9daf71bdf562bf42009ad75dbea80c3465b62bf8/supabase/functions/_shared/providers/booking_test.ts#L36-L94) covered booking failures and retries; Cho Yujin combined UI, Supabase functions, and SQL in one [MVP commit](https://github.com/snuhcs-course/swpp-2026-project-team-01/commit/b78494b).

## 4. Hallucinations / Errors

- Choi Haeseong: AI described dashboard candidates, but the API lacked a GET handler. A browser JSON-parsing error exposed this; a [later commit](https://github.com/snuhcs-course/swpp-2026-project-team-01/commit/76e495d258e79209e0355b6b61d1d7612091d590) added it. Cost unmeasured.
- Lee Eunwoo: AI wrongly said Supabase login was impossible without checking a saved token, and said it could not click through Google login before succeeding on retry. The user challenged these claims; the first cost about two minutes and one extra turn. Separately, an AI check finalized a real account's time profile at 14:00–18:00; the user noticed and had to create a new version ([log](https://github.com/snuhcs-course/swpp-2026-project-team-01/wiki/Iteration-1-Prompt-Log-Lee-Eunwoo)).
- Park Dohyeon: AI omitted Cloudflare DNS CLI from a comparison until the user pointed it out ([guide](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/9daf71bdf562bf42009ad75dbea80c3465b62bf8/AGENTS.md#L25-L37)). An OAuth helper's uppercase `DCR` was rejected by the CLI, while its refresh verifier misread a counter and timezone; comparison with CLI output and refresh evidence led to [corrections](https://github.com/snuhcs-course/swpp-2026-project-team-01/commit/5552dd0075d7edf0f68dd6063a6628428c75d90f). Time cost unmeasured.

## 5. Prompt Revisions

- **Before (Choi):** “링크의 이름을 설정할 수 있어야 한다.” **After:** “몇 시간 미팅인지, 링크 호스트가 결정할 수 있어야 한다.”, followed by candidate-count and selection requirements. **Why it worked:** The added constraints gave AI testable fields for the [form](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/98370a1a0bef076f13c0cd57d2534cd1ca956c10/apps/web/app/owner/create-link-form.tsx#L11). Quoted phrases are verbatim excerpts; complete prompts are in Choi's log.
- **Before (Lee):** “그럼 시간 프로필 설정하기를 저장하기 버튼 등으로 바꾸는게 낫지않아? 저장하고 AI로 자동 설정하기 버튼과 함께 보여주거나.” **After:** “그러니까 저장하기 버튼과 AI로 설정 시작하기 버튼 이렇게 두개만 내버려두고 가져온 일정보정 버튼이나 시간 프로필 설정하기를 대체하라고/” **Why it worked:** Naming the buttons to keep and replace resolved the UI misunderstanding ([commit](https://github.com/snuhcs-course/swpp-2026-project-team-01/commit/a80f543)).
- **Before (Park):** “Improve user experience and ui design. Use [https://ui.shadcn.com/blocks](https://ui.shadcn.com/blocks) as much as possible.” **After (excerpt):** “Let's make main UX as just chatting with artifacts and in-chat buttons. Hide manual controls in the other tab or setting modal” **Why it worked:** The revision specified the chat-first layout and where manual controls belonged ([commit](https://github.com/snuhcs-course/swpp-2026-project-team-01/commit/03ac6fe838b5d4ce5a26cf70a9e95f355d403ee0)).

## 6. Manual Fixes and Why

No direct manual edits to AI-generated code were confirmed. Manually written initial content and service configuration are not counted as fixes.

## 7. Takeaway for Iteration 2

Test UI builds and database integration separately; challenge unsupported claims that a task is impossible. Building four MVPs independently showed us how much the level of detail in a spec can change the resulting product. Next iteration, we should agree on the core requirements and their level of detail before building in parallel.
