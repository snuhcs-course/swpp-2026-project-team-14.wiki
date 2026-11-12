# AI Collaboration Report – Iteration 4

## Document Revision History

| Version | Date | Author | Changes |
|---|---|---|---|
| 0.1 | 2026-11-12 | Ki Hwan Kim | Added the wardrobe gap analysis section (PR #76): where AI was used, results, errors, the prompt revision and manual decisions. |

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
