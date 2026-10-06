# AI Collaboration Report

## Document Revision History

| Version | Date | Author | Changes |
|---|---|---|---|
| 0.1 | 2026-10-06 | Dongkun Moon | Created the page. Added the Iteration 1 report for body analysis (P9, P10). |

---

# Iteration 1 — Planning and Prototyping

## Team summary

> **TODO (team):** which AI tools the team used, for which deliverables, and shared lessons.

---

## Body analysis (P9 screen, P10 AI integration) — Dongkun Moon

### 1. How AI tools were used

I used **Claude Code** (Anthropic), an AI coding agent, inside the Claude desktop app with access to my local repository. Unlike a chat assistant, it could read the code, run commands and tests, build the Android app, drive the emulator over `adb`, and prepare GitHub issues and pull requests.

I used it throughout Iteration 1, from planning and design through prototyping and documentation. The working pattern was:
- **I set direction and made product decisions.** Scope, inputs, privacy rules, wording, what the screens should show, and what gets pushed and when.
- **The agent proposed, implemented and verified.** It drafted designs, wrote code and tests, ran benchmarks, and reported results with evidence.
- **I checked and decided.** I reviewed results on the emulator, asked for changes, and approved every issue or PR text before it was posted.

### 2. Major tasks where AI contributed

| Task | What the AI did | What I decided or checked |
|---|---|---|
| **Research and design** | Compared approaches for photo-based body measurement and wrote the feature design: user stories, measurement set, API, data model, benchmark plan. | Chose the approach: phone photos + height, analysis on our server, photos deleted after analysis. Set the measurement scope and privacy rules. |
| **Android prototype (P9)** | Built the Compose screens (capture guide, photo input, results, My Profile), the ViewModel, the API client, and later the tappable body figure and insight cards. | Gave UX feedback after trying the screens on the emulator, e.g. "too plain", "don't ask what the user wore". |
| **Body analysis AI (P10)** | Built the pipeline (MediaPipe pose + mask → geometric measurements) and the Django endpoint. Added a learned correction model and a loose-clothing detector, both trained on synthetic 3D bodies. | Required both photos, no clothing question, neutral wording for insights. Approved the models only after benchmark results. |
| **Evaluation** | Built a synthetic benchmark: rendered 3D bodies whose true measurements come from the mesh, then measured accuracy and wrong insights. | Asked for the accuracy % to be shown only for photos with known measurements. |
| **Debugging and verification** | Reproduced a teammate's crash report, found the root cause, fixed it with regression tests, then stress-tested all inputs. | Passed on the teammate's report and asked for an overall check. |
| **Process and documentation** | Drafted issues and PRs in the team format, CI workflows, the demo README, wiki pages and team-chat messages. | Read every text before posting, merged PRs myself, coordinated with teammates. |

### 3. Representative prompts and outputs

**(1) Design (planning)**
> *Prompt:* "start now with option 2 … Now design my part's features. Ask me if you need more information."

*Output:* the agent asked targeted questions: platform, inputs, and what happens to the photos. It then produced a design document with user stories, acceptance criteria, a measurement table, an API contract and a data model, plus a research brief comparing three measurement approaches.

*My part:* I answered the questions (Android + Django; height required, weight and gender optional; delete photos after analysis) and the design followed those answers.

**(2) A product decision overruling the AI's design**
> *Prompt:* "why would the user skip the side photo? Just don't enable it. Ask the user to give both front and side photos."

*Output:* the agent had designed an optional "front-only mode". It removed it, made both photos required in the app and the API, and updated the documents.

**(3) Improving accuracy**
> *Prompt:* "update the android fake analyzer to use the backend pipeline, and try to enhance the body analyzer model as much as you can."

*Output:* a synthetic benchmark (3D bodies from the Anny model, true measurements sliced from the mesh) and a learned correction model. On held-out bodies, errors fell by 40–90 % per measurement. The benchmark also exposed bugs in the AI's own code: the waist row was too high, the neck was measured across the trapezius, and the arm detection failed for most bodies.

**(4) UX feedback (Korean)**
> *Prompt:* "일단 치수가 나오는 페이지가 지금 너무 정형적이야. 귀여운 사람 모형에 각각의 신체가 하이라이트되어서 그 부분을 누르면 치수가 나오게끔 해줘 … 속옷, 몸에붙는옷, 헐렁한 옷을 사용자가 선택하게 하진 마."
> *(The results page is too plain. Highlight body parts on a cute figure and show a measurement when one is tapped … don't make the user choose underwear / tight / loose clothing.)*

*Output:*
- A Canvas-drawn body figure per gender, with 5 pinned values and tappable parts.
- Body-shape insight cards.
- A loose-clothing detector trained on the synthetic data, which replaced the question.

**(5) A bug report from a teammate (Korean)**
> *Prompt:* "우리 앱에 4배수의 pixel이 되어 있는 사진을 앨범으로 집어넣게 되면 계속 오류가 생긴다는 내 팀원 local의 보고가 있었어. 한번만 확인해줘"
> *(A teammate reports repeated errors when putting certain photos into the app from the album. Please check.)*

*Output:* the agent reproduced it and found the root cause: MediaPipe aborts the whole server process when the image width is not a multiple of 4. It padded images, added a regression test, and confirmed the new test fails without the fix.

**(6) Verification (Korean)**
> *Prompt:* "또 다른 문제는 없는지 전체적으로 한번 검증해줘" *(Check the whole thing again for other problems.)*

*Output:* a stress test covering 11 image formats, extreme sizes, broken files, wrong photos, invalid form values and concurrent requests, plus a memory check. It found and fixed four more problems:
- upside-down photos produced nonsense values
- an empty file caused a server error
- an unreadable photo crashed the app
- the bicep was measured around a loose sleeve

**(7) Clarifying an ambiguous request (Korean)**
> *Prompt:* "정확도 %로 나오게끔 구현해놓아줄 수 있어?" *(Can you make accuracy show as a percentage?)*

*Output:* before implementing, the agent asked what the percentage should be based on, because a % suggests a measured fact. I chose to show real accuracy only for our benchmark photos with known measurements. The result is shown for those photos only: 98.7 % mean accuracy, synthetic data.

### 4. What worked well

- **Speed with evidence.** A working end-to-end prototype was ready within the iteration: app, API, AI pipeline, CI and documents. Results came with numbers (tests, benchmark tables, CI runs) instead of "it should work".
- **Research depth.** The agent turned "is it accurate?" into a measurable question with a synthetic benchmark and held-out evaluation. Without real tape-measure data, I could not have done this alone in the time.
- **Root-cause debugging.** For the teammate's report, it reproduced the failure, narrowed it to a single condition (width not a multiple of 4), and proved the fix with a test that fails without it.
- **Asking before guessing.** On open-ended requests (the design, the accuracy %), it asked the decisions it needed rather than inventing them.

### 5. What required human verification or correction

| Case | What happened | How it was resolved |
|---|---|---|
| **Optional side photo** | The AI's design allowed a front-only mode. | I decided both photos are required (circumferences need body depth). |
| **Asking users what they wore** | The first UI had a clothing selector. On the emulator I saw users would answer it carelessly. | Replaced by automatic detection. |
| **A crash the AI's tests missed** | All sample photos were 960 px wide, so the MediaPipe crash never appeared in testing. | A teammate found it with real photos. A regression test now covers odd widths. |
| **Recognising benchmark photos** | The AI's first approach, matching photos by appearance, could not tell two similar bodies apart after JPEG compression. Its own check caught this before release. | Switched to a small marker in the demo photos, which is painted out before analysis. |
| **A wrong conclusion from a flawed comparison** | The AI claimed a downscaling issue cost 3 cm of accuracy, but the two runs used different gender settings. | It re-ran the comparison under equal conditions, found no real effect and reverted the change. |
| **Mitigations that made things worse** | A "hand clipping" fix for arm detection made the benchmark results worse. | Reverted, based on the benchmark. |
| **Process mistake with stacked PRs** | A second PR stacked on the first was merged seconds after the first. It landed in the wrong branch instead of `develop`. | The agent noticed it later while checking the repository and reopened it as a new PR. |
| **Accuracy of my own wording** | When writing my reflection, I wanted to say we "fine-tuned MediaPipe". | The agent pointed out that MediaPipe was used as-is and that we trained a separate correction model on top. |

What I always checked myself:
- every screen, on the emulator
- every issue, PR and team message before it was posted
- that accuracy numbers are labelled as synthetic
- the product decisions: privacy, wording, scope, what is not our role

### 6. Reflection

AI changed my role from writing most of the code to **deciding, reviewing and verifying**. The agent could implement a whole layer (pipeline, API, app screens, tests) in the time I would have spent on one. That moved my bottleneck to making clear decisions and to checking the results.

The main lesson is that AI output is **plausible but not automatically right**. Its design included an option I did not want, its tests missed a crash that real photos triggered, and once it drew a confident conclusion from an unequal comparison. What made the collaboration work was asking for **evidence**: benchmarks, regression tests that fail without the fix, CI, and checking on the device.

I also learned to treat **synthetic results with care**. The 98.7 % accuracy is real for our synthetic bodies but will be lower for real phone photos. Validating with real photos and tape measurements is the next step.

For the next iterations, I will keep this process:
1. State decisions explicitly.
2. Ask for evidence with every change.
3. Review all outward-facing text before it is posted.
4. Bring teammates' real-device testing in early, since that is where the AI's blind spots showed up.

---

## Other members

> **TODO (owners):** each member's tasks, representative prompts and outputs, verification, reflection.
