# Iteration 2 – Prompt Log

Selected prompt log for the [[AI Collaboration Report – Iteration 2]] (2026-10-14 ~ 2026-10-16). Dates and times are KST.

- Entries cover Hyeon U Jeong's login/onboarding contribution. Other members can add their own sections using the same structure.
- Korean prompts are edited summaries of actual messages: spelling, informal wording and long attachments are normalized or shortened while preserving the technical intent. They are not verbatim transcripts.
- Outcomes are retrospective summaries. A cited commit can include corrections made in subsequent turns.
- Omitted: one-word confirmations, routine commit/push commands, account/credential values, personal file paths, unlock replies, general concept questions and drafts of team-chat messages.

---

## Hyeon U Jeong — Codex (OpenAI), login and onboarding

The following 16 selected entries focus on requirements, implementation and real-device feedback. Entry IDs retain their original numbering after selection. Times are taken from the original session record; all dates are in 2026. Codex had repository/terminal access and could operate the connected Android app. I supplied product decisions and device feedback, approved the visual direction, and decided when work could be published.

### Planning and schema

| ID | Date · KST | Edited prompt | Outcome |
|---|---|---|---|
| L01 | 10-14 11:48 | 소셜 로그인 없이 회원가입·기존 계정 로그인을 제공하고, 사용자 정보는 최소한으로 수집해주세요. 가능하면 앱을 다시 열어도 로그인 상태를 유지하도록 해주세요. | Set the initial scope. Later design used app-specific ID/password accounts and a fixed 30-day session; this message did not itself implement authentication. |
| L02 | 10-16 02:58 | 마이프로필에서 로그인 버튼을 누르면 아이디·비밀번호·로그인 버튼이 있는 창을 열고 회원가입 링크를 제공해주세요. 비로그인은 안내문을 표시하고 로컬에 저장하게 해주세요. | Defined the guest/account entry flow and local-only guest persistence. Recovery/social login and extra required personal information were excluded in the following clarification. |
| L04 | 10-16 03:08 | 기존 로컬 저장과 신규 DB가 충돌하면 신규 구현을 우선해주세요. 기존 DB 호환성만을 위해 불필요한 파일이나 이중 저장 구조를 추가하지 마세요. | Recorded the priority in feature instructions; the resulting guest/account snapshot store did not introduce a parallel legacy compatibility store. |
| L06 | 10-16 03:17 | 기존 데이터는 보존할 필요가 없습니다. 로컬 데이터를 가져오고, 계정과 겹치면 교체 여부를 확인하도록 해주세요. | Authorized the transition cleanup and conflict-review direction. The implementation removes legacy unowned rows during migration; this is not a policy to delete newly created user data. |

### Onboarding scope and style profile

| ID | Date · KST | Edited prompt | Outcome |
|---|---|---|---|
| L07 | 10-16 03:23 | 참고 화면처럼 8페이지 온보딩을 로컬 저장에 연결하고 로그인은 사용자가 원할 때 하도록 해주세요. 마이프로필에는 스타일 프로필을 표시하고 체형 분석은 버튼을 눌러 별도 화면에서 보게 해주세요. | Added optional onboarding to this feature's scope and separated its completion/style data from the existence of body measurements. It was implemented later in [ea4bbb4](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/ea4bbb4). |
| L08 | 10-16 03:26 | 자주 입는 컬러는 처음에 비워두고 사용자가 저장한 값만 DB에 저장해주세요. 체형 정보는 체형 밸런스 참고에서 열도록 해주세요. | Confirmed empty initial colors and the body-details entry. No sample colors or wardrobe-derived palette were prefilled. |

### Authentication and local persistence

| ID | Date · KST | Edited prompt | Outcome |
|---|---|---|---|
| L10 | 10-16 04:10 | 입력 검증과 로그인 시도 제한을 추가해주세요. 5회 이상 실패하거나 짧은 시간에 반복할 때 제한하고, 프로필 요청의 입력 가짓수도 제한해주세요. | Implemented five failures in five minutes → five-minute ID lock, shared authentication IP limits, bounded JSON and allowed profile values; [81ca2f5](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/81ca2f5). |
| L12 | 10-16 04:44 | 연결한 폰에서 확인할 수 있도록 서버와 DB를 실행하고 로컬 테스트 데이터를 넣어주세요. | Applied the local setup and populated disposable sample data for phone verification. These test records were not committed as application data. |
| L15 | 10-16 05:25 | 비밀번호 확인 오류를 고친 뒤 가입하면 로그인 응답을 읽지 못한다고 나옵니다. 다시 가입하면 이미 존재하는 아이디라고 하고 로그인도 되지 않습니다. 원인을 확인하고 수정해주세요. | Reproduced successful account creation followed by an app parsing failure. Replaced the expiry parser with offset-aware parsing and added real-response-format regression checks; [7715550](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/7715550). |

### Manual imports and profile interaction

| ID | Date · KST | Edited prompt | Outcome |
|---|---|---|---|
| L17 | 10-16 06:20 | 로그인할 때 가져오기 창을 자동으로 띄우지 말고, 로그인한 뒤 사용자가 필요할 때 직접 눌러 가져오도록 바꿔주세요. | Changed the trigger to a separate manual action. Account data loads on login; guest upload waits for explicit consent. |
| L18 | 10-16 06:26 | 가져오기 아이콘을 로그아웃 아래에 두고, 누르면 개수와 취소·가져오기가 있는 팝업을 표시해주세요. 핏·무드·컬러의 중복 취소 버튼도 정리해주세요. | Added the count/consent interaction and simplified editor controls. The requested icon placement was subsequently moved beside the My Profile title. |

### Eight-step onboarding and phone feedback

| ID | Date · KST | Edited prompt | Outcome |
|---|---|---|---|
| L21 | 10-16 07:24 | 테스트 사진을 갤러리에 넣은 뒤, 현재 연결된 테스트 DB와 앱을 초기화해서 온보딩부터 확인할 수 있게 해주세요. | Prepared a first-run device test with explicit reset authorization. This did not authorize automatic deletion of later production user data. |
| L22 | 10-16 07:29 | Step 1은 시작하기 위·로그인 아래로 배치해주세요. Step 2는 처음부터 레귤러를 강제 선택하지 말고 자유롭게 선택하게 하되, 아무것도 고르지 않고 다음을 누르면 레귤러를 적용해주세요. 이번 작업 부분의 폰트와 디자인도 시안에 맞춰주세요. | Persisted an empty fit draft, applied regular on continue, and aligned selection marks, typography and the bold StyleMate login wordmark; [ea4bbb4](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/ea4bbb4). |

### Step 6 layout feedback

| ID | Date · KST | Edited prompt | Outcome |
|---|---|---|---|
| L26 | 10-16 09:01 | Step 6 옷장 등록 현황의 진행바를 제거해주세요. 서버 연결과 측정점 서버 오류도 확인해주세요. | Distinguished the extra wardrobe progress bar from the shared step indicator. Investigated local USB/server connectivity; the count-layout correction followed in L27–L28, without redesigning landmark inference. |
| L27 | 10-16 09:10 | 내 옷장 전체 개수 제목을 없애고 상의·하의·신발의 현재 개수와 목표를 한 줄에 보여주세요. | Removed the total-count heading and retained category-level counts; the visual separator/width feedback followed in L28. |
| L28 | 10-16 09:13 | 구분자는 문자로 넣지 말고 시각적인 선으로 표시하며, 세 항목이 가로 화면을 넓게 사용하도록 해주세요. | Used equal-width columns and actual vertical dividers. Updated the existing onboarding assertions and checked the final phone layout; [490fcab](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/490fcab). |

---
