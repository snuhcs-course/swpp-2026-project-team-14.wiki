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
| M01 | 10-30 | "Context: tapping a garment card in 옷장 should open a popup with '옷 정보 수정하기' and '이 옷과 어울리는 옷 보기'. Task: for the matching view, reuse the existing masked model instead of a new one: predict the category, colour and fit of a bottom for a top, and of a top for a bottom or outerwear. Also show up to three matching garments from my wardrobe." | Added the wardrobe-card action popup, `POST /api/outfits/match-external/` and `recommendation/external.py`, which reuses the masked model to predict the target slot's attributes and rank up to three owned garments; [772e7f7](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/772e7f7). |
| M02 | 10-30 | "Once the model predicts the matching attributes, could we fetch the top product images, names and links from the Musinsa search results?" | The proposed flow required automatic extraction of shopping results; not adopted (see M03). |
| M03 | 10-30 | "Could we instead make the search URL a shortcut button, so that the user opens Musinsa themselves?" | Model-predicted colour, fit, pattern and category became a URL-encoded Musinsa search keyword, opened only by an explicit user action; [772e7f7](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/772e7f7). |
| M04 | 10-31 | "`ExternalRecommendationDialogTest` does not compile: the `assertDoesNotExist` import fails. Find the cause and fix it." | Removed the invalid `assertDoesNotExist` import from the generated dialog test; [f0a06c9](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/f0a06c9). |
| M05 | 11-01 | "Apply the review comments on the #34 PR. Check the scoring of missing attributes and attributes outside the model vocabulary, unsupported categories such as shoes, a 503 response when the model fails to load, and late responses after the popup is closed or the request is repeated." | Applied the review feedback on matching recommendations; [1584404](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/1584404). |

### PR #37 · Recommendation reasons and in-chat satisfaction rating (issue #35)

| ID | Date | Prompt | Outcome |
|---|---|---|---|
| S01 | 10-31 | "Context: we want to measure satisfaction with 대화로 수정하기 results. Task: before implementing anything, define the metric and the pass criterion and document them. Keep it separate from 홈 and 코디북 feedback, and include a minimum sample size and the pass threshold (50 % satisfaction)." | Defined the satisfaction metric (likes / (likes + dislikes)), the 20-rating minimum and the 50% pass threshold before implementation; [d11e3e3](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/d11e3e3). |
| S02 | 10-31 | "Add like/dislike buttons, as on 홈, to the chat result card together with the recommendation reasons. Store each rating per account and garment combination, and use it for taste learning. Pressing the same button again cancels the rating. Also add a command that aggregates satisfaction for a given period and participant list." | Added feedback controls to the chat result card, account-owned chat outfit records, taste recalculation and the `chat_satisfaction` command; [11ac003](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/11ac003). |
| S03 | 10-31 | "Write tests for the chat satisfaction feature: like, dislike and cancel; no duplicate requests; the previous state kept on failure; the aggregation scope (period, participants); and the minimum-sample and pass/fail verdict." | Added Django, repository and ViewModel tests for chat feedback; [079984a](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/079984a). |
| S04 | 11-01 | "Apply the review comments on the #35 PR. When the same combination appears again, load its saved rating before enabling the buttons; count a rated outfit only once even after it is saved to the 코디북; and on cancel, recalculate taste while keeping the other feedback." | Added saved-rating lookup before enabling the controls, single counting after save, and recalculation on cancel; [78fd2e6](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/78fd2e6). |

### PR #39 · AI module test: chat intent with thresholds (issue #38)

| ID | Date | Prompt | Outcome |
|---|---|---|---|
| E01 | 10-31 | "Context: we want to evaluate `chat_intent.parse` as an AI module test. Task: before running the model, create and commit the fixed cases, a shared wardrobe, the scoring rubric and the pass criteria (pass rate ≥ 80 %, 0 critical errors, 0 format errors)." | Committed 34 fixed cases, a 14-item wardrobe and the rubric (≥80%, 0 critical, 0 format errors) before any model run; [f5b4255](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/f5b4255). |
| E02 | 10-31 | "Write an evaluation script that calls the real intent model on the fixed cases and saves the per-case results and the overall verdict as JSON." | Added `scripts/eval_chat.py`, which calls the real intent model and saves per-case results and a verdict; [eab64a0](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/eab64a0). |
| E03 | 10-31 | "The first run stopped on a Gemini API error. Distinguish invalid JSON from the model and network or server errors: count format errors as failed cases and retry infrastructure errors." | Classified invalid Gemini responses as format errors and retried infrastructure errors; [046fcac](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/046fcac). |
| E04 | 10-31 | "Rerun all 34 cases from the start with the fixed script and commit the result file as the official result. If any case fails, explain why." | Official run: 33/34 (97.06%), 0 critical and 0 format errors, PASS; [d16ae21](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/d16ae21). |
| E05 | 11-01 | "Apply the review comments on the #38 PR. Make the service and the evaluation script share the provider and model settings, record the provider, model and temperature actually used, add an option that only shows the configuration without exposing the API key, and an option that stops before any model call when the configuration differs from the deployment." | Shared `model_config()` between service and runner, recorded provider/model/temperature, added `--show-config` and expected-provider checks; [ad416e4](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/ad416e4). |

### PR #41 · ViewModel unit tests: Chat, Home (issue #40)

| ID | Date | Prompt | Outcome |
|---|---|---|---|
| T01 | 10-31 | "Context: in Iteration 2 the ViewModels were below their coverage target. Task: add kotlinx-coroutines-test and write JVM unit tests for ChatViewModel, HomeViewModel and CodiBookViewModel. Check the loading, success, failure, retry and saving state transitions, with MockWebServer in place of the server." | Added `kotlinx-coroutines-test`, `RoutedServer`, and 20 Chat, 14 Home and 4 Codibook ViewModel tests; [cd2e281](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/cd2e281). |
| T02 | 10-31 | "Running createDebugUnitTestCoverageReport ended in a Gradle daemon error. Check whether the generated coverage report can still be used." | Clarified whether the generated coverage reports were usable after the local Gradle daemon error. |
| T03 | 11-01 | "The documentation calls HomeViewModel 97 % and ChatViewModel 96 % line coverage, but that does not seem to match the report. Check the JaCoCo report columns and the XML counters, and correct it." | Corrected Home 97% / Chat 96% from line to instruction coverage after comparing the JaCoCo columns, XML counters and screenshots; class line coverage is 100%. |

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

Selected prompts from the fitting collaboration, grouped by topic from late October to 2026-11-05.

| ID | Topic | Prompt | Outcome |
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

Selected prompts from the PR #46 experiment and PR #49. Times are KST; outcomes summarize the subsequent work. G01–G02 cover the earlier PR #46 experiment; J01–J06 cover PR #49.

### Image-output refinement during PR #46 (11-02)

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| G01 | 11-02 13:59 | "Before building the full screen and API, run a small experiment: can Gemini image editing turn a garment in a worn photo into a flat-lay image? Do not confuse the garment analysis model with the image editing model, and compare whether the features visible in the original are preserved." | Set up the image-generation experiment and the original-feature comparison criteria. |
| G02 | 11-02 15:22 | "The current result only cuts out the visible pixels of the worn garment. The wardrobe image we want looks as if that one garment were taken off, laid flat and photographed. Use the segmentation only as the input to regenerating the image. Show the original, the segmentation and the regenerated image side by side, and mark the parts hidden in the original as estimated." | Clarified the role of segmentation, the expected flat-lay output and the visual review method for the following experiment. |

### PR #49 · OpenRouter analysis and validation (11-03)

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| J01 | 11-03 18:33 | "Garment photo analysis and garment detection in worn photos use the server's Gemini key, not OpenRouter. Is that a problem? It is a free key, so several people registering at once may hit the rate limit." | Raised the quota concern in the existing analysis paths. |
| J02 | 11-03 18:33 | "That is why we want to use OpenRouter. Switch those paths as well." | Implemented the provider change in [PR #49](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/49). |
| J03 | 11-03 19:17 | "That PR is already merged, so open a new one." | Opened the follow-up separately from PR #46; the request was repeated at 19:23. |
| J04 | 11-03 19:26 | "So we no longer use Gemini at all?" | Clarified the difference between the API provider and the Gemini model used through it. |
| J05 | 11-03 19:37 | "Add this test photo to the emulator's gallery." | Made the supplied photo selectable in the app. |
| J06 | 11-03 19:39 | "The app shows the error 'analysis result could not be read, please try the photo again'. Find out why." | Found and corrected the validation that rejected a distinct skirt and trousers; added a regression case. |
