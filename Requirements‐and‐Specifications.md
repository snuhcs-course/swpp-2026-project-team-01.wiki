# Find Me a Time — Requirements & Specifications

**Status:** Draft for team review  
**Product:** Find Me a Time (CalTalk)  
**Demo baseline:** [dodo/mvp-2](https://github.com/snuhcs-course/swpp-2026-project-team-01/tree/dodo/mvp-2)  
**Source documents:** [One-pager](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/dodo/mvp-2/documentations/01_one_pager.md) · [Product Requirements](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/dodo/mvp-2/documentations/02_product_requirements.md)

> This page summarizes the product requirements for review. It describes the intended product and proposed initial-release scope; it does not claim every requirement is implemented in the demo branch.

## 1. Product purpose

Find Me a Time helps a host and an external requester arrange a one-to-one meeting. It gathers the meeting details, finds feasible times, supports negotiation, and books only after the requester agrees and the host explicitly approves the current proposal. The product aims to reduce scheduling back-and-forth while keeping the host in control of their calendar and private information.

## 2. Users and needs

- **Host:** delegate repetitive coordination, define scheduling constraints, review a complete proposal, and make the final decision.
- **External requester:** explain the purpose and timing of a meeting, consider alternatives, and receive a confirmed invitation without creating a product account.
- **Personal agents:** help either party communicate with the service within that person's role and permissions. An agent connection is not meeting approval.

The initial product focuses on one host and one external requester per meeting. Group scheduling and internal team coordination are out of scope.

## 3. Product principles and agreed direction

- **Conversation-first:** minimize explicit settings UI. Collect requests and, where practical, host preferences through conversation; show a concrete summary for review and ask before saving settings.
- **Host control:** only the host can approve the current proposal. No model, agent credential, or general preference can approve on the host's behalf.
- **Privacy by role:** requesters see only their request and shared meeting details, never the host's private calendar, notes, or reasoning.
- **One shared request:** web, email, iMessage, and supported agent entry points should act on the same request and current proposal.
- **Truthful status:** a suggested time is not reserved. Report a booking only after calendar event creation is confirmed.

## 4. Functional requirements

1. **Host setup and calendar access:** authenticate the host; connect Google Calendar; select calendars for conflict checking and a destination calendar for bookings; review and confirm availability, duration, preferences, meeting mode/location, and travel buffers. Failed or revoked access must be visible and must not be treated as an empty calendar.
2. **Request intake:** accept a meeting request from a booking link or supported channel without requiring requester registration. Collect requester contact, meeting purpose, duration, date range/availability, timezone, mode, and location when needed. Ask follow-up questions when required information is ambiguous or missing.
3. **Candidate generation:** check the whole meeting interval against calendar conflicts and hard constraints, including required travel time and buffers for in-person meetings. AI may clarify details and rank feasible candidates, but must not make an infeasible candidate valid or silently waive a rule.
4. **Negotiation:** let the requester select, reject, or suggest alternatives. Keep the current request and proposal consistent across channels. Do not reveal private host context when explaining unavailable times.
5. **Review and approval:** present the host with the current proposal's participants, purpose, time/timezone, duration, mode/location, and any exception. The host can approve, revise, or decline. Any material proposal change invalidates the old approval; changed shared details also require renewed requester agreement.
6. **Booking and recovery:** immediately recheck feasibility and permissions before creating the event. Prevent retries or concurrent channel actions from creating duplicate events. If the outcome is uncertain, show a pending state and reconcile it before retrying or reporting success.
7. **Access and privacy:** limit requesters to their own request; keep host calendar credentials and private data server-side; make host agent/channel access revocable. Requester calendar access, if used, is optional and availability-only.

## 5. Quality requirements

- **Security:** enforce role and resource ownership on the server, not only in the UI. OAuth or agent access never grants blanket approval.
- **Reliability:** preserve request state through refreshes, delayed messages, retries, and recoverable provider failures; keep booking and message-delivery status distinct.
- **Usability:** support phone-sized host review, readable errors, clear next actions, keyboard access, and times shown with an explicit timezone.
- **Data minimization:** collect only information needed for scheduling; define retention and deletion before a real-user pilot.

## 6. Acceptance scenarios

- A requester with an incomplete or ambiguous time request is asked to clarify it before a proposal is finalized.
- A candidate that conflicts with a calendar event or cannot fit required travel plus buffer is not offered as feasible.
- A host revision or a change to an approved proposal requires the applicable new requester agreement and host approval.
- A stale, ambiguous, or requester-originated approval cannot create a calendar event.
- A repeated approval, timeout, or delayed message results in at most one confirmed event; uncertain outcomes remain pending until reconciled.
- A requester cannot retrieve another request or host-only calendar information, even when using a public booking link or agent.

## 7. Scope and status

The selected demo baseline is the repository's **dodo/mvp-2** branch. It is the branch planned for the live demo, and its owner may incorporate selected features from other prototypes. The product documentation also describes a broader proposed release direction, including web, email, iMessage, MCP, and CLI access. **Do not assume every channel or requirement in that broader direction is present or verified in the demo.** Use the demo branch README and implementation notes for claims about current behavior.

**Not in the initial product scope:** group scheduling, non-Google calendars, automatic booking without host approval, moving existing events to make room, native mobile apps, and automated post-booking rescheduling/cancellation.

## 8. Open decisions for team review

- Which supported channels and agent clients are in the first demonstrable/releasable sequence, and what compatibility evidence is required for each?
- What are the supported geography, travel modes, and fallback when a route estimate is unavailable?
- What retention, deletion, pilot success measures, and support ownership will apply before real users are onboarded?

## References

- [One-pager on dodo/mvp-2](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/dodo/mvp-2/documentations/01_one_pager.md)
- [Full Product Requirements Document on dodo/mvp-2](https://github.com/snuhcs-course/swpp-2026-project-team-01/blob/dodo/mvp-2/documentations/02_product_requirements.md)
- [Demo branch README](https://github.com/snuhcs-course/swpp-2026-project-team-01/tree/dodo/mvp-2)
