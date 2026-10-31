# AI Collaboration Report – Iteration 3

## Document Revision History

| Version | Date | Author | Changes |
|---|---|---|---|
| 0.1 | 2026-11-01 | Ki Hwan Kim | Documented AI-assisted matching recommendations, chat satisfaction feedback, chat-intent evaluation and ViewModel tests, including prompt revisions, corrections and local verification evidence. |


---
| | |
|---|---|
| **Scope** | Matching-item recommendations and shopping links; in-chat satisfaction; fixed-case chat-intent evaluation; Home/Chat/Codibook ViewModel tests |
| **Tool / model** | Codex (OpenAI) and Claude Code (Anthropic) |
| **Period** | 2026-10-30 ~ 2026-10-31 |
| **Submitted work** | [PR #36](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/36), [PR #37](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/37), [PR #39](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/39), [PR #41](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/41), targeting develop |
| **Full prompt log** | [[Iteration 3 – Prompt Log]] |

### a) Where AI was used

I used Codex and Claude Code to inspect the existing Android and Django implementation, develop the assigned features and tests, and prepare documentation from the implementation and evaluation records.

| Area | Files | Evidence |
|---|---|---|
| Matching recommendations and shopping links | `backend/recommendation/external.py`, `apps/outfits/views.py`, `ExternalRecommendationDialog.kt`, `WardrobeViewModel.kt` and `OutfitRepository.kt` | PR #36; commits 772e7f7 and f0a06c9 |
| In-chat satisfaction feedback | `ChatScreen.kt`, `ChatViewModel.kt`, `ChatRepository.kt`, `apps/outfits/views.py` and `management/commands/chat_satisfaction.py` | PR #37; commits d11e3e3, 11ac003 and 079984a |
| Chat-intent evaluation | `backend/eval/chat/cases.json`, `RUBRIC.md`, `scripts/eval_chat.py` and the committed result JSON | PR #39; commits f5b4255, eab64a0, 046fcac and d16ae21 |
| ViewModel unit tests | `ChatViewModelTest.kt`, `HomeViewModelTest.kt`, `RoutedServer.kt` and coroutine-test dependencies | PR #41; commit cd2e281 |
| Documentation and evidence | Requirements and Specifications, Design Documentation, Testing Documentation and coverage screenshots | Wiki updates based on the four PRs and local reports |

**Deliberately not done by AI**
- I selected the search-link approach for external shopping and specified the wardrobe-selection and popup interaction.
- I provided the assigned task list and course evaluation requirements.

### b) Prompt history

Representative prompts, as recorded in the [[Iteration 3 – Prompt Log]]:

| Date | Stage | Prompt |
|---|---|---|


### c) What AI did well

| Case | Evidence | Effect |
|---|---|---|
| Reused the existing masked model and garment vocabulary. | PR #36; `recommendation/external.py` | Connected selected garments to matching attributes, owned-item ranking and shopping search keywords through the existing inference pipeline. |
| Connected frontend state with backend persistence. | PR #37 | Implemented feedback controls, account-owned outfit records, pending-state guards, taste updates and satisfaction aggregation. |
| Made chat evaluation reproducible. | PR #39 | Defined 34 fixed cases and explicit thresholds, then saved per-case outputs and an overall verdict. |
| Added direct ViewModel tests. | PR #41 | Added 14 Home, 20 Chat and 4 Codibook tests covering loading, user actions, sessions, retries and saving. |

### d) Hallucinations and errors

| What the AI asserted | Why it was wrong | How it was caught | Cost |
|---|---|---|---|
| The generated dialog test imported `androidx.compose.ui.test.assertDoesNotExist`. | The import was invalid for the API used by the test. | The test source was corrected in f0a06c9. | One import-removal correction. |
| Initial documentation labelled Home 97% and Chat 96% as line coverage. | These values were instruction coverage in the JaCoCo class reports; the class line coverage was 100%. | Comparing the report columns, XML counters and captured screenshots. | Corrected the coverage table and screenshot descriptions. |

### e) Prompt revisions

**1. External shopping integration**

| | Prompt | Result |
|---|---|---|
| **Before** | “모델이 어울리는 속성을 예측하면 무신사 검색 결과의 상위 상품 이미지·이름·링크를 가져오면 되지 않나요?” | The proposed flow required automatic extraction of shopping results. |
| **After** | “검색 URL만 바로가기 버튼으로 만들어서 사용자가 무신사로 이동하게 하면 되지 않나요?” | The implementation generates model-based search keywords and opens the shopping page through an explicit user action. |

**Why it did not work:** 


### f) Manual fixes and why

| What I did by hand | Why |
|---|---|
| Selected the search-link approach and specified the popup flow. | Defining the user interaction and external-shopping scope is important. |
| Ran local test and coverage commands and reported the Gradle daemon error. | Checked actual execution results and clarified whether the generated reports were usable. |


### Takeaways for Iteration 4
- Define evaluation cases and thresholds before running the model.

---
