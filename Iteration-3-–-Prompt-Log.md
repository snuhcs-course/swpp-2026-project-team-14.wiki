# Iteration 3 – Prompt Log

Selected prompt log for the [[AI Collaboration Report – Iteration 3]] (2026-10-27 ~ 2026-11-05). Dates and times are KST.

- Outcomes are retrospective summaries. A cited commit can include corrections made in subsequent turns.
- Omitted: one-word confirmations, routine commit/push commands, account/credential values, personal file paths and general concept questions.

---

## Ki Hwan Kim — Codex (OpenAI) and Claude Code (Anthropic), PR #36, #37, #39, #41

The entries below are grouped by pull request. The AI tools had repository and terminal access; I chose the external-shopping approach and the popup interaction, ran the tests and coverage locally, and reviewed every change before it was pushed.

### PR #36 · Matching-item recommendation and shopping search (issue #34)

| ID | Date | Prompt | Outcome |
|---|---|---|---|
| M01 | 10-30 | 옷장에서 옷 카드를 누르면 '옷 정보 수정하기'와 '이 옷과 어울리는 옷 보기'를 고르는 팝업을 띄워주세요. 어울리는 옷은 새 모델을 만들지 말고 기존 masked 모델로 상의면 하의, 하의·아우터면 상의의 카테고리·색상·핏을 예측하고, 내 옷장에 있는 어울리는 옷도 최대 3개 보여주세요. | Added the wardrobe-card action popup, `POST /api/outfits/match-external/` and `recommendation/external.py`, which reuses the masked model to predict the target slot's attributes and rank up to three owned garments; [772e7f7](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/772e7f7). |
| M02 | 10-30 | 모델이 어울리는 속성을 예측하면 무신사 검색 결과의 상위 상품 이미지·이름·링크를 가져오면 되지 않나요? | The proposed flow required automatic extraction of shopping results; not adopted (see M03). |
| M03 | 10-30 | 검색 URL만 바로가기 버튼으로 만들어서 사용자가 무신사로 이동하게 하면 되지 않나요? | Model-predicted colour, fit, pattern and category became a URL-encoded Musinsa search keyword, opened only by an explicit user action; [772e7f7](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/772e7f7). |
| M04 | 10-31 | ExternalRecommendationDialogTest가 컴파일되지 않습니다. `assertDoesNotExist` import에서 오류가 나는데 확인하고 고쳐주세요. | Removed the invalid `assertDoesNotExist` import from the generated dialog test; [f0a06c9](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/f0a06c9). |
| M05 | 11-01 | #34 PR 리뷰 코멘트를 반영해주세요. 누락되거나 모델 어휘에 없는 속성의 점수 처리, 신발 등 지원하지 않는 카테고리, 모델 로딩 실패 시 503 응답, 팝업을 닫거나 다시 요청했을 때 늦게 온 응답 처리를 확인해주세요. | Applied the review feedback on matching recommendations; [1584404](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/1584404). |

### PR #37 · Recommendation reasons and in-chat satisfaction rating (issue #35)

| ID | Date | Prompt | Outcome |
|---|---|---|---|
| S01 | 10-31 | 대화로 수정하기 결과에 대한 만족도를 측정하려고 합니다. 구현 전에 지표와 통과 기준부터 정해서 문서로 남겨주세요. 홈·코디북 피드백과는 분리하고, 최소 표본 수와 통과 기준(만족도 50%)을 포함해주세요. | Defined the satisfaction metric (likes / (likes + dislikes)), the 20-rating minimum and the 50% pass threshold before implementation; [d11e3e3](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/d11e3e3). |
| S02 | 10-31 | 채팅 결과 카드에 추천 이유와 함께 홈 코디처럼 좋아요/별로예요 버튼을 추가해주세요. 평가는 계정과 옷 조합별로 DB에 저장하고 취향 학습에도 반영해주세요. 같은 버튼을 다시 누르면 취소되게 하고, 기간과 참가자를 지정해서 만족도를 집계하는 명령도 만들어주세요. | Added feedback controls to the chat result card, account-owned chat outfit records, taste recalculation and the `chat_satisfaction` command; [11ac003](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/11ac003). |
| S03 | 10-31 | 채팅 만족도 기능의 테스트를 작성해주세요. 좋아요·별로예요·취소, 중복 요청 방지, 실패 시 이전 상태 유지, 집계 범위(기간·참가자)와 최소 표본·통과 기준 판정을 포함해주세요. | Added Django, repository and ViewModel tests for chat feedback; [079984a](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/079984a). |
| S04 | 11-01 | #35 PR 리뷰 코멘트를 반영해주세요. 같은 조합이 다시 나오면 저장된 평가를 먼저 불러온 뒤 버튼을 활성화하고, 평가한 코디를 코디북에 저장해도 한 번만 집계되게 하고, 취소하면 다른 피드백은 유지한 채 취향을 다시 계산해주세요. | Added saved-rating lookup before enabling the controls, single counting after save, and recalculation on cancel; [78fd2e6](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/78fd2e6). |

### PR #39 · AI module test: chat intent with thresholds (issue #38)

| ID | Date | Prompt | Outcome |
|---|---|---|---|
| E01 | 10-31 | 채팅 의도 해석(chat_intent.parse)을 AI 모듈 테스트로 평가하려고 합니다. 모델을 돌리기 전에 고정 케이스와 공용 옷장, 채점 기준과 통과 기준(통과율 80% 이상, 치명적 오류 0, 형식 오류 0)을 먼저 만들어서 커밋해주세요. | Committed 34 fixed cases, a 14-item wardrobe and the rubric (≥80%, 0 critical, 0 format errors) before any model run; [f5b4255](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/f5b4255). |
| E02 | 10-31 | 고정 케이스로 실제 의도 해석 모델을 호출하고, 케이스별 결과와 전체 판정을 JSON으로 저장하는 평가 스크립트를 만들어주세요. | Added `scripts/eval_chat.py`, which calls the real intent model and saves per-case results and a verdict; [eab64a0](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/eab64a0). |
| E03 | 10-31 | 평가를 처음 돌렸더니 Gemini API 오류로 중간에 멈췄습니다. 모델이 잘못된 JSON을 준 경우와 네트워크·서버 오류를 구분해서, 형식 오류는 실패 케이스로 세고 인프라 오류는 재시도하도록 고쳐주세요. | Classified invalid Gemini responses as format errors and retried infrastructure errors; [046fcac](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/046fcac). |
| E04 | 10-31 | 수정한 스크립트로 전체 34개 케이스를 처음부터 다시 실행하고, 결과 파일을 공식 결과로 커밋해주세요. 실패한 케이스가 있으면 원인도 정리해주세요. | Official run: 33/34 (97.06%), 0 critical and 0 format errors, PASS; [d16ae21](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/d16ae21). |
| E05 | 11-01 | #38 PR 리뷰 코멘트를 반영해주세요. 서비스와 평가 스크립트가 같은 provider·model 설정을 쓰도록 하고, 결과에 실제 사용한 provider·model·temperature를 기록하고, API 키 노출 없이 설정만 확인하는 옵션과 배포 설정과 다르면 모델 호출 전에 멈추는 옵션을 추가해주세요. | Shared `model_config()` between service and runner, recorded provider/model/temperature, added `--show-config` and expected-provider checks; [ad416e4](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/ad416e4). |

### PR #41 · ViewModel unit tests: Chat, Home (issue #40)

| ID | Date | Prompt | Outcome |
|---|---|---|---|
| T01 | 10-31 | Iteration 2 커버리지에서 ViewModel이 목표에 못 미쳤습니다. kotlinx-coroutines-test를 추가하고 ChatViewModel, HomeViewModel, CodiBookViewModel의 JVM 단위 테스트를 작성해주세요. 로딩·성공·실패·재시도·저장 상태 전이를 확인하고, 서버 응답은 MockWebServer로 대신해주세요. | Added `kotlinx-coroutines-test`, `RoutedServer`, and 20 Chat, 14 Home and 4 Codibook ViewModel tests; [cd2e281](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/cd2e281). |
| T02 | 10-31 | createDebugUnitTestCoverageReport를 실행했더니 Gradle daemon 오류가 났습니다. 생성된 커버리지 리포트를 그대로 써도 되는지 확인해주세요. | Clarified whether the generated coverage reports were usable after the local Gradle daemon error. |
| T03 | 11-01 | 문서에 HomeViewModel 97%, ChatViewModel 96%를 line coverage라고 적었는데 리포트 화면과 다른 것 같습니다. JaCoCo 리포트의 열과 XML 수치를 확인해서 맞게 고쳐주세요. | Corrected Home 97% / Chat 96% from line to instruction coverage after comparing the JaCoCo columns, XML counters and screenshots; class line coverage is 100%. |

---

## Dongkun Moon — Claude Code (Claude Opus 5.5), PM, HE preparation and deployment

The 30 entries below cover the Iteration 3 schedule and meetings, the HE preparation, the fixes found while testing as an evaluator, the server diagnosis and the end-of-iteration documents. Claude Code worked in the local repository: it could read and edit files, run tests and scripts, build the app, and drive my phone over USB. It drafted every issue, PR and wiki change, and I read each one before it was posted. I ran every command on the school server myself.

### Iteration 3 plan and schedule (10-27 – 10-29)

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| D01 | 10-27 17:15 | "Context: we are now in Iteration 3 and I am the PM; our schedule sheet is attached. Task: write the Iteration 3 schedule in the same format as the earlier iterations, and assign the work." | A first draft of the Iteration 3 rows with owners |
| D02 | 10-27 17:32 | "Check the course schedule, not our project schedule, and tell me whether HE should come at the start or the end of Iteration 3." | HE falls in the middle of Iteration 3, so the HE features had to be finished in its first half |
| D03 | 10-28 15:39 | "The schedule is too long and hard to read. Rewrite it in our usual format: first list what Iteration 3 needs, split it among the developers (everyone except the PM), make one P-number per task, and add back the PM's tasks from earlier iterations." | 20 rows: three feature groups with their AI tests and ViewModel tests, plus the PM rows (check-in, documents, demo branch, retrospective) |
| D04 | 10-28 15:58 | "P4 and P14 overlap. If one person sets up P4 and another builds P14, the second has to wait for the first." | Merged into one task with one owner |
| D05 | 10-28 16:08 | "Check the task type of every developer row. Why is virtual try-on 'Programming - other' and not features, integration or refactoring?" | Types corrected; virtual try-on became "Programming - features" |
| D06 | 10-28 21:37 | "Context: the team's definitions from today's meeting: try-off registers clothes from a photo of the user wearing them; try-on shows saved garments on a 3D mannequin with the user's proportions. Task: check whether the tasks still match these definitions." | P4 and P7 reworded to match; no task added or removed |
| D07 | 10-28 21:44 | "Do a final check of the exported schedule, including the formulas." | Owner columns, the U–X formulas, the Metrics formulas and the 5 charts were correct, with no error cells |
| D08 | 10-28 22:01 | "Context: notes from today's meeting. Task: write the Meeting Log entry. Say that I am the PM and that the meeting was the Iteration 3 kickoff, record only what the team discussed, put who does what in the action items, and keep it short." | Wiki Meeting Log, 10/28 entry |
| D09 | 10-29 15:42 | "Context: the HE notice and the evaluation template. Task: tell us what we need to prepare." | Checklist: APK ZIP by 11/03 23:59, the team phone, dummy data and test accounts, the server kept on |

### Reviews and HE preparation (11-01 – 11-04)

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| D10 | 11-01 01:47 | "Review the open PRs. Write the reviews in short, plain English." | Reviews posted on the open PRs |
| D11 | 11-02 13:42 | "Update my local environment so that the whole project runs here, and tell me how to run it." | Personal settings outside the repository (SQLite, media folder), a launch configuration for the local server, and the run steps |
| D12 | 11-02 15:40 | "I am on the school network now. Check everything we need to check before HE." | The deployed API, login and wardrobe calls answered from the school network; the APK ran on my phone |
| D13 | 11-02 17:06 | "Context: the HE APK goes to about 80 evaluators, who install it on their own phones, and the app starts with login and onboarding. Task: for this HE only, make sure every evaluator can see our features right away." | Plan for a temporary wardrobe given to every account, switched on by a server setting |
| D14 | 11-03 14:29 | "Context: the AI Hub licence does not allow sharing K-Fashion images, and the TA suggested two CC0 clothing datasets. Task: build the HE wardrobe from them." | A labelled set built from the CC0 photos |
| D15 | 11-03 15:08 | "Is this good enough for our model? The backgrounds are distracting and the garments look poor. Also check our PR first: one check is failing." | CC0 set dropped; the failing check was a CI race, fixed in [PR #47](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/47) |
| D16 | 11-03 15:52 | "Could we generate the garment images with Gemini instead? I cannot make each one by hand, so prepare it so that I only run one step." | Prompts for a flat-lay set; the team generated 45 garments, which the app's own garment analysis labelled |
| D17 | 11-03 23:25 | "Context: this AI-generated wardrobe is for HE only. Task: give it to every account, whatever login an evaluator uses, as a temporary feature that is easy to remove after HE." | [PR #51](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/51): 45 shared garments added on login, wardrobe list and 홈, behind `HE_DUMMY_WARDROBE` |
| D18 | 11-04 00:39 | "Why does deleting a garment not work in the app? Would it work on the server?" | Deleted dummy garments were added back on the next request; the set is now given once per account ([9d23a00](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/9d23a00)) |

### Testing as an evaluator (11-04)

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| D19 | 11-04 14:27 | "Treat this as the HE: remove the app, install the APK and test every feature from the start." | Full run on my phone with a new account: the dummy wardrobe, recommendations and deletion worked; chat and worn-photo analysis failed |
| D20 | 11-04 14:34 | "Do recommendations and chat only appear after body analysis?" | Yes: 홈 asks for a body profile first |
| D21 | 11-04 14:41 | "Context: when I refresh 홈, the outfits always come in the same order, and in the same order again after logging out and in. Task: check whether there is any randomness per request." | The exploration pool is empty for a wardrobe of 15 garments per slot, so the order never changed |
| D22 | 11-04 14:47 | "Add randomness to the recommendations." | [PR #58](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/58): a new seed per request and a small random spread on the pick order; 9 different first outfits in 40 simulated requests, mean score −0.18 / 100 |
| D23 | 11-04 14:58 | "Does 대화로 수정하기 fail when no garment is locked? Why does almost every request end in 'could not interpret the request'? Check that we use the OpenRouter key." | Locks are not required. The same code and model worked locally (36 of 36 requests), so the server's key was the suspect |
| D24 | 11-04 15:34 | "Log in to the server with the team keys and fix it for me." | Not done: the agent does not handle private keys or passwords, and offered a script for me to run instead |
| D25 | 11-04 15:40 | "I will do it with Kihwan. Tell me exactly what to run." | A helper script that checks the key file, runs the diagnosis inside the pod and changes the secret only after I confirm. The server had no OpenRouter key; after adding it, both calls returned 200, and chat and worn-photo analysis worked on my phone |

### Documents and wrap-up (11-04 – 11-05)

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| D26 | 11-04 19:10 | "Clean up the branches: delete every branch that is already merged." | 10 remote and 3 local branches deleted; `main`, `develop` and the two demo branches kept |
| D27 | 11-04 23:24 | "Context: the feedback from today's TA meeting. Task: add it to the project schedule as unplanned tasks (An)." | A1–A5 in Iteration 4 and A1 in Iteration 5 |
| D28 | 11-05 03:29 | "HE is over; remove the dummy data." | [PR #60](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/60), released in [#61](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/61); dummy garments already in accounts left in place |
| D29 | 11-05 15:09 | "Context: the Iteration 3 notice and the course guidelines. Task: tell me what is left and what my part is, then do my part on GitHub." | Testing Documentation §4 (UAT plan) and §6 (HE summary), the frozen UAT stories in Requirements, the PR #58 design note, the 11/04 Meeting Log and the `iteration-3-demo` README |
| D30 | 11-05 15:23 | "Context: the Iteration 3 demo video. Task: check the user flow again, from the video or the code, and write how it should be better." | Testing Documentation §6.4 (12 flow issues with fixes); the video added to the demo branch |

---

## Hyeon U Jeong — Codex (OpenAI), virtual fitting (issue #33, PR #66)

Selected prompts from the fitting collaboration, grouped by topic across late October–2026-11-05. The prompt column contains **English translations and condensed excerpts of Korean instructions**, not original English quotations. Individual message dates/times are omitted where they cannot be established. Credentials, private image locations and routine confirmations are omitted.

| ID | Topic | Prompt translated into English | Outcome |
| --- | --- | --- | --- |
| V01 | Initial scope | “Create a mannequin with proportions similar to mine, dress it from 2D wardrobe photos, and let me rotate it to inspect the sides and back. If that is not feasible, a good-looking 2D preview is acceptable.” | Investigated 3D reconstruction and garment fitting, then adopted the approved 2D scope. |
| V02 | Resource measurement | “First test a model that can produce 3D without imposing the limit. Use our environment and measure the VRAM it needs.” | Tried Hunyuan3D/TripoSR prototypes and separated mesh generation from the harder person-specific clothing pipeline. |
| V03 | 2D performance | “Find a model suitable for our GPU and make an MVP. It should handle ten simultaneous requests and consecutive generation; waiting slightly more than ten seconds is acceptable.” | Compared self-hosted candidates and bounded worker/queue behavior. The latency goal was later relaxed further. |
| V04 | Candidate comparison | “Compare CatVTON, FASHN VTON 1.5 and Vertex under equivalent conditions, including memory, elapsed time and output images. Exclude Vertex if it is not free.” | Tested available local models, deferred Vertex and documented the conditions instead of inventing missing measurements. |
| V05 | Attribute-only input | “Our garment JSON contains detailed attributes. Find a model that can use those values and track the measurements. Assume the person is supplied as a photo.” | Tested attribute-conditioned alternatives and recorded their speed, VRAM and garment-detail limitations. |
| V06 | FASHN iteration | “Try FASHN at 30 steps and put that version into the app.” | Integrated the 30-step photo path before later quality and pipeline revisions. |
| V07 | Quality priority | “There is no latency constraint now. Find how to improve resolution, quality and accuracy, and run 50 steps through the app.” | Tested 50-step FASHN and measured direct timings separately; outerwear boundary errors remained. |
| V08 | Virtual reference models | “Offer my gallery or a virtual person with a similar body. Prepare about 12 realistic male and 12 female photos from height and body-build combinations; make the fuller silhouettes less extreme.” | Added 24 bundled reference photos and nearest-profile selection with restrained body descriptions. |
| V09 | Background result flow | “Show that fitting is being created, let me use other features, notify me when it finishes, and reopen the saved result from the outfit or notification.” | Added background work, checkpoints, account-scoped cached results and notification links. |
| V10 | Original inputs | “Why do direct GPU tests and app API requests produce different speed and quality? Why does the app send thumbnails and default to flat-lay?” | Inspected the input path and used original garment photos with the appropriate photo type. |
| V11 | Free API exploration | “I mean a recurring free-token allowance, not a one-time trial. Try that option.” | Tested the Cloudflare free API; the successful outerwear example required two edits and still changed some details. |
| V12 | Paid comparison budget | “Find stronger paid models through OpenRouter and test outerwear. The total budget is at most $3.” | Compared Nano Banana, GPT Image and Seedream, recording elapsed time, output availability and reported costs. |
| V13 | Existing outerwear | “Use this person photo that already has an outer coat. Test top and bottom only, and then a replacement outerwear outfit. Does adding outerwear require two edits?” | Tested existing-coat removal and replacement. Paid outputs used one request with all references; the Cloudflare example used two. |
| V14 | Honest timing documentation | “Explain the move from GPU/free APIs to quality over latency and then paid models for outerwear. Verify FASHN by direct execution rather than app waiting time.” | Consolidated the model table with explicit timing boundaries, settings, hardware differences and unknown API VRAM. |
| V15 | Final API integration | “Cleanly remove GPU handling and connect Nano Banana 2.1. Do not add compatibility components just to preserve old test databases.” | Implemented Django-to-OpenRouter fitting, with one provider call, bounded jobs and no fitting DB migration/compatibility layer. |
| V16 | Current application baseline | “Develop contains the latest features. Run fitting on that version and check the flow.” | Integrated against develop, synchronized the latest changes and preserved existing authentication/wardrobe behavior. |
| V17 | Full-flow testing | “Add tests throughout the try-on process and measure coverage.” | Added backend, HTTP/storage, worker and UI tests; reported fitting-only C0/C1 separately from model quality. |

The outcomes summarize the delivered feature and its investigation; an early prompt does not imply that its initial model, latency target or UI was retained. The original K-Fashion recommender-evaluation request is a separate evaluation scope, not a measured result of these fitting experiments.

---

## Juhyeon Choi — Codex (OpenAI, GPT-6.1), garment vision analysis (PR #49)

Selected messages from the actual conversation history. Korean wording is lightly edited or shortened without changing the request. Times are KST; outcomes summarize the subsequent work. G01–G02 cover the earlier PR #46 experiment; J01–J06 cover PR #49.

### Image-output refinement during PR #46 (11-02)

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| G01 | 11-02 13:59 | 전체 화면·API를 구현하기 전에 Gemini 이미지 편집으로 착용 사진 속 옷을 펼친 이미지처럼 만들 수 있는지 작은 실험을 해 주세요. 기존 옷 분석 모델과 이미지 편집 모델을 혼동하지 말고, 원본에서 확인 가능한 특징이 보존됐는지도 비교해 주세요. | Set up the image-generation experiment and the original-feature comparison criteria. |
| G02 | 11-02 15:22 | 현재 결과는 착용한 옷의 보이는 픽셀만 분리한 이미지이고, 원하는 최종 옷장 이미지는 그 옷 한 벌을 벗어서 평평하게 펼쳐 촬영한 듯한 이미지입니다. 분할은 이미지 재생성의 입력 단계로 사용해 주세요. 원본·분할·재생성 이미지를 나란히 보여주고, 원본에서 가려진 부분은 추정한 결과로 구분해 주세요. | Clarified the role of segmentation, the expected flat-lay output and the visual review method for the following experiment. |

### PR #49 · OpenRouter analysis and validation (11-03)

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| J01 | 11-03 18:33 | 옷 사진 분석이랑 착용 사진 옷 찾기는 OpenRouter가 아니라 서버 Gemini 키를 쓰는데 괜찮겠죠? 무료 키라 여러 명이 동시에 등록할 때 사용량 제한에 걸릴 것 같아서요. | Raised the quota concern in the existing analysis paths. |
| J02 | 11-03 18:33 | 그래서 OpenRouter 쓰려고! 그 부분도. | Implemented the provider change in [PR #49](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/49). |
| J03 | 11-03 19:17 | 그 PR은 이미 머지했으니 새로 만들어야 해. | Opened the follow-up separately from PR #46; the request was repeated at 19:23. |
| J04 | 11-03 19:26 | 지금 그러면 Gemini 안 쓰는 거 맞나? | Clarified the difference between the API provider and the Gemini model used through it. |
| J05 | 11-03 19:37 | [테스트 사진] 이거 에뮬레이터 갤러리에 넣어줘. | Made the supplied photo selectable in the app. |
| J06 | 11-03 19:39 | “분석 결과를 읽지 못했어요. 잠시 후 사진을 다시…”라는 오류가 나오잖아. | Found and corrected the validation that rejected a distinct skirt and trousers; added a regression case. |
