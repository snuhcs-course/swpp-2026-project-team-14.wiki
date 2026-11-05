# Iteration 3 – Prompt Log

Selected prompt log for the [[AI Collaboration Report – Iteration 3]] (2026-10-30 ~ 2026-11-05). Dates and times are KST.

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
