# 2026-10-07 데일리 스탠드업

## 회의록

### 2026-10-07: TA meeting

- PPT as TEXT

    CalTalk - 10.07 TA meeting presentation

    SWPP Team 1

    Team 1 Project Schedule

    Compared four MVP prototypes; selected flows to integrate.

    Current: integration and end-to-end validation underway.

    Plan:

    Wed demo

    Thu tests + user test

    Fri review/feedback.

    Schedule

    Live Working Demo

    We did battle-test for MVP

    [https://findmeatime.com](https://findmeatime.com/)

    [https://findmeatime-mvp.vercel.app](https://findmeatime-mvp.vercel.app/)

    [https://caltalk-mvp.vercel.app/](https://caltalk-mvp.vercel.app/)

    [https://mvp-yujin.vercel.app](https://mvp-yujin.vercel.app/)

    Booking-link/agent request → feasible options → requester agrees → host explicitly approves → event is booked.

    Live Working Demo

    Battle-Tested MVP Prototypes

    Main Production Domain

    [https://findmeatime.com](https://findmeatime.com/)

    FindMeATime MVP

    [link removed]

    CalTalk MVP

    [link removed]

    Yujin MVP

    [link removed]

    User Booking Flow

    1

    Booking-link / agent request

    2

    Generate feasible options

    3

    Requester agrees on option

    4

    Host explicitly approves

    ✓

    Event is Booked!

    Git and Implementation

    GitHub Flow: branch → PR → review & revise → merge into main.

    Git branch (main) protection

    Maybe we will change to git flow after launch

    mvp battle-test

    mvp/enu3379

    mvp/yujin

    mvp/dodo

    mvp/haeseong

    Team workflow: GitHub Flow. Work on a branch, open a pull request, review and revise, then merge into main. The selected MVP/demo branch is dodo/mvp-2. This does not claim that all reviewed integrations are already included.

    Reference: [https://docs.github.com/en/get-started/using-github/github-flow](https://docs.github.com/en/get-started/using-github/github-flow)

    Req & Spec / Design Documents

    Requirements: guest access by link, no signup; host approval before booking.

    Agreed design: minimal settings UI; requests mainly through conversation.

    Under review: web chat, iMessage, voice recognition

    제품 방향: 명시적인 설정 UI를 최대한 줄이고 대화로 요청하는 방향은 팀이 합의했다. 게스트는 가입 없이 링크로 들어올 수 있어야 한다. 웹 채팅, iMessage, 개인 에이전트에서 복사해 실행할 프롬프트를 핵심 진입 경로로 검토한다. 모든 경로가 MVP에서 구현·검증됐다는 뜻은 아니다.

    The one-pager, PRD, Technical Specification and UX documents on dodo/mvp-2 are the first-week baseline for team review. Existing requirements also cover feasible scheduling options; the design checks calendar constraints before AI ranking.

    Discussions

    Market Threats: What if personal agents can talk to each other?

    Agent as a service implementation:

    What is the best practice of AaaS implementation

    OpenAI/Anthropic SDK + code , Vercel Eve, Mastra

    Guest experience:

    How can guests resume a conversation while hosts keep calendar control?

    How about the users who don’t use Google Calendar or don’t want to share it?

    How should the UX differ between first-time guest users and returning users?

    Meeting experience

    Should our service offer some features like note-taking?

    Privacy

    How can we handle our users’ data responsibly while protecting their privacy?

    TODO

    Iteration 1 remaining task

    Document the requirements and design decisions discussed during the mvp battle and team meeting

    Iteration 2 upcoming tasks

    Receive user feedback

    Implement main functions

    Host Inbox

    AI chat UI

    Guest onboarding page

    Use PR #2's transplant guide to assess candidate features from the other MVP before integrating them into dodo/mvp-2. This is a reference, not a claim that PR #2 has been merged.

    [https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/2#issuecomment-5998516575](https://github.com/snuhcs-course/swpp-2026-project-team-01/pull/2#issuecomment-5998516575)

    The PM owns live-demo verification.

    Original weekly coordination: 해성 — PPT by Wed; 도현 + 은우 — unified MVP by Wed; 유진 — Requirements & Specifications and Design Documents by Thu; 해성 — Standup Log cleanup and AI Collaboration Report by Thu; all members — schedule update by Thu.

    

##### TA Feedback (디스커션 페이지)

- 1번 문제는 제품 방향성을 정해서 지금 말하기 좀 그렇긴 한데 구글 같은 대기업에서 만들면 파이를 뺏기기 쉽다
    - → 전화번호 같은 느낌으로 포지셔닝해보겠다
- 2번은 아직 경쟁 업체가 많고 자리잡은게 없을 것 같아가지고 당장 봐서 좋은 거를 이번 학기 과목에 하는게 좋을 것 같다
- 스케쥴 시트 마크를 가능한 빨리 해라
- 토큰 유시지 칼럼은: 딱히,,,, 에이전트를 쓰면 기록해도 좋은데 어떤 cli는 없기도 해서 가능하면 기록하면 좋겠지만 다시 한 번 확인해보겠다
- 대기업에서 기본적으로 스케쥴을 다루고 있으니 그에 대한 차별점을 찾아보기
    - 이터레이션이 빠르므로 기능을 리파인하는 과정에서 차별화 방안을 더 생각해보기
    - → 중간 플젝 장표에 우리 조교님이 말한 소기업들 말고 구글 캘린더 자체 등도 경쟁사로 넣고 분석해야 할 듯

- 테스크를 12시간처럼 크게 잡지 말고 시간 많이 나오는 건 쪼개기
- 팀원 간의 시간 분배가 잘 되었는지도 보는 듯,,,
-

## 박도현

1. 어제 한 일  
• MVP 갈아엎기  
2. 오늘 할 일  
• MVP 갈아엎기  
• TA미팅 발표  
3. 공유할 내용 (막힌 부분, 오늘 기분)  
• 200업그레이드시켜주세요  
:point_up_2: 위 양식을 복사해서 *오늘 21:55까지* 이 스레드에 남겨주세요!

## 최해성

1. 어제 한 일  
• TA session 1 대비 PPT 제작하기  
2. 오늘 할 일  
• TA session 1 대비 PPT 수정  
3. 공유할 내용 (막힌 부분, 오늘 기분)  
• 최선을 다해 열심히 하겠습니다.
