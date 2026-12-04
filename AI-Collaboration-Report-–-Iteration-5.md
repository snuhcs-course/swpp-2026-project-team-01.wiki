# AI Collaboration Report – Iteration 5

Period: November 21–December 4, 2026  
Contributors: Haesung, Yujin, Eunwoo, Dohyeon  
Tools used: Claude Code (`claude-opus-5-5`, `claude-fable-5-2`) and Codex Desktop/CLI (`gpt-6-luna`, `gpt-6.1-sol`, `gpt-6-sol`, `gpt-6.2-sol`, `gpt-6.2-astra`)

## 1. Where AI Was Used

Team members used Claude Code and Codex to refine the host and guest experience and build scheduling services. AI helped revise onboarding and tutorial steps, calendar-note review, guest chat and booking controls, and messenger and email copy. It also supported KakaoTalk group meetings, SMS and iMessage channels, Thyme's visual identity across services, testing, debugging, and PR review. At the end of the iteration, AI drafted the documentation updates from the commit history: the daily standups for November 21–December 3, version 5.0 of the Requirements and Specifications and Design Documentation pages, and the Iteration 5 rows of the Project Schedule. Dohyeon reviewed each draft before it was published.

## 2. Prompt History and Collaboration Process

The four members' local evidence contains 912 input events: Haesung 73, Yujin 221, Eunwoo 104, and Dohyeon 514. The separate [Iteration 5 Prompt Log](https://github.com/snuhcs-course/swpp-2026-project-team-01/wiki/Iteration-5-Prompt-Log) links their individual chronological records.

Team meetings made KakaoTalk group scheduling an iteration goal: calling Thyme in a room should return one link where members can submit Google Calendar availability or paint free times. Members used AI to draft the OpenSpec change and implement the participant page, room commands, scheduling logic, and tests. Real-room checks prompted targeted changes: return the link immediately, allow hostless meetings, ask for missing dates, and answer ordinary questions without starting a meeting. This was the iteration's largest AI collaboration.

Alongside this feature, members used AI to improve screens for beta testing, simplify onboarding and the tutorial, clarify messenger and email UX copy, and develop Thyme's cat persona across the web, email, and Telegram.

## 3. What Worked Well

Team members developed the KakaoTalk group-meeting plan and used AI to complete an initial prototype quickly, despite the feature being new to the product. [PR #504](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/504) gave participants one shared link for submitting availability. [PR #555](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/555) connected that flow to a KakaoTalk room, returning the link in the first reply even when nobody was a host. The implementation joined the participant page, group-meeting service, room commands, and agent instructions. Review agents also caught a potential deployment conflict before merge: [PRs #499](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/499) and [#504](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/504) had migrations older than production, so both were held and #499's migration regenerated.

## 4. Errors and Claims That Required Verification

Claude claimed one component showed Thyme's avatar beside every message, but page-authored setup messages lost it after [PR #506](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/506). Haesung saw it flash during drafting and disappear when finished; [PR #509](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/509) fixed the gap. Asked to accept “approve” in host chat, Claude built a command parser despite the team's natural-language decision. Dohyeon corrected it, and [PR #593](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/593) replaced it with conversational instructions ([`host-imessage.ts:44–46`](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/23b3836b/agent/instructions/host-imessage.ts#L44-L46)). Dohyeon's “The bot is choosing the candidate date range on its own.” caught a room meeting that guessed dates; [PR #632](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/632) now asks the room. [PR #626](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/626) also claimed to fix the room greeting, but a real-room test stayed silent; [PR #627](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/627) fixed the relay.

## 5. How We Revised Prompts

Yujin asked, “Make the chat follow chronological order. Don't put a card from an earlier message in the middle like that.” [PR #564](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/564) moved every open card to the bottom. She clarified that this was the problem: the cards should stay near their first messages, not all move to the bottom. [PR #574](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/574) anchored each card to its first message ([`guest-conversation.tsx:108–155`](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/23b3836b/apps/web/app/_components/guest/guest-conversation.tsx#L108-L155)).

Haesung changed “Fix both issues.” to “I think we need to look at the actual screen.” Screenshots exposed controls taking a third of the phone screen and disappearing day headers; both were corrected before [PR #485](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/485).

## 6. Human Decisions and Corrections

The team set group scheduling's goal and architecture, chose what the room could reveal, and judged participant and tutorial flows for beta testers. Members reviewed prototypes and real chat, then corrected AI when it missed those decisions. Dohyeon granted `kakao-ax` Accessibility and Full Disk Access and changed the Mac mini's screen lock with `sysadminctl`. AI could advise, but Dohyeon had to authorize macOS permissions and decide the team's screen-lock setting on the Mac mini. On December 4, Dohyeon decided to drop Telegram from the product, leaving iMessage, SMS and KakaoTalk as the messengers. The AI-drafted Requirements, Design and Beta Testing Plan pages had still described Telegram as an active channel, so they were revised to match the decision, and removing the Telegram code was left as a separate follow-up.

## 7. Lessons for the Remaining Development

- Verify changed screens and messaging channels in clients before accepting AI's completion reports.
- Name the source of truth and expected user-visible behavior in prompts; verify absence or impossibility claims against the environment.
- When vibe coding tangles state and logic, map state transitions and data ownership before refactoring with regression tests.
