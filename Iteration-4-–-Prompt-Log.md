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
