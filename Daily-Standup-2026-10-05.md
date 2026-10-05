# 2026-10-05 데일리 스탠드업

## 회의록

### 2026-10-05 · MVP 공유와 제품 방향

> ⏰ 

##### Weekly TODO

- 해성
    - PPT 만들기 `수요일`
    - Daily Standup Meeting Log 정리 `목요일`
    - AI Collaboration Report 취합 `목요일`
        - frontend skill을 가져오도록 하기
        - 문서 차례대로 쓰기
- 유진 `목요일`
    - Requirements & Specifications (PDF)
    - Design Documents (PDF) 
- 도현, 은우 `수요일`
    - 통합 MVP 만들기  
        - 오늘 이야기 나온거 바탕으로 제품 개선하기 
- 공통
    - schedule excel update `목요일`

##### 오늘의 어젠다

1. MVP 공유
    1. 각자 어려웠던거/서로에게 질문할거 (ex. 이런 문제 어떻게들 푸셨나요?)
        1. 해성: 
        1. AI에게 일정 설정 자체를 맡기기

    dotts, muse → personal agent service에 연결할 수 있게 (mcp)

    

1. 수업 제출물 준비
    1. 수요일 발표 자료 준비
    - 스케쥴 → 엑셀 업데이트 후 캡처
        - 유저 인터뷰도 하고 개인별 sdd 로 mvp 하나씩 만들어 논의했다
    - 라이브 데모
    - 깃 브랜치 설명:  For each branch, briefly explain its **purpose**, **origin branch**, and **merge plan**
        - Github flow 방식을 채택하기로 했다
    - **Req & Spec / Design Documents**
    - Discuss your team’s main **difficulties** at the current stage.
        - scope
        - 경쟁자들과의 차별성 및 에이전트 서비스의 발전에 따른 포지션 설정 (Aaas)
            - mastra, eve
            - 장표 하나로 만들기
    - 문자로 온보딩하는 ux

    ⇒ PPT & 발표

    

    b. 금요일 제출물 준비

    **1. GitHub Update**

    Create a separate Wiki page for each document.Please follow the guidelines below, available on eTL under the **Project** folder:

    - `2 - Requirements & Specifications Guidelines`
    - `3 - Design Documentation Guidelines`

    

    **2️⃣ Daily Standup Meeting Log**

    Create a **Daily Standup Meeting Log** page on your team’s GitHub repository Wiki. K**eep the log updated after each meeting throughout the iteration.**

    **3️⃣ Working Demo (MVP)**

    Create a separate branch named `iteration-1-demo` and push your working demo code to this branch.Include a `README.md` file in the root of the branch containing:

    - **How to run your demo**
        - Clear setup and execution instructions
        - The development/execution environment you used
    - **What your demo demonstrates**
        - Features implemented
        - Goals achieved and/or what you intended to validate through the prototype
    - **A short demo video**
        - Show the key functionalities of your prototype.
        - The video does not need to be polished or professionally edited. It just needs to clearly demonstrate that the key features are working.

    **2. eTL Submission**

    Submit a single ZIP file named:`team{X}-iter1.zip`The ZIP file should contain:

    - **Requirements & Specifications (PDF)**
        - Filename: `team{X}-iter1-reqspec.pdf`
        - Example: `team7-iter1-reqspec.pdf`
    - **Design Documents (PDF)**
        - Filename: `team{X}-iter1-design.pdf`
        - Example: `team7-iter1-design.pdf`
    - **Project Schedule (XLSX)**
        - Filename: `team{X}-iter1-schedule.xlsx`
        - Example: `team7-iter1-schedule.xlsx`

    ⇒ 자기 맡은 스케줄 수요일까지 채우기

    - **AI Collaboration Report (PDF)**
        - Filename: `team{X}-iter1-AI-collaboration-report.pdf`
        - Example: `team7-iter1-AI-collaboration-report.pdf`

1. 기능 논의

[Untitled](https://app.notion.com/p/3ed2cfba780a8110a77bea3b43547b53) 

[기획 디벨롭](https://app.notion.com/p/3eb2cfba780a8007961cd3920ec81380) 

####### UX principle

1. chat based
1. non register도 쉽게 온보딩

- 사용자가 명시적으로 볼 수 있는 ui는 최대한 숨기는 방향 (cerebravally)
    - 채팅과 캘린더 커넥션
    - 채팅식으로 (버튼) 뜨는게 좋을 것 같음
    - 모든 채팅을 한 화면에서 하면 난잡함 + 에이전트의 역할 혼동
    - 클라이언트는 링크로 진입
    - 채팅 화면에서 버튼으로 캘린더 넘어가는 오픈소스
    - 상세한 manifestation (한국인) vs 해줘 (미국인) ⇒ 구석에 setup 숨겨놓는 느낌

    

- 은우님 데모의 경우 운전 등 상황에 음성인식도 가능하게 하면 좋을 듯 
- 닷츠와 닷츠끼리 얘기해도 일정을 잡는 상황에, 닷츠 사용자에게 이 서비스가 필요할까?
    - 닷츠 쓰는 사람과 뮤즈 쓰는 사람 등 서로 다른 에이전트를 사용할 경우의 중간 레이어
    - 슬랙이나 메일 활용
    - 프라이버시나 권한 이슈
    - mcp에선 그런 부분을 scope으로 잡는다
    - 언젠가 모두가 personal agent를 쓸 때 가장 많이 일어날 상황이 일정 잡는 것 → 중간 프레젠테이션  때 이 말을 하면 좋겠음
- 일정에 대해 미팅 메모를 할 수 있는 기능
- 호스트용은 세션 하나, 마치 비서처럼
    - 클라이언트는 링크를 받아서
    - 초대장을 여러개 받았을 때 세션을 나누기?
        - 구글 로그인하면 계정에, 로그인 안 하면 브라우저에 저장
- guest의 imessage onboarding: 연락처 추가 불편
    - 링크를 놓쳤을 때 

###### 수요일까지 역할분배

Goal : 

1. Onboading UX & UX research
1. Host Approval UX
1. Guest Request UX

- 

1. 디자인 (키컬러, 랜딩 페이지, ux writing)
1. calandar 
1. Backend Architecture, MCP

---

#### 소개원실 팀 회의 — MVP 공유와 기능·역할 논의

> 💡 TL;DR — 네 명이 만든 MVP를 비교한 뒤 도현의 문서·인프라를 공통 뼈대로 삼아 하나의 방향으로 통합한다. 핵심 경험은 채팅 기반 일정 조율과 낮은 게스트 진입 장벽이다.

##### 📝 요약 (Summary)

**일시 · 참석자 · 목적:** 2026년 10월 5일 16:55–18:35(KST, 녹음 기준) · 도현, 은우, 유진, 해성 · 각자 만든 일정 조율 MVP를 공유하고 제품 방향, 이번 주 제출물, 역할을 정리.

네 사람은 호스트의 일정 공개·승인, 게스트의 예약 요청, AI 기반 선호 시간 설정, 문자·이메일 연동 등 서로 다른 프로토타입을 시연했다. 회의에서는 여러 버전을 계속 병렬 개발하기보다 도현의 제품 문서와 인프라를 뼈대로 삼아 좋은 흐름을 합치기로 했다. 사용자가 복잡한 설정을 직접 하지 않아도 되는 채팅 중심 UX를 우선하고, 10월 7일 팀 미팅과 10월 9일 제출물에 맞춰 데모·발표·문서를 준비한다.

###### Key points

- **제품 방향:** 웹의 채팅, iMessage, 개인 에이전트에서 복사해 실행할 수 있는 프롬프트를 핵심 진입 경로로 검토한다. 게스트는 가입 없이 링크로 들어올 수 있어야 한다.
- **MVP 통합:** 네 명의 시안을 비교한 사실을 조교에게 설명하고, 도현의 문서·인프라를 공통 기반으로 UX와 기능을 합친다. 10월 7일에는 현재 시안과 통합 방향을 보여주는 것도 가능하다고 봤다.
- **기술 판단:** 첫 출시 전까지는 별도 develop/release 환경 없이 **GitHub flow**를 쓰고, DB는 **Supabase**를 선택했다. MCP는 우선순위가 높고 CLI는 당장 필수는 아니다.
- **남은 쟁점:** 개인 에이전트 간 직접 일정 조율이 보편화됐을 때의 차별점, 게스트의 중단된 예약 세션 복원, AI가 제안한 시간의 정확성·충돌 방지, 음성 입력과 화면 시각화의 범위.
- **일정:** 10월 7일(수) 팀 미팅, 10월 9일(금) 제출을 기준으로 작업한다. 중간 발표 날짜는 회의 중 21일/26일로 엇갈려 **확인 필요**.

##### 💬 주제별 논의 (Q&A)

###### 1. 네 가지 MVP에서 무엇을 확인했나?

**Q. 해성의 데모는 어떤 흐름까지 동작했나?**

- A. Google Calendar를 연결해 **앞으로 2주 일정**을 읽고, 규칙 기반으로 미팅 가능 시간을 보여준다. 호스트는 **미팅 길이와 공개할 날짜 범위**를 정해 링크를 만들고, 링크를 닫거나 다시 열 수 있다. 게스트는 캘린더 연동 없이 시간을 고르거나 연동 후 요청할 수 있다. 호스트가 수락하면 캘린더 등록과 이메일 초대가 이어진다. **AI 모델은 아직 연결되지 않았다.**

**Q. 유진의 데모와 제품 제안은 무엇이었나?**

- A. 첫 바이브 코딩 시안으로 **캘린더 연동 여부와 수동 설정**, 요청 승인·거절 흐름을 프런트에서 제시했다. 차별화 방안으로 **VC–창업자용 미팅·회의록·자료 아카이브 도구** 또는 **기존 캘린더와 연동되는 확장형 서비스**를 제안했으며, 범위를 넓힐수록 기능이 덧붙는 위험도 함께 지적했다.

**Q. 은우와 도현의 시안에서 가져올 요소는 무엇인가?**

- A. 은우는 **과거 일정에서 업무·개인·미팅 시간을 분류하고 대화로 선호 시간을 조정**하는 흐름을 구현했다. 예약 단계에서는 AI가 시간을 임의로 만들지 않도록 **가능 시간 필터**를 두었다. 데모 서버에는 **Ollama의 Gemma 계열 모델**을 썼고, 다중 사용자 서비스에는 API 방식이 필요하다고 봤다. 도현은 **iMessage 시범 채팅, 이메일 인박스, 문서와 백엔드 기반**을 준비했고, 제품 전체의 인터페이스를 웹·이메일·iMessage·API·MCP·CLI로 나눠 검토했다.

**Q. 네 시안은 어떻게 합칠 것인가?**

- A. 별개 MVP 네 개를 계속 발전시키기보다 **도현의 원페이지어·PRD·사용자 여정·기술 설계·백엔드 문서**를 뼈대로 삼고, 오늘 논의한 UX와 각 시안의 유용한 기능을 반영한다. 수요일 시연에서는 통합 결과가 완전하지 않아도 **네 시안의 비교 결과와 앞으로 합칠 방향**을 설명할 수 있다고 봤다.

###### 2. 사용자는 어떻게 일정을 잡게 할 것인가?

**Q. 온보딩과 설정 화면을 어디까지 보여줄 것인가?**

- A. 도현과 은우는 **명시적인 설정 UI를 최대한 줄이고 채팅에서 요청하게 하는 방향**에 동의했다. 예를 들어 “Google Calendar 연결해 줘”, “가능한 시간 몇 개 잡아 줘”처럼 말하면 필요한 연결·제안으로 이어지게 한다. 다만 사용자가 수정할 수 있는 설정은 필요할 수 있어 숨겨진 보조 경로로 남겨두는 방안을 논의했다.

**Q. 호스트와 게스트의 경험은 같아야 하나?**

- A. **호스트**는 자신의 일정과 선호를 관리하는 지속적인 비서형 대화가 유용하다. **게스트**는 가입자가 아닐 수 있으므로 링크 클릭만으로 요청을 끝낼 수 있어야 한다. iMessage는 편리하지만 게스트에게 연락처 추가를 요구하면 진입 장벽이 생긴다. 여러 초대장을 받거나 중단한 대화를 나중에 이어가는 방식은 **미해결 설계 문제**로 남겼다.

**Q. 채팅 중심이라면 캘린더 시각화는 없어도 되나?**

- A. 아니다. 호스트와 게스트 모두 **실제 일정의 맥락과 제안된 시간**을 볼 수 있는 시각화가 유용하다고 봤다. 채팅 옆에 캘린더·후보 시간을 아티팩트처럼 보여주거나, 문자 환경에서는 다른 표현을 검토한다. 은우는 한 화면에서 여러 요청을 다룰 때 세션 구분이 필요할 수 있다고 지적했다.

**Q. 추가 UX 아이디어의 우선순위는?**

- A. 유진은 **운전 중 음성으로 일정 요청**할 수 있는 모드와 모바일 중심 온보딩을 제안했다. 은우는 **호스트 승인 경험**, 간단한 랜딩 페이지의 톤·키 컬러, 게스트 요청 흐름을 강조했다. 회의에서는 우선 **채팅 기반 온보딩, iMessage, 개인 에이전트용 한 번에 실행할 수 있는 프롬프트**를 코어로 두고 나머지를 발전시키기로 했다.

###### 3. 제품의 차별점과 범위는 무엇인가?

**Q. 기존 일정 서비스·개인 에이전트와 어떻게 구별할 것인가?**

- A. 단순한 링크 예약은 쉽게 구현되고 유사 서비스도 있다. 팀은 **서로 다른 개인 에이전트 사이의 일정 조율**과 **캘린더 접근 권한·개인정보 처리**를 중간에서 맡는 역할을 검토했다. 다만 Datch 같은 에이전트끼리 직접 일정을 잡을 수 있다면 이 중간 계층이 실제로 필요한지는 **검증해야 한다**.

**Q. 무엇을 먼저 만들고 무엇을 미룰 것인가?**

- A. 당장 중요한 것은 **온보딩과 실제 예약 흐름**이다. 개인 에이전트 연동을 위해 **MCP**는 우선 검토하되 **CLI는 현재 필수 작업에서 뒤로** 둔다. 회의 중 VC·창업자 특화 도구, 미팅 메모, 음성 모드 등 여러 확장 아이디어가 나왔지만 MVP 범위로 확정하지는 않았다.

**Q. AI가 제안하는 시간은 어떻게 신뢰할 수 있나?**

- A. 은우는 모델이 없는 시간이나 충돌하는 시간을 만들어내지 않도록 **가능 시간은 규칙·필터로 계산하고, AI는 선호와 대화를 해석하는 역할**에 두었다. 시연 중 일부 설정 반영과 시간 제안이 매끄럽지 않았으므로 **캘린더 충돌·제안 정확성**을 테스트해야 한다.

###### 4. 기술 구조와 협업 방식은 어떻게 정할 것인가?

**Q. 공통 기술 기반은 무엇인가?**

- A. 도현은 문서를 **원페이지어 → PRD → 사용자 여정/스토리 → 인터페이스 → 기술 설계 → 백엔드 구조** 순으로 구축했다. 데이터베이스는 **Neon과 비교해 Supabase**를 택했다. iMessage는 **Photon**, 이메일은 **AgentMail**을 이용해 초기 연결을 시험했고, 실제 에이전트 대화·이메일 왕복은 추가 구현이 필요하다. 웹·이메일·iMessage·API·MCP 사이의 경계를 정리해야 한다.

**Q. 브랜치와 배포는 어떻게 운영할 것인가?**

- A. **첫 MVP 출시 전까지 GitHub flow**로 작업해 기능 브랜치를 리뷰 후 main에 합친다. 별도 develop/release 브랜치와 테스트용 Supabase 환경은 현 단계에서 만들지 않는다. 학교가 관리하는 저장소에서 도현에게 **승인 권한이 없어 요청해 둔 상태**이며, 도현은 **커밋 규칙·lint·CI/자동 배포**를 준비하겠다고 했다.

**Q. 문서와 AI 협업 과정은 무엇을 제출할 것인가?**

- A. 네 명이 **각자 MVP를 만든 뒤 비교했다는 과정**과 OpenSpec을 사용한 경험을 AI 협업 설명에 담는다. 설계 문서는 현재의 시스템 구조를 스냅샷으로 정리하되 변경 가능성을 인정한다. **Requirements, Specification, Design Document, Project Schedule**와 GitHub Wiki 업데이트는 금요일 제출물에 맞춰 준비한다.

###### 5. 이번 주 일정과 역할은 어떻게 나뉘었나?

**Q. 수요일 팀 미팅에서는 무엇을 보여줄 것인가?**

- A. **10월 7일(수)** 조교와 다른 팀이 함께하는 미팅에서 네 시안 비교, 현재 동작하는 데모, 통합 방향을 보여준다. 코드가 하나로 완전히 합쳐지지 않아도 선택한 시안과 향후 계획을 설명할 수 있다고 봤다. 발표 슬라이드는 **영어**, 구두 발표는 **한국어도 가능**하다고 확인했다.

**Q. 누가 어떤 산출물을 맡기로 했나?**

- A. **도현·은우**가 공통 MVP의 통합·UX 방향을 진행한다. **해성**은 수요일 시연용 PPT와 GitHub 업데이트 목록, 일일 스탠드업 로그 정리를 맡아 **10월 6일(화) 밤**까지 초안을 준비하겠다고 했다. **유진**은 회의의 기능 논의를 정리해 **Requirements/Specification과 Design Document**에 반영하고 **10월 8일(목)**까지 팀의 생각과 맞는지 확인하기로 했다. **은우**는 본인 시안의 기능 의도와 플로우를 도현에게 전달한다. **도현**은 녹음 기반 회의록을 공유하고 공통 문서·기술 기반을 갱신한다.

**Q. 아직 확정하지 못한 일정·검증은?**

- A. 중간 발표 날짜는 대화 중 **10월 21일 또는 26일**로 엇갈렸으며 정식 공지가 없어 확인이 필요하다. 이번 주 뒤 친구나 VC 지인에게 **간단한 사용자 테스트**를 해보자는 제안이 있었지만 참여자와 시점은 정해지지 않았다. AI 협업 보고서의 양식도 예시가 없어 확인이 필요하다.

###### 6. 기타

**Q. 제품 가격은 결정했나?**

- A. **결정하지 않았다.** 앞선 인터뷰의 월 **$25** 예시와 더 낮은 가격·무료 배포 가능성이 언급됐지만, 수업 기간에는 보유 크레딧으로 무료 운영이 가능하다는 의견 수준이었다.

##### ✅ Action Plan

- [ ] **도현·은우:** 도현의 문서·인프라를 뼈대로 네 MVP에서 채택할 흐름을 통합하고 수요일 시연 범위를 정리한다. (10월 7일 팀 미팅 전)
- [ ] **해성:** 시연용 PPT 초안과 GitHub 변경·문서 업데이트 목록을 만들고 일일 스탠드업 로그를 정리한다. (10월 6일 밤 목표)
- [ ] **유진:** 기능 논의를 Requirements/Specification·Design Document로 정리하고 팀 의견과 맞는지 확인한다. (10월 8일)
- [ ] **은우:** 본인 MVP의 기능 의도·사용자 플로우를 도현에게 전달한다.
- [ ] **도현:** 녹음 기반 회의록을 팀에 공유하고 공통 문서, 커밋 규칙, lint·CI/자동 배포 준비를 이어간다.
- [ ] **팀:** 10월 9일 제출용 AI 협업 과정·프로젝트 일정·설계 문서를 정리하고, 중간 발표일과 AI 협업 보고서 양식을 확인한다.

###### Speakers

- **speaker_0 — 도현:** 회의 진행, 공통 문서·인프라 및 제품 방향 설명.
- **speaker_1 — 유진:** 본인 MVP 시연, 기획·제출물·문서화 논의.
- **speaker_2 — 해성:** 캘린더 링크·예약 MVP 시연, 발표 자료와 저장소 업데이트 논의.
- **speaker_3 — 은우:** AI 기반 선호 시간·예약 MVP 시연, UX·MCP·통합 방향 논의.

###### 전사 품질 메모

Scribe v2 한국어 화자 분리 전사. 참석자 이름(도현·은우·유진·해성), 소개원실, SDPP, 과목명을 인식 용어로 전달했다. 화자 매핑은 사용자가 제공한 참석자 목록과 녹음 속 자기소개·호칭·발언 연결을 대조했다. 고유명사와 제품명 일부(예: Datch, Photon, AgentMail, OpenSpec, Gemma)는 음성 인식 오기가 있을 수 있어 요약에서는 문맥상 확인 가능한 표기로 정리했으며, 원문 전사는 인식 결과를 유지했다. 중간 발표 날짜처럼 발언이 엇갈린 사항은 확정하지 않았다.

---

→ 원문 전사: [[2026-10-05 소개원실 팀 회의 — MVP 공유와 기능·역할 논의 (전사)]]

- 원문 전사 / Raw Transcript
