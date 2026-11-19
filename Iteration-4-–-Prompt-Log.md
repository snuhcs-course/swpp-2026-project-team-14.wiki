# Iteration 4 – Prompt Log

Selected prompt log for the [[AI Collaboration Report – Iteration 4]] (2026-11-07 ~ 2026-11-20). Dates and times are KST.

- Outcomes are retrospective summaries. A cited commit can include corrections made in subsequent turns.
- Omitted: one-word confirmations, routine commit/push commands, account/credential values, personal file paths and general concept questions.

---

## Ki Hwan Kim — Claude Code (Claude Opus 5.5), PR #76

### PR #76 · Wardrobe gap analysis (issue #75)

| ID | Date | Prompt | Outcome |
|---|---|---|---|
| G01 | 11-12 | "옷장을 전체적으로 분석해서 사용자에게 내놓는 알고리즘이 필요한데, 어떻게 할까?" | Proposed an exact optimisation on a bipartite compatibility graph (coverage gain, greedy selection); not adopted (see G02). |
| G02 | 11-12 | "수학적 최적화 문제로 바꾸지 말고, 현재 가지고 있는 옷과 어울리는 속성들을 투표 형식으로 결정하는 단순한 문제로 바꿔서 알고리즘 다시 제시하고 기능의 목적에 맞는지 검토해줘" | Vote-based method: each garment votes for the category–colour pairs it matches; items with at least two votes that I do not own, up to three, with the vote count as the reason. |
| G03 | 11-12 | "이 구현은 어떤 방식으로 구현 가능하며, 기존의 함수들을 어떻게 활용하는 방식이야?" | Mapped the method onto the masked-model prediction, `similar()` and the search URL of PR #36; only one helper extraction in `external.py`. |
| G04 | 11-12 | "옷장 탭 우측 위에 옷장 분석 버튼을 추가하고, 누르면 팝업에서 분석 중 상태를 보여 준 뒤 같은 팝업에 결과를 띄우고 싶어. 분석 결과는 어떻게 구성하는 게 좋을까?" | Popup layout: summary, up to three cards with the reason, owned-garment thumbnails and a Musinsa link; states for nothing to buy, too few garments and errors. |
| G05 | 11-12 | "지금까지 합의한 명세와 테스트를 모두 구현하고, 구현 후 실행해야 할 테스트, 커버리지 명령과 변경사항을 정리해줘." | Implemented the backend, Android and five test files; backend tests and coverage passed (`gaps.py` 100 %); [e7af30a](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/e7af30a), [4f7e3b3](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/4f7e3b3), [ea33a40](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/ea33a40). |
| G06 | 11-12 | "Issue와 PR 본문을 기존 양식에 맞춰 영어로 작성해줘." | Wrote the issue #75 and PR #76 bodies in the team format. |
| G07 | 11-12 | "Requirements, Design, Testing 문서에 이번 기능을 최소한으로 반영하고, 넣은 수치가 실제로 실행한 값인지 확인해줘." | Updated the three pages; corrected the gap-logic test count to 21 and replaced unverified environment details with my own run. |

---

## Juhyeon Choi — Codex (GPT-6.1), PR #82

### PR #82 · App UI and core-flow usability (issue #81)

Requests in this section are edited for brevity and clarity; dates refer to the original conversations. The CI-log entry is labeled as a supplied input.

| ID | Date | Prompt / input (edited for clarity) | Outcome |
|---|---|---|---|
| UX01 | 11-18 | 서비스의 주요 화면과 흐름을 점검하고, 먼저 개선할 UX 문제를 정리해줘. 이번에는 코드 수정 없이 진단만 해줘. | Outlined the first UX problems and implementation priorities. |
| UX02 | 11-18 | 정리한 개선안을 구현해줘. 기존 기능과 계정별 데이터 처리는 유지하고, 관련 테스트와 빌드·화면 확인까지 진행해줘. | Preserved tab edits and photo inputs, separated cancellation from errors, and revised fitting notification behavior. [69011f7](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/69011f7). |
| UX03 | 11-15 | 옷장 화면을 design.md의 디자인 기준에 맞춰 수정해줘. | Redesigned the wardrobe photo grid, filters and loading/empty/error states. [ac082f9](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/ac082f9). |
| UX04 | 11-15 | 같은 디자인 기준을 다른 화면에도 적용해줘. 앱 전체의 색상과 글꼴을 통일해줘. | Applied the shared monochrome palette, typography and controls across the app. [5097909](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/5097909). |
| UX05 | 11-16 | 대화 수정 조건을 더 알아보기 쉽게 정리해줘. 조건 선택과 전송을 구분하고, 결과에서는 어떤 옷이 바뀌었는지 보여줘. | Reorganized conditions and submission, and clarified changed/unchanged results. [69011f7](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/69011f7), [fba8649](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/fba8649). |
| UX06 | 11-16 | 아우터가 없는 코디에 아우터를 추가해 달라고 하면 잠금 해제 안내가 나와. 기존 옷은 유지한 채 아우터를 추가할 수 있도록 수정해줘. | Added explicit outerwear-slot constraints while preserving current garments and their locks. [47225b1](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/47225b1). |
| UX07 | 11-18 | 별점은 develop에 적용된 기존 보정 범위를 그대로 사용해줘. | Retained develop’s existing star calibration during merge review; no additional display rescaling was adopted. |
| UX08 | 11-18 | 코디북은 슬라이드와 목록 중 원하는 방식으로 볼 수 있게 해줘. | Added slide/list views, retained the selected outfit, and exposed existing fitting states. [f50b712](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/f50b712). |
| UX09 | 11-19 | 마이프로필 탭 이름을 MY로 바꿔줘. 처음에는 정보를 요약해서 보여주고, 수정은 별도 화면에서 하게 해줘. | Renamed the tab MY and separated its overview from explicit fit/mood editing. [dbb89d0](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/dbb89d0). |
| UX10 | 11-19 | 옷만 있는 사진에서도 의류를 인식할 수 있게 해줘. 두 명 이상이 나온 사진은 지금처럼 제외해줘. | Allowed zero or one person in candidate validation and discarded wearer observations for zero-person photos. [96eff0b](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/96eff0b). |
| UX11 | 11-19 | 탭마다 제목과 설명의 위치를 맞추고, 둘 사이 간격도 통일해줘. | Introduced shared page headers across tabs and child screens. [49bb538](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/49bb538). |
| UX12 | 11-19 | 하위 페이지 제목은 메인 화면보다 조금 작게 해줘. 뒤로가기 화살표의 왼쪽 여백도 줄여줘. | Distinguished 26sp tab titles from 20sp child titles and reduced the back-arrow inset. [49bb538](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/49bb538). |
| UX13 | 11-19 | 대화 화면의 옷 카드 여백을 줄여줘. 수정 기록과 저장 버튼은 헤더 오른쪽으로 다시 옮겨줘. | Reduced garment-card spacing and placed revision history and save controls in the chat header. [fba8649](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/fba8649). |
| UX14 | 11-19 | 문서용 스크린샷은 정리하되, 앱에서 사용하는 이미지는 유지해줘. | Removed documentation screenshots while retaining the capture-guide image used by the app. [f09169f](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/f09169f). |
| UX15 | 11-19 | [CI 피팅 테스트 실패 로그 전달] | Updated three fitting-test selectors from 닫기 text to the 뒤로 content description; the 39-case fitting rerun passed. [e4e4674](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/e4e4674). |

---

## Dongkun Moon — Claude Code (Claude Opus 5.5), PR #72, #74, #80

The 28 entries below cover the HE triage and fixes (P8), days and places in chat (P9), the recommendation evaluation, the reviews of teammates' PRs and the UAT build. Claude Code worked in the local repository: it could read and edit files, run tests and scripts, build the app, and drive the emulator and my phone over USB. It drafted every PR, review, message and wiki change, and I read each one before it was posted.

### UAT sheet and HE triage (11-09 – 11-10)

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| D01 | 11-09 16:27 | "Context: the course's acceptance-testing slides and our UAT sheet template. Task: fill in the sheet from the app's current user flow." | The UAT sheet filled in from the current user flow |
| D02 | 11-10 11:07 | "Context: my Iteration 4 tasks are P8 (HE feedback) and P9 (chat for places, dates and trips), plus two lower-priority items: shorter waits as API calls grow, and a calendar link (test only). Task: list all the HE feedback so we can decide what to work on today." | 29 items from the evaluator sheets, the team's notes and the TA's requests |
| D03 | 11-10 11:24 | "No laundry mode and no shortcuts. Guidance, capture hints, the login order, grouped chat buttons and the tutorial go to the UI owner. A chat request I regret should be undoable. Check whether the phone calendar can be connected without social login first. Task: make a clean sheet that separates my items, the UI owner's items and the dropped ones." | The HE feedback sheet with owner and handling for each item |
| D04 | 11-10 13:11 | "Remove severity and priority, and put the owner after the source. Also take on worn photos from the camera, the extra confirmation before generation, the matching result screen, style words that do not match their photos, the delete icon and bottom buttons pushed off screen; drop the empty-wardrobe item. Then plan the fixes and carry them out." | Sheet updated; the first round of PR #72 (delete icon, matching items, worn photos, labels, chat cancel) |
| D05 | 11-10 13:50 | "Research the calendar first." | Android's calendar provider reads the Google and Samsung calendars with one permission and no sign-in |
| D06 | 11-10 15:16 | "Check the failed CI, and start P9." | A flaky fitting test found; P9 built: rule-based day, place and occasion parsing and that day's forecast ([PR #74](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/74)) |
| D07 | 11-10 21:30 | "Check the CI of all my PRs." | Two more flaky tests found; all three fixed ([74c95fd](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/74c95fd), [f5af01f](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/f5af01f), [802f0b3](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/802f0b3)) |

### 홈, chat and the score (11-11 – 11-12)

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| D08 | 11-11 00:49 | "Put the dummy wardrobe we used before into my test account, on this laptop only." | 45 AI-generated garments in the local account and their photos in the emulator gallery |
| D09 | 11-11 01:14 | "Show only outfit-related events. Remove the top refresh button and show the three outfits at once, swiped horizontally; refresh replaces all three, and a small wardrobe shows one. Make the request cancel clearer, make 코디북에 저장 in chat a toggle, scroll the wardrobe and 코디북 to new items, drop the same-weekday repeat, find and fix the server latency, take special care with design and interactions, and add the calendar connection to My Profile." | [198aab7](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/198aab7), [dd92074](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/dd92074), [9a11a54](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/9a11a54), [b50cbf5](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/b50cbf5), [0ca86e3](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/0ca86e3) |
| D10 | 11-11 16:49 | "My phone is connected. Install the current build and the dummy data." | The old app had a different signature; reinstalled after I agreed |
| D11 | 11-11 18:30 | "The scores come out low, 64 to 68. What should we do?" | Measured the components: compatibility is a percentile against real outfits, so an ordinary outfit already scores 0.5 |
| D12 | 11-11 20:36 | "Context: the score stays the same when I swipe, and it feels low. Task: show it as stars and raise it, not by adding a constant, in a way that outliers do not affect. Put the chat cancel quietly next to 좋아요 and 별로예요, and confirm before cancelling." | Quantile-knot calibration on 3,000 outfits ([27af977](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/27af977)), stars per card ([4584337](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/4584337)), cancel with a confirmation ([9447dee](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/9447dee)) |
| D13 | 11-12 02:10 | "Update the wiki." | Design §5.4 describes the calibration (wiki c15f954) |
| D14 | 11-12 02:20 | "Most of what we recommend should read 4.5 or 5 stars. Is there a way?" | Knots moved to 70, 85, 90, 95, 98; it then proposed also dropping equal components |
| D15 | 11-12 02:27 | "Isn't this just a dummy-dataset problem? If so, don't worry about it." | All dummy garments were labelled 노멀; no scoring change ([134334a](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/134334a)) |
| D16 | 11-12 02:38 | "Write a KakaoTalk message asking the team to review, with what changed." | Message sent by me |

### Remaining HE items and reviews (11-12)

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| D17 | 11-12 15:25 | "What is left for this iteration?" | A list from the HE sheet and the meeting logs |
| D18 | 11-12 15:27 | "Go ahead with those, and review Kihwan's open PR." | Recommendation without a body profile, error messages and the home region ([67f13ec](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/67f13ec), [165eb25](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/165eb25), [3612897](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/3612897)); a draft review of PR #76 |
| D19 | 11-12 16:04 | "Doesn't #76 target develop?" | It did; the base had changed after the first check |
| D20 | 11-12 16:05 | "Then review it again." | Two points dropped (base branch, unnamed garments); two suggestions kept |
| D21 | 11-12 16:21 | "Review #78 too." | Found that `tokens.json` gets Django's import message in front of the JSON; reproduced locally |
| D22 | 11-12 16:44 | "Post the #76 and #78 reviews in English, with the points from my messages." | Two review comments posted |
| D23 | 11-12 16:54 | "Check #72's CI and merge it if it is fine. Resolve #74, and merge it when CI passes." | #72 merged ([221bb4b](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/221bb4b)); #74's conflict kept both weather changes; #74 merged ([be497c2](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/be497c2)) |

### Evaluation, documents and UAT (11-12 – 11-19)

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| D24 | 11-12 17:06 | "Without overlapping the open PRs, tell me what is left and do it." | Requirements, Design §5.12 and Testing for PR #72 and #74 (wiki d9d7f1a) |
| D25 | 11-12 17:15 | "Run the recommendation model evaluation and update the whole wiki." | Rubric and cases committed first ([9cbd9a8](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/9cbd9a8)); rules 95.0 %, bad outfits 95.0 % ([6b13f0d](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/6b13f0d), [PR #80](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/80)); Testing §3.9, NFR-O13/O14 (wiki d571ba3) |
| D26 | 11-12 17:33 | "Fill in my two schedule rows, with links on the final commit IDs, ready to paste." | P8 and P9 rows with the merge commits |
| D27 | 11-16 15:38 | "Run everything on GitHub on my emulator, connected to the school server. We are doing UAT." | The develop app built against the server; it pointed out that the server still runs the 11/09 backend, and I chose the develop app |
| D28 | 11-19 23:06 | "Fill in the remaining wiki parts and my AI report the way we did before." | This report section and prompt log |
