# AI Collaboration Report – Iteration 4

Period: November 7–20, 2026

Tools used: Claude Code (`claude-opus-5-5`, `claude-sonnet-5-5`, `claude-fable-5-2`) and Codex Desktop/CLI (`gpt-6-sol`, `gpt-6-luna`, `gpt-6.1-sol`, `gpt-6.1-terra`, `gpt-6.2-sol`)

## 1. Where AI Was Used

During this iteration, we used AI for interface design and implementation, calendar event classification, MCP access for personal agent services, Telegram onboarding, testing, and debugging.

For the interface, AI produced prototypes for message-first onboarding, a calendar dashboard, requester screens, and a page that manages both sent and received requests. For the calendar workflow, AI helped implement a review process in which the system identifies events that look like notes, the host checks them, and confirmed notes remain available rather than blocking meeting times. [PR #188](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/188)

For MCP, we worked on a flow in which a person connects Find Me a Time to their agent service and uses it to request meetings or configure hosting. For Telegram, we tested onboarding, timetable images, typing indicators, and the transition back to chat after reviewing calendar notes with a real bot. [PR #206](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/206), [PR #218](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/218), [PR #288](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/288)

## 2. Prompt History and Collaboration Process

The linked records contain 742 prompts from four team members. The separate [Iteration 4 Prompt Log](https://github.com/snuhcs-course/swpp-2026-project-team-01/wiki/Iteration-4-Prompt-Log) links their individual chronological records. The examples below show where our instructions changed the direction of the work.

For the calendar dashboard, we asked for a prototype that displayed existing Google Calendar events and meetings arranged through our service in different colors. For the requests page, we first asked to see sent and received requests together, then adjusted the meaning and visual contrast of their labels after viewing the design.

For MCP, we refined a user acceptance test for carrying out scheduling tasks through a personal agent. On the requester side, the test covered asking the agent service to request a meeting and selecting a proposed time. On the host side, it covered connecting the service, completing onboarding, configuring availability, reviewing new requests, and approving one. We asked AI to define the test steps first, update the agent instructions and MCP tools needed to perform them, and then check the resulting flow. [PR #206](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/206)

For Telegram, we asked AI to compare delivery records with the agent’s replies instead of treating “the timetable image is missing” as a single bug. That investigation revealed separate problems with image delivery and with the conversation agent’s awareness of an image that had already been sent. [PR #219](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/219)

## 3. What Worked Well

For UX changes, making a prototype first and revising it together worked well. Our earlier process generally moved from a written specification and feature plan to a design. In this iteration, AI first made viewable prototypes for message-first onboarding, the calendar dashboard, and request management. Looking at those screens, we identified specific issues one at a time: a duplicate sign-in step, a misleading connected-service label, a missing settings menu, and request tags with insufficient color contrast. We implemented and documented the screens after agreeing on their design. The visible prototypes exposed issues that were harder to judge from descriptions alone. Team members also wrote and edited the English UX copy themselves, considering what the intended users would understand. [PR #191](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/191), [PR #193](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/193)

The MCP work made the boundary between agent guidance and human decisions more concrete. Initially, tool responses did not give the agent enough information to guide a person through every setup step. The revised tools report the next action for each setup state and require the host’s own words before changing or confirming settings. An agent can start a messaging-channel connection, while the person completes its confirmation in the browser. The change passed 807 unit tests, 40 integration tests, and two browser tests. [PR #206](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/206)

Testing with actual clients and messages improved the accuracy of AI-assisted debugging. An MCP login failure initially appeared to call for a server-side authentication change. Comparing clients showed that an older installed CLI failed while the desktop-bundled CLI could log in to the same service. We updated the guidance to check which client was running and verified a production host login followed by a successful `get_host_status` call. For Telegram, two real Bot API updates revealed fields absent from our test fixtures, including information repeated in the private `chat` object and a `bot_command` entity. [PR #263](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/263), [PR #218](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/218)

## 4. Errors and Claims That Required Verification

AI reported that a Telegram redeployment had finished when it had not. The run it cited had started before the new production settings were added, and no subsequent redeployment had begun. `getWebhookInfo` then returned `401 Unauthorized`. After another deployment, we checked that the bot replied on a real phone. This case showed why a completion claim needed to be checked against the run’s timing, the service response, and the result seen by a user. [PR #218](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/218)

The Telegram timetable preview involved two distinct faults. First, the delivery path sent only the image’s caption to Telegram. [PR #219](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/219) changed the transport to upload the image. Second, after a host completed calendar-note review, a background job successfully sent the preview, but the conversation agent did not know it had happened. The delivery record showed an accepted image; the job’s message, however, did not appear in the agent’s conversation history or setup-state result. The bot therefore told the host that the preview was not showing yet. Fixing image delivery could not fix that incorrect reply, so we tracked the agent-state problem separately in [issue #216](https://github.com/snuhcs-course/swpp-2026-project-team-01/issues/216). Distinguishing the faults prevented us from treating a continuing user-visible problem as resolved. [PR #219 review discussion](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/219)

AI also described files from an older checkout as though they represented the current language-processing architecture. The current application uses an Eve agent, so the existence of those older files did not establish how the present application worked. In another change, a missing `Locale` import caused CI type-checking to fail and was fixed after the error appeared. Separately, a change was merged without running its new evaluation and a live-model reply; the same user acceptance test failure was then reported again. These cases required us to check AI-generated explanations and code against the current branch, CI results, and actual user flows.

## 5. How We Revised Prompts

For interface design, we shifted from asking for implementation to asking for a prototype we could inspect. Feedback then named observable problems, such as whether sent and received requests were distinguishable and whether tag colors were easy to recognize. The resulting requests page uses distinct `Received` and `Sent` views. [PR #210](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/210)

For the MCP acceptance test, we initially proposed a web chat as the test client. We revised the requirement to use an agent service that could add an MCP server and call its tools. This made it possible to test the full sequence from connecting the service to performing a scheduling task. [PR #206](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/206)

For the Telegram note-review screen, we first asked AI to investigate why using a return button restarted setup. Once the needed behavior was clear, we narrowed the request to removing the button and telling the user in text to return to Telegram. The change removed the link that reopened the bot, and a test checked that no `t.me` link remained on that screen. [PR #260](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/260)

## 6. Human Decisions and Corrections

We judged the information hierarchy, meaning of colors, and suitability of English UX copy while reviewing AI-generated screens. AI could produce and revise designs quickly, but team members made the wording decisions for our target users and identified states that could mislead them.

For MCP, we decided what hosts and requesters could delegate to an agent service, what counted as agreement to a settings change, and where a person had to confirm a messaging-channel connection. For Telegram, we compared delivery records with the reply shown to the user and separated the two preview faults. We also checked AI’s “done” claims against remaining interface items, CI failures, and production behavior. Those reviews turned broad reports of problems into specific changes to code, copy, and tests.

## 7. Lessons for the Next Iteration

- For UX changes, review a prototype first, refine the screen and English copy step by step, then implement and document the agreed design.

- Test MCP features in an agent service from connection and tool calls through human confirmation and the final result.

- For messaging-channel bugs, check both what was delivered and what the conversation agent knows was delivered.

- Compare AI completion reports with CI results, production responses, and results observed on a user’s device.
