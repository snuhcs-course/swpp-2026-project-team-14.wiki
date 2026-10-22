# AI Collaboration Report – Iteration 2

## Document Revision History

| Version | Date | Author | Changes |
|---|---|---|---|
| 0.1 | 2026-10-16 | Hyeon U Jeong | Created the Iteration 2 report for login, account-scoped storage, guest imports, My Profile and onboarding, with prompt revisions, observed errors and human decisions. |
| 0.2 | 2026-10-20 | Dongkun Moon | Added the outfit recommendation report (P20, P21): where AI was used, prompts, results, errors, prompt revisions and decisions. |
| 0.3 | 2026-10-20 | Dongkun Moon | Put both members' sections in the same layout: member heading with a summary table, items a)–f), matching table columns and a Takeaways heading. Wording unchanged. |
| 0.4 | 2026-10-22 | Dongkun Moon | Added the end-of-iteration work to the outfit recommendation section: coverage tooling and Testing Documentation (P29), wiki diagrams, code reviews and branch clean-up, with new rows in a)–f) and Prompt Log entries R49–R63. |
| 0.5 | 2026-10-22 | Ki Hwan Kim | Added the infrastructure (PR #27) and testing follow-up (PR #30) section, with Prompt Log entries K01–K05. |
| 0.6 | 2026-10-22 | Juhyeon Choi | Added the conversational outfit editing report (PR #28): interaction design, natural-language edit interpretation, integration with the recommendation engine, multi-turn state corrections, testing documentation and Prompt Log entries C01–C15. |

---

## Login and onboarding (P18, P19) — Hyeon U Jeong

| | |
|---|---|
| **Scope** | P18 login screen · P19 onboarding screens and user-flow test |
| **Tool / model** | Codex (OpenAI), with access to the repository, the terminal and the connected phone |
| **Period** | 2026-10-14 ~ 2026-10-16 |
| **Merged work** | [PR #26](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/26), squash commit [e21d6a4](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/e21d6a494e620e04d98fff91a8b79a9ddb75ca79) |
| **Full prompt log** | [[Iteration 2 – Prompt Log]] (16 selected entries, L01–L28) |

### a) Where AI was used

I used **Codex (OpenAI)** to develop the login feature across the existing Android app and Django backend, then revise it after testing the connected phone. The work began with requirements on October 14 and continued through implementation, review and documentation on October 16, 2026. This report covers my contribution as **Hyeon U Jeong**.

The feature was merged into `develop` through [PR #26](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/26), squash commit [e21d6a4](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/e21d6a494e620e04d98fff91a8b79a9ddb75ca79). Codex could inspect/edit the repository, run checks, build/install the app and operate the connected Android device. Image generation was used for approved concept images and onboarding artwork. Body and garment analysis reused the existing implementation.

| Area | Files | Evidence |
|---|---|---|
| Requirements and design | `docs/login/README.md`, approved concepts, feature instructions | [2b9accb](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/2b9accb); L01–L02, L04, L06–L08 |
| Authentication, ownership and request validation | `backend/apps/users/`; owner foreign keys in `apps/wardrobe/models.py` and `apps/outfits/models.py` | [81ca2f5](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/81ca2f5); L10 |
| Device persistence and identity separation | `data/LocalUserStore.kt`, `BodyProfileStore.kt`, `ui/StyleMateApp.kt` | [1373c3a](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/1373c3a), [7715550](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/7715550); L04, L12 |
| Login UI, encrypted sessions and My Profile | `data/AuthRepository.kt`, `AuthSessionStore.kt`, `ui/profile/AuthScreens.kt`, `AuthViewModel.kt`, `MyProfileScreen.kt` | [1271c3c](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/1271c3c), [7715550](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/7715550); L02, L15 |
| Explicit guest imports | `backend/apps/users/imports.py`, `data/GuestImportRepository.kt`, `ui/profile/GuestImportViewModel.kt`, `GuestImportDialog.kt` | [a225c60](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/a225c60); L17–L18 |
| Eight-step onboarding and preference drafts | `ui/profile/OnboardingScreen.kt`, `BodyProfileViewModel.kt`, existing wardrobe editor and local store | [ea4bbb4](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/ea4bbb4), [490fcab](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/490fcab); L21–L22, L26–L28 |
| Integration review and documentation | Account pagination, outfit/garment integrity, input bounds, tests and Wiki requirements/design | [aad9b75](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/aad9b75), [Wiki revision](https://github.com/snuhcs-course/swpp-2026-project-team-14/wiki/_compare/d4d5e2f49e5d5d636efa272c73cc4a66ebd82929...b5466065600ada6be601f95b6fec2fd6d5726f5c) |

Android paths beginning with `data/` or `ui/` are relative to `frontend/app/src/main/java/com/swpp/stylemate/`. Prompt IDs in [[Iteration 2 – Prompt Log]] retain their original numbering after selection.

I retained the decisions about required information, account/guest behavior, feature boundaries and acceptable UI. For example, I excluded social login and password recovery, permitted a one-time cleanup of legacy unowned data, rejected unnecessary legacy compatibility layers, and chose manual import instead of a popup at every login. Codex implemented these decisions and prepared changes for my review.

### b) Prompt history

The linked [[Iteration 2 – Prompt Log]] contains 16 selected requests. The Korean prompts are edited summaries of actual messages, with spelling and informal wording normalized; they are not verbatim quotations. Dates and times come from the session record in KST. Outcomes summarize the resulting work and can include follow-up turns.

| Date | Stage | Prompt |
|---|---|---|
| 10-16 | Storage boundary (L04) | 기존 로컬 저장과 신규 DB가 충돌하면 신규 구현을 우선해주세요. 기존 DB 호환성만을 위해 불필요한 파일이나 이중 저장 구조를 추가하지 마세요. |
| 10-16 | Device-discovered bug (L15) | 비밀번호 확인 오류를 고친 뒤 가입하면 로그인 응답을 읽지 못한다고 나옵니다. 다시 가입하면 이미 존재하는 아이디라고 하고 로그인도 되지 않습니다. 원인을 확인하고 수정해주세요. |
| 10-16 | Import behavior (L17) | 로그인할 때 가져오기 창을 자동으로 띄우지 말고, 로그인한 뒤 사용자가 필요할 때 직접 눌러 가져오도록 바꿔주세요. |

### c) What AI did well

| Case | Evidence | Effect |
|---|---|---|
| **Connected authentication to the data lifecycle.** | `User`, hashed expiring tokens, required garment/outfit owners, `AccountAccess`, encrypted session storage; [81ca2f5](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/81ca2f5), [7715550](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/7715550) | The work covered startup restoration, logout, expiration, old-session responses and account switching, rather than stopping at login forms. |
| **Reused existing storage and feature flows.** | `LocalUserStore`, the existing `OutfitItem` relation, body analysis and garment editor; [1373c3a](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/1373c3a), [ea4bbb4](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/ea4bbb4) | Guests could save locally and complete optional onboarding without a second app, backend or legacy compatibility store. |
| **Implemented recovery around explicit imports.** | Account-specific UUID mapping, conflict/version checks and local receipts; [a225c60](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/a225c60) | The user chooses replacements, guest originals remain, and retries can resume unfinished work without duplicating confirmed records. |
| **Converted review findings into regression checks.** | Datetime-response tests, bounded pagination, invalid UUID handling and category-change restrictions; [7715550](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/7715550), [aad9b75](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/aad9b75) | Concrete failures received targeted corrections, including requests that otherwise failed at integration boundaries. |

The final feature record reports **111 Django tests, 142 pytest tests and 108 Android unit tests**, Android builds/lint and device flows, with GitHub CI passing for feature head `490fcab`. These are suite totals, not counts of tests newly added by this feature. Lint still had 23 existing warnings. A local onboarding persistence test failed once, then passed in isolation and on the full rerun without a code change. These checks do not establish a complete security audit or live MySQL concurrency validation; new body/garment AI accuracy and real AR capture were also outside these checks. See the [merged validation record](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/e21d6a494e620e04d98fff91a8b79a9ddb75ca79).

### d) Hallucinations and errors

The main recorded problems were integration failures and UI mismatches. The following distinguishes observed defects from later changes to my requirements.

| What the AI asserted | Why it was wrong | How it was caught | Cost |
|---|---|---|---|
| **The app rejected Django's successful authentication response.** The expiry parser used `Instant.parse` for a timestamp containing `+00:00`. | Registration could create the account on the server while the app reported failure. Retrying registration then found a taken ID. | I reported the mismatch/registration/login sequence on the phone (L15). | Switched to offset-aware parsing and added tests using the actual Django response format, including correction after a password-confirmation error; [7715550](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/7715550). Existing response tests had not caught this contract mismatch. |
| **Initial account data paths had incomplete bounds and pagination/integrity handling.** | Larger responses could exceed the app limit; editing a page-boundary item could duplicate or break the next page; a category change could invalidate an outfit link. | I requested a codebase review and a second review, then limited corrections to login-related integration. | Added bounded pages with stable cursor boundaries, matching request limits, ownership/category checks and regression tests; [aad9b75](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/aad9b75). This required another review/fix cycle after the initial flow worked. |
| **Some concept/implementation choices did not match the interaction I wanted.** Headers/skip actions were inconsistent, the fit step initially selected regular, and Step 6's count display was too crowded. | Passing functional checks did not make the screen acceptable. | I compared the concepts and tried the phone screens (L22, L26–L28). | Unified the header and upper-right skip, allowed an empty fit draft with regular applied on continue, and used three equal-width count columns with visual dividers; [ea4bbb4](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/ea4bbb4), [490fcab](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/490fcab). |

Moving import to an explicit user action was a product-policy refinement (L17), not evidence that AI ignored an already fixed requirement. No measured time-saving or productivity percentage was recorded.

### e) Prompt revisions

**1. Make the import trigger explicit**

| | Prompt | Result |
|---|---|---|
| **Before** (10-16, L06) | 기존 데이터는 보존할 필요가 없습니다. 로컬 데이터를 가져오고, 계정과 겹치면 교체 여부를 확인하도록 해주세요. | Defined import/conflict behavior, but did not settle the final trigger and placement. |
| **After** (10-16, L17) | 로그인할 때 가져오기 창을 자동으로 띄우지 말고, 로그인한 뒤 사용자가 필요할 때 직접 눌러 가져오도록 바꿔주세요. | Login stopped initiating the dialog. Later prompts placed the import icon beside the My Profile title; confirmation precedes upload. |

**Why it worked:** the follow-up separated authentication from a potentially surprising upload and specified who starts it, including use on another phone.

**2. Define the fit-selection behavior precisely**

| | Prompt | Result |
|---|---|---|
| **Before** (10-16, L07) | 8페이지 온보딩을 로컬 저장에 연결하고 로그인은 선택 사항으로 해주세요. | Established the setup flow, while the exact initial fit-selection behavior remained to be refined. |
| **After** (10-16, L22) | Step 2는 처음부터 레귤러를 강제 선택하지 말고 자유롭게 선택하게 하되, 아무것도 고르지 않고 다음을 누르면 레귤러를 적용해주세요. | An empty fit draft could be restored; regular was applied on continue rather than shown as a forced initial selection. |

**Why it worked:** the follow-up distinguished an empty editable draft from the default value saved when continuing.

### f) Manual fixes and why

Implementation corrections in this recorded workflow were made through Codex follow-up prompts. My contributions were product decisions, device feedback and approval of the changes; the record does not establish separate hand-edited fixes by me.

| What I decided | Why |
|---|---|
| Defined ID/password-only accounts, minimum user data, no recovery flow and optional login | These decisions set the product scope rather than following automatically from the framework. |
| Set the data transition policy | I allowed cleanup of legacy unowned data while requiring new user data to be preserved, and rejected unnecessary compatibility layers. |
| Chose manual import and conflict replacement rules | The acceptable cross-device experience and overwrite policy needed an explicit user decision. |
| Tried the registration/onboarding screens and reported failures | The successful-server/failed-app registration case and visual layout problems became clear during actual use. |
| Supplied references, chose the common theme and specified exact UI corrections | Automated tests could check selection or navigation, but could not decide that the card was too tall or the count row was visually crowded. |
| Unlocked the phone, authorized test-data resets, and reviewed publication | Device access, destructive resets of disposable data, and commit/merge/Wiki publication were explicit human decisions. |

### Takeaways for Iteration 3

Test the real response contract early, agree on guest/account and import rules before polishing screens, and include large lists, interrupted requests and account changes in integration checks. Keep implementation status and review scope explicit in shared documentation. See [[Iteration 2 – Prompt Log]] for the selected requests and outcomes.

---

## Outfit recommendation (P20, P21) and testing (P29) — Dongkun Moon

| | |
|---|---|
| **Scope** | P20 integrate the recommendation model for outfit suggestions · P21 retrain the model on top+bottom outfits · P29 coverage tooling and Testing Documentation · end-of-iteration wiki diagrams, code reviews and branch clean-up |
| **Tool / model** | Claude Code (Anthropic), Claude Opus 5.5, used as a coding agent in the local repository |
| **Period** | 2026-10-07 ~ 2026-10-22 (groundwork on 10-07 and 10-08, just before Iteration 2 started) |
| **Merged work** | [PR #25](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/25), merged as [b3acbc5](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/b3acbc5); [PR #30](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/30), merged into `develop` as [bc54db0](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/bc54db0) |
| **Full prompt log** | [[Iteration 2 – Prompt Log]] (entries R01–R63) |

### a) Where AI was used

| Area | Files | Evidence |
|---|---|---|
| Recommendation engine: candidate checks, scoring (compatibility 30 %, body/fit 25 %, colour, weather and taste 15 % each) and ranking | `backend/recommendation/search.py` ([L39](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/b3acbc5d2d62fbae96b790dd05b41c3ac76b1a0c/backend/recommendation/search.py#L39)), `compat.py`, `masked.py`, `weather.py` | [9c85272](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/9c85272) |
| K-Fashion pipeline: reading 1,088,781 labels, removing repeated product shots (352,673 training outfits), PMI statistics, the team-proposed masked attribute transformer exported to ONNX, FITB evaluation | `backend/scripts/kfashion/`, `backend/recommendation/models/` | [9c85272](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/9c85272) |
| P21: training on outfits with both a top and a bottom, and the comparison on the same questions | `train_masked.py` ([L230–239](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/b3acbc5d2d62fbae96b790dd05b41c3ac76b1a0c/backend/scripts/kfashion/train_masked.py#L230-L239)), `eval_masked.py` | [9c85272](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/9c85272) |
| Garment labels from the garment's measurements and the user's body, labels API and `labels` column | `backend/recommendation/labeling.py`, `backend/apps/wardrobe/` | [c7b3d99](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/c7b3d99) |
| Outfit tables and APIs: recommend, 코디북, feedback, weather | `backend/apps/outfits/` | [cf3a4a1](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/cf3a4a1) |
| Android: home "오늘의 코디", 코디북 tab, "내 몸 기준 라벨" review | `ui/home/`, `ui/wardrobe/GarmentLabels.kt` | [1e62f20](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/1e62f20) |
| Registration: front photo for tops and outerwear, one Gemini call that also suggests subcategory, styles, details and visible materials, a single fit control, the AR garment type passed on | `apps/wardrobe/analysis.py`, `ui/wardrobe/FrontPhoto.kt`, `GarmentEditor.kt`, `data/wardrobe/CaptureType.kt` | [eefd936](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/eefd936), [3982c35](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/3982c35) |
| Documents: `docs/recommendation/`, wiki Requirements and Specifications (0.5, 0.6) and Design Documentation (0.4, 0.5) | | [f3a46cf](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/f3a46cf); wiki 12afc81, 9e3692d |
| Real-phone test of the integrated app for the demo video (Galaxy S22 over USB, local server) | local settings outside the repository | Prompt Log R29–R44 |
| Men's training data feasibility test | kept outside the repository (AI Hub data) | Prompt Log R28 |
| Coverage tooling: statement and branch coverage with coverage.py and JaCoCo, tables per backend component and Android layer, CI run summary and report artifacts | `backend/.coveragerc`, `backend/scripts/coverage_by_component.py`, `frontend/scripts/coverage_by_layer.py`, `.github/workflows/` | [PR #30](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/30), [f4b15b3](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/f4b15b3) |
| Test runs and the Testing Documentation: backend, JVM unit and emulator device tests, coverage targets and results | wiki Testing Documentation | wiki 2b9200c |
| Wiki clean-up: member names removed from the headings; my five diagrams redrawn with hand-placed layouts (SVG and PNG) | wiki Design Documentation and Requirements 0.7 | wiki ed2e4f3, abfc59c, b4fc1c4 |
| Code reviews written from the team-chat discussions; branch clean-up and the `iteration-2-demo` branch | comments on PR #2, #18, #20, #26, #27 and #28 | Prompt Log R51–R55 |

Android paths are relative to `frontend/app/src/main/java/com/swpp/stylemate/`. Every new code file in PR #25 carries an `AI-generated with Claude Code … reviewed by Dongkun Moon` header.

**Deliberately not done by AI**
- **Product decisions:** recommend only from the user's own wardrobe and use K-Fashion only for training; require a front photo for tops and outerwear; keep one fit control; keep the full-data model after P21; keep the K-Fashion terms as they are (no display names); no care-label photo.
- **Review and merge:** Hyeon U reviewed PR #25, fixed the label-to-model mismatches in [28942eb](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/28942eb) and merged it.
- **PR #30:** Hyeon U and Kihwan reviewed it, and Kihwan fixed the layer filter and two unstable tests in [bfe69cd](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/bfe69cd). I merged it into `develop` after the team agreed on the merge order.
- **Teammates' work:** the failing device test and the flaky import test belong to Kihwan's code, so they were reported, not edited. Hyeon U's diagrams were left for him to redraw.
- **Checks on a real device:** I registered garments with AR capture and the front photo on my phone (10-17).
- **Publishing:** I read every issue and PR text before it was posted.

### b) Prompt history

Representative prompts, as recorded in the [[Iteration 2 – Prompt Log]]:

| Date | Stage | Prompt |
|---|---|---|
| 10-12 | Integration (R16) | "Context: Iteration 2 has started … Task: move the model from our test server into the app on a new branch. Constraints: K-Fashion is training data only; recommendations come from the garments the user has registered; label each new garment from its measurements and the body profile and let the user review the labels before saving; reuse Hyeon U's registration screen; follow the attached mock-up's style; leave chat out." |
| 10-12 | Registration (R21) | "Implement now and tell Hyeon U afterwards: (1) add a front photo; (2) let the same Gemini call suggest the subcategory, styles and details; (3) merge the two fit controls into one; (4) pass on the garment type chosen during AR capture instead of discarding it; (5) finally, verify the whole app for errors." |
| 10-13 | Men's data (R28) | "Context: our model is trained only on women's clothing. Task: as a separate test, check whether men's clothing can be learned from labelled data in the same way. First check whether crawling, preprocessing and labelling Musinsa data is feasible; if not, find another source our model can learn from." |
| 10-21 | Wiki and reviews (R54) | "Context: [team chat export, course guidelines and the TA feedback]. Task: remove every member name from the wiki section headings; redraw all diagrams so that they read on a white background and attach PNGs; draft code reviews from the team chat in a short, natural tone, in the past tense because the PRs are already merged." |
| 10-22 | Testing (R55) | "Post the code reviews in English. Then complete my wiki parts and the remaining Iteration 2 work, starting with testing according to these guidelines." |
| 10-22 | Diagrams (R59) | "My redrawn diagrams look unprofessional and unnatural, especially the lines. Check them properly and redraw them." |

### c) What AI did well

| Case | Evidence | Effect |
|---|---|---|
| **Turned 1.09 M K-Fashion labels into a trained, evaluated model.** It read the labels straight from the zips, removed repeated shots of one product, trained the team-proposed masked transformer and measured it with a fill-in-the-blank test (hide the top or the bottom, pick it back among 4). | `backend/scripts/kfashion/`; `masked_vocab.json` (`fitb_top_bottom`) | App score 48.8 % vs PMI alone 44.5 % vs chance 25 %, on 5,000 validation outfits |
| **Ran P21 as a controlled experiment.** The top+bottom retraining ran in the background while other work continued, and both models answered the same 5,000 questions. | `eval_masked.py`; table in [PR #25](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/25) | 48.5 % vs 48.8 %, so the existing model stayed; about 1 h of work against 3 h planned |
| **Delivered P20 across backend, app and docs in one PR, with tests.** | [PR #25](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/25), 7 commits | 135 pytest, 54 Django, 60 Android unit and 23 UI tests passed; CI green on the first run |
| **Checked Gemini's new fields against ground truth before shipping.** It ran the extended prompt on 4 K-Fashion photos with known labels. | 10-12 session (R21) | Subcategory 4/4; one neckline error (a V-neck read as round) found before users saw it |
| **Diagnosed the real-phone setup from logs.** "Analysis fails" had four separate causes: the HRNet model missing locally (it is created only at Docker build), Gemini timeouts and 503 "high demand", a dropped USB link, and a stopped server. | Prompt Log R35–R44 | Demo recorded the same day; local timeout 30 → 40 s and local model `gemini-3.5-flash-lite` (1.7–2.8 s instead of 3.4–5.7 s), team code unchanged |
| **Found why a device test failed without changing it.** On the emulator, `OnboardingTest` looked for the label `키 (cm)` while the screen shows `키 (cm) *`. It confirmed that the corrected label makes the test pass, then reverted its change. | wiki Testing Documentation | Reported to the owner; Kihwan applied the fix in [bfe69cd](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/bfe69cd) |
| **Traced a flaky Django test to the clock.** The import version is `updated_at`, and Python 3.11 on Windows moves the clock in steps of a few milliseconds, so a quick second save kept the same version. | wiki Testing Documentation | Kihwan made the test independent of the clock in [bfe69cd](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/bfe69cd) |
| **Kept the demo APK unchanged.** It noticed that device-test coverage instruments the debug APK itself and made it opt-in. | `frontend/app/build.gradle.kts` (`-PandroidTestCoverage`) | The APK used for demos carries no JaCoCo instrumentation |

### d) Hallucinations and errors

| What the AI asserted | Why it was wrong | How it was caught | Cost |
|---|---|---|---|
| Three label and UI rules: the label editor could keep its state between visits; palette colours map to K-Fashion colours by nearest Lab distance; a top longer than 1.6× the torso is "롱". | Unsaved edits leaked into the next garment; the palette's green became 카키; ordinary T-shirts were labelled long. | My emulator checks (10-12) | Fixed before the PR: a fresh state per visit ([`GarmentLabels.kt` L121–126](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/b3acbc5d2d62fbae96b790dd05b41c3ac76b1a0c/frontend/app/src/main/java/com/swpp/stylemate/ui/wardrobe/GarmentLabels.kt#L121-L126)), the palette's own mapping first ([`labeling.py` L82–85](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/b3acbc5d2d62fbae96b790dd05b41c3ac76b1a0c/backend/recommendation/labeling.py#L82-L85)), threshold 1.7 ([L136](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/b3acbc5d2d62fbae96b790dd05b41c3ac76b1a0c/backend/recommendation/labeling.py#L136)) |
| The saved labels match the model's input. | Five mismatches: sub-colour order, the confirmed season ignored, 하운즈 투스 written with a no-break space in K-Fashion, the category not validated, saving allowed while labels were still being computed. | Hyeon U's review | Fixed by Hyeon U in [28942eb](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/28942eb) before the merge |
| A labelling schema with one shape per garment slot (about 700 values) would work with Gemini. | Gemini rejected it as "invalid argument", and also rejected `maxItems` on a list of objects. | A test request with a drawn picture, then narrowing it down | About 20 min; one shared garment shape |
| "Enter a weight such as 55 kg" for the demo body photos. | The synthetic demo bodies have no true weight, and weight changes the correction. | My follow-up question (R34) | Corrected in the next answer: leave it empty |
| "Put the pictures in my wardrobe and my gallery" meant copying them to the gallery. | Copying photos does not register garments. | I saw an empty 옷장 (R43) | One more round trip; 49 garments then registered through the API |
| A back-merge of `main` into `develop` was needed. | It relied on a note an earlier session had written, not on a team decision. | I asked whether it had checked our team chat (R46) | Proposal dropped; no change made |
| Classes whose names start with `BuildConfig`, `R` or `ComposableSingletons` are generated (written as a prefix test). | The test also dropped every app class whose name starts with R (`RemoteBodyAnalyzer`, `ReviewScreen`, …), so the Android layers were under-counted (data 1,223 lines instead of 1,305). | Kihwan's review of PR #30 | Fixed by Kihwan in [bfe69cd](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/bfe69cd) and [b14de4f](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/b14de4f); wiki numbers updated |
| "Redraw all diagrams" meant every diagram on the page. | 7 of the 12 were Hyeon U's. | I asked who had made them (R57) | Hyeon U's restored (wiki abfc59c); he redrew his own |
| Mermaid's automatic layout was good enough for "professional" diagrams. | Curved and crossing connectors, lines through boxes and group titles. | My visual check (R59) | Redrawn as hand-placed SVG (wiki b4fc1c4) |

### e) Prompt revisions

**1. What the recommendation picks from**

| | Prompt | Result |
|---|---|---|
| **Before** (10-08, R04) | "… the K-Fashion dataset (AI Hub) will be the garment database. Task: decide what criteria each garment should be scored on …" | A prototype that recommended K-Fashion catalogue garments (20,000 cut-outs) |
| **After** (10-12, R16 and R17) | "Constraints: K-Fashion is training data only; recommendations come from the garments the user has registered … Correction: recommending from the user's own wardrobe was always the goal." | Wardrobe-only engine with label review at registration ([PR #25](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/25)) |

**Why it worked:** it separated the training data from what the user sees. My first prompt mixed the two because I had misread the team's goal.

**2. Registration changes**

| | Prompt | Result |
|---|---|---|
| **Before** (10-12, R17–R18) | "Which attributes should be checked when the photo is taken? Must the user enter them by hand?" | Explanations and options, but no change |
| **After** (10-12, R21) | "Implement now: (1) add a front photo; (2) … (3) merge the two fit controls into one; (4) pass on the garment type chosen during AR capture; (5) verify the whole app." | All four changes in one pass, after three clarifying questions ([eefd936](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/eefd936), [3982c35](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/3982c35)) |

**Why it worked:** each numbered item was a decision that could be checked, so the agent only had to ask about the details left open.

**3. Wiki diagrams**

| | Prompt | Result |
|---|---|---|
| **Before** (10-21, R54) | "Redraw all diagrams so that they read on a white background and attach PNGs." | All twelve diagrams re-rendered with Mermaid's automatic layout, Hyeon U's included |
| **After** (10-22, R58 and R59) | "Keep today's redraw only for my diagrams and put Hyeon U's back as they were … My redrawn diagrams look unprofessional and unnatural, especially the lines. Check them properly and redraw them." | My five diagrams redrawn by hand with right-angle connectors; Hyeon U's left to him |

**Why it worked:** the second prompt limited the scope to my own diagrams and named a concrete problem, the lines, that could be checked in the picture.

### f) Manual fixes and why

I did not edit code by hand this iteration. Every problem above could be shown on the emulator, the phone or in tests, so prompting with that evidence was faster than editing. The one hand-made fix was Hyeon U's review commit [28942eb](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/28942eb). My own work was the decisions:

| What I decided | Why |
|---|---|
| Recommend only from the user's wardrobe; K-Fashion is for training only | The product goal; recommending outside garments stays an optional later feature |
| Keep the full-data model after P21 | The retrained model was not better on any measure (48.5 % vs 48.8 %) |
| Front photo for tops and outerwear; one fit control | The back photo hides necklines and prints, and two fit controls showed conflicting values |
| No display names for K-Fashion terms; no care-label photo | The saved values must stay identical to the training vocabulary; a care-label photo adds a step for little gain |
| AI Hub data and the men's-data test stay outside git | AI Hub forbids redistribution and the repository is public |
| Coverage targets: business logic C0 ≥ 90 % and C1 ≥ 80 %, Android ViewModels 60 % / 40 %, Android UI C0 ≥ 40 % | The lecture's reference points (60 % acceptable, 75 % commendable, 90 % exemplary): business logic higher, UI lower |
| Merge PR #30 into `develop`, not `main` | The team's merge order: `develop` first, so that the chat PR can be updated on the login-required code |
| Report teammates' failing tests instead of fixing them | The tests belong to their code; Kihwan fixed them in the same PR |

### Takeaways for Iteration 3

- **State what is training data and what the user sees in the first prompt,** and have the agent restate the goal before it builds.
- **Test the hand-off between features**, here saved labels → model input, with a test that loads a saved garment into the model.
- **Run the whole flow on a real phone before opening the PR,** not after the merge: the missing HRNet model and Gemini latency only showed up there.
- **Prepare the Iteration 3 AI evaluation now:** a frozen set of at least 30 cases with thresholds committed before results.
- **Check who made something before a bulk edit,** and limit the prompt to my own parts.
- **Spot-check generated tooling against known cases:** listing a few known classes per layer would have caught the R-prefix filter before the review did.

---

## Infrastructure (PR #27) and testing follow-up (PR #30) — Ki Hwan Kim

| | |
|---|---|
| **Scope** | Deployment infrastructure for the login-required app (PR #27) · test and coverage fixes and the review follow-up on PR #30 · checking the branches of PR #28 and PR #30 before the merge |
| **Tool / model** | Codex (OpenAI) for PR #27 and the PR #30 test fixes; Claude Code (Anthropic, Claude Opus 5.5) for the review follow-up and the branch check, after the Codex session ran out of tokens on 10-22 |
| **Period** | 2026-10-17 ~ 2026-10-22 |
| **Merged work** | [PR #27](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/27) ([a695449](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/a695449)); on [PR #30](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/30): [bfe69cd](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/bfe69cd), [b14de4f](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/b14de4f), [886a814](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/886a814) |
| **Full prompt log** | [[Iteration 2 – Prompt Log]] (entries K01–K05) |

### a) Where AI was used

| Area | Files | Evidence |
|---|---|---|
| Kubernetes manifests for the login-required backend: MySQL, storage, ingress, config and the backend Deployment | `infra/apps/mysql.yaml`, `storage.yaml`, `ingress.yaml`, `config.yaml`, `backend.yaml` | [a695449](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/a695449), Prompt Log K01–K02 |
| PR #30 test fixes: re-running the coverage, the R-prefix layer filter, the clock-dependent import test and the `OnboardingTest` label | `frontend/scripts/coverage_by_layer.py`, `backend/apps/users/test_imports.py`, `OnboardingTest.kt` | [bfe69cd](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/bfe69cd), Prompt Log K03 |
| PR #30 review follow-up: backend CI split into separate steps so that the coverage report is built even when a test fails | `.github/workflows/backend-ci.yaml` | [886a814](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/886a814), Prompt Log K04 |
| Branch check: the bases of PR #28 and PR #30, and a trial merge of PR #28 against `main` | — | Prompt Log K05 |

**Deliberately not done by AI**
- **Server installation:** K3s and Argo CD were installed on the school server by hand (see f).
- **Merge order:** PR #30 → `develop`, then PR #28 synced and merged, then `develop` → `main` was a team decision.
- **Review:** I read every change before committing it and every PR comment before posting it.

### b) Prompt history

Representative prompts, as recorded in the [[Iteration 2 – Prompt Log]]:

| Date | Stage | Prompt |
|---|---|---|
| 10-17 | Infrastructure (K02) | "아니 자꾸 왜 서버 사양을 확인하려 하는거야... 텅빈 서버인데 k3s / argoCD 연동하는 명령어만 알려줘. 서버 사양 확인하는 명령어 말고, 설치하는 명령어만 줘." |
| 10-22 | Test fixes (K03) | "현재 추가된 Testing Coverage 관련 항목을 재실행해서 수치 맞는지 확인해주고, 또 카톡으로 담당자가 애뮬레이터로 기기 테스트를 돌려보니 OnboardingTest가 라벨 차이(키 (cm) *)라서 실패한다고 하는데, 이러한 테스트 충돌 부분에 대해서 알려주고 어떻게 재구성하면 될지 파일 수정 후 변경사항 나에게 보고해. 내가 보고 커밋할게." |
| 10-22 | Review follow-up (K04) | "코드리뷰에서 backend-ci.yaml을 어떻게 수정하길 바라는거야? 모든 별개의 step으로 분류하라는 내용이야? 그렇다면, 새로운 backend-ci.yaml 을 적절한 job의 분리로 다시 구성해줘." |
| 10-22 | Branches (K05) | "28번 PR이랑 30번PR(맞나?) 둘이 origin 상태가 다른것 같은데, 맞아? 확인해주고 어떻게 해결해야 할지 알려줘." |

### c) What AI did well

| Case | Evidence | Effect |
|---|---|---|
| **Explained both test conflicts and fixed the tests, not the app.** `OnboardingTest` searched for `키 (cm)` while the field is labelled `키 (cm) *` and sits below the fold; the import test saved twice inside one Windows clock step, so the version (`updated_at`) did not change. | [bfe69cd](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/bfe69cd), Prompt Log K03 | Label + `performScrollTo()`, and `updated_at` set one second later; device tests 39 passed, 0 failed |
| **Re-measured the coverage instead of reusing old numbers, and fixed the layer filter.** The prefix test for generated classes also dropped app classes starting with R (`RemoteBodyAnalyzer`, …); it now matches exact names. | `frontend/scripts/coverage_by_layer.py`, Prompt Log K03 | Backend 141 passed / 1 skipped, 110 Django OK; Android data 80.2 %, ViewModel 31.8 % → 33.9 %, UI 44.4 % |
| **Kept one job and split the steps.** Separate jobs would not share the coverage data file that pytest and the Django tests write together, so it split the step inside the `test` job and ran the later steps with `if: ${{ !cancelled() && steps.deps.outcome == 'success' }}`; it checked the YAML before I pushed. | [886a814](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/886a814), Prompt Log K04 | The coverage report now uploads when a test fails; CI green on the first push |
| **Confirmed the two PRs started from different bases.** PR #28 branched from the old `develop` (#26), PR #30 from `main` after #27; a trial merge showed 4 conflicting files and a guest path that #27 had removed. | Prompt Log K05 | Merge order: PR #30 → `develop`, the author synced `feature/chat`, then `develop` → `main` |

### d) Hallucinations and errors

| What the AI asserted | Why it was wrong | How it was caught | Cost |
|---|---|---|---|
| The school server's hardware had to be checked before installing K3s and Argo CD, so it sent CPU, memory and disk inspection commands first. | The server was empty and the install steps did not depend on its size. | The commands did not install anything | One round trip |
| After I asked for install commands only (K02), it still mixed inspection steps into the answer. | It repeated the same assumption instead of following the correction. | Reading the answer | Session abandoned; installed by hand |

### e) Prompt revisions

**1. Server installation**

| | Prompt | Result |
|---|---|---|
| **Before** (10-17, K01) | "학교 서버에 K3s랑 ArgoCD 설치하는 명령어 알려줘." | Hardware inspection commands first |
| **After** (10-17, K02) | "아니 자꾸 왜 서버 사양을 확인하려 하는거야... 텅빈 서버인데 k3s / argoCD 연동하는 명령어만 알려줘. 서버 사양 확인하는 명령어 말고, 설치하는 명령어만 줘." | Still mixed in inspection commands |

**Why it did not work:** stating that the server was empty and naming what to leave out was not enough; I switched to installing by hand (see f).

**2. Review follow-up**

| | Prompt | Result |
|---|---|---|
| **Before** (10-22, K04, first part) | "코드리뷰에서 backend-ci.yaml을 어떻게 수정하길 바라는거야?" | An explanation of why the report was missing |
| **After** (10-22, K04, second part) | "모든 별개의 step으로 분류하라는 내용이야? 그렇다면, 새로운 backend-ci.yaml 을 적절한 job의 분리로 다시 구성해줘." | The whole workflow file, with the steps split inside one job, ready to paste |

**Why it worked:** asking for the whole file instead of an explanation gave a change I could check line by line and paste as it was.

### f) Manual fixes and why

| What I did by hand | Why |
|---|---|
| Installed K3s and Argo CD on the school server | Codex kept asking for hardware details; running the known install commands myself was faster than another prompt |
| Reviewed the test fixes and committed them myself (K03) | I asked for a report of the changes first, so that I read every line before it reached `29-test-coverage` |

### Takeaways for Iteration 3

- **Describe the target environment in the first prompt** (for example, "an empty server, install only") so the agent does not stop to inspect it.
- **Ask for a report of the changes before committing,** as in K03, for anything that touches tests or CI.
- **Ask for whole files** when a change touches a config file, instead of a list of edits.

## Conversational outfit editing (PR #28) — Juhyeon Choi

| | |
|---|---|
| **Scope** | Conversational outfit editing: home-to-chat flow · natural-language edit interpretation · quick edit actions · garment locking · integration with the existing recommendation engine · chat testing and documentation |
| **Tool / model** | Codex (OpenAI), with access to the repository and local development environment; Gemini/OpenRouter used by the implemented feature for free-text intent interpretation |
| **Period** | 2026-10-18 ~ 2026-10-22 |
| **Merged work** | [PR #28](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/28), including [aa5d2ea](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/aa5d2ea), [6c578e2](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/6c578e2), [a6477af](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/a6477af), and integration commit [84689d3](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/84689d3) |
| **Full prompt log** | [[Iteration 2 – Prompt Log]] (15 selected entries, C01–C15) |

### a) Where AI was used

I used **Codex (OpenAI)** to inspect the existing recommendation and outfit flows, implement the conversational editing screen, connect natural-language requests to the existing recommendation engine, and revise the feature after testing multi-turn interactions.

The conversational feature does not introduce a separate recommendation algorithm. The existing wardrobe recommendation system remains responsible for selecting garments, while the conversational layer translates user requests into constraints that the recommendation system can use.

I defined the interaction rules, including how users keep garments, which state should persist between messages, how explicit UI locks should differ from one-request natural-language instructions, and when a model call was necessary. Codex implemented these decisions and helped trace unexpected behavior during testing.

| Area | Implementation / role | Evidence |
|---|---|---|
| Existing recommendation integration | Reviewed the recommendation API, outfit save flow and home entry point before implementing chat; reused the existing wardrobe recommendation engine instead of creating a separate recommender | Prompt Log C01–C03 |
| Home-to-chat interaction | Current outfit is brought into the conversational editing screen, where the user can request revisions and view the revised outfit | Prompt Log C04 |
| Garment keep/lock interaction | Garments explicitly tapped by the user are treated as persistent locks across subsequent edits | Prompt Log C05, C08 |
| Natural-language interpretation | Free-text requests such as "상의만 밝게", "바지는 그대로", and "출근용으로 바꿔줘" are interpreted as structured edit constraints rather than directly generating an outfit | [aa5d2ea](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/aa5d2ea), [6c578e2](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/6c578e2); Prompt Log C06, C09 |
| Quick edit actions | Deterministic button selections are converted directly into recommendation constraints instead of unnecessarily calling the language model | Prompt Log C07 |
| Chat UI and recommendation connection | Android chat UI, structured intent extraction and the wardrobe recommendation engine were connected into one editing flow | [a6477af](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/a6477af); Prompt Log C09 |
| Failure and retry behavior | Free-text interpretation uses the configured model path; failures remain retryable without requiring a separate rule-based fallback | Prompt Log C10 |
| Multi-turn state correction | Persistent UI locks were separated from temporary natural-language keep constraints after repeated conversations exposed incorrect state persistence | Prompt Log C11–C12 |
| Integration with login-required `develop` | Reviewed changed authentication and wardrobe paths and updated the chat branch against the latest `develop` | [84689d3](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/84689d3), [PR #28](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/28); Prompt Log C13–C14 |
| Testing documentation | Chat testing and coverage results were organized for the team's Testing Documentation, with the scope of each result stated separately | Prompt Log C15 |

**Deliberately not done by AI**
- **Interaction model:** I chose direct tap-to-lock for garments the user wants to keep, rather than requiring every constraint to be typed into chat.
- **Persistent vs temporary state:** I decided that an explicit UI lock persists across edits, while a sentence such as "바지는 그대로" applies only to that edit unless the user actually locks the garment.
- **Role of the language model:** free text is interpreted into structured constraints; the language model does not replace the existing recommendation engine.
- **Quick actions:** explicit button choices should not require a model request when their meaning is already deterministic.
- **Failure behavior:** I did not require a separate rule-based fallback for arbitrary free text when the configured model is unavailable.
- **Integration behavior:** the conversational feature had to work with the login-required wardrobe flow after the latest `develop` changes.

### b) Prompt history

Representative prompts, as recorded in the [[Iteration 2 – Prompt Log]]:

| Date | Stage | Prompt |
|---|---|---|
| 10-19 | Architecture (C03) | "현재 추천 시스템이 코디를 어떤 형태로 반환하고 저장하는지 확인해주세요. 채팅에서 코디를 수정할 때 별도 추천 로직을 만들지 않고 기존 추천 엔진을 재사용하려면 어떤 정보를 넘겨야 하는지도 정리해주세요." |
| 10-20 | Interaction design (C05) | "유지하고 싶은 옷은 사용자가 직접 터치해서 잠그게 해주세요. 타이핑할 내용은 최대한 줄이고, 채팅으로도 수정할 수 있어야 합니다." |
| 10-20 | Intent design (C06) | "채팅 요청을 바로 새로운 코디로 생성하지 말고 기존 추천 시스템이 사용할 수 있는 조건으로 해석해주세요. '상의만 밝게', '바지는 그대로', '출근용으로 바꿔줘'처럼 수정 대상, 유지 대상, 스타일 조건이 다른 요청을 구분할 수 있어야 합니다." |
| 10-20 | State semantics (C08) | "화면에서 직접 잠근 옷은 다음 대화에서도 유지하되, '바지는 그대로'처럼 채팅에서 말한 유지 요청은 그 수정에만 적용되게 해주세요. 직접 잠근 상태와 대화에서 나온 일회성 조건을 구분해야 합니다." |
| 10-21 | Real-use feedback (C12) | "하의를 잠그라고 한 적이 없는데 계속 잠깁니다. 잠금을 풀고 다음 대화를 넣어도 다시 잠기니, 실제 대화 내용을 보고 원인을 확인해주세요. 이전 메시지가 현재 잠금 상태를 다시 덮어쓰면 안 됩니다." |
| 10-22 | Integration (C14) | "PR #30이 들어간 최신 `develop`을 제 PR #28 브랜치에 반영해주세요. 로그인한 사용자의 옷장에서 추천을 불러오고 채팅으로 수정하는 흐름이 기존 기능과 함께 동작하는지도 확인해주세요." |

### c) What AI did well

| Case | Evidence | Effect |
|---|---|---|
| **Reused the existing recommendation system instead of duplicating it.** | Existing recommendation API and outfit flow reviewed before implementation; Prompt Log C01–C03 | Conversational editing became another way to specify recommendation constraints rather than a second, inconsistent recommendation system. |
| **Separated language understanding from garment selection.** | Structured intent extraction connected to the existing recommendation engine; [aa5d2ea](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/aa5d2ea), [6c578e2](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/6c578e2) | Requests such as changing only the top, keeping the pants or changing the occasion could be interpreted without giving the language model responsibility for selecting the final wardrobe items. |
| **Avoided unnecessary model calls for deterministic UI actions.** | Prompt Log C07 | Quick edit buttons can become recommendation constraints directly; free text remains the part that needs model interpretation. |
| **Helped trace a multi-turn state problem from actual behavior.** | Prompt Log C11–C12 | Repeated edits exposed that an earlier keep instruction could affect a later request after the visible lock had been removed. The state handling was revised around the intended interaction. |
| **Adapted the feature to the updated account and wardrobe flow.** | [84689d3](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/84689d3); Prompt Log C13–C14 | The chat feature was updated against the login-required `develop` instead of remaining tied to the older guest/account assumptions of its original branch. |

The most useful part of the AI-assisted workflow was tracing behavior across the chat UI, structured interpretation and the existing recommendation engine. However, the final interaction rules still required manual judgment: implementation alone could not decide whether a previous conversational instruction should remain active after the user visibly unlocked a garment.

### d) Hallucinations and errors

The main recorded problem was an incorrect interpretation of conversational state that became visible during repeated use.

| What the AI implemented or assumed | Why it was wrong | How it was caught | Cost |
|---|---|---|---|
| **A previous natural-language keep instruction could influence later edits.** | A phrase such as "바지는 그대로" was treated too much like persistent state. After the user manually unlocked the garment, an earlier message could effectively make it behave as locked again. | I repeatedly edited the outfit, unlocked the bottom and sent another request; the bottom continued to behave as if it were locked (C11–C12). | Required another debugging and correction cycle to separate UI lock state from per-request conversational constraints. |
| **The initial state model did not distinguish persistent locks and temporary text constraints clearly enough.** | Both express "keep this garment," but they have different lifetimes. Treating them as the same state produces surprising behavior across messages. | Actual multi-turn use of the chat screen rather than a single request exposed the difference (C11–C12). | The interaction rule was made explicit: UI locks persist; text keep instructions apply only to the current edit. |

This was an implementation/interaction error rather than a hallucinated external fact. It was difficult to catch from a single successful request because the incorrect behavior depended on the sequence of earlier messages and the user's later unlock action.

### e) Prompt revisions

**1. Separate persistent locks from conversational keep requests**

| | Prompt | Result |
|---|---|---|
| **Before** (10-20, C05) | "유지하고 싶은 옷은 사용자가 직접 터치해서 잠그게 해주세요. 타이핑할 내용은 최대한 줄이고, 채팅으로도 수정할 수 있어야 합니다." | Established tap-to-lock, but did not completely specify how a text request such as "바지는 그대로" should behave across later messages. |
| **After** (10-20, C08) | "화면에서 직접 잠근 옷은 다음 대화에서도 유지하되, '바지는 그대로'처럼 채팅에서 말한 유지 요청은 그 수정에만 적용되게 해주세요. 직접 잠근 상태와 대화에서 나온 일회성 조건을 구분해야 합니다." | Persistent UI locks and one-request conversational constraints became separate concepts. |

**Why it worked:** the revised prompt defined not only what "keep" means, but also how long each kind of keep instruction should remain active.

**2. Correct the behavior after real multi-turn use**

| | Prompt | Result |
|---|---|---|
| **Before** (10-21, C11) | "지금 구현된 채팅을 실제 사용 흐름처럼 여러 번 이어서 확인해주세요. '상의만 밝게' → '바지는 그대로' → 잠금 해제 → 다른 수정 요청처럼 이전 대화가 다음 수정에 잘못 영향을 주는 경우가 있는지도 봐주세요." | Multi-turn use exposed that an earlier keep instruction could still influence a later edit. |
| **After** (10-21, C12) | "하의를 잠그라고 한 적이 없는데 계속 잠깁니다. 잠금을 풀고 다음 대화를 넣어도 다시 잠기니, 실제 대화 내용을 보고 원인을 확인해주세요. 이전 메시지가 현재 잠금 상태를 다시 덮어쓰면 안 됩니다." | The state handling was revised so that the current explicit UI lock state persists, while an earlier text instruction cannot restore an unlocked garment. |

**Why it worked:** instead of asking generally whether the chat worked, I described the exact sequence that produced the unexpected behavior and stated the expected state after unlocking.

**3. Integrate only after checking the changed data flow**

| | Prompt | Result |
|---|---|---|
| **Before** (10-22, C13) | "최신 `develop`에서 로그인과 wardrobe 데이터 흐름이 바뀌었으니 바로 합치기 전에 제 채팅 기능과 충돌할 부분을 확인해주세요. 특히 현재 코디와 사용자의 옷장을 가져오는 경로를 봐주세요." | The changed authentication and wardrobe paths were reviewed before modifying the branch. |
| **After** (10-22, C14) | "PR #30이 들어간 최신 `develop`을 제 PR #28 브랜치에 반영해주세요. 로그인한 사용자의 옷장에서 추천을 불러오고 채팅으로 수정하는 흐름이 기존 기능과 함께 동작하는지도 확인해주세요." | The branch was updated against `develop`, with account and guest wardrobe handling adjusted for the integrated code ([84689d3](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/84689d3)). |

**Why it worked:** the first prompt separated impact analysis from modification, and the second gave a concrete end-to-end behavior to preserve during integration.

### f) Manual fixes and why

Implementation changes in this workflow were made through Codex follow-up prompts rather than separate hand-edited code. My contribution was primarily deciding the conversational interaction rules, testing the implemented behavior and identifying when the implementation did not match those rules.

| What I decided or checked | Why |
|---|---|
| Reuse the existing recommendation engine rather than build a chat-specific recommender | Conversational editing should change how the user expresses constraints, not create a second source of outfit recommendations. |
| Use tap-to-lock as the persistent keep mechanism | It gives the user an explicit visual way to control which garments must remain without repeatedly typing the same instruction. |
| Treat natural-language keep requests as temporary | A sentence such as "바지는 그대로" is useful for the current request, but should not silently become permanent UI state. |
| Use the language model only for free-text interpretation | Deterministic button actions already have a known meaning and do not need an additional model request. |
| Tested repeated conversational edits and reported the lock-state failure | The bug depended on interaction history and was visible only after using the feature across multiple messages. |
| Required compatibility with the updated login-required `develop` branch | PR #28 had to operate on the team's current account and wardrobe flow rather than only on the branch state where chat development began. |
| Reviewed the chat testing and coverage information for documentation | The report needed to distinguish what was actually tested and measured rather than implying broader coverage than the recorded results. |

### Takeaways for Iteration 3

- **Define the lifetime of conversational state explicitly.** "Keep this garment" can mean persistent UI state or a constraint for one request; those should be separate from the beginning.
- **Keep the language model's responsibility narrow.** Natural-language interpretation can be model-assisted while deterministic recommendation and application state remain in the existing system.
- **Test conversations as sequences, not isolated prompts.** The lock problem appeared only after a keep request, an unlock action and another edit.
- **Check integration boundaries before merging branches.** Authentication and wardrobe ownership changed while the chat feature was being developed, so the affected data paths needed to be reviewed before updating the branch.
- **Use concrete interaction traces when correcting AI-generated behavior.** Reporting the exact sequence that caused the unexpected lock state was more effective than asking generally whether the chat worked.