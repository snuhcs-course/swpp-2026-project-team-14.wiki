# Iteration 3 – Prompt Log

Selected prompt log for the [[AI Collaboration Report – Iteration 3]] (2026-10-27 ~ 2026-11-05). Dates and times are KST.

- Korean prompts are edited summaries of actual messages: spelling, informal wording and long attachments are normalized or shortened while preserving the technical intent. They are not verbatim transcripts.
- Outcomes are retrospective summaries. A cited commit can include corrections made in subsequent turns.
- Omitted: one-word confirmations, routine commit/push commands, account/credential values, personal file paths and general concept questions.

---

## Ki Hwan Kim — Codex (OpenAI) and Claude Code (Anthropic), PR #36, #37, #39, #41

The entries below are grouped by pull request. The AI tools had repository and terminal access; I chose the external-shopping approach and the popup interaction, ran the tests and coverage locally, and reviewed every change before it was pushed.

### PR #36 · Matching-item recommendation and shopping search (issue #34)

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| M01 | 10-30 --:-- | TODO: 기능 요청 프롬프트 (옷장에서 고른 옷과 어울리는 옷을 기존 masked 모델로 예측) | TODO |
| M02 | 10-30 --:-- | 모델이 어울리는 속성을 예측하면 무신사 검색 결과의 상위 상품 이미지·이름·링크를 가져오면 되지 않나요? | The proposed flow required automatic extraction of shopping results; not adopted (see M03). |
| M03 | 10-30 --:-- | 검색 URL만 바로가기 버튼으로 만들어서 사용자가 무신사로 이동하게 하면 되지 않나요? | Model-predicted colour, fit, pattern and category became a URL-encoded Musinsa search keyword, opened only by an explicit user action; [772e7f7](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/772e7f7). |
| M04 | 10-31 --:-- | TODO: 다이얼로그 테스트 컴파일 오류 보고 프롬프트 | Removed the invalid `assertDoesNotExist` import from the generated dialog test; [f0a06c9](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/f0a06c9). |
| M05 | 11-01 --:-- | TODO: #34 리뷰 피드백 반영 프롬프트 | Applied the review feedback on matching recommendations; [1584404](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/1584404). |

### PR #37 · Recommendation reasons and in-chat satisfaction rating (issue #35)

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| S01 | 10-31 --:-- | TODO: 만족도 지표·통과 기준 정의 프롬프트 | Defined the satisfaction metric (likes / (likes + dislikes)), the 20-rating minimum and the 50% pass threshold before implementation; [d11e3e3](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/d11e3e3). |
| S02 | 10-31 --:-- | TODO: 채팅 결과 카드에 좋아요/별로예요 추가 프롬프트 | Added feedback controls to the chat result card, account-owned chat outfit records, taste recalculation and the `chat_satisfaction` command; [11ac003](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/11ac003). |
| S03 | 10-31 --:-- | TODO: 테스트 작성 프롬프트 | Added Django, repository and ViewModel tests for chat feedback; [079984a](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/079984a). |
| S04 | 11-01 --:-- | TODO: #35 리뷰 피드백 반영 프롬프트 | Added saved-rating lookup before enabling the controls, single counting after save, and recalculation on cancel; [78fd2e6](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/78fd2e6). |

### PR #39 · AI module test: chat intent with thresholds (issue #38)

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| E01 | 10-31 --:-- | TODO: 고정 평가 케이스·통과 기준 작성 프롬프트 | Committed 34 fixed cases, a 14-item wardrobe and the rubric (≥80%, 0 critical, 0 format errors) before any model run; [f5b4255](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/f5b4255). |
| E02 | 10-31 --:-- | TODO: 평가 스크립트 작성 프롬프트 | Added `scripts/eval_chat.py`, which calls the real intent model and saves per-case results and a verdict; [eab64a0](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/eab64a0). |
| E03 | 10-31 --:-- | TODO: 첫 실행 API 오류 보고 프롬프트 | Classified invalid Gemini responses as format errors and retried infrastructure errors; [046fcac](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/046fcac). |
| E04 | 10-31 --:-- | TODO: 공식 평가 실행 프롬프트 | Official run: 33/34 (97.06%), 0 critical and 0 format errors, PASS; [d16ae21](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/d16ae21). |
| E05 | 11-01 --:-- | TODO: #38 리뷰 피드백 반영 프롬프트 | Shared `model_config()` between service and runner, recorded provider/model/temperature, added `--show-config` and expected-provider checks; [ad416e4](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/ad416e4). |

### PR #41 · ViewModel unit tests: Chat, Home (issue #40)

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| T01 | 10-31 --:-- | TODO: ViewModel 테스트 작성 프롬프트 | Added `kotlinx-coroutines-test`, `RoutedServer`, and 20 Chat, 14 Home and 4 Codibook ViewModel tests; [cd2e281](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/cd2e281). |
| T02 | 10-31 --:-- | TODO: Gradle daemon 오류 보고 프롬프트 | Clarified whether the generated coverage reports were usable after the local Gradle daemon error. |
| T03 | 11-01 --:-- | TODO: 커버리지 수치 확인 프롬프트 | Corrected Home 97% / Chat 96% from line to instruction coverage after comparing the JaCoCo columns, XML counters and screenshots; class line coverage is 100%. |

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
