# AI Collaboration Report – Iteration 4

## Document Revision History

| Version | Date | Author | Changes |
|---|---|---|---|
| 0.1 | 2026-11-12 | Ki Hwan Kim | Added the wardrobe gap analysis section (PR #76): where AI was used, results, errors, the prompt revision and manual decisions. |
| 0.2 | 2026-11-19 | Juhyeon Choi | Added the PR #82 collaboration record: AI-assisted UI/UX implementation, requests edited for clarity, human decisions, screen-review corrections and fitting-test recovery, with recorded validation limits. |
| 0.3 | 2026-11-19 | Dongkun Moon | Added the HE feedback, chat context and recommendation evaluation section (PR #72, #74, #80) in the same layout: summary table with the prompt log entries D01–D28, items a)–f) and the takeaways. |

---

## Wardrobe gap analysis (issue #75, PR #76) — Ki Hwan Kim

| | |
|---|---|
| **Scope** | 옷장 분석: recommending garment types missing from the whole wardrobe, with Musinsa search links; tests and wiki updates |
| **Tool / model** | Claude Code (Anthropic, Claude Opus 5.5) |
| **Period** | 2026-11-12 |
| **Merged work** | [PR #76](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/76) (commits [e7af30a](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/e7af30a), [4f7e3b3](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/4f7e3b3), [ea33a40](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/ea33a40) and [fd62f45](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/fd62f45) (review fixes)), merged into `develop` |
| **Full prompt log** | [[Iteration 4 – Prompt Log]] |

### a) Where AI was used

I used Claude Code to inspect the existing matching code, design the analysis, implement the backend and Android parts with tests, and draft the PR body and wiki updates.

| Area | Files | Evidence |
|---|---|---|
| Analysis design | — | Proposed a coverage-gain design first, then implemented the vote-based method I chose |
| Gap analysis API | `backend/recommendation/gaps.py`, `apps/outfits/views.py`, `apps/outfits/urls.py` and `docs/recommendation/api.md` | PR #76; commit 4f7e3b3 |
| Shared search keyword builder | `backend/recommendation/external.py` | PR #76; commit e7af30a |
| Android button and popup | `WardrobeScreen.kt`, `WardrobeAnalysisDialog.kt`, `WardrobeViewModel.kt` and `OutfitRepository.kt` | PR #76; commit ea33a40 |
| Tests | `test_gaps.py`, `test_wardrobe_gaps.py`, `WardrobeGapsRepositoryTest.kt`, `WardrobeViewModelAnalysisTest.kt` and `WardrobeAnalysisDialogTest.kt` | 21, 8, 5, 10 and 7 tests |
| Documentation | Issue and PR body; Requirements, Design and Testing Documentation | PR #76; wiki commit 2e69c64 |

**Deliberately not done by AI**
- I decided the user flow: a 옷장 분석 button at the top right of 옷장, and one popup that shows the loading state and then the result.
- I chose a simple vote-based method instead of an exact optimisation, since a plausible and explainable result is enough for the user.

### b) Prompt history

Representative prompts, as recorded in the [[Iteration 4 – Prompt Log]].

### c) What AI did well

| Case | Evidence | Effect |
|---|---|---|
| Combined existing functions into a new feature. | `gaps.py` reuses the masked-model prediction, `similar()` and the search URL of PR #36 | Added wardrobe gap analysis without a new model or changes to existing behaviour; `test_external.py` passed unchanged. |
| Wrote the test cases and set up the test environment. | Five test files, one per layer; a Python 3.12 environment with the Backend CI commands | 51 new tests; `recommendation/gaps.py` 100 %. |

### d) Hallucinations and errors

| What the AI asserted | Why it was wrong | How it was caught | Cost |
|---|---|---|---|
| Asked for a whole-wardrobe analysis, it turned the feature into an exact optimisation problem on a bipartite top–bottom compatibility graph (coverage gain with greedy selection). | The feature only needs a plausible, explainable suggestion; exact optimisation added complexity the user would not see. | I checked the proposal against the purpose of the feature and asked for a simpler method (e). | One design round |

### e) Prompt revisions

**1. Scope of the wardrobe analysis**

| | Prompt | Result |
|---|---|---|
| **Before** | "옷장을 전체적으로 분석해서 사용자에게 내놓는 알고리즘이 필요한데, 어떻게 할까?" | An exact optimisation on a bipartite compatibility graph, with a coverage-gain score and greedy selection. |
| **After** | "수학적 최적화 문제로 바꾸지 말고, 현재 가지고 있는 옷과 어울리는 속성들을 투표 형식으로 결정하는 단순한 문제로 바꿔서 알고리즘 다시 제시하고 기능의 목적에 맞는지 검토해줘" | Garments vote for the items they lack; items with at least two votes that I do not own, up to three, with the vote count as the reason. |

**Why it did not work:** The first prompt asked for an algorithm without stating the goal or its limits, so the answer aimed at precision. The feature needed a short, explainable result in one popup.

### f) Manual fixes and why

| What I did by hand | Why |
|---|---|
| Decided the popup flow and the vote-based scope. | The interaction and the level of precision are product decisions. |
| Ran the Android unit and device tests and re-ran the backend tests and coverage on my machine. | The AI environment could not build Android, and the wiki needed numbers I had measured. |

### Takeaways for Iteration 5
- State the goal and the expected level of precision in the first prompt, not only the task.
- Ask the AI to check a design against the purpose of the feature before implementing it.

---

## UI and core-flow usability (issue #81, PR #82) — Juhyeon Choi

| | |
|---|---|
| **Scope** | Shared Android UI, edit drafts, garment registration, chat refinement, Codi Book and MY |
| **Tool / model** | Codex (OpenAI), GPT-6.1 |
| **Period** | 2026-11-15 ~ 2026-11-19 (KST) |
| **Work** | [PR #82](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/82), implementation and validation through `e4e4674` |
| **Related prompt log** | [[Iteration 4 – Prompt Log]] |

### a) Where AI was used

I used Codex to inspect the existing app, identify UX problems, implement the selected changes, and run builds and regression checks. I reviewed intermediate screens and provided the interaction decisions and corrections.

| Area | AI-assisted work | Evidence |
|---|---|---|
| Shared UI | Applied the monochrome theme and common page headers and outfit components. | [5097909](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/5097909), [49bb538](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/49bb538) |
| Input and navigation | Preserved edits across tabs and photo inputs through cancellation and capture-guide navigation. | [69011f7](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/69011f7) |
| Garment flows | Separated details, editing and matching; simplified estimate displays; supported photos containing garments without a wearer. | [040d167](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/040d167), [96eff0b](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/96eff0b) |
| Chat | Improved conditions and controls, preserved clarification context, and supported explicit outerwear additions. | [47225b1](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/47225b1), [fba8649](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/fba8649) |
| Codi Book, onboarding and MY | Added slide/list browsing, prevented unnecessary onboarding, and separated the MY overview from editing. | [f50b712](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/f50b712), [8140c7c](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/8140c7c), [dbb89d0](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/dbb89d0) |
| Verification | Updated regression tests and corrected fitting-test selectors after the shared-header change. | [e4e4674](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/e4e4674), `docs/login/VALIDATION.md` |

### b) Prompt history

The following requests were edited for brevity and clarity from the implementation conversations.

| Task | Request |
|---|---|
| UX diagnosis | 서비스의 주요 화면과 흐름을 점검하고, 먼저 개선할 UX 문제를 정리해줘. 이번에는 코드 수정 없이 진단만 해줘. |
| Implementation | 정리한 개선안을 구현해줘. 기존 기능과 계정별 데이터 처리는 유지하고, 관련 테스트와 빌드·화면 확인까지 진행해줘. |
| Wardrobe design | 옷장 화면을 design.md의 디자인 기준에 맞춰 수정해줘. |
| Shared theme | 같은 디자인 기준을 다른 화면에도 적용해줘. 앱 전체의 색상과 글꼴을 통일해줘. |
| Common headers | 탭마다 제목과 설명의 위치를 맞추고, 둘 사이 간격도 통일해줘. |
| Child-page headers | 하위 페이지 제목은 메인 화면보다 조금 작게 해줘. 뒤로가기 화살표의 왼쪽 여백도 줄여줘. |
| Photo registration | 옷만 있는 사진에서도 의류를 인식할 수 있게 해줘. 두 명 이상이 나온 사진은 지금처럼 제외해줘. |

### c) Results of AI-assisted work

Codex helped carry changes through the affected screens, state holders and tests. Preserving edits required changes to the account/tab state boundary, while fixing outerwear additions required changes to both chat interpretation and search constraints. Shared components also made later layout corrections easier to apply consistently.

The final validation record reports:

| Check | Recorded result |
|---|---|
| Android JVM tests | 375 passed |
| Django tests | 241 passed |
| Recommendation pytest cases | 195 passed |
| Targeted Android UI cases | 56 distinct cases passed across the recorded runs |
| Android build and lint | Builds passed; 0 lint errors, 39 warnings and 1 hint |

These totals include existing regression tests. They are not counts of newly written tests. A later fitting-selector correction also passed a separate 39-case fitting rerun.

Evidence: [validation record](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/e4e4674bb41ee2c2498a2bbce50c9fc664b5b946/docs/login/VALIDATION.md#L230) and [fitting device CI](https://github.com/snuhcs-course/swpp-2026-project-team-14/actions/runs/44382526784/job/135078356241).

Backend checks used isolated data and mocked external responses. Live photo-recognition accuracy, paid generation, body-analysis execution, physical-device AR and full TalkBack behavior were outside the recorded validation.

### d) Issues found during review and CI

| Issue | Correction | Additional work |
|---|---|---|
| Opening chat photos could remove input focus and display duplicate previews. | After I reported the behavior, Codex changed the photos to expand inline while preserving input focus and limiting their height. | Another layout revision and focused UI checks. |
| Fitting tests still searched for `닫기` after the shared header changed to a back arrow. | I supplied the CI failure output. Codex updated three selectors to use the `뒤로` content description. | A 39-case fitting rerun and coverage report generation. |

### e) Prompt revisions

**1. From wardrobe styling to a shared app theme**

| | Request, edited for clarity | Result |
|---|---|---|
| Before | 옷장 화면을 design.md의 디자인 기준에 맞춰 수정해줘. | The initial redesign targeted the wardrobe. |
| After | 같은 디자인 기준을 다른 화면에도 적용해줘. 앱 전체의 색상과 글꼴을 통일해줘. | The shared theme was applied across authentication, onboarding and service screens. |

The follow-up made the app-wide scope explicit.

**2. Defining the hierarchy of child pages**

| | Request, edited for clarity | Result |
|---|---|---|
| Before | 탭마다 제목과 설명의 위치를 맞추고, 둘 사이 간격도 통일해줘. | Established a common header layout. |
| After | 하위 페이지 제목은 메인 화면보다 조금 작게 해줘. 뒤로가기 화살표의 왼쪽 여백도 줄여줘. | Distinguished 26sp tab titles from 20sp child titles and reduced the back-arrow inset. |

The second request specified how child pages should differ while keeping the overall layout consistent.

### f) Decisions and checks I owned

My manual work was screen review, product decisions and reporting failures. Codex applied the code changes and ran the recorded checks.

- I chose the visual direction and reviewed the actual screens for hierarchy, spacing and recognizable controls.
- I requested slide/list browsing for Codi Book and separated the MY summary from editing.
- I specified that standalone garment photos should work while photos containing multiple people remain rejected.
- During merge review, I chose to retain develop’s existing star calibration.
- I refined the child-page titles and the placement of chat save/history controls.
- I supplied the failing CI output and requested corrections.
- I asked to remove documentation screenshots while preserving images used by the app.

### Takeaways for Iteration 5

- Specify hierarchy and interaction states, then review the actual screen.
- Recheck dependent UI tests when shared navigation or labels change.
- Distinguish regression-test totals from new tests and live-model validation.

---

## HE feedback, chat context and the recommendation evaluation (PR #72, #74, #80) — Dongkun Moon

| | |
|---|---|
| **Scope** | P8 HE feedback (홈 carousel and star ratings, chat cancel and save toggle, phone calendar, home weather region, recommending without a body profile, error messages, latency) · P9 days and places in chat · the recommendation-engine evaluation of Testing Documentation §3.9 · reviews of PR #76 and #78 · UAT build |
| **Tool / model** | Claude Code (Anthropic), Claude Opus 5.5, used as a coding agent in the local repository, on the emulator and on my phone over USB |
| **Period** | 2026-11-09 ~ 2026-11-19 |
| **Merged work** | [PR #72](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/72) ([221bb4b](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/221bb4b)), [PR #74](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/74) ([be497c2](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/be497c2)), [PR #80](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/80) ([2c66f82](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/2c66f82)), merged into `develop` |
| **Full prompt log** | [[Iteration 4 – Prompt Log]] (entries D01–D28) |

### a) Where AI was used

| Area | Files | Evidence |
|---|---|---|
| HE triage: 29 items sorted into mine, the UI owner's and dropped, with how each is handled | HE feedback sheet (`docs/course/`, not in git) | Prompt Log D02–D04 |
| 홈: three outfits swiped side by side, a star rating per card, 새로 추천 replaces the set | `HomeScreen.kt`, `HomeViewModel.kt`, `StarRating.kt` | [dd92074](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/dd92074), [4584337](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/4584337) |
| Shown score calibrated on 3,000 recommended outfits (quantile knots, ranking unchanged) | `recommendation/search.py` | [27af977](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/27af977), [134334a](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/134334a) |
| Chat: subtle request cancel with a confirmation, save as a toggle | `ChatScreen.kt`, `ChatViewModel.kt` | [9a11a54](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/9a11a54), [9447dee](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/9447dee) |
| Phone calendar without sign-in; only outfit-related events on 홈 | `DeviceCalendar.kt`, `ConnectionsSection.kt` | [198aab7](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/198aab7) |
| Latency: weather cache and 8 gunicorn threads | `recommendation/weather.py`, `backend/Dockerfile` | [0ca86e3](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/0ca86e3) |
| Recommending without a body profile, error messages, home region | `profile.py`, `body.py`, `ErrorMessages.kt`, `HomeRegion.kt` | [67f13ec](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/67f13ec), [165eb25](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/165eb25), [3612897](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/3612897) |
| P9: day, place and occasion from chat text; that day's forecast at that place | `recommendation/trip.py`, `weather.py`, `apps/outfits/chat.py` | [PR #74](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/74) |
| Recommendation evaluation: rubric and cases committed before the run, runner, results | `backend/eval/recommendation/` | [9cbd9a8](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/9cbd9a8), [6b13f0d](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/6b13f0d) |
| Three flaky CI tests (two fitting tests, one auth order) | `FittingFlowTest.kt`, `PhotoFittingTest.kt`, `AuthRepository.kt` | [74c95fd](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/74c95fd), [f5af01f](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/f5af01f), [802f0b3](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/802f0b3) |
| Reviews of PR #76 and #78, team messages, schedule rows | GitHub, KakaoTalk drafts | Prompt Log D18–D22, D26 |
| Documents: Requirements O1-8–O1-12, O2-5–O2-7, NFR-O13/O14; Design §5.4 and §5.12; Testing §2.2 and §3.9 | wiki | wiki c15f954, 27ef2a8, d9d7f1a, d571ba3 |

**Deliberately not done by AI**
- **Product decisions:** which HE items are mine; three outfits swiped instead of a counter; stars instead of a number; no flat offset on the score; the cancel next to the rating, with a confirmation; dropping the same-weekday repeat; the calendar only without social login.
- **Accounts and servers:** I logged in to the app myself; the agent never typed a password on the school server or handled the server keys.
- **Publishing and merging:** I read every review, PR and message before it was posted, and I chose to merge #72 before a teammate review.

### b) Prompt history

Representative prompts, as recorded in the [[Iteration 4 – Prompt Log]]:

| Date | Stage | Prompt |
|---|---|---|
| 11-10 | HE triage (D02) | "Context: my Iteration 4 tasks are P8 (HE feedback) and P9 (chat for places, dates and trips). Task: list all the HE feedback so we can decide what to work on today." |
| 11-11 | 홈 and chat (D09) | "Show only outfit-related events. Remove the top refresh button and show the three outfits at once, swiped horizontally; refresh replaces all three, and a small wardrobe shows one. Also find and fix the server latency, and take special care with design and interactions." |
| 11-11 | Score (D12) | "Context: the score stays the same when I swipe, and it feels low. Task: show it as stars and raise it, not by adding a constant, in a way that outliers do not affect." |
| 11-12 | Review (D21) | "Review #78 too." |
| 11-12 | Evaluation (D25) | "Run the recommendation model evaluation and update the whole wiki." |

### c) What AI did well

| Case | Evidence | Effect |
|---|---|---|
| **Measured before fixing the latency.** It timed every home call and found Open-Meteo taking about 1.4 s per load, and only 2 gunicorn threads behind the HE "server not responding". | [0ca86e3](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/0ca86e3) | Weather from the cache in about 20 ms; light requests no longer wait behind AI calls |
| **Raised the score without distorting it.** It took the quantiles of 3,000 recommended outfits as knots, so the map is monotone and extreme outfits do not move it. | [27af977](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/27af977), Design §5.4 | Shown scores 65–73 → 82–98; the ranking did not change |
| **Reproduced a bug before reporting it.** In the #78 review it ran Django's shell locally and showed the extra stdout line that breaks `tokens.json`. | [PR #78 review](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/78) | The load test would otherwise not have started |
| **Committed the evaluation criteria before the run.** | [9cbd9a8](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/9cbd9a8) before [6b13f0d](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/6b13f0d) | The results can be checked against criteria fixed in advance |

### d) Hallucinations and errors

| What the AI asserted | Why it was wrong | How it was caught | Cost |
|---|---|---|---|
| Rule compliance was 99.7 %. | Its runner counted 17 outfits as disclosed exceptions without checking the rubric's condition that no suitable garment existed. | It checked the disclosed cases before committing (a jacket existed at 6 °C) | Runner fixed; the recorded result is 95.0 % |
| 58 of 60 outfits read 4.5 stars or more. | Its script did not send the account's preferences, unlike the app. | The emulator showed 4.5 / 4.0 / 4.0 | One more measurement; the gap came from the dummy wardrobe |
| PR #76 targeted `main`. | It had been changed to `develop` after the first check. | I asked (D19) | The point was removed before posting |
| In the first #76 review, one garment without a name would break the whole popup. | Saving a garment already requires a name of at least one character. | Re-reviewing the code when I asked (D20) | The point was dropped before posting |

### e) Prompt revisions

**Raising the stars**

| | Prompt | Result |
|---|---|---|
| **Before** (11-12, D14) | "Most of what we recommend should read 4.5 or 5 stars. Is there a way?" | After moving the knots, it proposed also dropping any score component that is equal for every outfit |
| **After** (11-12, D15) | "Isn't this just a dummy-dataset problem? If so, don't worry about it." | It checked: all 45 dummy garments were labelled 노멀, so the fit score was flat; no scoring change was made |

**Why it worked:** the first prompt asked for a target number, so the agent kept changing the scoring until the number moved. Asking where the low scores came from pointed to the test data instead of the engine.

### f) Manual fixes and why

I did not edit code by hand this iteration. My own work was in the decisions and the checks on devices:

| What I did or decided | Why |
|---|---|
| Decided the carousel, the stars, the cancel position and the save toggle after trying them on the emulator | Interaction quality is judged on the screen, not in the diff |
| Kept "last week's same weekday" out of scope | It needs a wear history the app does not record |
| Built the UAT app from `develop` against the school server, knowing the server still ran the 11/09 backend | The new screens were what testers should see; stars and chat dates would follow the old backend |
| Logged in to the UAT account myself | Credentials stay with me |

### Takeaways for Iteration 5

- **Measure with the request the app actually sends,** including the account's preferences, before trusting a number.
- **Test a new checker with a case it must fail** before using it for a recorded result.
- **Deploy the backend that matches the app build** before user testing, or list what will differ.
