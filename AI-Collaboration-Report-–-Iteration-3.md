# AI Collaboration Report – Iteration 3

## Document Revision History

| Version | Date | Author | Changes |
|---|---|---|---|
| 0.1 | 2026-11-01 | Ki Hwan Kim | Documented AI-assisted matching recommendations, chat satisfaction feedback, chat-intent evaluation and ViewModel tests, including prompt revisions, corrections and local verification evidence. |
| 0.2 | 2026-11-05 | Dongkun Moon | Added the PM, HE preparation and deployment section (PR #47, #51, #58, #60): where AI was used, prompts, results, errors, prompt revisions and decisions. |
| 0.3 | 2026-11-05 | Ki Hwan Kim | Added the section heading, corrected the period and merged-work entry, listed the review-fix commits, and completed the reason for the external-shopping prompt revision. |


---

## Matching recommendations, chat satisfaction, chat evaluation and ViewModel tests (PR #36, #37, #39, #41) — Ki Hwan Kim

| | |
|---|---|
| **Scope** | Matching-item recommendations and shopping links; in-chat satisfaction; fixed-case chat-intent evaluation; Home/Chat/Codibook ViewModel tests |
| **Tool / model** | Codex (OpenAI) and Claude Code (Anthropic) |
| **Period** | 2026-10-30 ~ 2026-11-01 |
| **Merged work** | [PR #36](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/36), [PR #37](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/37), [PR #39](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/39), [PR #41](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/41), merged into `develop` on 2026-11-03 as [87cbfbe](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/87cbfbe), [99002c9](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/99002c9), [8a0e721](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/8a0e721) and [30968f2](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/30968f2), and released to `main` |
| **Full prompt log** | [[Iteration 3 – Prompt Log]] |

### a) Where AI was used

I used Codex and Claude Code to inspect the existing Android and Django implementation, develop the assigned features and tests, and prepare documentation from the implementation and evaluation records.

| Area | Files | Evidence |
|---|---|---|
| Matching recommendations and shopping links | `backend/recommendation/external.py`, `apps/outfits/views.py`, `ExternalRecommendationDialog.kt`, `WardrobeViewModel.kt` and `OutfitRepository.kt` | PR #36; commits 772e7f7, f0a06c9 and 1584404 (review fixes) |
| In-chat satisfaction feedback | `ChatScreen.kt`, `ChatViewModel.kt`, `ChatRepository.kt`, `apps/outfits/views.py` and `management/commands/chat_satisfaction.py` | PR #37; commits d11e3e3, 11ac003, 079984a and 78fd2e6 (review fixes) |
| Chat-intent evaluation | `backend/eval/chat/cases.json`, `RUBRIC.md`, `scripts/eval_chat.py` and the committed result JSON | PR #39; commits f5b4255, eab64a0, 046fcac, d16ae21 and ad416e4 (review fixes) |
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

**Why it did not work:** Collecting product images, names and links from Musinsa search results would have meant crawling the shopping site, which the team ruled out on 10/28 (product data only with acceptable terms, no Musinsa crawling). A search link reaches the same products without the app reading or storing any shopping-site data.


### f) Manual fixes and why

| What I did by hand | Why |
|---|---|
| Selected the search-link approach and specified the popup flow. | Defining the user interaction and external-shopping scope is important. |
| Ran local test and coverage commands and reported the Gradle daemon error. | Checked actual execution results and clarified whether the generated reports were usable. |


### Takeaways for Iteration 4
- Define evaluation cases and thresholds before running the model.

---

## PM, HE preparation and deployment (PR #47, #51, #58, #60) — Dongkun Moon

| | |
|---|---|
| **Scope** | Iteration 3 plan and schedule; HE dummy wardrobe and device check; recommendation variety; production diagnosis; UAT plan, HE summary and demo README |
| **Tool / model** | Claude Code (Anthropic), with access to the repository, the terminal and the connected Galaxy S22 over adb |
| **Period** | 2026-10-28 ~ 2026-11-05 |
| **Merged work** | [PR #47](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/47), [PR #51](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/51), [PR #58](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/58), [PR #60](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/60), released through #55, #59 and #61 |

### a) Where AI was used

| Area | Files | Evidence |
|---|---|---|
| HE dummy wardrobe, given once per account and removed after HE | `apps/wardrobe/dummy_wardrobe.py`, `infra/apps/config.yaml` | PR #51 (9d23a00), PR #60 (c085b63) |
| CI race, debug launcher icon, committed coverage files, dislike moving to the next outfit | `frontend/`, `backend/` | PR #47 (1e91831), dd9f4a3 |
| Different outfits on each refresh | `recommendation/search.py`, `apps/outfits/views.py` and two tests | PR #58 (2cf56cd) |
| Diagnosing chat and garment-analysis failures on the school server | A diagnostic script that prints only the key's length and hash prefix and the HTTP status of two OpenRouter calls | Server key was missing; after the fix both calls returned 200 |
| HE run-through on the phone, UAT plan, HE summary, demo README | Wiki Testing Documentation §4 and §6; `iteration-3-demo` README | Wiki commit d9b4f4b; 5d29d58 |

**Deliberately not done by AI**
- Choosing the dummy images: K-Fashion photos were ruled out because of the AI Hub licence, so we used our own AI-generated set.
- Server access: I ran every SSH and kubectl command myself. The AI never received or stored the private keys or the API key.
- Choosing the five UAT stories and the 80 % pass threshold.

### b) Prompt history

| Date | Stage | Prompt |
|---|---|---|
| 11-03 | HE prep | "전신 사진 분석할 때에도 더미 파일이 이미 있어야 하지 않아? 모든 로그인 계정에 이 더미 파일도 있다는 것 확실해?" |
| 11-04 | Variety | "기기당 랜덤성이 조금은 있는 거지?" → "랜덤성 추가" |
| 11-04 | Diagnosis | "왜 이렇게 대화로 수정하기에서 뭐만 하면 요청을 해석하지 못 해서 다시 시도하라고 해? … openrouter 키로 연결된 것 맞지?" |
| 11-05 | Docs | "Tell me what's left over and what my part is left. Proceed what I should do for my part" |

### c) What AI did well

| Case | Evidence | Effect |
|---|---|---|
| Reproduced the production chat and vision errors locally with the same code and model | 36/36 local chat requests and the worn-photo call succeeded | Showed the code was fine and the server key was the cause, before anyone changed code |
| Measured the variety change before merging | 40 simulated requests: 9 different first outfits, mean score −0.18 / 100 | The change was merged with evidence that quality barely dropped |

### d) Hallucinations and errors

| What the AI asserted | Why it was wrong | How it was caught | Cost |
|---|---|---|---|
| A new random seed per request would vary the outfits | With 15 garments per slot the exploration pool is empty, so the seed changed nothing | The simulation showed the same first outfit every time | One more change (random pick order) |
| Its new test was placed correctly | It was inserted inside an existing test, splitting it | Reading the diff before committing | Moved the asserts back |
| A phone screenshot saved to `/sdcard` was harmless | It appeared in the gallery and the photo picker selected it during the HE test | The screenshot showed our own capture selected | Unselected it; later screenshots used `/data/local/tmp` |

### e) Prompt revisions

| | Prompt | Result |
|---|---|---|
| **Before** | "그냥 너가 좀 해줘 제발" (asking the AI to log in to the server with the team keys) | The AI declined to handle the private keys and passwords |
| **After** | "지금 기환이랑 할 테니까, 뭘 돌려야 하는지 다시 알려줘" | A script I ran myself: it checked the key file, ran the diagnosis inside the pod and changed the secret only after I typed Y |

**Why it did not work:** the first prompt asked the AI to act with credentials it should not hold. Asking for the commands kept the keys with us and still fixed the server.

### f) Manual fixes and why

| What I did by hand | Why |
|---|---|
| Put the OpenRouter key into the server secret and restarted the backend | Secrets and server access stay with the team |
| Tested the HE APK on the phone as an evaluator would | To see what evaluators see, beyond the unit tests |

### Takeaways for Iteration 4
- List the server secrets in the deployment document, so that a missing key is found before a demo.
- Check that a fix actually changes the behaviour with a quick simulation or test before merging it.

