# AI Collaboration Report – Iteration 3

## Document Revision History

| Version | Date | Author | Changes |
|---|---|---|---|
| 0.1 | 2026-11-01 | Ki Hwan Kim | Documented AI-assisted matching recommendations, chat satisfaction feedback, chat-intent evaluation and ViewModel tests, including prompt revisions, corrections and local verification evidence. |
| 0.2 | 2026-11-05 | Dongkun Moon | Added the PM, HE preparation and deployment section (PR #47, #51, #58, #60): where AI was used, prompts, results, errors, prompt revisions and decisions. |
| 0.3 | 2026-11-05 | Ki Hwan Kim | Added the section heading, corrected the period and merged-work entry, listed the review-fix commits, and completed the reason for the external-shopping prompt revision. |
| 0.4 | 2026-11-05 | Dongkun Moon | Put the PM, HE preparation and deployment section in the same layout as the other sections: summary table with the prompt log entries D01–D30, items a)–f) and the takeaways. |
| 0.5 | 2026-11-05 | Hyeon U Jeong | Added virtual-fitting model investigation, final API integration, prompt revisions, test/CI corrections, human decisions and lessons from issue #33 / PR #66. |
| 0.6 | 2026-11-05 | Juhyeon Choi | Added the PR #49 collaboration record, the earlier PR #46 image-output prompt revision, validation results, personal decisions and selected actual prompts. |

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

Representative prompts, as recorded in the [[Iteration 3 – Prompt Log]].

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
| **Before** | “Once the model predicts the matching attributes, could we fetch the top product images, names and links from the Musinsa search results?” | The proposed flow required automatic extraction of shopping results. |
| **After** | “Could we instead make the search URL a shortcut button, so that the user opens Musinsa themselves?” | The implementation generates model-based search keywords and opens the shopping page through an explicit user action. |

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
| **Scope** | Iteration 3 PM: schedule, meetings, branch clean-up and end-of-iteration documents (P16–P19) · HE dummy wardrobe and device check (P24) · CI and launcher fixes (P25) · recommendation variety and the server diagnosis found while testing as an evaluator |
| **Tool / model** | Claude Code (Anthropic), Claude Opus 5.5, used as a coding agent in the local repository and on my phone over USB |
| **Period** | 2026-10-27 ~ 2026-11-05 |
| **Merged work** | [PR #47](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/47), [PR #51](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/51), [PR #58](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/58), [PR #60](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/60); released to `main` in #55, #59 and #61 |
| **Full prompt log** | [[Iteration 3 – Prompt Log]] (entries D01–D30) |

### a) Where AI was used

| Area | Files | Evidence |
|---|---|---|
| Iteration 3 schedule: tasks split among the developers, task types, formulas and charts checked | Project Schedule (Schedule and Metrics sheets) | Prompt Log D01–D07 |
| HE dummy wardrobe: 45 AI-generated garments given once to every account, behind a server setting, removed after HE | `apps/wardrobe/dummy_wardrobe.py`, `infra/apps/config.yaml` | [PR #51](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/51) ([9d23a00](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/9d23a00)), [PR #60](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/60) ([c085b63](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/c085b63)) |
| CI race, debug launcher icon, committed coverage files; dislike moving to the next outfit | `frontend/`, `backend/` | [PR #47](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/47) ([1e91831](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/1e91831)), [dd9f4a3](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/dd9f4a3) |
| Different outfits on each 홈 refresh: a seed per request and a random spread on the pick order | `recommendation/search.py`, `apps/outfits/views.py` | [PR #58](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/58) ([2cf56cd](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/2cf56cd)) |
| Chat and garment-analysis failures on the school server: local reproduction and a diagnostic script that prints only the key's length and hash prefix | scripts kept outside the repository | Prompt Log D23–D25 |
| HE run-through on my phone as an evaluator | the HE APK on a Galaxy S22 | Prompt Log D19–D21 |
| Documents: UAT plan, HE summary and user flow review, frozen UAT stories, PR #58 design note, Meeting Log 11/01 and 11/04, `iteration-3-demo` README and video | wiki Testing Documentation §4 and §6, Requirements 1.0, Design 1.0 | wiki d9b4f4b, 7ef2f26; [5d29d58](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/5d29d58), [52022fd](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/52022fd) |
| Branch clean-up and releases from `develop` to `main` | GitHub | Prompt Log D26, D28 |

**Deliberately not done by AI**
- **Product decisions:** no K-Fashion photos in the HE build because of the AI Hub licence; our own AI-generated wardrobe instead of the CC0 sets; the five UAT stories and the 80 % pass rule.
- **Server access:** I ran every SSH and kubectl command and put the OpenRouter key into the server secret myself. The agent never received the private keys, the passwords or the API key.
- **Teammates' work:** the recommender evaluation stays with Hyeon U (issue #33), and teammates' wiki sections were left as they wrote them.
- **Publishing:** I read every issue, PR and wiki text before it was posted.

### b) Prompt history

Representative prompts, as recorded in the [[Iteration 3 – Prompt Log]]:

| Date | Stage | Prompt |
|---|---|---|
| 10-28 | Schedule (D03) | "The schedule is too long and hard to read. Rewrite it in our usual format: first list what Iteration 3 needs, split it among the developers (everyone except the PM), make one P-number per task, and add back the PM's tasks from earlier iterations." |
| 11-02 | HE preparation (D13) | "Context: the HE APK goes to about 80 evaluators, who install it on their own phones, and the app starts with login and onboarding. Task: for this HE only, make sure every evaluator can see our features right away." |
| 11-04 | Variety (D21) | "Context: when I refresh 홈, the outfits always come in the same order, and in the same order again after logging out and in. Task: check whether there is any randomness per request." |
| 11-04 | Diagnosis (D23) | "Does 대화로 수정하기 fail when no garment is locked? Why does almost every request end in 'could not interpret the request'? Check that we use the OpenRouter key." |
| 11-05 | Documents (D29) | "Context: the Iteration 3 notice and the course guidelines. Task: tell me what is left and what my part is, then do my part on GitHub." |

### c) What AI did well

| Case | Evidence | Effect |
|---|---|---|
| **Found the cause of the HE failures without touching the code.** It ran the server's chat and worn-photo code locally with the same model, and both worked. | 36 of 36 chat requests and the worn-photo call succeeded locally (D23) | The cause was narrowed to the server's missing OpenRouter key before anyone changed code |
| **Measured the variety change before merging.** It simulated 40 refreshes on the HE wardrobe. | [PR #58](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/58) | 9 different first outfits, mean score −0.18 / 100 |
| **Made the HE wardrobe temporary by design.** One setting turns it on, stable IDs give it once per account, and the PR listed what to delete after HE. | [PR #51](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/51), [PR #60](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/60) | Removed the day after HE in one PR, with no data migration |

### d) Hallucinations and errors

| What the AI asserted | Why it was wrong | How it was caught | Cost |
|---|---|---|---|
| A new random seed per request would vary the outfits. | With 15 garments per slot the exploration pool is empty, so the seed changed nothing. | The simulation showed the same first outfit every time | One more change: the random spread on the pick order |
| Its new test was in the right place. | It was inserted inside an existing test and split it. | Reading the diff before committing | Asserts moved back |
| The dummy wardrobe could be refilled on every request. | Garments an evaluator deleted came back on the next request. | My delete test on the phone (D18) | Given once per account ([9d23a00](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/9d23a00)) |
| A screenshot saved to the phone's shared storage was harmless. | It appeared in the gallery, and the photo picker selected it during the HE run. | The next screenshot showed it selected | Unselected; later screenshots went to the app's temporary folder |

### e) Prompt revisions

**Fixing the school server**

| | Prompt | Result |
|---|---|---|
| **Before** (11-04, D24) | "Log in to the server with the team keys and fix it for me." | Not done: the agent does not handle private keys or passwords |
| **After** (11-04, D25) | "I will do it with Kihwan. Tell me exactly what to run." | A script I ran myself: it checked the key file, ran the diagnosis inside the pod and changed the secret only after I confirmed |

**Why it worked:** the first prompt asked the agent to act with credentials it should not hold. Asking for the steps kept the keys with the team and still fixed the server.

### f) Manual fixes and why

I did not edit code by hand this iteration. My own work was on the server and in the decisions:

| What I did or decided | Why |
|---|---|
| Put the OpenRouter key into the server secret and restarted the backend | Secrets and server access stay with the team |
| Tested the HE APK on my phone as an evaluator | Unit tests passed, but the missing server key only showed up on a real device |
| Used our own AI-generated wardrobe for HE | AI Hub forbids sharing K-Fashion images, and the CC0 photos had distracting backgrounds |
| Left the dummy garments already in accounts after removing the feature | Deleting rows from the production database could not be undone |

### Takeaways for Iteration 4

- **List every server secret in the deployment document,** so that a missing key is found before a demo, not during it.
- **Check that a fix changes the behaviour** with a quick simulation or test before merging it.
- **Run the release build on a phone over the school network** before every evaluation, as an evaluator would.

---

## Virtual fitting and model investigation (issue #33, PR #66) — Hyeon U Jeong

| | |
| --- | --- |
| **Scope** | Model investigation, virtual model photos, Android fitting UI/background work, Django API integration, photo lifecycle, tests and documentation |
| **Tool** | Codex (OpenAI), used as a coding/research agent with repository, terminal and connected-device access |
| **Period** | Late October–2026-11-05 |
| **Delivered work** | [Issue #33](https://github.com/snuhcs-course/swpp-2026-project-team-14/issues/33), [PR #66](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/66), targeting develop; final CI fix a1af9c2 |
| **Prompt history** | [[Iteration 3 – Prompt Log]], entries V01–V17 |

### a) Where AI was used

Codex inspected the app/backend, researched model options, prepared experiments, measured elapsed time and GPU peaks where available, implemented the selected pipeline, and drafted tests and documentation.

| Area | Contribution and evidence |
| --- | --- |
| Model investigation | Compared more than ten 2D/API candidates and explored Hunyuan3D/TripoSR. The consolidated comparison records input types, latency, VRAM availability, outerwear behavior and measurement limitations. |
| Integration | Implemented apps/fittings and Android data/tryon + ui/tryon. The final Nano Banana path sends person and original garment photos in one request through the CPU backend. |
| Interaction and reference models | Implemented gallery/virtual-model choices, 24 bundled body-proportion reference photos, background generation, shared alert settings and cached result reopening/saving. |
| Tests and CI | Added provider/queue/account/cleanup tests, HTTP/worker/UI tests, scoped coverage and emulator CI; corrected the profile-test teardown race in a1af9c2. |
| Documentation | Prepared model comparison, requirements/design/testing additions, this report and the prompt log for human review before publication. |

The human defined the feature scope, model/cost constraints, body-model appearance and interaction changes, reviewed phone UI and generated images, selected Nano Banana, and authorized permanent Git changes.

### b) Prompt history

The prompt log groups the instructions by investigation, product flow, integration and verification.

### c) What AI did well

| Case | Result |
| --- | --- |
| Explored the complete implementation problem | Identified that a rotatable mesh alone did not solve body alignment, garment replacement and occlusion, supporting the approved move from 3D to 2D. |
| Distinguished speed from useful output | Recorded fast attribute-based models alongside their face/pose/pattern changes, rather than selecting the shortest latency alone. |
| Investigated outerwear failures | Compared original photos and garment types, tried FASHN quality changes, then tested paid editors on existing-coat removal and replacement. |
| Reused existing application structure | Kept authentication, wardrobe storage and deployment in the existing CPU backend, with one provider request and bounded jobs rather than another GPU service. |
| Verified software independently of paid inference | Used synthetic images and local HTTP responses for account isolation, queue/load behavior, recovery, storage, notifications and cleanup, while reporting live API measurements separately. |

### d) Errors and corrections

| Problem | How it was identified | Correction |
| --- | --- | --- |
| More FASHN steps did not fix outerwear boundary errors. | Visual inspection still showed clipped sleeves, shoulders and front panels after the 50-step tests. | Treat compositing as a pipeline limitation and evaluate a joint image-edit request; adopt Nano Banana for the final path. |
| App and direct model tests did not always use equivalent garment inputs. | The user questioned different app quality/speed; code inspection found thumbnail/original and photo-type differences. | Fetch original garment photos and preserve model/flat-lay distinctions; label timing intervals and settings explicitly. |
| Connected-device coverage removed the installed target app and local-only data. | The physical-device test affected the installed app's data. | Restore server-backed state; isolate subsequent instrumentation on dedicated emulators, specify ANDROID_SERIAL, and enable leaveApksInstalledAfterRun. Local-only caches were not claimed as restored. |
| Local unit tests passed but CI reported UncaughtExceptionsBeforeTest in a profile test. | CI logs and two regression cases exposed cleanup returning before cancelled IO finished. | Await ViewModel/IO completion before resetting Main. Both regression cases failed before the fix and passed after it; 315 unit tests then passed three full local runs and CI. |
| Historical model measurements could be mistaken for a common benchmark. | Different settings, GPU hardware, inputs and timing boundaries were used during exploration. | Keep the conditions beside the table, separate direct model experiments from integrated API runs, and report undisclosed API VRAM as unknown. |

### e) Prompt revisions

| Initial instruction | Revised instruction | Effect |
| --- | --- | --- |
| Create a body-matched, rotatable 3D mannequin with front/side/back views. | Switch to a 2D try-on model after investigating feasibility. | Removed mesh generation, body alignment and 3D rendering from the delivered feature. |
| Aim for many concurrent users with about ten seconds of waiting. | Allow longer waits and prioritize quality, including 50-step FASHN trials. | Adopted asynchronous generation and assessed garment fidelity rather than enforcing the original deadline. |
| Show a loading popup until the image is ready. | Let users leave, notify on completion, and reopen the saved result; later remove the custom alert popup and retain a shared bell setting. | WorkManager, result cache, notification links and account-wide alert preferences became the interaction model. |
| Run fitting on the school GPU. | Remove GPU handling and integrate Nano Banana 2.1 directly, without compatibility code for old test databases. | Simplified deployment and removed the separate fitting inference service. |
| Compare the available models. | Use original photos, test existing outerwear, verify direct-call times, and distinguish settings and unmeasured VRAM. | Made the comparison more specific and prevented unsupported latency/quality claims. |

### f) Human decisions and review

| Human action | Reason |
| --- | --- |
| Selected the 2D scope, Nano Banana integration and quality-first latency policy. | The product needed useful outfit/outerwear previews rather than an incomplete 3D demonstration. |
| Specified gallery vs virtual-model choices, representative body builds, result buttons, caching and the shared bell. | These choices determine the user's experience and the presentation of body diversity. |
| Reviewed phone screens and generated outputs and reported outerwear problems. | A valid response or high software coverage does not establish that the generated garment looks correct. |
| Approved a $3 paid experiment budget and an exploratory comparison without a preregistration commit. | Controlled cost while keeping exploration distinct from formal AI evaluation. |
| Required approval before issues, PRs, commits, pushes and wiki publication; requested an English draft and Korean translation. | Kept permanent project records reviewable. Code edits, measurements and report drafting remained agent-assisted rather than being described as manual coding. |

### Takeaways

- Compare models with explicit inputs, settings and timing intervals; queued API requests are not the same as simultaneous GPU inference.
- A larger step count cannot guarantee correct layered clothing. Inspect the failure and change the pipeline when necessary.
- Keep image-quality experiments separate from deterministic software tests and coverage.
- Isolate connected-device testing and await asynchronous cleanup before releasing shared test infrastructure.
- Keep the user in control of product tradeoffs, paid usage and publication.

---

## Garment vision analysis (PR #49) — Juhyeon Choi

| | |
|---|---|
| **Scope** | OpenRouter garment analysis and layered-garment validation (PR #49), with an earlier image-output clarification from PR #46 |
| **Tool / model** | Codex (OpenAI), GPT-6.1 |
| **Period** | 2026-11-02 ~ 2026-11-03 |
| **Merged work** | [PR #49](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/49), following the worn-photo registration in PR #46 |
| **Full prompt log** | [[Iteration 3 – Prompt Log]] (G01–G02: image-output refinement; J01–J06: PR #49) |

### a) Where AI was used

Codex inspected the existing analysis paths and implemented the OpenRouter request/response handling, provider-error messages and separate analysis/landmark concurrency limits. It also helped investigate the app error reported during testing and added regression tests for the corrected validation.

### b) Prompt history

The selected messages in [[Iteration 3 – Prompt Log]] cover the image-output clarification during PR #46, followed by the provider decision and app feedback for PR #49.

### c) Results of AI-assisted work

| Check | Recorded result |
|---|---|
| Backend regression | 197 Django tests passed; pytest recorded 230 passed and 1 skipped. These are full-suite totals for the PR revision. |
| Android regression | JVM tests and the debug APK build passed in CI. The PR also reports 168 passing JVM tests and a successful local lint run. |
| Live API checks | Ordinary garment analysis completed in 3.43 s and worn-photo detection in 3.23 s. The corrected layered-photo case returned three garments in 3.26 s. |

Evidence: [PR test report](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/49), [Backend CI](https://github.com/snuhcs-course/swpp-2026-project-team-14/actions/runs/41621949008), [Frontend CI](https://github.com/snuhcs-course/swpp-2026-project-team-14/actions/runs/41621949004). Test cases and reproduction commands are in [[Testing Documentation]], under “Garment vision analysis validation (2026-11-03)”. The live calls are individual examples, not an accuracy or load benchmark.

### d) Issues found during testing and corrections

| Issue | Cause and correction |
|---|---|
| A skirt-over-trousers photo was rejected. | Server validation allowed only one bottom candidate. The fix accepts a distinct skirt and trousers while rejecting repeated or ambiguous groups. Regression tests cover detection and preparing/saving the garments separately. |

### e) Prompt revisions

**Clarifying the expected garment image during worn-photo registration (PR #46)**

| | Prompt | Result |
|---|---|---|
| **Before** (G01) | “Run a small experiment: can Gemini image editing turn a garment in a worn photo into a flat-lay image?” | Started exploring the image output for worn-photo registration. |
| **After** (G02) | “The current result only cuts out the visible pixels of the worn garment. The wardrobe image I want looks as if that one garment were taken off, laid flat and photographed. Use the segmentation not as the final result but as the input to regenerating the image.” | Clarified the role of segmentation and the expected final image. The subsequent experiment compared the original photo, segmentation and generated flat-lay output. |

**Why the revision helped:** I made the expected output explicit after inspecting the intermediate result. Separating segmentation from image generation gave us a concrete basis for reviewing the next output.

### f) Decisions and checks I owned

- I chose the provider change in response to the free-key quota concern.
- I supplied the test photo and reported the analysis error encountered in the app.
- I required a separate PR because the earlier registration work had already merged.

### Takeaways for Iteration 4

- Include distinct garments sharing a category in the regression cases.
- Assess concurrent usage separately from single-call success.
