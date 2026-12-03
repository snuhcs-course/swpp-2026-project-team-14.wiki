# Testing Documentation

<div align="center">

## Recommendation Quality: Key Results

**StyleMate is an outfit recommender, so how well it recommends is the app's main quality measure.**<br/>
This section collects every recommendation evaluation in one place. The rest of the page covers the other tests.

![Rule compliance](https://img.shields.io/badge/rule_compliance-95.0%25-2ea44f?style=flat-square)
![Bad outfits avoided](https://img.shields.io/badge/bad_outfits_avoided-95%25-2ea44f?style=flat-square)
![Fill in the blank](https://img.shields.io/badge/fill--in--the--blank-48.8%25_(LLM_39.0%25)-1f6feb?style=flat-square)
![Latency](https://img.shields.io/badge/p95_latency-77_ms-8250df?style=flat-square)
![Criteria frozen](https://img.shields.io/badge/criteria-committed_before_run-555?style=flat-square)

</div>

> [!IMPORTANT]
> **Both pass/fail evaluations passed.** On 40 fixed wardrobes, **342 of 360** recommended outfits followed every rule (target ≥ 95 %). On 100 real-versus-broken outfit pairs, the engine preferred the real outfit **95 times** (target ≥ 90 %). The criteria and cases were committed before the first run ([9cbd9a8](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/9cbd9a8)), so they could not be tuned to the results. Charts and a one-page summary: [[Recommendation Evaluation]].

### Scorecard

| | Evaluation | Question it answers | Result | Target | Verdict |
|:-:|---|---|:-:|:-:|:-:|
| **A** | Rule compliance | Does every recommended outfit follow the rules a user relies on? | **342 / 360 = 95.0 %** | ≥ 95 % | ✅ PASS |
| **B** | Clearly bad outfits | Does the engine score a real outfit above the same outfit with one rule broken? | **95 / 100 = 95.0 %** | ≥ 90 % | ✅ PASS |
| **C** | Human preference | Do people prefer our outfit to a baseline from the same wardrobe? | not run yet (planned with alpha/beta testers) | > 50 % | ⏳ pending |
| — | Fill-in-the-blank | Can it pick the real missing garment among 4? | **48.8 %** vs LLM 39.0 %, chance 25 % | none (comparison) | 📊 exploratory |
| — | Latency (§2.3) | How fast is one recommendation on the course server? | **p50 54 ms · p95 77 ms** at 24 req/s, 0 failures | ≤ 10 s (NFR-O4) | ✅ PASS |

```mermaid
%%{init: {'theme':'neutral'}}%%
xychart-beta
    title "Pass/fail evaluations: result (bars) against target (line), %"
    x-axis ["A · Rule compliance", "B · Bad outfits avoided"]
    y-axis "%" 80 --> 100
    bar [95.0, 95.0]
    line [95, 90]
```

<table>
<tr>
<td width="50%" valign="top">

**What is measured**
- **A** checks the whole engine (`recommendation/search.py::recommend`) as 홈 and chat call it, with the shipped models on CPU.
- **B** checks the compatibility score that ranks outfits.
- **Fill-in-the-blank** compares that score with other models on real K-Fashion outfits.

</td>
<td width="50%" valign="top">

**Why it can be trusted**
- Criteria and thresholds were written here and committed **before** any run.
- Part A recomputes every rule from the case's own measurements and does not rely on the engine's filters.
- No licensed data is in git. A second run gives the same numbers.

</td>
</tr>
</table>

### A · B · C: fixed cases and pass criteria

Iteration 4, [PR #80](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/80) (issue #79). The three
criteria below were written here before any run. The rubric and the fixed cases were committed before the first
run ([9cbd9a8](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/9cbd9a8)), as for the chat (§3.1) and garment (§3.10) evaluations:
1. **Rule compliance (≥ 95 %):** on 30+ fixed wardrobes, every outfit uses only owned garments, fits the weather band, keeps locked garments, excludes garments that are too small, and does not repeat an outfit already shown.
2. **Avoiding clearly bad outfits (≥ 90 %):** the model scores a real K-Fashion outfit above the same outfit with one rule broken (for example a padded jacket with shorts).
3. **Pairwise human preference:** testers choose between our outfit and a baseline outfit from the same wardrobe without knowing which is which; ours should win more than 50 % of the pairs.

*Evaluation target.* The whole engine (`recommendation/search.py::recommend`), as 홈 and chat call it, with
the shipped models on CPU.

*Fixed cases* ([`backend/eval/recommendation/`](https://github.com/snuhcs-course/swpp-2026-project-team-14/tree/develop/backend/eval/recommendation)):

| Part | Cases | What is fixed |
|---|---|---|
| A. Rule compliance | 40 wardrobes, 3 requests each (basic, again with the outfits already shown, a locked top), 3 outfits per request: 360 outfits | Synthetic garments in the app's format (attributes and AR dimensions), labelled with `labeling.label` as at registration. Each wardrobe has 5–8 tops, 3–6 bottoms, 0–5 outerwear and two garments 6 cm smaller than the body. 4 bodies, 9 temperatures from −3 to 30 °C, 3 preferred fits, 4 style choices |
| B. Clearly bad outfits | 100 pairs, 25 per break | A real K-Fashion validation outfit and the same outfit with one rule broken: winter outfit with shorts or with a sleeveless top (2 °C), summer outfit with a padded jacket (29 °C), classic outfit with sporty joggers or leggings. Only record line numbers are stored |

*Scoring.*
- **A, rules:** each outfit is checked against the rubric's rules (owned, not too small, the weather table by temperature, the lock kept, no repeat). The checks use the case's own measurements, not the engine's filters.
- **A, disclosed exception:** if the wardrobe has no garment that fits the weather, the engine uses the closest one and says so in its notes. That outfit counts as correct, as the requirements' failure handling specifies (Requirements §6.3).
- **B:** a pair passes when the shown-score calculation gives the real outfit a higher raw score than the broken one, under the same conditions.

| Evaluation | Result | Target | Verdict |
|---|---|---|---|
| A. Rule compliance | **342 / 360 = 95.0 %** | ≥ 95 % | **PASS** |
| B. Clearly bad outfits | **95 / 100 = 95.0 %** | ≥ 90 % | **PASS** |
| C. Pairwise human preference | not run yet | > 50 % | planned with alpha/beta testers |

| B break | Passed | Median score gap |
|---|---|---|
| Winter outfit with shorts | 25 / 25 | 0.31 |
| Winter outfit with a sleeveless top | 25 / 25 | 0.36 |
| Summer outfit with a padded jacket | 25 / 25 | 0.57 |
| Classic outfit with joggers or leggings | 20 / 25 | 0.21 |

*Findings.*
- **A, the 18 failed outfits.** 17 have the same cause. Under 9 °C the engine drops outerwear with warmth below 2.0 (a jacket, a cardigan). A wardrobe that has only such outerwear gets a top and a bottom, with the note that no outerwear fits. The rubric's weather table accepts a jacket at that temperature, so these count as violations, not disclosed exceptions. The other failure is a locked-top request that returned two outfits instead of three.
- **A, rules with no violations.** No outfit used a garment from outside the wardrobe or a too-small garment, lost a lock or repeated an outfit. 36 outfits are disclosed exceptions, where the wardrobe really had no garment that fits the weather. Part A passes exactly at its threshold, so the outerwear rule is the next thing to improve: allow light outerwear with a note instead of none.
- **B, the weather breaks.** The engine never preferred a broken outfit (75 / 75).
- **B, the style breaks.** It missed 5 of 25. In those 5 the real outfit already had a low compatibility score (C 4–33), and the swapped bottom also suited the temperature better, so the break changed two things at once.
- **Runner fix.** The first run counted the 17 outerwear cases as disclosed exceptions, because the runner did not check the rubric's condition that the wardrobe had no suitable garment. The runner was fixed to match the rubric before the recorded run; the rubric and the cases did not change.

*Reproduction.* `python eval/recommendation/run.py` from `backend/` (part B needs the K-Fashion dataset locally);
the recorded run is `results/20261112-172339.json`, and a second run gives the same numbers. The checkers have
unit tests in `tests/recommendation/test_eval_recommendation.py`. Part C needs testers. The two UAT cycles (§4.5–4.11) tested scenarios, not pairwise preference, so C is planned with the alpha/beta testers (§5).

### Fill-in-the-blank comparison (exploratory)

**Evaluation target.** The compatibility score used to rank outfits: the K-Fashion PMI statistics and the masked attribute transformer's pair score, each calibrated and averaged (Design Documentation §5.4–5.5).

**Fixed set and ground truth.** 5,000 fill-in-the-blank questions from K-Fashion validation outfits that have a top and a bottom (`backend/scripts/kfashion/eval_masked.py`, seed 3). In each question the top or the bottom is hidden and must be picked back among 4 garments of the same kind: the real one and 3 random others. The real garment is the ground truth; chance is 25 %. A separate 4,000 validation outfits are used only for calibration. The questions are rebuilt from the dataset by the script with a fixed seed; the dataset itself is not committed because AI Hub does not allow redistribution.

**Results.** All rows answer the same questions.

| Model | Accuracy | Questions |
|---|---|---|
| **Our app** (PMI + masked transformer) | **48.8 %** | 5,000 |
| PMI statistics only | 44.5 % | 5,000 |
| Masked transformer only | 42.8 % | 5,000 |
| Untrained masked transformer (same vocabulary, random weights) | 24.3 % | 5,000 |
| LLM (`google/gemini-3.1-flash-lite`, temperature 0, attributes as text); our app on the same questions: 50.0 % | 39.0 % | first 300 |
| FashionCLIP (`patrickjohncyh/fashion-clip`), garment photo with the background removed; our app on the same questions: 49.0 % | 53.2 % (95 % CI 48.8–57.6) | first 500 |
| Chance | 25 % | |

**Supplementary checks.**

| Check | Result | What it shows |
|---|---|---|
| Our app on 5,000 questions built the same way from **training** outfits | 49.6 % | Almost the same as on validation (48.8 %), so the model is not overfitting: with attributes only, about 50 % is the ceiling of this question format, because random garments of the same kind often match as well as the real one |
| FashionCLIP on the full box crop, background kept | 66.4 % | Inflated: the real garment comes from the same photo as the rest of the outfit |
| FashionCLIP on the background only (garment pixels removed) | 42.2 % | Confirms that the same-photo background alone gives a large advantage, so only the background-removed result is comparable |
| Agreement between our app and FashionCLIP (500 questions) | Same answer 36.8 % (about 34 % if they were independent); at least one right 74.2 % | The two models get different questions right (attributes vs. appearance), so combining them has room to improve |

**Findings.**
- Training helps (24.3 % → 42.8 %), and combining it with PMI is better than either alone.
- Our app is 10 points above the LLM and about level with a public fashion image model, although it uses only attributes.
- Fill-in-the-blank accuracy cannot reach high values with this question format, so it is reported as a comparison, not as a pass/fail target. No threshold was committed before these runs, so this subsection is an exploratory comparison.

**Evidence and reproduction.** [`eval_masked.py`](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/develop/backend/scripts/kfashion/eval_masked.py) builds the questions and scores our app and its parts; the FITB numbers are stored in `backend/recommendation/models/masked_vocab.json` (`fitb_top_bottom`). The LLM, FashionCLIP, agreement and training-split checks reuse the same question builder (seed 3, same calibration) and need the K-Fashion dataset locally.

---

## 1. Test Responsibility & Schedule

### 1.1 Who

| Component | Team member responsible for writing and maintaining tests |
| --- | --- |
| Authentication and profile | Ki Hwan Kim |
| Wardrobe analysis and labels | Hyeon U Jung, Dongkun Moon |
| Recommendation and outfit APIs, and their Android screens (home, Codibook (코디북), garment labels, front photo) | Dongkun Moon |
| Conversational outfit editing (chat API and Android chat screen) | Juhyeon Choi |
| OpenRouter garment vision integration and layered-garment regression (PR #49) | Juhyeon Choi |
| Body analysis: pose pipeline, measurement API and Android client | Dongkun Moon |
| Android client | Hyeon U Jung, Juhyeon Choi |
| Coverage configuration and CI coverage reports | Dongkun Moon |
| Matching recommendations, chat satisfaction, chat-intent evaluation and Home/Chat/Codibook ViewModel tests | Ki Hwan Kim |
| In-app satisfaction ratings (rating decision and storage, `export_metrics`, Android rating dialog) | Ki Hwan Kim |

**Policy for new code:** The author of each new feature writes its tests and submits them in the same PR as the implementation. Relevant tests are updated whenever the feature changes.

### 1.2 When

Backend CI runs on PRs affecting backend paths and on pushes to `main` affecting those paths. It runs pytest, Django application tests, a migration check and container/model/health checks.

Frontend CI runs on PRs affecting frontend paths and pushes to `main` affecting those paths. Its regular job collects JVM coverage and builds debug and release APKs. A separate API 35 emulator job runs fitting UI/worker/flow tests with coverage and checks the signed release app’s network policy.

Both workflows also measure coverage on every run (from PR #30). Backend CI writes statement and branch coverage per component to the run summary and uploads the HTML report as the `backend-coverage` artifact. Frontend CI does the same per Android layer for the JVM unit tests (`android-unit-coverage`). Coverage targets are reported but still are not enforced as numeric CI gates: test/build failures fail the workflow, while a below-target percentage alone does not. Backend CI runs the tests and the report generation as separate steps, so its HTML report is uploaded even when a test fails.

Virtual-fitting device tests run in a dedicated CI emulator job as well as locally. Other instrumented tests, including camera/AR paths, continue to require their supported local device environment; see §2.1 and the virtual-fitting validation results.

**Additional test execution schedule:** Both CI workflows support manual execution through `workflow_dispatch`.

**Tests required before merging a PR:** include tests for changed behaviour in the same PR, pass the relevant backend/frontend workflows, and record every linked issue’s Test Plan outcome in the PR. Device-dependent camera/AR and live-provider checks must state their environment and any unexecuted checks; passing mocked tests does not substitute for them.

## 2. Unit Testing & Integration Testing

### 2.1 Plan

#### Frameworks

| Component | Test frameworks / Mocking libraries | Coverage tool |
| --- | --- | --- |
| Authentication and profile | Django TestCase/TransactionTestCase, unittest.mock | coverage.py 7.16.2 (statements and branches), run around the Django test runner |
| Wardrobe and outfit APIs | Django TestCase/SimpleTestCase/TransactionTestCase, unittest.mock | coverage.py 7.16.2, run around the Django test runner |
| Recommendation logic | pytest 9.1.1, fixtures, monkeypatch | coverage.py 7.16.2 through pytest-cov 7.1.0 |
| Body analysis (pipeline and measurement API) | pytest 9.1.1; `FakeEstimator` and `FakeDetector` replace MediaPipe and the clothing detector; synthetic mannequin poses (`tests/synthetic.py`) | coverage.py 7.16.2 through pytest-cov 7.1.0 |
| Android data and presentation layers | JUnit 4.13.2, MockWebServer 4.12.0; AndroidX Test and Compose UI Test for device tests | JaCoCo 0.8.14 through the Android Gradle Plugin 9.1.1 (`enableUnitTestCoverage`; `enableAndroidTestCoverage` with `-PandroidTestCoverage`) |
| Virtual fitting jobs, provider adapter and background flow | pytest/Django with synthetic images; JUnit, MockWebServer, Compose UI Test and AndroidX work-testing | coverage.py for apps/fittings; merged JaCoCo source-line/branch counters for data/tryon and ui/tryon |

Iteration 3 adds `kotlinx-coroutines-test` for Android ViewModel tests. JUnit and MockWebServer provide controlled responses, while coroutine test dispatchers exercise loading, completion, error, retry and cancellation transitions. PR #41 adds `RoutedServer`, which routes responses by HTTP method and path.

pytest and the Django test runner write to one coverage data file, so each backend number includes every backend test that reaches that code.

#### Coverage goals by architectural pattern

Targets are statement or line coverage (C0) and branch coverage (C1). Each target counts all automated tests of that component together: pytest and the Django tests on the backend, and JVM unit tests and device tests merged on Android. The levels follow the reference points from the lecture (60 % acceptable, 75 % commendable, 90 % exemplary): highest for business logic, lowest for UI.

| Architectural component / layer | Target | Reason for target |
| --- | --- | --- |
| Backend authentication/profile logic (original target included import) | C0 ≥ 90 %, C1 ≥ 80 % | Security-critical token checks and account isolation; the original target also included import conflicts. Pure server logic that the Django test client reaches completely with an in-memory database. |
| Backend wardrobe/outfit application logic | C0 ≥ 85 %, C1 ≥ 75 % | Mostly request validation and storage around external calls (Gemini, the landmark model, weather). Those calls are mocked, so some of their failure branches stay uncovered by design. |
| Backend virtual-fitting application logic | C0 ≥ 85 %, C1 ≥ 75 % | Applies the same application-logic target to validation, job ownership, bounded queues, provider failures and photo cleanup. |
| Recommendation business logic | C0 ≥ 90 %, C1 ≥ 80 % | The core of the outfit feature. Given labels and the shipped model it is deterministic, so every rule and filter can be unit tested. A mistake here gives wrong outfits instead of a crash, so tests are the main safety net. |
| Backend body analysis | C0 ≥ 90 %, C1 ≥ 80 % | The core of the body profile. Deterministic geometry and measurement code, testable with synthetic mannequins and fake pose estimators. Wrong measurements do not crash either. |
| Android data/repository layer | C0 ≥ 75 %, C1 ≥ 50 % | Network contracts, JSON parsing and account-scoped storage, all testable on the JVM with MockWebServer. Kotlin adds compiler-generated null-check and `when` branches that tests cannot reach in a meaningful way, so the branch target is lower. |
| Android ViewModels | C0 ≥ 60 %, C1 ≥ 40 % | Screen state and user actions. Coroutines and the Android lifecycle make some paths costly to unit test, so the target is the "acceptable" level. |
| Android UI | C0 ≥ 40 %, no branch target | Compose screens are checked by device tests of the key flows and by manual runs on a phone. The Compose compiler adds `$changed`/`$default` bitmask branches to every composable, so branch coverage there mostly measures generated code. AR capture needs ARCore, which the emulator does not have. |

#### Scope & exclusions

| Component | Test scope |
| --- | --- |
| Authentication and profile | Registration/login/logout, token validation, account isolation and profile validation |
| Wardrobe and outfit APIs | Garment validation and label persistence; own-wardrobe recommendations, outfit save/list/feedback and error handling |
| Recommendation logic | Label calculation, rules, filtering, search and model-input contracts |
| Body analysis | Keypoints to measurements, the regression and clothing corrections, request validation, image limits and error responses of the analysis API; on Android, response parsing, insights, figure geometry and the stored profile |
| Android data and presentation layers | Authenticated requests, response handling, account-scoped state, onboarding and changed home/wardrobe flows |

Tests added during Iteration 2 include `backend/apps/users/tests.py`, `test_security.py`, `test_migrations.py`, `backend/apps/outfits/tests.py`, and `backend/tests/recommendation/`. Existing wardrobe/API tests were modified. Android additions include `AuthRepositoryTest.kt`, `BodyProfileStoreTest.kt`, `LocalUserStoreTest.kt` and `OutfitRepositoryTest.kt`. Device-test additions cover authentication, onboarding, home, front-photo and garment-label flows.

**Coverage exclusions and reasons:**

- **Backend** (`backend/.coveragerc`): only `apps/`, `body_analysis/` and `recommendation/` are measured.
  - Not measured: `config/` (settings and URL wiring) and `scripts/` (offline benchmark, dataset and K-Fashion training scripts). The scripts need the AI Hub data and are evaluated as AI modules from Iteration 3.
  - Left out because they are not app code: migrations, test files, the local test page `recommendation/demo/` and the command-line tool `body_analysis/cli.py`.
  - `recommendation/stylist.py`, `decision.py`, `intent.py`, `tryon.py` and `gemini.py` are used only by that test page and offline scripts, not by any API of the app. They go back into the measured set once the app uses them (the chat feature in PR #28 imports `stylist.py`).
  - Lines `if __name__ == "__main__":` and `raise NotImplementedError` are not counted.
- **Android** (`frontend/scripts/coverage_by_layer.py`): the generated classes `BuildConfig`, `R` (and their inner classes such as `R$string`) and `ComposableSingletons` are left out. Only exact names are matched, so app classes whose names merely start with `R` (for example `RemoteBodyAnalyzer`) are counted (fixed in `bfe69cd`; earlier numbers left them out by mistake). Every other class under `com.swpp.stylemate` counts. The data layer is `com.swpp.stylemate.data.*`, the ViewModel layer is every class with `ViewModel` in its name, and the UI layer is the rest (screens, `MainActivity`, theme).

Django application tests use an isolated in-memory SQLite database through `config.test_settings`. Relevant external service calls are patched or replaced with test doubles. Local model contract/inference tests use the required local model files.

**External dependencies replaced in each suite:**

- Wardrobe tests patch `apps.wardrobe.views.analyze_image`, the Gemini HTTP opener and the landmark session where applicable, providing controlled responses or heatmaps instead of paid API requests or live model inference.
- Authentication/security tests patch time for rate-limit behavior and patch analysis/weather services to verify that rejected requests do not invoke them.
- Weather API tests patch `apps.outfits.views.weather.current`.
- Recommendation-rule/search tests use a small hand-made catalog instead of the external K-Fashion dataset. `test_ai.py` replaces `gemini.generate`; model-contract tests load the shipped masked model and exercise actual ONNX inference.
- Android repository tests use MockWebServer, in-memory session stores and temporary directories instead of the production API and persistent account files.
- Regression pipeline tests use synthetic mannequin inputs and fake estimators/detectors where applicable. The MediaPipe model-load smoke test uses the real pose model and is conditionally skipped if that file is absent.

#### Integration tests

Unit tests check one module with its neighbours replaced. The tests below check that two parts work together across a boundary.

| Boundary | Test |
| --- | --- |
| Android app ↔ body analysis API | `ServerContractTest` parses recorded responses of the real server; `backend/tests/test_api.py` sends photos through the whole pipeline behind the API |
| Saved garment labels ↔ recommendation model | `backend/tests/recommendation/test_model_contract.py`: every value the label editor can save is a token the model was trained on, and saved labels run through the shipped ONNX model |
| Outfit API ↔ database and wardrobe | `backend/apps/outfits/tests.py`: recommend, save to Codibook, feedback and ownership checks through the Django test client |
| Android repositories ↔ backend API contracts | `AuthRepositoryTest`, `OutfitRepositoryTest` and `RemoteBodyAnalyzerTest` against MockWebServer with the server's request and response formats |
| Screens ↔ ViewModels ↔ local stores | Device tests (`OnboardingTest`, `HomeScreenTest`, `FrontPhotoTest`, `GarmentLabelFlowTest`, `WardrobeScreenTest` and others) |
| Backend ↔ production image | Backend CI `image` job: the pose, garment-landmark and recommendation models load and the server answers health checks inside the Docker image |
| Whole app on a phone | Manual run of the full flow at the end of the iteration (sign-in, body profile, AR capture, front photo, labels, home outfits, Codibook), because AR capture needs ARCore and a real camera |

#### Reproducible commands

| Environment item | Value |
| --- | --- |
| Operating system | GitHub-hosted Ubuntu runner (`ubuntu-latest`) |
| Python version | Python 3.12 selected by Backend CI; dependencies are pinned in `backend/requirements-dev.txt` and `backend/requirements.txt` |
| JDK version | Temurin JDK 21 selected by Frontend CI |
| Android SDK / device / emulator | App compile/target SDK 36, minimum SDK 26; Gradle wrapper 9.3.1. Frontend CI executes JVM tests without a device/emulator. Device tests were run on the Android Emulator (Medium Phone, Android 16 / API 36, Google Play x86_64 image). |
| Required environment variables and model files | pytest sets `DJANGO_SETTINGS_MODULE=config.test_settings` through `tests/conftest.py`; the Django command selects the same settings explicitly. Those settings use in-memory SQLite and an empty Gemini API key. Recommendation model-contract tests require the committed files in `backend/recommendation/models/`. The optional real MediaPipe pytest smoke test requires `backend/models/pose_landmarker_heavy.task`; without it, that check is skipped. |

Backend commands, executed from `backend/` in the prepared Python environment:

```bash
python -m pip install -r requirements-dev.txt
python -m pytest -q
python manage.py makemigrations --check --dry-run --settings=config.test_settings
python manage.py test apps.users apps.wardrobe apps.outfits --settings=config.test_settings --noinput
```

Android unit-test command, executed from `frontend/` with the required JDK and Android SDK:

```bash
./gradlew --no-daemon testDebugUnitTest
```

On Windows, use `gradlew.bat` instead of `./gradlew`. If the project path contains non-ASCII characters, map it to a drive letter first (for example `subst X: <project path>`); otherwise Gradle unit tests fail with `ClassNotFoundException`.

Backend CI first installs `default-libmysqlclient-dev` and `pkg-config` through apt so that the pinned Python dependencies can be built. To include the optional MediaPipe pytest smoke test, download the pose model before running pytest:

```bash
mkdir -p models
curl -L -o models/pose_landmarker_heavy.task https://storage.googleapis.com/mediapipe-models/pose_landmarker/pose_landmarker_heavy/float16/latest/pose_landmarker_heavy.task
```

Frontend CI also runs `./gradlew --no-daemon assembleDebug`. Additional Android checks use `:app:compileDebugAndroidTestKotlin` and `:app:lintDebug`.

**Device-test command and required setup:** Start an emulator (or connect a phone with USB debugging) so that `adb devices` lists it, then run from `frontend/`:

```bash
./gradlew --no-daemon connectedDebugAndroidTest
```

- `local.properties` needs `sdk.dir`. `stylemate.apiBaseUrl` is optional: the device tests replace the server with fakes, except the live tests below.
- Three tests are opt-in because they talk to a real server, and they are skipped otherwise:
  - `AuthScreensTest.liveServerRegistrationAfterMismatchRestoresAndLogsInOnPhone` needs `-Pandroid.testInstrumentationRunnerArguments.authTestUsername=<unused username>` and a running development server.
  - `GarmentLandmarksTest.localModelAcceptsAnAndroidEncodedFrame` needs `-Pandroid.testInstrumentationRunnerArguments.landmarkServer=true` and an account signed in on the device.
- The live tests create accounts, so they are never pointed at the shared school server.

**Coverage tool versions, configuration, exact collection commands and report paths:**

| | Backend | Android |
| --- | --- | --- |
| Tool | coverage.py 7.16.2 through pytest-cov 7.1.0 (pinned in `requirements-dev.txt`) | JaCoCo 0.8.14 through the Android Gradle Plugin 9.1.1 |
| Configuration | `backend/.coveragerc`: `branch = True`, measured packages and exclusions | `frontend/app/build.gradle.kts`, `debug` build type: `enableUnitTestCoverage = true`; `enableAndroidTestCoverage` only with `-PandroidTestCoverage`, because it instruments the debug APK itself |
| Per-component table | `backend/scripts/coverage_by_component.py` | `frontend/scripts/coverage_by_layer.py` |
| CI | Backend CI: run summary and `backend-coverage` artifact | Frontend CI: run summary and `android-unit-coverage` artifact (JVM unit tests only) |

Backend, from `backend/` (`pytest --cov` starts a new data file, so it runs first):

```bash
python -m pytest -q --cov --cov-report=
python -m coverage run --append manage.py test apps.users apps.wardrobe apps.outfits apps.fittings apps.usage --settings=config.test_settings --noinput
python -m coverage report
python -m coverage html
python -m coverage json -o coverage.json
python scripts/coverage_by_component.py coverage.json
```

The HTML report is `backend/htmlcov/index.html`. The last command prints the per-component table used in 2.2.

Android, from `frontend/`:

```bash
# JVM unit tests only (what CI runs)
./gradlew --no-daemon createDebugUnitTestCoverageReport
python scripts/coverage_by_layer.py app/build/reports/coverage/test/debug/report.xml

# JVM unit tests and device tests, merged (needs a running emulator or phone)
./gradlew --no-daemon -PandroidTestCoverage createAggregatedCoverageReport
python scripts/coverage_by_layer.py app/build/intermediates/aggregated_code_coverage_data/global/collectDebugAggregatedCoverage/debugAppAggregatedXmlReport.xml
```

| Android report | Path under `frontend/app/build/` |
| --- | --- |
| JVM unit tests | `reports/coverage/test/debug/index.html` |
| Device tests | `reports/coverage/androidTest/debug/connected/index.html` (`-PandroidTestCoverage createDebugAndroidTestCoverageReport`) |
| Merged | `reports/aggregated_code_coverage_html_report/global/index.html` |

### 2.2 Results

#### Latest regression results (2026-12-03)

| Scope | Recorded result | Tested revision / evidence |
|---|---|---|
| Backend regression | **373 passed, 1 skipped**; the optional pose-model smoke test requires its model file | CI merge `06c9a49` · [Backend CI](https://github.com/snuhcs-course/swpp-2026-project-team-14/actions/runs/47031929932/job/143998636789) |
| API/database integration | **335 passed**; migration check passed | Same Backend CI |
| Production image | Pose, wardrobe and recommendation model checks and health checks passed | [Image job](https://github.com/snuhcs-course/swpp-2026-project-team-14/actions/runs/47031929932/job/143998636468) |
| Android JVM | **502 passed** in the combined feature validation; CI unit tests and debug/release builds passed | Combined `aac4e75` + `33e07d8` tree; [validation](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/143), [Frontend CI](https://github.com/snuhcs-course/swpp-2026-project-team-14/actions/runs/47032828020) at merge `375dbf1` |
| Fitting and related device regressions | **48 passed**, no failures or skips, on the CI API 35 emulator | [Device job](https://github.com/snuhcs-course/swpp-2026-project-team-14/actions/runs/47032828020/job/144001613870) |
| Release network policy | **3 passed** | Same device job |
| Chat/photo/connection integration | **35** chat-save phrase cases, **69** affected Django tests, **498** JVM tests and **27** API 36 device tests passed | [Integration validation](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/142) at `aac4e75` |

Earlier regression, coverage and device records below retain their recorded dates, revisions and scopes.


Latest recorded regression results are below; subsequent tables retain their original test dates and commits. Backend commands run from `backend/`, Android commands from `frontend/` (§2.1).

| Scope | Recorded result | Date / revision | Evidence |
|---|---|---|---|
| Backend regression | **326 passed, 1 skipped**; optional pose-model smoke test requires the model file | 2026-11-26 · 9b6a5fa | [Backend CI](https://github.com/snuhcs-course/swpp-2026-project-team-14/actions/runs/45773239322/job/139750639918) |
| API/database integration | **262 passed**; migration check passed | 2026-11-26 · 9b6a5fa | Same Backend CI |
| Production image | Pose, wardrobe inference, recommendation models and health checks passed | 2026-11-26 · 9b6a5fa | [Image job](https://github.com/snuhcs-course/swpp-2026-project-team-14/actions/runs/45773239322/job/139750640338) |
| Android JVM regression | **388 passed** in feature validation; CI unit tests passed | 1321df8 · CI 2026-11-26 | [Validation](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/100); [Frontend CI](https://github.com/snuhcs-course/swpp-2026-project-team-14/actions/runs/45773239302) |
| Core UI integration | **56 distinct cases passed**, including 320 dp width and 200% text | 2026-11-19 · e4e4674 | [UI validation](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/e4e4674/docs/login/VALIDATION.md) |
| Fitting/background/display integration | **40 tests passed** on API 35 | 2026-11-26 · 9b6a5fa | [Device job](https://github.com/snuhcs-course/swpp-2026-project-team-14/actions/runs/45773239302/job/139750640092) |
| Release network policy | **3 tests passed** | 2026-11-26 · 9b6a5fa | Same device job |
| Android builds | Debug/release APK builds passed | 2026-11-26 · 9b6a5fa | [Build job](https://github.com/snuhcs-course/swpp-2026-project-team-14/actions/runs/45773239302/job/139750640469) |

#### Test date, commit hash (or tag), and command used

| Item | CI run | Local run with coverage |
| --- | --- | --- |
| Test date | 2026-10-18, approximately 16:39–16:43 KST (07:39–07:43 UTC) | 2026-10-22 KST |
| Tested commit hash or tag | `7e905fa71f969d504ca541a74324554e628fdd67` for both Backend CI and Frontend CI | [`bc54db0`](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/bc54db0): `develop` after merging PR #30, i.e. `main` at `0a3a216` plus the coverage configuration and the test fixes below. The application code is the same as `0a3a216`. |
| Environment | GitHub-hosted Ubuntu runner | Windows 11, Python 3.11.9, JDK 21.0.10 (Android Studio JBR), Android Emulator Medium Phone (Android 16 / API 36) |
| Commands used | Backend: `python -m pytest -q`; `python manage.py makemigrations --check --dry-run --settings=config.test_settings`; `python manage.py test apps.users apps.wardrobe apps.outfits --settings=config.test_settings --noinput`. Frontend: `./gradlew --no-daemon testDebugUnitTest`, followed by `./gradlew --no-daemon assembleDebug`. | The coverage commands in 2.1 (backend; Android JVM unit tests; Android merged with device tests) |

Additional feature-test records:

| PR | Tested revision | Reproduction commands |
|---|---|---|
| #36 | f0a06c9 | Backend: `python -m pytest tests/recommendation/test_external.py`; `python manage.py test apps.outfits.test_external --settings=config.test_settings --noinput`. |
| #37 | 78fd2e6 | Backend: `python manage.py test apps.outfits.test_chat_feedback --settings=config.test_settings --noinput`. Android: `./gradlew --no-daemon testDebugUnitTest assembleDebug`. |
| #39 | ad416e4 | `python -m pytest tests/recommendation/test_eval_chat.py tests/recommendation/test_chat_intent.py` |
| #41 | cd2e281 | `./gradlew --no-daemon createDebugUnitTestCoverageReport` |
| [#49](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/49) | cc25b5e; CI merge 4079b0a | Backend: `python manage.py test apps.wardrobe --settings=config.test_settings --noinput`. Android: `./gradlew --no-daemon createDebugUnitTestCoverageReport assembleDebug`; local lint: `./gradlew --no-daemon lintDebug`. |
| [#76](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/76) | dcb038c (Android: ea33a40) | Backend: `python -m pytest tests/recommendation/test_gaps.py`; `python manage.py test apps.outfits.test_wardrobe_gaps --settings=config.test_settings --noinput`. Android: `./gradlew --no-daemon testDebugUnitTest`; `./gradlew --no-daemon connectedDebugAndroidTest -Pandroid.testInstrumentationRunnerArguments.class=com.swpp.stylemate.wardrobe.WardrobeAnalysisDialogTest`. |
| [#72](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/72) | 3612897; merged as 221bb4b | Backend: `python -m pytest -q`; `python manage.py test apps.outfits apps.users apps.body_profiles --settings=config.test_settings --noinput`. Android: `./gradlew --no-daemon testDebugUnitTest assembleDebug`; device: `HomeScreenTest`. |
| [#74](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/74) | e17b04b (after merging `develop`); merged as be497c2 | Backend: `python -m pytest tests/recommendation/test_trip.py tests/recommendation/test_weather_cache.py`; `python manage.py test apps.outfits.test_chat --settings=config.test_settings --noinput`; chat evaluation `backend/eval/chat/`. |
| [#80](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/80) | 6b13f0d (cases and rubric 9cbd9a8) | Backend: `python eval/recommendation/run.py` (part B needs the K-Fashion dataset locally); `python -m pytest tests/recommendation/test_eval_recommendation.py`. Results in §3.9. |
| [#106](https://github.com/snuhcs-course/swpp-2026-project-team-14/issues/106) (issue) | d406d84 | Backend: `python manage.py test apps.users apps.wardrobe apps.outfits apps.fittings apps.usage --settings=config.test_settings --noinput`; `python manage.py makemigrations --check --dry-run --settings=config.test_settings`. Android: `./gradlew testDebugUnitTest assembleDebug`. |

Backend commands run from `backend/`; Android commands run from `frontend/`. On Windows, use `gradlew.bat` instead of `./gradlew`.

Backend tests, container checks, Android JVM unit tests and the debug APK build passed. Container checks included pose-model loading, wardrobe-model inference, recommendation-model loading and server health checks.

- [Backend CI results](https://github.com/snuhcs-course/swpp-2026-project-team-14/actions/runs/39108460228)
- [Frontend CI results](https://github.com/snuhcs-course/swpp-2026-project-team-14/actions/runs/39108460227)

#### Coverage per component compared against the target

**Latest measurement (2026-12-03, with [PR #150](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/150) and [PR #154](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/154), both in review).** #154 adds tests only, for backend failure cases and for screens without a device test; models, prompts and app behaviour are unchanged.

| Component / Layer | Target (C0 / C1) | Actual C0 | Actual C1 | Before (C0) | Met |
| --- | --- | --- | --- | --- | --- |
| Backend authentication and profile | 90 % / 80 % | 97.8 % (407/416) | 94.0 % (126/134) | 97.8 % | Yes |
| Backend wardrobe and outfits | 85 % / 75 % | **96.0 %** (2323/2419) | 88.9 % (601/676) | 88.9 % | Yes |
| Recommendation logic | 90 % / 80 % | **95.4 %** (2116/2219) | 87.4 % (603/690) | 93.3 % | Yes |
| Backend body analysis | 90 % / 80 % | **96.3 %** (764/793) | 85.3 % (128/150) | 95.2 % | Yes |
| Virtual fitting API and jobs | 85 % / 75 % | **100 %** (387/387) | 99.0 % (95/96) | 96.6 % | Yes |
| Android ViewModels | 60 % / 40 % | 83.8 % (1131/1350) | 68.4 % (671/981) | 83.8 % | Yes |
| Android data/repository layer | 75 % / 50 % | 83.8 % (2206/2631) | 64.5 % (1341/2078) | 83.9 % | Yes |
| Android UI | 40 % / – | **74.1 %** (6058/8174) | 53.7 % (3438/6402) | 62.7 % | Yes |

- **Tests run:** backend pytest 394 and Django 365 passed; Android JVM 503 passed; device tests 213: 204 passed, 9 skipped, 0 failed. Android values merge JVM and device tests.
- **Backend total:** 96.3 % of statements (6361/6608) and 89.3 % of branches (1689/1892).

**`develop` before these tests (2026-12-03, [859f3fe](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/859f3fe)),** with the commands in §2.1. Every component meets its target. The October table below keeps its original values for comparison.

| Component / Layer | Target (C0 / C1) | Actual C0 | Actual C1 | Met | Scope |
| --- | --- | --- | --- | --- | --- |
| Backend authentication and profile (`apps/users`) | 90 % / 80 % | 97.8 % (407/416) | 94.0 % (126/134) | Yes | pytest + Django tests |
| Backend wardrobe and outfits (`apps/wardrobe`, `apps/outfits`) | 85 % / 75 % | 88.9 % (2151/2419) | 80.5 % (544/676) | Yes | same |
| Recommendation logic | 90 % / 80 % | 93.3 % (2070/2219) | 84.9 % (586/690) | Yes | same |
| Backend body analysis | 90 % / 80 % | 95.2 % (755/793) | 84.0 % (126/150) | Yes | same |
| Virtual fitting API and jobs (`apps/fittings`) | 85 % / 75 % | 96.6 % (374/387) | 94.8 % (91/96) | Yes | same |
| **Android ViewModels** | 60 % / 40 % | **83.8 %** (1131/1350) | **68.3 %** (670/981) | **Yes** | JVM and device tests, merged |
| Android data/repository layer | 75 % / 50 % | 83.9 % (2205/2629) | 64.3 % (1337/2078) | Yes | same |
| Android UI | 40 % / – | 62.7 % (5128/8174) | 49.6 % (3174/6402) | Yes | same |

- **Tests run:** backend pytest 373 passed, 1 skipped (the optional pose-model smoke test); Django 335 passed; Android JVM 502 passed, 0 failed. Backend total: 92.6 % of statements (6121/6608) and 85.0 % of branches (1609/1892).
- **ViewModels:** 33.9 % of lines in October, 83.8 % now. JVM tests alone give 77.3 % for ViewModels, 69.8 % for the data layer and 5.2 % for the UI; the merged values above add the device tests.
- **Device tests:** 202 on the emulator (Android 16): 185 passed, 9 skipped, 8 failed; coverage includes the lines the failed tests reached. Five failures expect earlier screens or data: logout now sits under 계정 설정, 홈 no longer shows star ratings, the wardrobe buttons have equal width, the delete dialog has new text, and one fake weather response lacks `temp`. The other three needed window focus or the on-screen keyboard: an emulator popup covered the app in one, and Gboard shows only a small floating bar when a hardware keyboard is reported in the other two. The missing `temp` also exposed an app crash on unreadable replies. [PR #150](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/150) (in review) fixes the crash and the tests; after the fixes 200 of 201 passed, and the last one passed once its time limit was raised. These tests are not part of the CI device job, except `UsageDisplayTest`.

**First measurement (2026-10-22)**

| Component / Layer | Frameworks | Target (C0 / C1) | Actual C0 | Actual C1 | Met | Date | Command / Report |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Backend authentication/profile/import logic | Django test runner, unittest.mock, coverage.py | 90 % / 80 % | 94.7 % (637/673) | 86.7 % (196/226) | Yes | 2026-10-22 | Backend coverage commands; `backend/htmlcov/index.html` |
| Backend wardrobe/outfit application logic | Django test runner, unittest.mock, coverage.py | 85 % / 75 % | 91.4 % (811/887) | 82.9 % (189/228) | Yes | 2026-10-22 | same |
| Recommendation business logic | pytest, pytest-cov | 90 % / 80 % | 94.8 % (1215/1281) | 87.8 % (360/410) | Yes | 2026-10-22 | same |
| Backend body analysis | pytest, pytest-cov | 90 % / 80 % | 96.3 % (759/788) | 85.1 % (126/148) | Yes | 2026-10-22 | same |
| Android data/repository layer | JUnit, MockWebServer, JaCoCo | 75 % / 50 % | 80.2 % (1046/1305) | 55.2 % (560/1015) | Yes | 2026-10-22 | `-PandroidTestCoverage createAggregatedCoverageReport`; merged report |
| Android ViewModels | JUnit, Compose UI Test, JaCoCo | 60 % / 40 % | 33.9 % (206/607) | 30.0 % (114/380) | **No** | 2026-10-22 | same |
| Android UI | Compose UI Test, JaCoCo | 40 % / – | 44.4 % (1508/3393) | 31.9 % (716/2244) | Yes | 2026-10-22 | same |

Backend in total: 94.3 % of statements and 86.1 % of branches.

On Android, JVM unit tests and device tests reach different layers. The merged numbers above are what the targets compare against:

| Android layer | JVM unit tests only (C0 / C1) | Device tests only (C0 / C1) | Merged (C0 / C1) |
| --- | --- | --- | --- |
| data | 74.1 % / 49.0 % | 33.5 % / 18.1 % | 80.2 % / 55.2 % |
| ViewModel | 7.2 % / 10.3 % | 33.4 % / 28.9 % | 33.9 % / 30.0 % |
| UI | 2.1 % / 2.5 % | 44.1 % / 30.8 % | 44.4 % / 31.9 % |

Repeated device-test runs on the same commit differ by up to 0.3 percentage points, because some Compose UI tests take slightly different paths depending on timing. The backend and JVM unit numbers are identical between runs.

Additional class- and function-level coverage from the feature PRs:

| Component | PR | Line coverage (C0) | Branch coverage (C1) |
|---|---|---:|---:|
| recommendation/external.py | [#36](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/36) | 100% | 100% |
| OutfitRepository.matchExternal() | #36 | 100% | — |
| ChatRepository.feedback() | [#37](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/37) | 100% | — |
| ChatViewModel.feedback() | #37 | 96% | 83% |
| HomeViewModel | #41 | 100% | 78% |
| ChatViewModel | #41 | 100% | 61% |
| CodiBookViewModel | #41 | 100% | — |

HomeViewModel and ChatViewModel exceed the existing ViewModel reference targets of C0 ≥60% and C1 ≥40% at class level. The table records measurements from the respective PR commits. Whole-layer coverage follows the architectural aggregation defined in section 2.1.

**Coverage report screenshots** (coverage.py and JaCoCo HTML reports). The backend and Android JVM unit reports are identical on [`f4b15b3`](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/f4b15b3) and `bc54db0`. The Android device-test and merged screenshots come from the first run on `f4b15b3`, before the OnboardingTest fix, so their totals are about 2 percentage points lower than the table above, which uses `bc54db0`:

Backend (coverage.py HTML report, pytest and Django tests together):

![Backend coverage report](images/testing-backend-coverage.png)

**Matching recommendation coverage — PR #36, commit f0a06c9.** Statement coverage: 100% (73/73); branch coverage: 100% (20/20).
<img width="956" height="275" alt="1" src="https://github.com/user-attachments/assets/1833f71b-fe45-41c0-997a-daaf1596d38c" />

**Chat satisfaction aggregation coverage — PR #37, commit 079984a.** Statement coverage: 100% (19/19); branch coverage: 100% (2/2).
<img width="1051" height="273" alt="2" src="https://github.com/user-attachments/assets/15225284-ca3e-4739-a9b1-01fd8035443d" />

Android, JVM unit tests (JaCoCo):

![Android unit-test coverage report](images/testing-android-unit-coverage.png)

**HomeViewModel coverage — PR #41, commit cd2e281.** Instruction coverage: 97%; line coverage: 100% (38/38); branch coverage: 78% (25/32).
<img width="958" height="320" alt="4" src="https://github.com/user-attachments/assets/f0b98d68-b91f-46ee-947b-4261fd00c390" />

**ChatViewModel coverage — PR #41, commit cd2e281.** Instruction coverage: 96%; line coverage: 100% (81/81); branch coverage: 61% (53/86).
<img width="929" height="602" alt="5" src="https://github.com/user-attachments/assets/63c5ce48-695d-48fb-86ac-46c4607980c4" />

**CodiBookViewModel coverage — PR #41, commit cd2e281.** Instruction coverage: 100%; line coverage: 100% (8/8); branch coverage: not applicable.
<img width="1037" height="257" alt="6" src="https://github.com/user-attachments/assets/9446cb6b-07b9-46a0-a829-48f38e8a786c" />

Android, device tests (JaCoCo):

![Android device-test coverage report](images/testing-android-device-coverage.png)

Android, unit and device tests merged (overview; the per-layer numbers come from `coverage_by_layer.py`):

![Android merged coverage report](images/testing-android-merged-coverage.png)

#### Test counts, failures/skips, and follow-up actions

**Local test run:**

- Test date: 2026-10-22 KST
- Tested commit: [`bc54db0`](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/bc54db0) (`develop` after PR #30; application code of `main` at `0a3a216`)

| Test suite | Total | Passed | Failed | Skipped | Report / Screenshot |
| --- | --- | --- | --- | --- | --- |
| Django users/wardrobe/outfit suites combined | 110 | 110 | 0 | 0 | Backend coverage report above; [validation notes](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/0a3a216eadfb9647dfb774c1da2d27bb524217a2/docs/login/VALIDATION.md) |
| Backend pytest | 142 | 142 | 0 | 0 | same (in CI, without the pose model: 141 passed, 1 skipped) |
| Android JVM unit tests | 95 | 95 | 0 | 0 | Android unit-test coverage report above |
| Android UI/instrumentation tests | 42 | 39 | 0 | 3 | Android device-test coverage report above; JUnit XML in `frontend/app/build/outputs/androidTest-results/connected/debug/` |

Tests per component (same run):

| Component | Backend tests | Android JVM unit tests | Android device tests |
| --- | --- | --- | --- |
| Authentication, profile and legacy-data import | 50 (Django, `apps.users`) | 32: `AuthRepositoryTest` 17, `GuestImportRepositoryTest` 9, `LocalUserStoreTest` 6 | 13: `AuthScreensTest` 6, `GuestImportTest` 3, `AuthenticationFlowTest` 2, `OnboardingTest` 2 |
| Wardrobe analysis and labels | 48 (Django, `apps.wardrobe`, including the label endpoints) | 9: `MeasurementGeometryTest` | 23: `AppNavigationTest` 5, `GarmentLandmarksTest` 4, `WardrobeScreenTest` 4, `CaptureFilesTest` 3, `GarmentEditorTest` 3, `GarmentLabelFlowTest` 2, `WardrobeColorTest` 2 |
| Recommendation and outfit APIs | 56 (pytest, `tests/recommendation/`) + 12 (Django, `apps.outfits`) | 15: `OutfitRepositoryTest` 6, `GarmentLabelsTest` 6, `CaptureTypeTest` 3 | 6: `HomeScreenTest` 3, `FrontPhotoTest` 3 |
| Body analysis | 86 (pytest, `tests/test_*.py`; 3 of them check the service endpoints) | 39: `RemoteBodyAnalyzerTest` 9, `BodyMeasurementsTest` 8, `InsightsTest` 7, `BodyProfileStoreTest` 5, `BodyFigureGeometryTest` 4, `ReferenceAccuracyTest` 3, `ServerContractTest` 3 | Body analysis screens are reached through `OnboardingTest` |
| **Total** | 142 pytest + 110 Django | 95 | 42 |

**Known failing, skipped or unexecuted tests and reasons:**

- **Fixed in PR #30 (`bfe69cd`), previously failing:** `OnboardingTest.accountOnboardingSavesPreferencesResumesDraftAndCanSkipOptionalBodyAndClothes` looked for a text field labelled `키 (cm)`, but the label on the screen is `키 (cm) *` and the field sits below the fold. The test now uses `키 (cm) *` with `performScrollTo()`; the app was not changed. On `b14de4f` all 39 non-opt-in device tests pass on the emulator.
- **Fixed in PR #30 (`bfe69cd`), previously flaky on Windows:** `apps.users.test_imports.GuestImportTests.test_conflict_can_keep_or_replace_and_changed_version_cannot_overwrite` failed in some local runs under coverage (`200 != 409`). The import version is the row's `updated_at` timestamp, and on Windows a second save inside the same clock step kept the same version. The test now sets `updated_at` explicitly one second later, so it no longer depends on clock resolution. The Linux CI runner and the server keep microseconds, so the app itself was not affected.
- **Skipped (device):** the three opt-in live tests listed under the device-test command (`AuthScreensTest` and `GuestImportTest` live-server tests, `GarmentLandmarksTest.localModelAcceptsAnAndroidEncodedFrame`). They need a development server, an unused username or a signed-in account, and were not enabled in this run.
- **Skipped (backend, CI only):** the MediaPipe model-load smoke test is skipped when the pose model file is absent. CI does not download it; the Backend CI `image` job loads the same model inside the Docker image instead.
- External Gemini responses and production MySQL were not tested in the mocked/local suite.
- The AR measurement screens (`ui.wardrobe.capture`, 0 % on Android) need ARCore and a real camera, so no automated test covers them. They were checked by hand on a phone.

Additional feature-test results:

| PR | Test scope | Result |
|---|---|---|
| #36 | Matching recommendation logic | 29 tests passed |
| #36 | Matching recommendation API | 11 tests passed |
| #36 | External recommendation repository | 5 tests passed |
| #36 | Wardrobe ViewModel matching state | 9 tests passed |
| #37 | Chat feedback API and satisfaction aggregation | 24 tests passed |
| #37 | Chat repository | 11 tests passed |
| #37 | Chat ViewModel feedback | 10 tests passed |
| #39 | Evaluation scoring, provider/model selection, error classification and case validation | 60 tests passed |
| #41 | HomeViewModel | 14 tests passed |
| #41 | ChatViewModel | 20 tests passed |
| #41 | CodiBookViewModel | 4 tests passed |
| #76 | Wardrobe gap analysis logic | 30 tests passed |
| #76 | Wardrobe gap analysis API | 10 tests passed |
| #76 | Wardrobe gap repository | 5 tests passed |
| #76 | Wardrobe ViewModel analysis state | 10 tests passed |
| #76 | Wardrobe analysis popup (device test) | 7 tests passed |

**Android JVM unit-test results — PR #41, commit cd2e281.** All 138 tests passed, with 0 failures and 0 skipped tests. The suite includes 20 ChatViewModel tests, 14 HomeViewModel tests and 4 CodiBookViewModel tests.
<img width="876" height="789" alt="3" src="https://github.com/user-attachments/assets/06753908-075d-42bb-88a9-169c1daa5165" />

The full Android JVM suites recorded 114 passing tests on PR #36, 116 on PR #37 and 138 on PR #41. Suite totals are recorded separately for each PR revision.

| Area | Test method | Checked behaviours |
|---|---|---|
| Matching recommendation | pytest with controlled model distributions | Target-slot restrictions, attribute and pattern prediction, explanation probabilities, missing-attribute penalties, complete-attribute score preservation, owned-item ranking and search keywords |
| Matching API | Django TestCase | Authentication, saved-item ownership, invalid requests, unsupported shoes, expected model failures returning 503, unexpected programming errors propagating and owned-match scope |
| Matching Android client | MockWebServer and coroutine tests | Request/response contracts, URL validation, loading, retry, close, late responses and latest-request handling |
| Chat satisfaction | Django TestCase | Like/dislike/cancel, rating→save→cancel→rate flows, single-count aggregation, taste recalculation preserving other feedback, participant/period filters, minimum sample size and threshold comparison |
| Chat feedback client | MockWebServer and coroutine tests | Pending state, persisted-rating restoration, lookup retry, session isolation, feedback changes, taste persistence, cancellation, duplicate requests and failure-state preservation |
| HomeViewModel | JUnit, MockWebServer and kotlinx-coroutines-test | Loading, missing profile, weather fallback, retry, profile changes, next outfit, feedback, saving and action guards |
| ChatViewModel | JUnit, MockWebServer and kotlinx-coroutines-test | Session reuse, draft limits, locks, directions, send guards, edit results, snapshots, retry, unlock-and-retry, undo/restore and saving |
| CodiBookViewModel | JUnit, MockWebServer and kotlinx-coroutines-test | Loading, load failure, removal and failed removal |

PR #41 adds 38 ViewModel tests and implements the coroutine-based testing follow-up identified in the earlier coverage results.

Follow-up checks:
- (Finished) Run the external-recommendation device tests and verify Musinsa navigation.
- (Finished) Verify chat feedback persistence on a real device.
- Collect chat satisfaction data and run the aggregation command.
- Measure integrated coverage after merging the feature PRs.

**Results below the coverage targets, reasons and corrective actions:**

The following findings and corrective actions were recorded for the 2026-10-22 test run.
- **Android ViewModels: 33.9 % / 30.0 % against 60 % / 40 %.**
  - Reason: ViewModels are reached only through device UI tests, and four have no test of their own: `WardrobeViewModel`, `GarmentAnalysisViewModel` and `CodiBookViewModel` (0 %), and `HomeViewModel` (16.9 %). The project also has no coroutine test library yet.
  - Corrective action (Iteration 3): add `kotlinx-coroutines-test` and JVM unit tests for each ViewModel with fake repositories, written by the owner of each screen, starting with the four above. Re-measure at the end of Iteration 3.
- The other six components meet their targets.

#### Conversational outfit editing: test and coverage results (2026-10-22)

The chat tests cover garment locking and unlocking, combined text and direction input, saving a revised
outfit, and retrying errors or a locked-item conflict. `backend/apps/outfits/test_chat.py` also checks
account ownership, request validation, model failure, one-edit text keeps, and duplicate-safe saves.
`frontend/app/src/test/java/com/swpp/stylemate/chat/ChatRepositoryTest.kt` checks the Android API
contract; `frontend/app/src/androidTest/java/com/swpp/stylemate/chat/ChatScreenTest.kt` exercises the
chat screen on an emulator.

| Run | Environment and command | Result |
| --- | --- | --- |
| Backend chat/API coverage | Backend CI on `05581e5`; [run and `backend-coverage` report](https://github.com/snuhcs-course/swpp-2026-project-team-14/actions/runs/39773173004) | Passed |
| Android JVM unit tests | Local JDK 21; `./gradlew --no-daemon -PandroidTestCoverage createAggregatedCoverageReport` | 100 passed, 0 failed |
| Android device tests | Medium Phone emulator, Android API 37; same command | 46 total: 43 passed, 0 failed, 3 opt-in live tests skipped |

The Android command combines JVM unit and device-test data in the JaCoCo report at
`frontend/app/build/reports/aggregated_code_coverage_html_report/global/index.html`.

| Chat component | Lines (C0) | Branches (C1) | Evidence |
| --- | --- | --- | --- |
| Backend chat API (`apps/outfits/chat.py`) | 89.2 % (141/158) | 76.6 % (49/64) | Backend CI coverage report |
| Backend text-intent extraction (`recommendation/chat_intent.py`) | 51.6 % (32/62) | 38.5 % (10/26) | Backend CI coverage report; external model responses are mocked |
| Android chat repository package | 90.3 % (65/72) | 50.0 % (12/24) | Local JaCoCo merged report |
| Android chat UI package | 66.8 % (243/364) | 43.1 % (113/262) | Local JaCoCo merged report |
| `ChatViewModel` | 8.6 % (7/81) | 0 % (0/86) | Local JaCoCo merged report |

The architectural Android targets are compared against the complete local merged report, not the
individual chat-package rows:

| Android layer | Target (C0 / C1) | Actual C0 | Actual C1 | Met |
| --- | --- | --- | --- | --- |
| Data/repository | 75 % / 50 % | 80.9 % (1114/1377) | 55.1 % (573/1039) | Yes |
| ViewModels | 60 % / 40 % | 30.9 % (224/726) | 24.6 % (124/504) | No |
| UI | 40 % / – | 48.4 % (1761/3642) | 35.3 % (864/2450) | Yes |

The ViewModel layer remains below its target. `ChatViewModel` needs tests for session continuity,
locks, undo, retry, and save state; these can be added with a coroutine test dispatcher and a fake
chat repository. The four new screen tests cover the visible controls but do not directly exercise
those ViewModel branches. Espresso 3.7.0 is used for the local device run because the older
transitive version failed before tests started on API 37.

**Changes to previously submitted targets, if any:** None. These are the first coverage targets of the project.

#### Garment vision analysis validation (2026-11-03)

[PR #49](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/49), head commit [`cc25b5e`](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/cc25b5e4e56929f0979d9dff1a11f9f5876b8c5f), moves garment-photo analysis and worn-photo detection to OpenRouter and fixes skirt-over-trousers candidate validation. The final PR CI checked the temporary merge commit `4079b0a` against base `1e91831`. The results below are historical PR/CI records, not a new test run for this documentation update.

| Area | Test method | Checked behaviours |
|---|---|---|
| Vision request and response contract | `OpenRouterVisionTests` in `backend/apps/wardrobe/tests.py`, with the HTTP opener mocked | OpenRouter endpoint, Authorization header, configured model, image data URL, strict JSON Schema, disabled provider fallback and no key in the URL or body |
| Provider failures | `OpenRouterVisionTests`, controlled HTTP and embedded error responses | Credit shortages, rate limits, invalid requests, model/authentication failures and timeouts produce safe codes; failed calls are not retried |
| Analysis capacity and configuration | `AnalysisEndpointTests`, mocked analysis and occupied semaphore slots | A second external analysis can proceed while the landmark slot is occupied; a full analysis pool returns 429; a missing OpenRouter key is rejected even when a Google key exists |
| Original-image candidate validation | `WornDetectionTests` in `backend/apps/wardrobe/test_worn_batch.py`, mocked provider output | Original-only attributes, bounds conversion, one person and at most three garments; a skirt and trousers have distinct IDs and regions; duplicate trouser groups are rejected |
| Layered-garment persistence | `WornBatchFlowTests`, Django test client with detection and image generation mocked | Coat, skirt and trousers are prepared and saved as three separate garments with distinct generation candidate IDs |

Django tests use isolated SQLite and temporary media storage. Mocked vision responses and image generation keep automated regression tests independent of paid calls. Backend CI uses Ubuntu and Python 3.12; Frontend CI uses Ubuntu and Temurin JDK 21.

| Check | Evidence | Result |
|---|---|---|
| Django application regression | Final [Backend CI](https://github.com/snuhcs-course/swpp-2026-project-team-14/actions/runs/41621949008), `test` job; users, wardrobe and outfit suites | 197 tests passed |
| Python regression | Same CI job: `python -m pytest -q --cov --cov-report=` | 230 passed, 1 skipped |
| Migration drift | Same CI job: `python manage.py makemigrations --check --dry-run --settings=config.test_settings` | Passed; no changes detected |
| Container checks | Same CI run, `image` job | Pose model, wardrobe inference, recommendation models and server health checks passed |
| Android JVM tests and debug APK | Final [Frontend CI](https://github.com/snuhcs-course/swpp-2026-project-team-14/actions/runs/41621949004): `createDebugUnitTestCoverageReport`, then `assembleDebug` | Both steps passed; coverage report and APK uploaded |
| Local Android validation | PR #49 test report | 168 JVM tests, debug build and lint reported as passed; lint is a local result, not a step in the linked Frontend CI |

The full Django CI command is `python -m coverage run --append manage.py test apps.users apps.wardrobe apps.outfits apps.fittings apps.usage --settings=config.test_settings --noinput`, run after pytest as in §2.1. The focused wardrobe command is listed in the feature-test record above. CI uploads `backend-coverage` and `android-unit-coverage`; existing coverage figures elsewhere in this document retain their original dates and commits.

**Live OpenRouter checks.** The PR report records the following individual calls using the configured vision model. These are examples of successful routing and parsing, not an accuracy benchmark or a latency percentile.

| Check | Observed result | Time | Reported cost (USD) |
|---|---|---|---|
| Ordinary garment analysis | One analysis succeeded | 3.43 s | $0.0012485 |
| Worn-photo detection | Shorts and outerwear detected | 3.23 s | $0.0023237 |
| Previously rejected layered photo | Coat, skirt and trousers parsed successfully | 3.26 s | $0.0029764 |

These live checks made no flat-lay generation calls or database writes. The layered prepare/save check above instead uses isolated test records and mocked generation. An [approving reviewer](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/49#pullrequestreview-5750855705) also reported verifying garment analysis and worn-photo detection on an emulator with the same labels as before. This is a manual review record, not an additional automated UI-test result.

#### Wardrobe deletion validation (2026-11-03)

The change adds confirmed deletion from the upper-right corner of a wardrobe card. Confirming removes the owner garment and every outfit referencing it in one transaction. Other garments, unrelated outfits and other accounts are preserved.

| Layer | Evidence | Result |
|---|---|---|
| Backend deletion API | `backend/apps/wardrobe/test_delete.py`: owner success, list/detail/image removal, all linked outfits, unrelated records, authentication, foreign IDs, repeated deletion, generation cascade and transaction rollback | 7 new tests passed |
| Android repository / ViewModel / cache | `WardrobeDeleteTest.kt`: success, error/retry, overlapping mutations, already-deleted response and 401; account caches are checked after the request | 5 new JVM tests passed |
| Home / Codibook state | `HomeViewModelTest.garmentDeletionInvalidatesOldRecommendationsOnlyOncePerRevision`; `CodiBookViewModelTest.garmentDeletionClearsOldOutfitsEvenIfTheFollowingReloadFails` | 2 new JVM regressions passed |
| Device UI | `WardrobeScreenTest` plus `WardrobeDeletePreviewTest`: existing browsing/capture, icon vs card action, confirmation, cancellation, count/empty state, disabled controls, failure/retry and flow screenshots | 9 tests passed on Samsung SM-G977N / Android 12 |
| Regression | Django users/wardrobe/outfits, Python suite, Android JVM suite, debug app/test APK build and lint | 204 Django tests; 230 pytest passed / 1 skipped; 175 JVM tests; builds and lint passed |
| Database compatibility | `manage.py makemigrations --check --dry-run --settings=config.test_settings` | No migration changes |

Reproduction uses the existing commands with `config.test_settings`; the device selection is `-Pandroid.testInstrumentationRunnerArguments.class=com.swpp.stylemate.wardrobe.WardrobeScreenTest,com.swpp.stylemate.wardrobe.WardrobeDeletePreviewTest`. Android unit tests use MockWebServer; device screenshots use sample screen records; database checks use isolated SQLite. No school account data was deleted by these checks. The skipped Python smoke test needs a local pose-model file. Production MySQL concurrency and deployed-server deletion were not exercised by these local checks.

Implementation: [PR #53 — Add Confirmed Wardrobe Deletion](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/53), commit [`bfdcdda`](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/bfdcddae4d604f671ea082e28eaad4acd67a6484), based on `develop` at `e8b5dad8bc05e81d28f1e2a1cf158366ba084657`.

#### Garment photo cleanup validation (2026-11-05)

The follow-up fixes files left behind by garment deletion. The database change stays atomic; physical cleanup runs after commit and checks remaining references across all accounts. The results below are a separate run from the 2026-11-03 deletion checks above.

| Check | Evidence | Result |
|---|---|---|
| Commit and rollback | `DeleteGarmentMediaTests` checks callback timing and outer rollback; `DeleteGarmentCommitTests` calls the API through a real SQLite commit without manually executing callbacks | Files remain before commit and on rollback; unused files are removed after commit |
| Generated and source photos | The deletion suite checks original, segmented and generated outputs, duplicate names, the last source-photo reference and unrelated files | Each unused name is deleted once; an unused source row and file are removed with the last related garment |
| Shared references | Another account's garment, an unsaved draft, every generation image field, source-photo references and a reference added before commit | Shared files remain, including legacy HE demo images |
| Failures and access checks | Missing files, storage exceptions, continued cleanup, unauthenticated requests, foreign IDs and unknown IDs | Missing files are harmless; storage errors are logged while the committed DELETE succeeds; rejected requests schedule no cleanup |
| Backend regression | `python manage.py test apps.users apps.wardrobe apps.outfits --settings=config.test_settings --noinput` | 219 tests passed, including 14 new media-cleanup tests; the deletion file now contains 21 tests |
| Python regression | `python -m pytest -q` | 231 passed, 1 skipped because the local pose-model file was absent |
| New cleanup module coverage | coverage.py statement and branch report for `apps/wardrobe/media.py` | 100% statements and branches for this module; this is not an updated whole-wardrobe coverage figure |
| Compatibility and documentation | Migration drift check, Django system check, Python compilation, whitespace check and local document links | No migration changes or system issues; the other checks passed |

The deletion suite can be reproduced from `backend/` with `python manage.py test apps.wardrobe.test_delete --settings=config.test_settings --noinput`. Its file tests use temporary storage and isolated SQLite, not existing account photos. Android and the API contract did not change, so this follow-up does not require a new APK. Production MySQL concurrency and deletion on the school server were not exercised.

Both Backend CI jobs (`test` and `image`) passed for [PR #62](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/62), [PR #63](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/63) and the merged main commit. The main [CI run](https://github.com/snuhcs-course/swpp-2026-project-team-14/actions/runs/41988429818) verified model loading and health checks inside the container. The [deployment workflow](https://github.com/snuhcs-course/swpp-2026-project-team-14/actions/runs/41988429808) built and pushed the image and updated its deployment tag; it does not establish that the school endpoint has synced or is healthy.

Implementation: [`7cd6bf9`](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/7cd6bf9ec1a8ccba5937c192c404a50865167e16), merged into main as [`4c7199b`](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/4c7199b8aa605dfa73ad86e208ad17bf1e536510). Existing orphan files and automatic retry or recovery of failed cleanup are outside this fix.

#### Android ViewModel testing expansion (2026-11-05)

[PR #65](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/65), commit [`e210131`](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/e2101315305e74e9b888f707195f80d98f836f2e), adds **98 Android JVM tests** to the existing 175-test suite. All **273 tests passed locally**, with **0 failures, 0 errors and 0 skipped tests**. The local debug APK build and Android lint also passed. These results use `develop` at `6dec3a6` as the baseline.

**Behavior covered**

| Test class | New tests | Main assertions |
| --- | ---: | --- |
| `WardrobeViewModelTest` | 16 | Cached and paged loading, empty lists, options fallback, malformed responses, saving existing/new garments, same-ID retry, cache updates, 401 and overlapping-action guards |
| `GarmentAnalysisViewModelTest` | 7 | Draft restoration, photo selection, analysis success/failure/retry, duplicate requests, stale responses and cancellation |
| `WornBatchViewModelTest` | 21 | Detection and candidate selection, stable operation IDs after lost responses, sequential generation, partial failure, credit/network failures, GET polling without repeated paid POSTs, explicit regeneration, review/edit/save and reset |
| `WornGenerationViewModelTest` | 14 | Analysis and generation IDs, polling limits, explicit retry/regeneration, generated/crop approval, rejection, failed review, cancellation and temporary/transferred photo ownership |
| `AuthViewModelTest` | 19 | Missing/valid/expired/corrupt sessions, storage failures, login/signup/logout, confirmation mismatch, 429 countdown, exact expiry boundary, duplicate guards, verification 401 and late-response cancellation |
| `GuestImportViewModelTest` | 21 | No automatic import, consent, fresh snapshots, explicit conflict decisions, ordered imports, linked-outfit blocking after a garment failure, recoverable and aborting errors, account/session cancellation, refresh-only retry and bounded error display |

Expected outcomes are linked to individual test methods in the [wardrobe test specification](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/e2101315305e74e9b888f707195f80d98f836f2e/docs/wardrobe/wardrobe-viewmodel-spec.md) and [authentication/import test specification](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/e2101315305e74e9b888f707195f80d98f836f2e/docs/login/viewmodel-testing.md).

Wardrobe list/save and authentication tests connect the real ViewModels and repositories to MockWebServer and temporary or in-memory stores. Analysis, generation and import tests control the image/file/repository execution boundaries while exercising the production state transitions. Coroutine test dispatchers, a shared virtual clock and response gates control timing; the tests do not wait for arbitrary wall-clock sleeps. Existing repository tests remain in the full suite, including 17 authentication and 9 import tests. No new dependencies were added, and the public screen constructors still delegate to the existing production operations.

**Regression found by the tests.** Initially, two reset-and-restart tests failed: a cancelled worn-photo job's `finally` block cleared `busy` after a new job had started. The single- and multi-garment ViewModels now prevent cancelled jobs from publishing error or completion state. Both tests pass after the fix without changing their expected outcomes; the new request remains busy until its own response arrives.

**Latest JVM-only coverage — Frontend CI**

| ViewModel and its coroutine classes | Lines (C0) | Branches (C1) |
| --- | --- | --- |
| `WardrobeViewModel` | 93.4% (71/76) | 82.5% (33/40) |
| `GarmentAnalysisViewModel` | 79.3% (23/29) | 80.0% (8/10) |
| `WornBatchViewModel` | 89.5% (136/152) | 86.4% (57/66) |
| `WornGenerationViewModel` | 86.5% (77/89) | 68.8% (22/32) |
| `AuthViewModel` | 95.4% (62/65) | 80.8% (42/52) |
| `GuestImportViewModel` | 96.7% (89/92) | 93.4% (71/76) |

| Aggregate scope | Lines (C0) | Branches (C1) | Comparison with existing target |
| --- | --- | --- | --- |
| All app ViewModels | 69.4% (768/1106) | 61.4% (444/723) | Meets 60% lines / 40% branches |
| Wardrobe ViewModels | 77.5% (316/408) | 61.1% (135/221) | Exceeds the ViewModel reference target |
| Android data layer | 74.8% (1126/1505) | 50.9% (591/1160) | 75% line target remains unmet |

In the local before/after runs, all-app ViewModel line coverage increased from 34.5% to 69.5%, and wardrobe ViewModel line coverage from 15.5% to 77.5%. The same commit's CI artifact gives the figures in the tables above. Locally, one additional line was covered in `AuthRepository` and one in the `AuthViewModel` refresh coroutine: local data-layer coverage was 74.9% (1127/1505), all-app ViewModel coverage 69.5% (769/1106), and AuthViewModel-family coverage 96.9% (63/65). Local and CI runs are recorded separately, not merged.

Aggregation uses the existing `coverage_by_layer.py` rules, exclusions and targets. Constructor/callback boundaries increased the measured source denominator; no class was removed to raise coverage. The wardrobe aggregate also includes Kotlin helper classes whose names contain `ViewModel`, so it is not the simple sum of the four class-family rows.

These are JVM-only results, not a replacement for the earlier merged JVM/device measurements. No new camera, AR, Keystore or device UI run, live AI accuracy evaluation, or production-server check was performed for this change. Remaining work includes the data-layer line target and device/integration paths outside these controlled operations.

Reproduce from `frontend/`:

```sh
./gradlew --no-daemon createDebugUnitTestCoverageReport assembleDebug lintDebug
python3 scripts/coverage_by_layer.py app/build/reports/coverage/test/debug/report.xml
```

On Windows PowerShell, use `.\gradlew.bat` and `python` with the same arguments. The [Frontend CI run](https://github.com/snuhcs-course/swpp-2026-project-team-14/actions/runs/42003661937) **passed**, including unit tests, coverage reporting and the debug APK build. Its `android-unit-coverage` and `stylemate-debug-apk` artifacts were uploaded; the downloaded coverage XML was checked against the figures above. Lint was run locally.

#### Virtual fitting validation (2026-11-05)

Issue #33 / PR #66 deliver the Nano Banana fitting flow. Backend tests use pytest/Django with synthetic images and a mocked provider. Android tests use JUnit, MockWebServer, Compose UI Test and WorkManager's `work-testing`; the ordinary production constructors remain available.

| Layer | Tests and verified behavior |
| --- | --- |
| Backend generation | `test_fitting_generation.py`: one paid-call contract, reference roles and outerwear instructions, safe provider errors, invalid/oversized outputs, and redirect credential protection. |
| Backend queue/API | `test_fitting_jobs.py` and `apps/fittings/tests.py`: consent, ownership/token checks, category/image validation, capacity, 10 concurrent submissions, 30 consecutive jobs, cancellation, failure, expiry and input/result cleanup. |
| Android HTTP/storage | `TryOnClientTest`, `FittingRepositoryTest`, `FittingTaskStoreTest`, `VirtualFittingModelsTest`: input bytes, polling, deadlines, account separation, checkpoints, private cache and all 24 model assets/selections. |
| Android background/UI | `FittingWorkerTest`, `FittingFlowTest`, `PhotoFittingTest`: gallery/virtual-model choices, invalid/cancelled photos, garment originals, duplicate guards, resume, completion notifications, saved results, gallery-save pixels, notification links and account changes. |
| Test isolation | `ProfileDispatcherRuleTest`: delayed IO must finish before resetting Main under both Standard and Unconfined test dispatchers. This addresses the intermittent CI exception observed before the next profile test. |

**Execution results.** At `a1af9c2`, regression verification passed: pytest **267 passed / 1 existing skip**, Django **232**, Android JVM **315**, migration checks, debug APK and instrumentation APK builds, and local lint. The 315 JVM tests passed in three full local runs. Fitting-specific counts are **49 backend**, **40 JVM** and **39 device** tests; these are subsets, not extra tests to add to the regression totals.

All 39 fitting device tests passed without skips on local Android 16/API 36 and CI Android 15/API 35. [Backend CI](https://github.com/snuhcs-course/swpp-2026-project-team-14/actions/runs/42015017344) and [Frontend CI](https://github.com/snuhcs-course/swpp-2026-project-team-14/actions/runs/42015017331) passed.

The fitting CI job provisions an emulator, grants notification permission and runs the fitting UI/worker/flow classes with merged coverage. Permission grant/denial branches use controlled registry/context responses; notification posting is checked with OS permission granted. The regular frontend job retains JUnit XML and HTML as well as coverage reports even after failure. Camera, AR and other device tests still follow their existing execution policies.

**Coverage snapshot.** Backend C0 is statement coverage and Android C0 is source-line coverage. C1 is branch coverage. The Android snapshot merges JVM and local API 36 device execution and is limited to `data/tryon` and `ui/tryon`.

| Scope | C0 | C1 |
| --- | ---: | ---: |
| Backend apps/fittings | 100.0% (311/311) | 98.8% (79/80) |
| Android fitting data package | 96.8% (328/339) | 86.6% (251/290) |
| Android fitting UI | 93.3% (319/342) | 73.7% (171/232) |
| Android fitting combined | 95.0% (647/681) | 80.8% (422/522) |

These results exceed the existing backend application-logic and Android data/UI C0 targets in §2.1. The backend and Android data C1 targets also pass; the UI has no C1 target because Compose adds generated branches. No source was excluded to improve these fitting figures. Coverage does not measure image fidelity or external-provider service reliability.

**Reproduction.** Use the existing development environment; no paid inference is required.

~~~sh
# backend/
python -m coverage erase
python -m coverage run -m pytest -q
python -m coverage run --append manage.py test apps --settings=config.test_settings --noinput
python -m coverage html
python -m coverage json -o coverage.json
python scripts/coverage_by_component.py coverage.json

# frontend/: a running dedicated emulator is required for the device command.
./gradlew --no-daemon createDebugUnitTestCoverageReport assembleDebug lintDebug
ANDROID_SERIAL=emulator-5556 ./gradlew -PandroidTestCoverage \
  -Pandroid.testInstrumentationRunnerArguments.class=com.swpp.stylemate.home.PhotoFittingTest,com.swpp.stylemate.data.tryon.FittingWorkerTest,com.swpp.stylemate.data.tryon.FittingFlowTest \
  createDebugAndroidTestCoverageReport createAggregatedCoverageReport
python3 scripts/coverage_by_layer.py \
  app/build/intermediates/aggregated_code_coverage_data/global/collectDebugAggregatedCoverage/debugAppAggregatedXmlReport.xml \
  --package-prefix com/swpp/stylemate/data/tryon \
  --package-prefix com/swpp/stylemate/ui/tryon
~~~

On PowerShell use `$env:ANDROID_SERIAL='emulator-5556'`, `.\gradlew.bat` and `python`. Install the instrumented debug APK and grant `android.permission.POST_NOTIFICATIONS` before tests that post notifications. Use an explicit emulator serial; connected tests must not remove a user's installed app or data. The project enables `android.injected.androidTest.leaveApksInstalledAfterRun=true`. HTML reports, raw measurement records and synthetic test output files remain outside Git.

#### HE feedback and chat context validation (2026-11-12)

PR #72 (HE feedback: the home carousel and star ratings, the calendar, the home region, recommending
without a body profile, error messages, latency) and PR #74 (days and places in chat). Windows 11,
Python 3.11, JDK 21 and Android Emulator Medium Phone (Android 16 / API 36), on `73-chat-trips` after
merging `develop` (`e17b04b`), which contains both PRs.

| Scope | Result |
|---|---|
| Backend | pytest 285 passed; Django tests (`apps.outfits`, `apps.users`, `apps.body_profiles`) 120 passed |
| Android JVM unit tests | 336 passed, 0 failed |
| Android device test | `HomeScreenTest` 6/6 passed (swipe, one outfit for a small wardrobe, star rating, region picker, body-analysis row) |
| Chat evaluation (PR #74) | 33 of 34 fixed cases passed, the same as before the change |
| CI | Backend and Frontend CI passed on `3612897` (#72) and `e17b04b` (#74) |

**Behaviour covered.**
- **Recommendation without a body profile:** works with no `body` and with only the preferences. Nothing is filtered as too small, and the shown score leaves the body component out.
- **Shown score:** the calibration is monotone with fixed ends and leaves out flat taste.
- **Days and places in chat:** day parsing (absolute dates, weekdays, weekends, relative words), place lookup, the forecast note and the fallback when the forecast is unavailable.
- **Weather cache:** fresh, stale with one background refresh, and a failed refresh.
- **Home:** three outfits or one, swiping selects the outfit actions use, refresh replaces the set, a region change reloads the weather and the outfits, and a failed refresh keeps the outfits and gives the reason.
- **Chat:** the save toggle and a failed unsave, opening without a body profile, cancelling a request.
- **Error messages:** each failure code maps to its message.

**Checked on the emulator with the local backend.**
- **Outfit cards:** neighbouring outfit cards showed different ratings (5.0 / 4.0 / 3.5).
- **Region:** picking 대구 changed the weather to 17 °C and loaded new outfits.
- **No server:** with the server stopped, 홈 showed the connection message and recovered with 다시 시도.
- **Calendar:** only "팀 회의" out of two test events was shown.
- **Chat:** the cancel confirmation and the save toggle worked.

**Coverage.** Coverage was not measured for these PRs.

**Not tested here.** The gunicorn change (2 → 8 threads) is configuration. It was not load-tested on the course server; §2.3 was measured before it.

#### Wardrobe gap analysis validation (2026-11-12)

PR #76 on Windows. Backend: commit `dcb038c`, Python 3.12, the same commands as Backend CI. Android: commit `ea33a40`, JDK 21 and Android Emulator Medium Phone (Android 16 / API 36).

| Scope | Result |
|---|---|
| Backend | pytest 315 passed; Django tests 249 passed; no migration changes |
| Backend coverage | `recommendation/gaps.py` 100 %; Recommendation logic 93.5 % / 84.8 %; Wardrobe and outfit APIs 88.8 % / 80.3 % |
| Android JVM unit tests | All passed. JVM-only coverage: data 74.4 % / 53.3 %, ViewModel 70.0 % / 61.5 % |
| Android device test | `WardrobeAnalysisDialogTest` 7/7 passed. UI is measured with device tests, so the JVM-only UI number is not reported. |

#### In-app satisfaction rating validation (2026-11-26)

Issue #106, commit `d406d84`. Backend: Linux, Python 3.10.12 and Django 5.2.17 with SQLite test settings. Android: Windows, JDK 25.0.2 (Android Studio JBR).

| Scope | Result |
|---|---|
| New backend tests (`apps/usage/test_ratings.py`) | 15 passed: prompt decision (first use, 12-hour boundary, "don't show again" per task, other accounts, failure → no prompt), the four answers, re-sent events, 16 invalid payloads rejected atomically, authentication, rows kept after account deletion, CSV columns and KST time, and `rating_prompt` on the recommendation, garment save and completed fitting responses |
| Existing backend tests | `apps.users`, `apps.wardrobe`, `apps.outfits`, `apps.fittings`, `apps.usage`: 277 passed; no migration changes. Two existing assertions were extended for the new `rating_prompt` field (garment save round trip, worn-photo batch save). |
| Backend pytest | `tests/recommendation/test_gaps.py` and `test_search.py` (the pytest files that call the changed APIs): 49 passed. The full pytest suite was not run in this environment (no OpenCV/MediaPipe). |
| New Android tests (`RatingPromptsTest`) | 6 passed: drag position → 0.5-step score, event format matching the server, skip event, one request at a time, cancel only before showing, onboarding pause and expiry |
| Android JVM unit tests | 394 passed, 0 failed; debug APK built |
| Device checks | Not yet run: dialog after a home refresh (≈5 s) and a fitting result (≈2 s), no repeat when reopening a result, and closing only with the buttons. To be checked before the alpha session. |

#### Iteration 5 feature validation (2026-11-23 – 12-03)

Dongkun Moon's Iteration 5 PRs. Each PR ran the backend (pytest and Django tests with `config.test_settings`) and the Android JVM tests locally, and the device tests listed below on the emulator (Android 16, 1080×2400); CI ran on every push. Counts are the full suites at the time of each PR, so they grow from row to row. Design: §10 of the Design Documentation.

| PR | New or changed tests | Backend | Android JVM | Device and manual checks |
|---|---|---|---|---|
| [PR #94](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/94) refresh rotation, one 코디북 entry, chat reasons, fitting progress | `test_search.py` (rotation keeps every score), `test_chat_reasons.py` (directions, colours, named, added and removed garments, forecast, honest warmth); Django: one entry per combination, hidden duplicates, `changes`, fitting stage/progress | pytest 327, Django 257 | 399 | Emulator, local backend: three refreshes led with three different outer layers; 밝게 and 따뜻하게 showed their reasons. Fitting progress not run on a device (paid generation); covered by unit and API tests. |
| [PR #96](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/96) login-only | Import tests removed; the import routes return 404; MY tests check the entry is gone | pytest 322, Django 243 (401 on every remaining API) | 364 | `UxPhaseOneTest#profileHasNoGuestDataImport`, `AppNavigationTest` (6) passed |
| [PR #98](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/98) chat validation, parallel downloads | Iteration 5 chat set (§3.11) | pytest 322, Django 254 | 396 | Both chat sets run: base 34/34, Iteration 5 23/24, 0 critical |
| [PR #102](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/102) 홈 save state | 3 new `HomeViewModelTest` cases (removed → unsaved, saved elsewhere → saved, a failed check keeps the buttons) | — | 399 | Emulator: removed in 코디북, back on 홈 the card shows + 저장 |
| [PR #107](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/107) wardrobe rail | 11 display-image tests; 27 rail, hanger and cutout tests; 5 device tests updated for the rail | pytest 327, Django 258 | 397 | `WardrobeRailTest` 6/6 and the wardrobe device tests passed; 47-garment account checked on the emulator |
| [PR #109](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/109) stored cutouts | 14 Django tests: save hooks for both paths, stored PNG served without the model, re-render on a new photo or model, unclear photo still saves, delete and shared files, backfill, garment-only crops, colour shortcut only for AI flat-lays, enclosed gaps | pytest 327, Django 272; `makemigrations --check` clean | 400 | `make_cutouts` stored 47 PNGs in 15.6 s; a save returned in 0.02 s and its PNG appeared ~1 s later; real phone photos (T-shirt on a floor, ivory slacks) cut out cleanly after the fixes |
| [PR #112](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/112) styled looks | `test_sizes` (measured length, then label, then kind); GrabCut cases; `OutfitHangersTest` (one scale, coat longer than a tee, top balanced against the bottom, jacket never narrower than the shirt, stable tilts, fit and centring) | pytest 327, Django 278 | 410 | `HomeScreenTest`, `OutfitActionLayoutTest` passed; 홈 and 코디북 checked with coats, puffers, shirts, knits, slacks and skirts |
| [PR #114](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/114) fitting flow | Person and full-body checks before any job; `FittingTaskStoreTest` (card choice with several fittings, old tasks never shown, gallery preview lifetime); `fittingNotificationsPlayTheAppsSoftChime` | pytest 327, Django 283 | 417 | `PhotoFittingTest`, `FittingFlowTest`, `FittingWorkerTest`, `HomeScreenTest` passed; on the emulator: one fitting to the end, one followed by the card, saving while running, two at once, swiping a card away, gallery photos, retry with another photo, a T-shirt photo and a half-body photo refused. Not automated: the 3-fitting limit (WorkManager). |
| [PR #125](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/125) hold to spread, region picker | `test_places.py` (ranking, city retry, one-day cache, login, long queries, provider failures); spread layout; `RegionPickerTest` (initial consonants, projection, sky icons, tip rule, every city hall inside the coastline and sea points outside, keys by coordinates) | pytest 331, Django 330 | 466 | Hold on 홈 and the 코디북 grid; the tip; 부산 from the map; 홍대 in Korean and ㄱㄹ; a searched place kept after restart |
| [PR #134](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/134) (merged) connection states | 3 `ConnectionProblemTest`, 2 `ConnectionStateTest` | — | all passed | Wi-Fi and data off → offline state on 홈, 옷장, 코디북; server stopped → retried by itself and showed server-down; server back → 다시 시도 loaded |
| [PR #137](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/137) (merged) save by asking | `test_chat_save.py` (19 phrases); `apps.outfits.test_chat` 29 (no model call for a pure save, only the edit text reaches the model, a failed edit does not save, 저장 취소 is not a save); `ChatViewModelTest` 35 | Django chat tests 29 | all passed | `ChatScreenTest` (10), `OutfitActionLayoutTest` (5) passed |
| [PR #138](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/138) (merged) savable ranges | `tests/test_body_ranges.py` (8); `SavableRangeTest` (3) | pytest 339, Django 330 | `BodyProfile*` passed | — |
| [PR #140](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/140) (merged) frame type, silhouette, deletion notice | `BodyFrameTest` (7), `BodySilhouetteTest` (7) | — | 480 | Emulator: the card with the silhouette in MY → 내 체형 정보; the deletion card with steps on the capture guide and without on the photo input screen. The analysing and result screens were not run end to end with new photos. |

**Known failures outside these PRs.** These device tests also fail on clean `develop` and are not counted as regressions: four delete-confirmation tests in `WardrobeScreenTest` and `WardrobeDeletePreviewTest` (they expect older dialog text), `AuthenticationFlowTest` (2), `UxHierarchyTest.photoPreviewStaysInlineAndKeepsTheMessageFocused`, `UxPhaseOneTest.bodyInputKeeps…` and `WornRegistrationTest` (3). On PR #138, `PhotoFittingTest` and `HomeRegionSelectionTest` timed out once each in CI while waiting for the keyboard and window focus; neither touches the change, and the waits are being made tolerant of slow CI emulators.

#### Virtual-fitting reference expansion (2026-12-03)

[PR #143](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/143), head [`33e07d8`](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/33e07d840c64f3bf2994d6b65e5e1127ed81df3c), expands the reference catalog from 24 to 49 photographs and was merged into `develop` as [`859f3fe`](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/859f3fe8b0bd041f32f3dcb57595bc032bf8a078). The local validated integration tree was unchanged when the feature commit was moved onto `develop` at `9b55c10`.

| Scope | Result | What it checks |
| --- | --- | --- |
| Full Android JVM suite | **500 passed**, 0 failures, errors or skips | Seven catalog tests include the 168 cm / 44 kg feedback case, intermediate heights, all 49 references being selectable, nearest endpoints, invalid inputs and stable cache identities. These seven are included in the total. |
| API 36 read-only emulator | **42 passed**, no skipped cases, across `PhotoFittingTest`, `FittingWorkerTest` and `FittingFlowTest` | The UI displays the new female 170 cm / 45 kg match; all 49 assets decode at 576 × 864; existing selection, saved results, background work, notifications and reopening still work. |
| APK and assets | Debug app and instrumentation APK builds passed | The APK and prompt manifest each contain 49 distinct matching images. All original 24 image hashes are unchanged; total model-image size is about 1.1 MB. |
| Static checks | Android lint: **0 errors**; `git diff --check` passed | Existing lint warnings remain. |
| Compatibility with issue #141 / PR #142 | **No overlapping changed files or merge conflicts**; combined Android JVM suite **502 passed** with no skips; combined debug/instrumentation builds and lint passed | Verified an actual uncommitted integration of both PR heads; PR #142 was not merged as part of this fitting change. The 502-test combined run is separate from the 500-test feature run. |

[Frontend CI](https://github.com/snuhcs-course/swpp-2026-project-team-14/actions/runs/47032828020) **passed** both `test-and-build` and `fitting-device-tests`, including the API 35 emulator tests and signed-release network-policy checks. Its results are reported separately from the local API 36 run.

**Interpretation.** Imagegen supplied the 25 new source assets; their framing, outfit, background and silhouette differences were visually inspected. Software-flow tests use synthetic photos and controlled server/provider responses. They do not measure body-weight reconstruction accuracy, image-generation quality or live provider latency; no paid fitting regeneration or school GPU test was run for this expansion. Existing coverage figures remain dated snapshots, not a new coverage measurement or a probability of correctness.

### 2.3 Load testing (recommendation API)

Traffic test of the home outfit recommendation button (`POST /api/outfits/recommend/`) on the course server. Scripts and run order: `backend/loadtest/` ([PR #78](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/78)).

| Item | Setting |
|---|---|
| Server | One backend pod (backend image `sha-7793a43`; gunicorn, 1 worker and 2 threads; CPU limit 2 cores) and MySQL |
| Load | k6 with 20 test accounts copied from one wardrobe (the API locks the user row, so each virtual user has its own account) |
| Pass criteria | NFR-O4 (within 10 s), failed requests < 1 %, no failed request during a rolling restart |

**Measured version.** All runs used the deployment before PR #72, which raises the gunicorn threads from 2 to 8 and caches the weather ([0ca86e3](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/0ca86e3)). That configuration was not re-measured. The test sends a fixed temperature, so the weather call and its cache are not part of these numbers.

| Test | Date | Result |
|---|---|---|
| Step load, 1 → 8 requests/s (20 s ramp and 60 s hold per step) | 2026-10-26 | 2,809 requests, 0 failed; p50 58 ms, p95 72 ms |
| Step load, 3 → 24 requests/s | 2026-10-26 | 8,429 requests, 0 failed; p50 54 ms, p95 77 ms, p99 100 ms, max 223 ms. At 24 requests/s: p95 88 ms, backend CPU about 1.86 cores |
| Latency breakdown at 1 request/s | 2026-10-26 | Average 66 ms: network round trip (health check) about 17 ms, recommendation calculation in the pod (`inproc_timing.py`) about 9 ms, the rest mainly database access (user row lock, garment reads and outfit save) |
| Rolling restart under 2 requests/s, before the fix | 2026-10-26 | 2 of 675 requests failed (504); the old pod was stopped while still receiving requests |
| Rolling restart, after the fix | 2026-11-01 | No failed request. Fix: a 10 s `preStop` wait before the old pod stops ([6de3dfc](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/6de3dfc)) |

**Findings.** Latency did not rise up to 24 requests/s, so the limit was not reached. The calculation is a small part of the response time; the next limits are database access and the backend CPU (close to its 2-core limit at 24 requests/s).

### 2.4 Slowest flows and pipelining (Iteration 5)

Issue [#97](https://github.com/snuhcs-course/swpp-2026-project-team-14/issues/97), [PR #98](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/98). The question was which user-facing flow takes longest, and which of its steps can overlap. Paid generation was not run for this; the generation times below are the ones recorded in §3.7.

| Flow | Typical time | Where the time goes | Source |
|---|---|---|---|
| Virtual fitting | **≈ 24 s** per image (22–24 s) | One synchronous call to the image model; the server allows 2 at a time, so 10 jobs submitted together finished after 105 s | §3.7 |
| Garment photo analysis | tens of seconds | One vision-model call per photo | PR #49 |
| Chat with free text | ≈ 1.9 s | One language-model call; buttons need none (≈ 0.08 s) | PR #72 |
| 홈 recommendation | 54 ms p50 on the course server | The calculation itself is ≈ 9 ms; the rest is network and database | §2.3 |
| Weather | 1.4 s → ≈ 20 ms | Open-Meteo, now cached | PR #72 |

**Virtual fitting, step by step.**
1. **On the phone:** read the person photo, check the outfit, and download each garment photo from the server. The downloads used to run one after another.
2. **Upload:** send the person photo and up to three garment photos as one JSON request.
3. **On the server:** wait in the queue (2 jobs at a time), then make one call to the image model. This is ≈ 24 s and cannot be split.
4. **On the phone:** poll the job every second, then download the finished image.

**What overlaps now.**
- **Garment photos:** they are independent, so the worker downloads them together and keeps the slot order. Locally three photos took 49 ms one after another and 14 ms together. On the school server each request also crosses the gateway, so three round trips become one.
- **The wait itself:** the model call cannot be split, so the remaining improvement is perceived. PR #94 shows the stage and an estimated progress bar instead of a blank wait.

**Not changed, with the reason.**
- **More than 2 fitting jobs at once:** this would shorten the queue (105 s for 10 jobs) but depends on the provider's rate limit and cost, which the fitting owner manages (`FITTING_CONCURRENCY`).
- **Downloading garment photos while the user picks a person photo:** this would hide the remaining download time. It needs the downloads cached between the fitting screen and the background worker, which is more change than the saving justifies.

The local weather-cache probe recorded approximately **1.4 s** for the first request and **20 ms** for a cached response (PR #72).


## 3. AI Module Testing

### 3.1 Evaluation target and fixed cases

PR #39 evaluates `recommendation/chat_intent.py::parse`, which converts natural-language requests into structured editing intent.

The evaluation set contains 34 fixed cases and one synthetic 14-item wardrobe.

| Category | Cases |
|---|---:|
| Single directions | 8 |
| Slot restrictions | 5 |
| Keep and change | 3 |
| Negation and colours | 4 |
| Occasion-to-direction mapping | 4 |
| Undo | 2 |
| Named garments | 3 |
| Unsupported or contradictory requests | 3 |
| Locks and conversation history | 2 |
| **Total** | **34** |

Each case specifies the request, current outfit, locks, history and expected fields.

### 3.2 Scoring method and success criteria

The runner compares the structured output with each case's specified expectations. Every specified expectation must pass for the case to pass.

Scored fields include action, included/excluded directions, changed/kept slots, requested/excluded colours, exact garment IDs and outerwear removal.

Critical errors include case-specific negation and keep violations, invented garment IDs, and assigning the same slot to both keep and change. ChatModelError carries explicit kind and code fields. Invalid JSON or schema responses are classified as format errors and count as failed cases without retry. Infrastructure failures are retried; unresolved infrastructure errors produce an INCOMPLETE run.

| Metric | Predefined pass criterion |
|---|---:|
| Case pass rate | ≥80%: at least 28/34 cases |
| Critical errors | 0 |
| Format errors | 0 |

Cases and criteria were committed before the official evaluation:

| Commit | Content |
|---|---|
| f5b4255 | Fixed cases and rubric |
| eab64a0 | Evaluation runner |
| 046fcac | Invalid Gemini response classification |
| d16ae21 | Official evaluation results |

### 3.3 Execution and results

| Item | Recorded value |
|---|---|
| Execution time | 2026-10-31 01:13:59 KST |
| Provider | Gemini API, direct call |
| Model | gemini-3.1-flash-lite |
| Temperature | 0 |
| Case-set version | 1 |
| Scored cases | 34 |
| Passed cases | 33 |
| Pass rate | 97.06% |
| Critical errors | 0 |
| Format errors | 0 |
| Unresolved infrastructure errors | 0 |
| Verdict | PASS |

Chat-intent evaluation — PR #39, commit d16ae21. Direct Gemini API evaluation with gemini-3.1-flash-lite passed 33 of 34 cases (97.06%), with 0 critical errors, 0 format errors and a PASS verdict. Execution time: 2026-10-31 01:13:59 KST. This recorded run used direct Gemini. Runtime provider selection is configurable through `CHAT_PROVIDER`/`model_config()`; the source defaults do not by themselves verify the deployed provider or model.
<img width="321" height="507" alt="7" src="https://github.com/user-attachments/assets/f4770978-6529-46d3-b2d9-b3b90ecee711" />


The first attempt encountered a transient API error. Error classification was corrected, and the complete rerun above was committed as the official result.

### 3.4 Findings

Case dir-02, “전체적으로 차분한 느낌으로 바꿔줘”, failed because the model selected formal while the case expected darker. This phrase is an improvement target for subsequent prompt development and evaluation cases.

> [!NOTE]
> Fixed in Iteration 5: a prompt rule now reads 차분하게 as darker, and the base set passes 34 / 34 on the current model (§3.11).

The measured pass rate describes structured request interpretation on the fixed case set.

### 3.5 Evidence and reproduction

- [Fixed cases](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/d16ae21/backend/eval/chat/cases.json)
- [Rubric](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/d16ae21/backend/eval/chat/RUBRIC.md)
- [Runner](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/d16ae21/backend/scripts/eval_chat.py)
- [Per-case results](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/d16ae21/backend/eval/chat/results/20261031-011359.json)

Run from backend/. The service and evaluator share model_config() for provider/model selection. The runner records the resolved provider, model and temperature.

Inspect the configuration without making a model call:

```powershell
.\.venv\Scripts\python.exe scripts/eval_chat.py --show-config
```

Reproduce the recorded direct-Gemini configuration:

```powershell
$env:CHAT_PROVIDER = 'gemini'
$env:GEMINI_TEXT_MODEL = 'gemini-3.1-flash-lite'
.\.venv\Scripts\python.exe scripts/eval_chat.py --expected-provider gemini --expected-model gemini-3.1-flash-lite
```

For production-path evaluation, configure OpenRouter and the deployed model. The --expected-provider and --expected-model options stop execution before model calls if the resolved configuration differs.

### 3.6 Chat satisfaction metric

PR #37 collects in-chat ratings separately from home and Codi Book feedback.

| Item | Definition |
|---|---|
| Data | Latest non-null channel=chat rating per account and garment combination |
| Scope | Explicit participant allowlist and evaluation period |
| Metric | likes / (likes + dislikes) |
| Excluded | Cancelled/unrated combinations, home/Codi Book ratings, accounts outside the allowlist and ratings outside the period |
| Minimum sample | 20 valid account–garment-combination ratings |
| PASS | At least 20 valid ratings and satisfaction ≥50% |
| FAIL | At least 20 valid ratings and satisfaction <50% |
| INCOMPLETE | Fewer than 20 valid ratings |
| Collection status | User-data collection scheduled after deployment/device verification |

Saving a rated chat outfit reuses the existing outfit. Rating changes and cancellation recalculate taste from the baseline and remaining feedback records. Repeating the same rating preserves its timestamp and does not create another learning event.

The minimum sample counts ratings, not distinct participants. Team/test accounts are excluded from the participant allowlist. The evaluation period and participant list are fixed before collection.

Aggregation command; replace the example dates and account names with the actual evaluation scope:

```powershell
python manage.py chat_satisfaction --since "2026-11-03T00:00:00+09:00" --until "2026-11-04T00:00:00+09:00" --participants he_user01 he_user02
```

The command reports the period, selected account count, rating counts, satisfaction rate and verdict.

### 3.7 Virtual fitting model experiments

The exploratory investigation below covers the school GPU, free Cloudflare API, three paid editors, and earlier 2D/3D candidates. [Design Documentation §7.2](Design-Documentation#72-model-selection) retains the resulting implementation decision. These comparisons were authorized as **exploratory experiments without a preregistration commit**, and do not constitute a formal pass/fail image benchmark or a K-Fashion recommender evaluation.

The paid comparison checked garment presence, visible inner/outer separation, removal of an existing coat, preservation of person/pose/background, and graphic/fabric details. Nano Banana and GPT returned images in all four tested cases each; Seedream returned three and blocked the coat-to-cardigan case. These small samples do not establish a general success rate.

| Nano Banana integration case | Image receipt time | Observation |
| --- | --- | --- |
| One top + bottom job | 24.3 s | 24.0 s server generation interval. |
| One job with outerwear | 22.3 s | 21.9 s server generation interval. |
| Ten simultaneous top + bottom submissions | First 19.8 s; all 105.3 s | Two external calls at a time; all ten jobs completed. |

The integration run returned 12 JPEGs at 1696 × 2528, including the two single-job cases. It checked account isolation, input deletion and server-job deletion after retrieval. It used a script, not ten phones. The recorded paid comparison and integration costs were $0.8253 and $0.7007 respectively ($1.5260 combined), within the approved $3 experiment budget.

Direct API measurements include upload, provider processing and image receipt, while excluding app navigation and notification delay. Earlier FASHN batch measurements and external API response times use different intervals; they are not interchangeable. Provider VRAM is undisclosed.

The feature's acceptance checks cover the implemented flow and manually reviewed local previews. A controlled visual-quality study, physical-fit accuracy, 50-user production load, provider-side immediate deletion, and live school-server end-to-end generation are not established by these results. K-Fashion FITB and chat-intent evaluations retain their separate cases and criteria.

The table summarizes **exploratory observations**, not a benchmark under identical conditions. Times are direct script/API image-receipt times; model loading and GPU allocation are excluded. Earlier models used different hardware, settings and inputs. Ten-request values mean the last completion, not ten simultaneous GPU executions.

| Model | Top + bottom / with outerwear | Peak VRAM (GiB) | Observed quality limitations | 10 requests | Outerwear observation |
| --- | --- | --- | --- | --- | --- |
| Nano Banana 2.1 | 46.4 s / 23.3–37.8 s | API: undisclosed | Face, fit and denim-pattern reinterpretation | 105.3 s; 2 external calls at a time | 4/4 tested cases; existing-coat removal/replacement succeeded |
| GPT Image 2.6 Sunburst | 42.1 s / 37.2–41.3 s | API: undisclosed | Changes to faces, framing and fine garment details | Not measured | 4/4 tested cases succeeded |
| Seedream 5.0 Pro | 39.9 s / 43.8–45.1 s | API: undisclosed | Fine-pattern changes and provider filtering | Not measured | 3/4; coat-to-cardigan case blocked |
| FASHN VTON 1.5 | 23.3 s / 34.7–35.9 s | 10.39 | Clipped sleeves/shoulders/front panels and mask boundaries | 217.9 s of server processing | Sequential inference plus compositing; errors remained |
| Cloudflare FLUX.2 Klein 4B | 4.3 s / 9.6 s | API: undisclosed | Graphic lettering, identity and proportion changes | Not measured | Successful example used 2 edits; 1-edit attempts were blocked |
| CatVTON | 5.3 s / not measured | 11.67 | Denim noise and lost skin texture | Not measured | Layering not verified |
| Qwen-Image 2.1 Turbo | 3.5 s / 3.8 s | 41.24 | Fit, small-pattern and logo changes | 28.3 s | Supported in tested cases |
| FLUX.2 Klein 4B | 1.4 s / 1.4 s | 7.52 | Limited product-pattern/logo fidelity | 11.2 s | Attribute-JSON description input |
| FastFit | 2.8 s / 5.3 s | 6.53 | Hand/shoe distortion, mixed inner/outer layers, lost details | Not measured | Experimental and unstable |
| DreamLite-mobile | 0.78 s / 0.78 s | 7.03 | Face, pose and shoe changes | 7.9 s | Unstable |
| Mobile-VTON | 5.4 s / 8.0 s | 6.61 | Incorrect bottoms and missing inner layers | 54.3 s | Unstable |
| VIBE-DistilledCFG | 0.89 s / 0.88 s | 10.24 | Face, hat, shoe and inner-color changes | 8.9 s | Unstable |
| Google Vertex AI Virtual Try-On | Not measured | Not measured | Not evaluated | Not measured | Excluded when paid usage was not authorized |

Additional 3D prototypes were considered separately:

| Model | Investigation result | Reason for exclusion from the delivered feature |
| --- | --- | --- |
| Hunyuan3D | Textured, rotatable mesh generation | A mesh generator alone did not provide garment replacement, body alignment and reliable layer handling. |
| TripoSR | Fast single-image shape reconstruction | Reconstructed shape did not meet the required person-specific, clothed preview quality. |

Measurement conditions matter:

- The later FASHN row used A100 40GB, BF16, 576 × 864 and 50 steps per garment. 10.39 GiB is maximum **reserved** CUDA memory; maximum allocated memory was 5.63 GiB. Its 217.9 s value is a server batch interval, excluding app scheduling and not an outerwear load test. An earlier 30-step run measured 16.4 s / 21.4 s and 7.32 GiB; it is a different configuration.
- Cloudflare's 9.6 s is the sum of top/bottom generation and a second outerwear edit, using 576 × 864 output and four steps. Paid models used one request per image.
- Paid top/bottom values used the seated, already-coated person. Outerwear ranges cover different successful cases; they do not imply that adding outerwear is intrinsically faster.
- External APIs disclose no provider VRAM. “Undisclosed” does not mean zero. Historical GPU peaks are observations, not minimum hardware requirements.

The **integrated Nano Banana API** was also tested separately: one top/bottom job took 24.3 s, one outerwear job 22.3 s, and ten simultaneous backend submissions returned the first image at 19.8 s and all images at 105.3 s. Two external calls ran at once; all 12 requests returned 1696 × 2528 JPEGs. This test submitted jobs from a script rather than ten phones.

The choice is based on outerwear behavior and integration requirements, not a universal quality ranking. Face, texture and garment-detail changes remain possible. Full settings, costs and measurement-record references are in the [model comparison](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/a1af9c2/docs/tryon/model-comparison-2026-10-30.md).

Recorded person-input probe: **71 photos**; the 31 person photos had at least 0.7% head pixels, while 40 garment/flat-lay/screenshot inputs had at most 0.2%. All **22** full-body examples passed the person/full-body gate. These observations support the gate thresholds in Design §10.4; they are separate from paid fitting-quality evaluation.

### 3.8 Body analysis

**Evaluation target.** `body_analysis` estimates body measurements from front/side photos and height using the pose, clothing and ridge-correction pipeline. The shared API schema has 16 types; this benchmark scores the 14 types with ground truth in its `EVALUATED` list, rather than every possible returned field.

**Fixed set and ground truth.** Real photos with tape measurements are not available yet, so the module is evaluated on a synthetic benchmark: 8 fixed 3D bodies (4 female, 4 male, from slim to heavy and short to tall) rendered from the front and the side in underwear, tight and loose clothing. The true values are measured on each body's 3D mesh (`docs/body-analysis/04-synthetic-benchmark.md` §3). This gives 112 measurements per clothing condition. The correction model was trained on 240 other, randomly sampled bodies and is also checked on 48 held-out random bodies.

**Scoring and criteria.** Per measurement, accuracy = 100 − |estimate − truth| / truth × 100, and the error in cm. The benchmark plan (`docs/body-analysis/03-benchmark-plan.md`, committed on 2026-09-24 before the results of 10-03) expects a measurement error of 3–6 cm on real photos and sets its pass targets (ratio error ≤ 0.08, silhouette κ ≥ 0.6, invalid photos rejected ≥ 90 %) for the real-photo set. On the synthetic set the result is reported against the 3 cm end of that range, and loose clothing must be flagged rather than measured silently.

**Results** (run `backend/scripts/accuracy_report.py`, 2026-10-03, 56 s):

| Clothing | Mean accuracy | Lowest single value | Mean error (cm) | Measurements | Detected clothing |
|---|---|---|---|---|---|
| Underwear | **98.7 %** | 94.5 % | 0.55 | 112 | fitted (8/8) |
| Tight | **98.8 %** | 95.1 % | 0.53 | 112 | fitted (8/8) |
| Loose | 81.5 % | 21.2 % | 9.84 | 97 | top and bottom flagged (8/8) |

On the 48 held-out bodies the correction model lowers the error of every measurement by 40–90 % compared with geometry alone (for example waist 3.64 → 0.81 cm in underwear). The largest remaining errors are the neck and wrist circumferences (mean 97.3 % and 97.7 %).

**Findings.**
- In underwear and tight clothing every mean error is below 1 cm, well inside the 3 cm bound.
- Loose clothing inflates circumferences (waist 24.5 cm, chest 19.4 cm). The detector flagged it on all 8 bodies, so the app warns the user and lowers its confidence instead of showing those values as accurate.
- The result is optimistic: bodies, renders and the correction's training data come from the same 3D model, and the photos are perfectly framed. Validation on real photos with tape measurements (the plan's T1–T4 sets) was planned for Iteration 4 and has not been run yet; it remains open.

**Evidence and reproduction.** [Benchmark plan](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/cd3fbac/docs/body-analysis/03-benchmark-plan.md) · [synthetic benchmark](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/develop/docs/body-analysis/04-synthetic-benchmark.md) · [learned correction](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/develop/docs/body-analysis/05-learned-correction.md) · [accuracy report](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/develop/docs/body-analysis/07-accuracy-report.md). From `backend/`, with the benchmark photos in `private/benchmark_photos/`:

```powershell
.\.venv\Scripts\python.exe scripts/accuracy_report.py
```

### 3.9 Recommendation model

Moved to the top of this page, because recommendation quality is the app's key measure: [Recommendation Quality: Key Results](#recommendation-quality-key-results).

In 40 simulated requests on the
   45-item HE wardrobe the first outfit took 9 different values, and the mean score of the picked outfits
   fell by about 0.18 points out of 100. A jitter of 0 keeps results deterministic (used in the tests).

With a six-garment wardrobe one request takes about 10 ms of engine time on a laptop CPU
(onnxruntime, models loaded once per process via `lru_cache`).

**Finding: H and T hardly vary.** In the HE wardrobe, C and S spread widely across outfits, but H stays at about 70–75 and T at about 50–67.5. Because these two components barely change, they add almost the same amount to every outfit, so they do little to rank outfits and make the scores of different outfits look alike.

**Why the raw total looked low.** C is a percentile against real K-Fashion outfits, so an ordinary real outfit already scores only 0.5 on it, and the card showed round(100 × raw). In the 11/04 HE the shown scores bunched at 64–68, and two cards next to each other often differed by one point or not at all.

- **Effect:** a typical recommended outfit reads 4.5 stars, the top quarter 5, and only the weakest tenth (wrong for the weather, clashing colours) 3.5 or less. For the test account without style choices, 58 of 60 home outfits read 4.5 or 5 stars (scores 82–98, median 88; 65–73 before the calibration).

**Measurement: fill-in-the-blank (FITB).** One slot of a held-out validation outfit is hidden and the
model must pick the real garment among four candidates; chance is 25 %. 5,000 validation outfits.

| Scorer | All slots | Top+bottom outfits |
|---|---|---|
| PMI statistics only | 44.8 % | 44.5 % |
| Masked model only | 45.4 % | 42.8 % |
| Masked model, style token removed | 38.7 % | — |
| Masked + PMI (log-probability combination) | **50.1 %** | 48.2 % |
| What the app computes (pair score + PMI percentile average) | — | **48.8 %** |

Two conclusions were used: the two models are complementary — combining them gains about 5 points over
either alone, which is why `compat` averages both (`MASKED_SHARE = 0.5`) — and the style token matters
(removing it costs 6.7 points), which is why the profile's style chips are fed into the model as context
rather than used only as a filter. Because the two scores live on different scales, each is converted
into a percentile against the distribution of real K-Fashion outfits (`pair_calibration` per slot pair,
`calibration` for the logistic score) before they are averaged.

**P21: retraining on top+bottom outfits only.** Since the app never produces one-piece outfits and most
outfits are a top and a bottom, we retrained the masked model on the 105,066 outfits that contain both a
top and a bottom (`train_masked.py --require 상의,하의`) and evaluated both models on the same top+bottom
FITB set. The retrained model was slightly worse on every metric — app score 48.5 % vs **48.8 %**, masked
only 42.3 % vs 42.8 %, masked + PMI 47.9 % vs 48.2 % — so **the model trained on all outfits was kept**.
The reading is that one-piece and outerwear outfits still teach useful relationships between upper and
lower garments, and that the larger training set outweighs the closer match to the target distribution.
Only the quantile calibration of the pair score the app uses (`pair_calibration`) was added.

Display-calibration check: two runs with different seeds agreed within **0.01** at every knot, while their minima differed by **0.07**.

### 3.10 Garment analysis

**Evaluation target.** `apps/wardrobe/analysis.py::analyze_image`, which sends one garment photo to the OpenRouter vision model (`google/gemini-3.5-flash-lite`) and returns the garment's attributes, including its group (top, bottom, outerwear) and kind (for example 티셔츠, 청바지, 코트).

**Fixed set and ground truth.** 45 garment photos generated by the team with AI (flat-lays on a white background, the wardrobe used for HE; no K-Fashion data): 15 tops (T-shirt, shirt, sweatshirt, knitwear), 15 bottoms (jeans, pants, slacks, shorts, skirt) and 15 outerwear (jacket, coat, cardigan, puffer, vest). The ground truth is the garment kind each photo was generated as, written in its file name. A shirt also counts as correct when read as a blouse; every other kind has one correct answer.

**Scoring and criteria** (`backend/eval/garment/RUBRIC.md`, committed with the cases in [19dea87](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/19dea87) before the first run):

| Metric | Pass criterion |
|---|---|
| Group accuracy | ≥ 95 % |
| Kind accuracy | ≥ 85 % |
| Format errors (response fails the app's validation) | 0 |
| Unresolved provider errors (retried twice) | 0, otherwise INCOMPLETE |

A photo the model rejects (for example "more than one garment") counts as wrong. Key, credit or model-configuration errors stop the run, because they are not the model's judgement.

**Results** ([5538869](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/5538869), 2026-11-05):

| Item | Value |
|---|---|
| Model | `google/gemini-3.5-flash-lite` through OpenRouter |
| Scored cases | 45 |
| Group accuracy | **100 %** (45/45) |
| Kind accuracy | **100 %** (45/45) |
| Format errors / unresolved provider errors | 0 / 0 |
| Median time per photo | 1.84 s |
| Verdict | **PASS** |

**Findings.**
- Every group and kind was recognised, including the near kinds (slacks vs. pants, sweatshirt vs. T-shirt, puffer vest vs. puffer).
- The photos are clean flat-lays on a white background, so this measures recognition on easy inputs. Colour, fit and style are not scored, because a photo alone does not give an exact answer for them. Worn photos (worn-photo registration) and real phone photos are planned as the next set.

**Evidence and reproduction.** [Cases](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/5538869/backend/eval/garment/cases.json) · [rubric](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/5538869/backend/eval/garment/RUBRIC.md) · [runner](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/5538869/backend/scripts/eval_garment.py) · [per-case results](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/5538869/backend/eval/garment/results/20261105-231434.json) · [PR #69](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/69). From `backend/`, with `OPENROUTER_API_KEY` set:

```powershell
.\.venv\Scripts\python.exe scripts/eval_garment.py
```

### 3.11 Chat validation (Iteration 5)

Issue [#97](https://github.com/snuhcs-course/swpp-2026-project-team-14/issues/97), [PR #98](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/98). Two questions: does the original evaluation (§3.1–3.4) still pass on the current model, and does the parser handle the request types added since then?

**A second fixed set.** `backend/eval/chat/iteration5/` holds 24 new cases on the same 14-item wardrobe, scored with the same rubric (§3.2: pass rate ≥ 80 %, 0 critical errors, 0 format errors). The cases and rubric were committed ([fec8c07](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/fec8c07)) before the first run.

| Category | Cases | What it checks |
|---|---:|---|
| Days, places and occasions | 6 | The day and place are read by rules (`trip.py`); the model must not refuse and must give the direction the occasion implies (하객룩 → formal, 바닷가 → cooler) |
| Adding an outer layer | 3 | "아우터 하나 추가해줘", "코트 걸칠래" on an outfit without one |
| Answers to a clarifying question | 3 | A short answer ("상의만") after the assistant asked which part to change |
| Informal sentences | 4 | "ㄱㄱ", "넘 칙칙해", "꽉끼는듯" |
| Several conditions | 4 | Different directions per slot, colour to avoid plus a direction, keep one slot and name another |
| Unsupported requests and undo | 4 | A bag, a garment that is not in the wardrobe, a weather question; "아까 걸로" |
| **Total** | **24** | |

**Results.** The model is `gemini-3.1-flash-lite` in every run. The runs before the fix called the Gemini API directly; the runs after the fix went through OpenRouter, as the course server does.

| Set | Run (provider) | Passed | Critical | Format | Verdict | Record |
|---|---|---:|---:|---:|---|---|
| Base (34) | before the prompt fix (Gemini) | 32 / 34 | 0 | 0 | PASS | [1a86a16](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/1a86a16) |
| Iteration 5 (24) | before the prompt fix (Gemini) | 24 / 24 | 0 | 0 | PASS | [1a86a16](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/1a86a16) |
| **Base (34)** | **after the fix (OpenRouter)** | **34 / 34** | 0 | 0 | **PASS** | [07cbdc6](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/07cbdc6) |
| **Iteration 5 (24)** | **after the fix (OpenRouter)** | **23 / 24** | 0 | 0 | **PASS** | [07cbdc6](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/07cbdc6) |

**Failure cases and what was done.**

| Case | Request | What the model did | Cause | Action |
|---|---|---|---|---|
| dir-02 | "전체적으로 차분한 느낌으로 바꿔줘" | chose *formal* instead of *darker* | Same failure as in §3.4; it repeats on every run, so it is systematic | Prompt rule: "차분하게 / 톤 다운" describes colour, never formality ([bdae9cb](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/bdae9cb)). Passes after the fix |
| neg-03 | "상의를 흰색으로 바꿔줘" | asked which garment, because several garments have that colour | Unstable between runs | Prompt rule: a colour for a slot is an edit of that slot ([bdae9cb](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/bdae9cb)). Passes after the fix |
| casual-04 | "윗옷 색 좀 바꿔봐" | picked the right slot but asked which colour | No colour given; the model chose to ask. Passed in the earlier run | Not changed: asking is a safe outcome and not a critical error |

**Findings.**
- Interpretation accuracy on the current model is **57 of 58 cases (98.3 %)** across both sets, with no critical or format errors.
- Every new request type passed, including days and places in a sentence, which the parser hands to the rule-based trip reader instead of refusing.
- The remaining risk is over-asking rather than misreading: the only miss is a clarifying question where an edit was expected.
- **Read the base-set 34 / 34 with care.** The two prompt rules were written from the base set's own failures, so that score is optimistic. The Iteration 5 set was not used to write the rules, so its 23 / 24 is the fairer check after the fix. The rubric, cases and thresholds of both sets were not changed.
- Gemini's direct API returned 503 for most calls during one rerun on 2026-11-23, so that run stayed INCOMPLETE and was not used. The runner's infrastructure-error rule (§3.2) kept it from counting as a failure.

**Provider check.** The after-fix runs used OpenRouter with `google/gemini-3.1-flash-lite`, the default the course server resolves to. The results JSON records the provider and model of each run. The server-side confirmation step in `backend/eval/chat/README.md` (read the deployed provider, then run with `--expected-provider` and `--expected-model`) has not been recorded for these runs yet.

**Reproduce.** From `backend/`; the expected-value options stop the run before any model call if the local configuration differs:
```bash
export CHAT_PROVIDER=openrouter
python scripts/eval_chat.py --expected-provider openrouter --expected-model google/gemini-3.1-flash-lite
python scripts/eval_chat.py --cases eval/chat/iteration5/cases.json --expected-provider openrouter --expected-model google/gemini-3.1-flash-lite
```

## 4. Acceptance Testing

The plan in §4.1–4.4 was prepared during Iteration 3. Cycle 1 results are recorded in §4.5–4.8; Cycle 2 scenarios, results, changes and findings are recorded in §4.9–4.11.

### 4.1 User stories under test (frozen)

The five stories below were chosen for UAT at the end of Iteration 3 and are not changed afterwards. Each one is a core flow of StyleMate, and together they cover the path from a new account to an outfit the user can act on. The acceptance criteria are those in [Requirements and Specifications](Requirements-and-Specifications) §4; the table names the criteria each UAT task checks.

| UAT | User story | Criteria checked |
|---|---|---|
| UAT-1 | **US-B1** Measure my body from two photos (with **US-B2** review) | B1-2, B1-3, B1-4, B1-5; B2 results shown and editable |
| UAT-2 | **US-W2** Get basic information from a garment photo, and **US-W4** Save a wardrobe item | W2-1, W2-2, W2-3, W4-1 |
| UAT-3 | **US-O1** Get an outfit from my own wardrobe | O1-1, O1-4, O1-5, O1-6, O1-7 |
| UAT-4 | **US-O2** Refine an outfit through conversation, and **US-O3** Keep selected garments fixed | O2-1, O2-2, O2-4, O3-1, O3-2 |
| UAT-5 | **US-O5** Get product recommendations for wardrobe gaps | O5-5, O5-6, O5-7, O5-8, O5-9 |

### 4.2 Participants and setup

| Item | Plan |
|---|---|
| Testers | At least five testers planned; individual results are recorded in the Cycle 1 and Cycle 2 tabs below. |
| Device | The team's Galaxy test phone (ARCore supported) with the UAT APK (due 11/13); testers' own Android phones as a fallback |
| Server | The deployed school server (`main`), checked from the test device before each session |
| Account | Each tester registers a new account during the session, so no team data is shown |
| Materials | Printed task cards (one per UAT), 3 garments laid out for photos (a top, a bottom, an outer), a plain wall for body photos |
| Privacy | Testers may wear tight clothing or use the provided sample body photos; photos are deleted from the device after the session |

### 4.3 Procedure

1. A team member explains the purpose in one sentence and hands over the first task card. The card states the goal, not the steps (for example, "Find out what to wear today from your wardrobe").
2. The tester works alone. The observer does not help, except to recover from a crash or a network outage; any help is recorded as a deviation.
3. The observer records, per task: completed or not, time taken, errors seen, and help given.
4. After each task the tester rates how easy it was (1–5).
5. Tasks run in order UAT-1 → UAT-5, because later tasks need the body profile and the garments from earlier ones. If UAT-2 fails, the observer adds the three garments with the team's photos so that UAT-3 to UAT-5 can still be tested, and records this.

### 4.4 Task cards and pass criteria

| UAT | Task card (what the tester reads) | Pass when the tester, without help |
|---|---|---|
| UAT-1 | "Create your body profile from two photos." | adds a front and a side photo and a valid height, starts the analysis, and sees the measurement result; an invalid photo produces a retake hint and keeps the other photo |
| UAT-2 | "Add three of the garments on the table to your wardrobe." | registers the garments, sees a suggested name, category and colours for each, and finds all three in 옷장 after reopening the app |
| UAT-3 | "Find out what to wear today." | opens 홈, sees three outfits made only of their own garments with the weather band and the reasons, and steps through them |
| UAT-4 | "Keep the top you like and make the rest of the outfit more casual." | locks a garment, sends a request in 대화로 수정하기, and gets a revised outfit in which the locked garment is unchanged |
| UAT-5 | "Find what would go well with one of your garments, and where to buy it." | opens 어울리는 옷 추천 for a saved garment, sees the predicted attributes and up to three owned matches, and opens the Musinsa search link |

Each executed sheet case is assessed against its observable Given/When/Then criterion. Report Accepted, Rejected and Not Tested separately; satisfaction ratings supplement the functional result. The original story-level target is at least four of five testers completing each task without help.

### 4.5 UAT cycle 1: execution and evidence

Source: [Week 12 UAT sheet — Team 14](https://docs.google.com/spreadsheets/d/1Lsh8GLRmgiKxkeM9_EfZkGijvm40sycIWdlP6f7fKmY/edit). The [Tester 1 tab](https://docs.google.com/spreadsheets/d/1Lsh8GLRmgiKxkeM9_EfZkGijvm40sycIWdlP6f7fKmY/edit#gid=989714994) and [Tester (TA) tab](https://docs.google.com/spreadsheets/d/1Lsh8GLRmgiKxkeM9_EfZkGijvm40sycIWdlP6f7fKmY/edit#gid=458609308) contain the recorded results. Both list **2026-11-16** and **S22**. The `Comments` column is treated as participant feedback, including comments on rows marked `Accepted`.

The workbook's `User Story` and `UAT Document` tabs define five stories and 36 application-specific Given/When/Then cases per tester. Rows 8–9 are example GPS-permission cases and are excluded. The `UAT Document` tab is the unexecuted scenario template; its `Not Tested` values are not additional participant results. The analysis below uses only **rows 10–45 of the two tester tabs**: status in I, satisfaction in J, severity in K and feedback in L.

| Result tab | Application cases | Accepted | Failed/Rejected recorded | Not Tested | Satisfaction mean (rated cases) |
|---|---|---|---|---|---|
| Tester 1 | 36 | 36 | 0 | 0 | 4.83/5 (n=36) |
| Tester (TA) | 36 | 29 | 0 | 7 | 5.00/5 (n=29) |
| **Total** | **72** | **65** | **0** | **7** | **4.91/5 (n=65)** |

- Recorded execution coverage: **65/72 = 90.3%**. Recorded acceptance among executed cases: **65/65 = 100%**. `Not Tested` is neither a pass nor a failure.
- The weighted satisfaction mean is **319/65 = 4.91**; unrated cases are excluded. There are **four non-empty feedback cells**. Severity cells are blank, so no participant severity score is inferred.
- Task durations and assistance were not recorded in the Cycle 1 sheet.
- Exact APK/backend revisions and OS version are not recorded in the sheet. The 11/09-build decision in the [11/09 Meeting Log](Meeting-Log#20261109) is the intended setup, not proof of a tested commit. Consequently, these results are not attributed to the later `develop` head.

### 4.6 Scenarios, acceptance criteria and results

The mapping below retains the frozen story IDs in §4.1. Row ranges refer to both tester tabs. The observable criteria are summarized from the actual sheet; a case-level `Accepted` does not by itself prove the full task-card criterion in §4.4.

| UAT / story | Sheet rows and scenario | Observable acceptance criteria in the sheet | Accepted / available cases | Not Tested | Satisfaction |
|---|---|---|---|---|---|
| UAT-1 / US-B1, US-B2 | 21–30: create, validate, save and reopen a two-photo body profile | Both previews and valid height enable analysis; one missing photo disables it; height 100 and 220 cm are accepted while 99 and 221 are rejected; optional weight may be blank; results appear and saved measurements are retained | **19/20** | 1 | **5.00/5**, n=19 |
| UAT-2 / US-W2, US-W4 | 10–20: photo → candidates → generated image → edit → save → reopen | Reject unsuitable empty-room/multiple-person input under the tested protocol; require at least one selection; show a generated preview before save; reject an empty name; save exactly one reviewed item and retain its photo and attributes | **20/22** | 2 | **4.95/5**, n=20 |
| UAT-3 / US-O1 | 31–35: owned-wardrobe recommendation and saving | Recommend only saved garments with weather and a score; work with one top and one bottom; explain an incomplete wardrobe; show another outfit when alternatives exist; saving updates Codi Book and the saved state | **9/10** | 1 | **4.67/5**, n=9 |
| UAT-4 / US-O2, US-O3 | 36–41: open chat, lock a top, replace a bottom, save | Open the same outfit in chat; visibly retain the locked top while replacing the bottom; guard empty input and the all-locked condition as specified in that build; save the revised outfit | **10/12** | 2 | **5.00/5**, n=10 |
| UAT-5 / US-O5 | 42–45: matching attributes, owned matches and external search | Show suggested attributes; show owned matching-item names; explain no owned match while keeping external search available; open a Musinsa query based on the attributes | **7/8** | 1 | **4.71/5**, n=7 |

The seven unexecuted cases are all in `Tester (TA)`: **row 11** (empty-room input), **14** (zero selection), **22** (remove side photo), **33** (no bottom), **39** (empty chat), **40** (all garments locked), and **44** (no owned matching bottom). Tester 1 recorded these cases as accepted; they still need independent follow-up coverage.

**Protocol differences to account for on retest.** PR #82 now allows valid standalone garment photos, changes the registration confirmation/loading flow and replaces the matching-result dialog with a separate page containing garment photos. An empty room still differs from a valid garment-only photo. Its chat changes also permit valid additions such as outerwear while the existing items stay locked; the old blanket all-locked-send prohibition is not the current rule. Retest against the updated requirements and UI, recording the changed criterion explicitly instead of treating the old row labels as proof of current behaviour. The sheet also records saving one garment, not the original task card's three-garment registration and app-restart check. Times and assistance were not captured, and satisfaction must not be relabelled as the planned ease measure.

### 4.7 Feedback and follow-up

All four comments below come from Tester 1. Their rows remain `Accepted`; the comments identify quality and usability problems that the status alone misses. The current implementation was inspected at `develop` commit `459c65d`. Implementation or automated regression evidence is distinguished from a participant confirming that a problem is solved.

| Feedback and source | Evidence from the session | Change/evidence on develop | Result and next action |
|---|---|---|---|
| **Some garments cannot be generated** — [L15](https://docs.google.com/spreadsheets/d/1Lsh8GLRmgiKxkeM9_EfZkGijvm40sycIWdlP6f7fKmY/edit#gid=989714994&range=L15) | Garment generation accepted; satisfaction **4/5** | PR #82 consolidates loading/error feedback. [Generation tests](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/459c65da7f4434bc73a51c67d0f6807f374e3089/frontend/app/src/test/java/com/swpp/stylemate/wardrobe/WornGenerationViewModelTest.kt) cover retained drafts, retry/polling and explicit regeneration. The PR's limited live smoke check completed two try-off generations, but also records a segmentation failure in one process. | **Open reliability issue.** The failing image, request ID and failure frequency were not recorded in UAT, so the cause and a success rate cannot be determined. Reproduce with an agreed sample set, record stage/error and successes/attempts, and verify recovery without losing the draft or silently repeating a paid request. |
| **The matching score is hard to accept** — [L31](https://docs.google.com/spreadsheets/d/1Lsh8GLRmgiKxkeM9_EfZkGijvm40sycIWdlP6f7fKmY/edit#gid=989714994&range=L31) | Home recommendation accepted; satisfaction **3/5** | Home hides compatibility stars and prioritizes the styled look, garment details and recommendation reasons. | **Implemented.** The original **3/5** feedback remains the test result; beta checks recommendation understanding and usefulness. |
| **Similar combinations are recommended repeatedly** — [L34](https://docs.google.com/spreadsheets/d/1Lsh8GLRmgiKxkeM9_EfZkGijvm40sycIWdlP6f7fKmY/edit#gid=989714994&range=L34) | Another-outfit case accepted; satisfaction **4/5** | Recent-set/lead-garment rank penalties and leading-card rotation diversify the displayed set; pinned recommendations retain the chosen garment. | **Implemented with regression coverage.** Measure repetition and perceived variety during beta with wardrobes containing alternatives. |
| **Names alone make owned matches hard to identify** — [L43](https://docs.google.com/spreadsheets/d/1Lsh8GLRmgiKxkeM9_EfZkGijvm40sycIWdlP6f7fKmY/edit#gid=989714994&range=L43) | Owned-match lookup accepted; satisfaction **3/5** | PR #82's `GarmentMatchScreen` shows each owned match with an **80 dp garment photo**, name/category and a link to its details, before the shopping section. [Matching tests](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/459c65da7f4434bc73a51c67d0f6807f374e3089/frontend/app/src/androidTest/java/com/swpp/stylemate/wardrobe/GarmentDetailFlowTest.kt#L147) check the separate sections and navigation. | **Implemented and regression checked; participant retest pending.** Repeat the lookup with several similarly named garments and confirm that the tester identifies the intended item from its photo and details. |

Implementation references: [generation regression tests](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/459c65da7f4434bc73a51c67d0f6807f374e3089/frontend/app/src/test/java/com/swpp/stylemate/wardrobe/WornGenerationViewModelTest.kt), [HomeViewModelTest](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/459c65da7f4434bc73a51c67d0f6807f374e3089/frontend/app/src/test/java/com/swpp/stylemate/home/HomeViewModelTest.kt), [matching screen](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/459c65da7f4434bc73a51c67d0f6807f374e3089/frontend/app/src/main/java/com/swpp/stylemate/ui/wardrobe/GarmentMatchScreen.kt), [matching-screen regression](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/459c65da7f4434bc73a51c67d0f6807f374e3089/frontend/app/src/androidTest/java/com/swpp/stylemate/wardrobe/GarmentDetailFlowTest.kt), and the [11/23 feedback meeting](Meeting-Log#20261123). The later meeting contains additional qualitative feedback; it is not counted as extra participants or cases in this UAT sheet.

### 4.8 Acceptance conclusion and next evaluation

The available records support **65 accepted executions across all five core flows**, with **90.3% execution coverage** and **4.91/5 mean satisfaction**. They also show that accepted functionality can still have generation reliability, recommendation diversity and explanation problems.

Cycle 2 results and changed scenarios are recorded in §4.9–4.11. For further evaluation, repeat affected scenarios after fixes. Record the APK commit/version, backend revision, device/OS, task time, assistance, exact expected result, status and feedback. Prioritize reproduction of generation failures and repeated recommendations, then check score presentation and photo-based owned-item identification with participants. Add the resulting fixes and retests to the project schedule under their feature owners; the assignments in the 11/23 Meeting Log provide the current ownership. No dates or successful retest results are inferred here. The pairwise human-preference evaluation in §3.9 also remains pending; these scenario satisfaction scores do not replace it.

### 4.9 UAT cycle 2: scenarios, criteria and results

Source: [UAT Sheet Cycle 2 — Team 14](https://docs.google.com/spreadsheets/d/1heC9Sd8Ow2n-1Fba982LdtJGFkgVvVgvG9eWn-kGcIg/edit), [Tester 1](https://docs.google.com/spreadsheets/d/1heC9Sd8Ow2n-1Fba982LdtJGFkgVvVgvG9eWn-kGcIg/edit#gid=244412537) and [Tester 2](https://docs.google.com/spreadsheets/d/1heC9Sd8Ow2n-1Fba982LdtJGFkgVvVgvG9eWn-kGcIg/edit#gid=350650295). Both result tabs record **2026-11-23**, device **S23**. Each contains **45 application cases in rows 10–54**. Example GPS cases in rows 8–9 and the unexecuted `UAT Document` template are excluded. Columns I/J/K/L contain status, satisfaction, severity and comments respectively. The APK and backend commit hashes are not specified in the sheet.

| Result tab | Executed / available | Accepted | Rejected | Not Tested | Satisfaction, all rated cases |
|---|---|---|---|---|---|
| Tester 1 | 45/45 | 45 | 0 | 0 | 4.91/5 (221/45) |
| Tester 2 | 45/45 | 43 | 2 | 0 | 4.67/5 (210/45) |
| **Total** | **90/90 (100%)** | **88** | **2** | **0** | **4.79/5 (431/90)** |

Recorded acceptance is **88/90 = 97.8%**. The satisfaction mean includes the two rejected cases. Fourteen case-level comment cells and one additional body-insight comment in Tester 1's E4 are treated as feedback, including comments attached to accepted cases.

| User flow / story | Rows per tester | Scenario and observable acceptance criteria | Accepted / executed | Rejected | Satisfaction |
|---|---|---|---|---|---|
| Photo registration / US-W2, US-W4 | 10–21 | Cancelling the picker saves nothing; empty-room and two-person inputs produce guidance; a worn photo yields separate top/bottom/outerwear candidates; zero selection and an empty name block progress; three reviewed items are saved, followed by two more, leaving exactly 2 tops, 2 bottoms and 1 outerwear | **24/24** | 0 | **4.92/5**, n=24 |
| Body profile / US-B1, US-B2 | 22–33 | Require both photos and valid height; accept 100/220 cm and reject 99/221 cm; reject no-person, swapped-view and cropped-body inputs without saving a successful profile; analyse, save and reopen a valid photo pair | **23/24** | 1 | **4.83/5**, n=24 |
| Today's outfit / US-O1 | 34–39 | Use only the saved wardrobe and show an explanation; work without a body profile; handle no bottoms; refresh recommendations, swipe candidates and save the selected outfit | **11/12** | 1 | **4.83/5**, n=12 |
| Chat editing / US-O2, US-O3 | 40–45 | Open the same outfit, show the top lock and block empty input; change to another owned bottom and add owned outerwear while preserving the locked top; do not invent an unowned red skirt; save the revised outfit | **12/12** | 0 | **4.42/5**, n=12 |
| Matching items / US-O5 | 46–48 | Open the dedicated matching screen with owned matches and suggested attributes; preserve a valid empty state with no owned bottoms; open Musinsa with the suggested search query | **6/6** | 0 | **4.67/5**, n=6 |
| Virtual fitting / US-F1, US-F2, US-F3 | 49–54 | Opening setup or cancelling the picker starts no job; selecting a photo submits generation; the app remains usable in another tab; reopen the selected outfit's result and save it to the gallery | **12/12** | 0 | **4.83/5**, n=12 |

Two criteria were rejected in Tester 2: **I23**, enabling body analysis after selecting the second photo with the stated prerequisites, and **I37**, obtaining a new recommendation after refresh. Their source severity labels are `4  Minor` and `3  Moderate`; these labels are retained as recorded rather than converted to the HE severity scale. The other four flows have no rejected case, but comments still identify quality and usability work below.

### 4.10 Changes since cycle 1

| Area | Cycle 1 | Cycle 2 and delivered changes |
|---|---|---|
| Scenario coverage | 5 flows, 36 cases per result tab; 65/72 executions recorded | 6 flows, 45 cases per tab; 90/90 executed. Virtual fitting adds 6 cases; the remaining changes expand or revise the original flows. |
| Garment registration | One reviewed garment saved in the primary case | A three-garment batch followed by a second photo establishes a five-item wardrobe. Picker cancellation and explicit no-garment input are covered. PR #82 delivered the revised registration/loading flow. |
| Body input and recovery | Photo presence and height boundaries, then a successful analysis/save | Adds no-person, swapped front/side and cropped-body analysis attempts. A rejected second-photo gate exposes a remaining prerequisite or guidance problem. |
| Home and chat | Recommendations and scores; change a bottom while retaining a top | Explicitly tests recommendation after deleting the body profile, wardrobe removal/restoration, refresh versus swiping, adding outerwear and refusing an unowned skirt. PR #72/#74 and #82 provide the corresponding implemented flows. |
| Matching-item identification | Names in the result dialog prompted identification feedback | Tests the dedicated matching page delivered by PR #82, with actual owned-item photos and detail navigation. Broader category coverage remains a separate request. |
| Virtual fitting | Not included in the Cycle 1 sheet | Adds setup, cancellation, submission, background operation, result retrieval and gallery save (US-F1–F3). Comments expose progress visibility and sleeve/arm quality problems. |

Cycle 1's recorded acceptance was 65/65 executed cases and satisfaction 4.91/5; Cycle 2 records 88/90 and 4.79/5. The case set and input sequences changed, so these are descriptive session results, not a controlled before/after comparison. The similar-outfit complaint from Cycle 1 reappears as a rejected refresh case in Cycle 2; the names-only matching concern has an implemented photo-based replacement, while its broader recommendation scope remains open.

### 4.11 Cycle 2 findings and follow-up

| Finding and evidence | Recorded outcome | Change or follow-up |
|---|---|---|
| **Body-analysis prerequisites are unclear or block progress** — Tester 2 [L22:L23](https://docs.google.com/spreadsheets/d/1heC9Sd8Ow2n-1Fba982LdtJGFkgVvVgvG9eWn-kGcIg/edit#gid=350650295&range=L22:L23) | Row 23 **Rejected**, satisfaction **1/5**; the comment reports other requirements blocking the next step. | Reproduce with both correct photos and an explicitly valid height, then align the screen guidance and scenario prerequisites. A completed fix or retest is not recorded. |
| **Refresh keeps producing the same outfit** — Tester 2 [L37](https://docs.google.com/spreadsheets/d/1heC9Sd8Ow2n-1Fba982LdtJGFkgVvVgvG9eWn-kGcIg/edit#gid=350650295&range=L37) | Row 37 **Rejected**, **4/5**; repeats after several attempts. | The current implementation changes garment ranking and the leading candidate. Verify repeated refreshes with alternatives and measure repetition in §5.2; implementation and regression evidence is in §5.1. |
| **Garment recognition feels slow** — Tester 1 [L13](https://docs.google.com/spreadsheets/d/1heC9Sd8Ow2n-1Fba982LdtJGFkgVvVgvG9eWn-kGcIg/edit#gid=244412537&range=L13) | Accepted, **5/5**, with a request for faster processing; no elapsed time recorded. | Up to five photos can be selected with per-photo progress/retry. Automatic timing ends at confirmed server save; the observed task also checks saved visibility. Report successful times by garment count against the 120-second target. |
| **Explain chat changes and distinguish a lock icon from verified preservation** — Tester 1 [L40](https://docs.google.com/spreadsheets/d/1heC9Sd8Ow2n-1Fba982LdtJGFkgVvVgvG9eWn-kGcIg/edit#gid=244412537&range=L40), Tester 2 [L41](https://docs.google.com/spreadsheets/d/1heC9Sd8Ow2n-1Fba982LdtJGFkgVvVgvG9eWn-kGcIg/edit#gid=350650295&range=L41) | Accepted, **4/5** and **5/5**. The latter comment notes that seeing a lock does not prove it survives an edit. | The implementation provides per-slot change reasons. Keep row 41's visual-state check separate from row 43's before/after locked-ID check, which both testers accepted. Retest explanations and request correctness. |
| **Saving is hard to find and duplicate outfits should not create copies** — [Tester 1 L45](https://docs.google.com/spreadsheets/d/1heC9Sd8Ow2n-1Fba982LdtJGFkgVvVgvG9eWn-kGcIg/edit#gid=244412537&range=L45), [Tester 2 L45](https://docs.google.com/spreadsheets/d/1heC9Sd8Ow2n-1Fba982LdtJGFkgVvVgvG9eWn-kGcIg/edit#gid=350650295&range=L45) | Accepted; **3/5** and **2/5**. | The implementation provides one saved entry per garment combination; repeated-save regression evidence is in §5.1. The star action's discoverability still needs a user check. |
| **No clear indication that fitting is still running** — Tester 2 [L52](https://docs.google.com/spreadsheets/d/1heC9Sd8Ow2n-1Fba982LdtJGFkgVvVgvG9eWn-kGcIg/edit#gid=350650295&range=L52) | Background operation accepted, **3/5**; the absence of progress can look like failure. | Scan loading, stage/estimated progress, a cross-tab progress card and completed-result reveal are implemented; photos download concurrently. Measure first-image display time during beta and retain the recorded alpha feedback in §5.5. |
| **An arm is outside the jacket sleeve in the generated result** — Tester 1 [L53](https://docs.google.com/spreadsheets/d/1heC9Sd8Ow2n-1Fba982LdtJGFkgVvVgvG9eWn-kGcIg/edit#gid=244412537&range=L53) | Result retrieval accepted, **5/5**, but the comment identifies an image-quality defect. | Retain the image as a failing quality example and review person/garment identity and natural arm/sleeve placement. No provider-quality fix or successful retest is recorded. |
| **Errors and controls need clearer placement or names** — Tester 2 [L11](https://docs.google.com/spreadsheets/d/1heC9Sd8Ow2n-1Fba982LdtJGFkgVvVgvG9eWn-kGcIg/edit#gid=350650295&range=L11), [L21](https://docs.google.com/spreadsheets/d/1heC9Sd8Ow2n-1Fba982LdtJGFkgVvVgvG9eWn-kGcIg/edit#gid=350650295&range=L21), [L35](https://docs.google.com/spreadsheets/d/1heC9Sd8Ow2n-1Fba982LdtJGFkgVvVgvG9eWn-kGcIg/edit#gid=350650295&range=L35) | Accepted; error below the visible area **3/5**, repeated 분석 labels **5/5**, hard-to-find deletion **4/5**. | The 11/23 Meeting Log assigns error placement, distinct action names and deletion discovery to the UI work. Record a matching build and retest before closing these findings. |
| **Matching suggestions cover too few category pairs** — Tester 2 [L46](https://docs.google.com/spreadsheets/d/1heC9Sd8Ow2n-1Fba982LdtJGFkgVvVgvG9eWn-kGcIg/edit#gid=350650295&range=L46) | Accepted, **3/5**, requesting broader recommendations. | Broader category pairs and multiple external options were explicitly left out of scope in the 11/23 Meeting Log. Keep the limitation documented. |
| **More detailed advice in body insights** — Tester 1 [E4](https://docs.google.com/spreadsheets/d/1heC9Sd8Ow2n-1Fba982LdtJGFkgVvVgvG9eWn-kGcIg/edit#gid=244412537&range=E4) | Additional feedback outside the case table, with no separate rating. | Record as an enhancement request. No implementation or validation result is established. |

The two rejected criteria remain open until repeated successfully. Accepted statuses are preserved even when comments identify poor quality or confusing controls. The alpha plan below turns repetition, waiting time and chat reliability into measured outcomes instead of inferring them from satisfaction scores.

## 5. Alpha & Beta Testing

### 5.1 Alpha testing and issue follow-up

The class alpha session ran on **2026-11-30**; results and resulting fixes are recorded in §5.5. The table links Cycle 2 issues to the current implementation and the remaining beta checks.

| Area / problem | Change and evidence available before alpha | Result and remaining work |
|---|---|---|
| **Outfit repetition and duplicate Codi Book saves** — Cycle 1 L34; Cycle 2 Tester 2 L37/L45 | Recent-garment penalties and leading-card rotation diversify results. Combination-based saving keeps one visible entry, and Home synchronizes saved state on return. Regression results are in §2.2. | Implemented on `develop`. Repeat refresh/save/unsave from Home and chat during alpha; check repetition and extra saved rows (§5.2). |
| **Long garment-registration wait** — Cycle 2 Tester 1 L13 | Registration retains loading/retry states and automatically records entry-to-confirmed-save duration and outcome. | Measure successful one-, two- and three-garment batches during alpha; target **median ≤120 s** for up to three garments. Verify saved visibility in the observed task. |
| **Fitting appears stalled; result can have sleeve/arm defects** — Cycle 2 Tester 2 L52 and Tester 1 L53 | Waiting/generating/done stages, estimated progress and concurrent garment-photo downloads are implemented. The existing three-photo probe recorded **49 ms sequentially versus 14 ms in parallel** (§2.4). | Validate the visible stage/result sequence and automatic first-display timing against **median ≤90 s**. Review arm/sleeve quality separately. |
| **Chat interpretation and missing reasons** — Cycle 2 Tester 1 L40 and the 11/23 feedback | Per-slot reasons, save requests, edit-and-save and negation/reference exclusions are implemented. The fixed intent sets retain **34/34** and **23/24**, with **0 critical and 0 format errors** (§3.11); save parsing has 35 additional regression cases. | Recheck requested edits, locks, ownership and saving in beta; measure technical failures against **≤10%**. |

Implementation: [per-slot chat reasons](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/develop/backend/recommendation/chat_reasons.py) and [parallel fitting downloads](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/develop/frontend/app/src/main/java/com/swpp/stylemate/data/tryon/FittingWork.kt). Other input/UI findings remain in §4.11. Alpha outcomes and implemented fixes are in §5.5; beta records retest outcomes and remaining issue reasons.

### 5.2 Usage data: four tracked items

**Automatic collection is implemented for alpha/beta evaluation.**

| Item | Recorded data and metric | Target | User stories |
|---|---|---|---|
| Outfit duplication | Server compares sorted garment-ID combinations. Recommendation duplicate rate = sum(duplicate_count) / sum(total_count), covering returned Home/chat candidates. Save events separate already_saved overlap from post-save duplicate rows. | **0 extra saved rows**; observe repeated leading outfits during refresh tasks | US-O1, O7 |
| Registration time | Registration entry to confirmed server save, with source, attempt and outcome. Worn-photo batches are analysed separately; session notes record batch size. | **Median ≤120 s** for up to three garments | US-W2, W4 |
| Fitting time | Generation selection to first image draw. A separate generated phase records completion of generation/download/local storage. | **Median ≤90 s** | US-F1–F3 |
| Chat failures | Each sent request records outcome, status, duration and structured error. Technical rate = technical failures / finished non-cancelled requests; OUTFIT_EDIT_FAILED is reported separately. | **≤10% technical failures**, **≥80% correct reviewed edits** | US-O2, O3, U3 |

The refresh task investigates three identical leading results when at least two combinations are available. Repeated saves with `already_saved=true` and `duplicate_count=0` confirm correct reuse.

### 5.3 Collection, validation and reporting

| Component | Current collection |
|---|---|
| Android | Started/finished attempts, fitting generated/first-display phases, monotonic duration, app version and safe outcome/error codes |
| Backend | Recommendation/save counts, owner-linked UsageEvent records and occurrence/receipt times |
| Delivery | Account-private persistent queue, network-constrained WorkManager retries and acknowledged removal |
| Integrity | Stable event IDs and unique account/attempt/phase records prevent repeated callbacks or lost responses from duplicating measurements |
| Privacy | Metadata-only events exclude photos, body measurements, garment IDs/names, chat contents and credentials |
| Export | Date-filtered CSV groups events by account UUID and attempt; release/backend revisions accompany the test window |

Completed, failed, cancelled and incomplete attempts are reported separately. Completion-time median, p90 and range use successful non-null durations. Reboot clock resets remain marked. Batch size and participant interpretation feedback are recorded with session observations.

```bash
python manage.py export_usage --since 2026-11-30T00:00:00+09:00 --until 2026-12-01T00:00:00+09:00 > alpha-2026-11-30.csv
```

Quality review checks original garment category/colour/shape, owned-garment recommendations, request/lock correctness, recognisable fitting outputs with natural sleeves, and successful body-analysis saving. The reviewed-pass target is **≥80% per feature**. Alpha rehearsal verifies visible actions against stored events and exported CSV. Collection design: [alpha usage documentation](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/develop/docs/testing/alpha-test.md).

Alpha was held on **2026-11-30** (§5.5). Fixes/retests run through **December 1–6**; beta remains planned for **December 7–11** with **three participants on their own Android 8.0+ devices**. Distribution uses One Store or a signed APK with a guide and samples. Record the actual version/commit, backend revision and release date. The PM reviews feedback daily and verifies prioritized fixes before beta.

**App stability data.** Alongside the four feature measurements and satisfaction ratings, the app records daily active installations, Java/Kotlin crashes, Android 11+ OS-confirmed crash/ANR exits and foreground stalls of at least five seconds. A suspected stall is reported separately from a confirmed ANR. Diagnostics use random installation/session IDs and sanitized code frames; photos, user input, exception messages, credentials and hardware IDs are excluded.

The app-private queue retains 200 diagnostics and sends authenticated batches of five to `/api/usage/stability/`. The database record is installation-scoped rather than assigned to the uploading account. `export_stability` produces raw CSV or a KST daily summary:

```bash
python manage.py export_stability --summary --since 2026-11-29T15:00:00Z --until 2026-12-06T15:00:00Z > stability-daily.csv
```

Observed ANR rate = active Android 11+ installations with a foreground/visible confirmed ANR that day / active Android 11+ installations that day; target **<1%**. Crash/stall rates use all active installations and remain separate. Report eligible counts and delayed uploads with each measurement window; a window without supported activity has no ANR-rate value. Collection and interpretation: [app stability documentation](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/develop/docs/testing/app-stability.md).

### 5.4 In-app satisfaction ratings

The four items above are measured automatically. Issue #106 adds the users' own ratings of the same features, asked in the app right after use (Requirements US-R1, Design §9).

| Rated feature | When it is asked | Scores (0–5, 0.5 steps) | User stories |
|---|---|---|---|
| Outfit recommendation | ≈5 s after a 홈 refresh succeeds | 대기시간 (wait), 완성도 (quality), 편의성 (convenience) | US-O1 |
| Garment registration | After a new garment or worn-photo batch is saved | Same three | US-W2, US-W4 |
| Virtual fitting | ≈2 s after the result is first displayed | Same three | US-F1, US-F2, US-F3 |

- **Collection:** the server asks at most once per feature every 12 hours per account and never after "같은 평가 다시 보지 않기"; only submitted ratings are stored in `metrics`.
- **Export:** `python manage.py export_metrics --since <start> --until <end>` in the backend Pod → `user_id, task, wait_score, quality_score, convenience_score, rated_at` (KST).
- **Report:** per feature and score, the number of ratings and testers, mean, median and distribution; the number of "don't show again" choices from `no_seen`. Compare wait scores with the measured times of the same feature (§5.2 items 2 and 3) and read low quality or convenience scores together with the interview notes.
- **Limits:** skipped prompts are not stored, so a response rate cannot be computed; testers who answer may differ from those who skip; the 12-hour limit gives at most a few ratings per tester per feature in a five-day beta. Ratings complement, and do not replace, the §5.2 targets.

### 5.5 Alpha results (2026-11-30) and follow-up

Source: the team's Alpha Testing Sheet (4 testers outside the team, observed in class). Each tester ran the sheet's five scenarios (S1 register clothes from photos, S2 body analysis, S3 recommendation, S4 chat edit with a lock, S5 virtual fitting), filled in the SUS questionnaire and answered five additional questions.

| Measure | Result |
|---|---|
| Scenarios completed | **20 / 20**: 14 unaided, 6 with difficulty (S1 ×2, S2 ×2, S3 ×1, S4 ×1), 0 failed |
| SUS | **78.8** mean (90, 90, 65, 70); above the commonly used 68 average |
| "Helps me choose what to wear" (1–5) | **4.5** (4, 5, 5, 4) |
| Virtual fitting reflects the clothes and the person (1–5) | **4.25** (5, 4, 4, 4); the progress display made the wait acceptable |
| Recommendation fits weather, body and taste (1–5) | **3.5** (3, 4, 4, 3); weather was matched, body and variety less so |
| Garment attributes corrected by hand | none (4 / 4) |

**Strengths:** the virtual-fitting quality (three testers), outfits from one's own clothes that match the weather (two), the 옷장 screen and the lock for keeping a garment (one each).

**Weaknesses:** registering clothes one photo at a time; body measurements that varied with clothing and pose (one tester saw an error of about 40 cm and typed values by hand); recommendations and the fitting model that reflected the body only partly.

| Alpha feedback | Response | Status (2026-12-03) |
|---|---|---|
| Register several garments at once | Up to five source photos with per-photo selection, edits, progress and retry. Replacement confirmation protects unfinished drafts and already saved garments remain available. | Implemented; registration/replacement regressions passed (#136, #142). |
| Longer body insights (≥ 100 characters) | Supported shape/proportion insights include longer explanations and practical styling examples; insufficient-evidence notices remain concise. | Implemented (#136). |
| Chat answered that saving to 코디북 is not supported | Pure save and successful edit-and-save use the same save path as the star; negations/references do not save. | Implemented; 35 save-phrase regressions passed (#137, #142). |
| Large body-measurement errors; a profile save refused 26 times | Wider, shared measurement ranges and a named out-of-range message prevent avoidable save refusals. | Save validation implemented and tested (#138); the body-measurement model is unchanged. |
| Tell me straight / wave / natural | Results and MY body details display the frame-type card, silhouette, shares and styling tips. | Implemented (#140). |
| Make it clear that body photos are deleted | Prominent deletion card, capture-guide steps and short analysing/result notices; photos remain memory-only. | Implemented (#140). |
| The virtual model for 168 cm / 44 kg was a 170 cm / 55 kg model | Expanded to **49** references with 5 cm intervals and a very slender female category. **168 cm / 44 kg selects 170 cm / 45 kg.** | Implemented; 49 assets and selection/device regressions passed (#143). |

The beta (December 7–11, three participants on their own devices) uses the build that includes the implemented fixes above. The current `develop` candidate declares Android **0.2.4** (`versionCode 6`). The beta release record includes the actual distributed APK/commit, backend revision and release date.

## 6. Heuristic Evaluation

The heuristic evaluation was held in class on 11/04 with the HE APK (`main` on 11/03, a 45-item dummy wardrobe in every account so evaluators could see recommendations right after signing up). Five evaluators rated the app against Nielsen's 10 heuristics on the course sheet (`team14-iter3-he.xlsx`).

### 6.1 Severity ratings

Five evaluators rated the app in two rounds (Round 1: three students from other teams; Round 2: one student from another team and the TA). Severity is 0 (no problem) to 4 (usability catastrophe).

| Heuristic | R1-1 | R1-2 | R1-3 | R2-1 | R2-2 (TA) | Max | Mean |
|---|---|---|---|---|---|---|---|
| Visibility of system status | 1 | 2 | 2 | 0 | 1 | 2 | 1.2 |
| Match between system and the real world | 0 | 1 | 1 | 2 | 0 | 2 | 0.8 |
| User control and freedom | 1 | 0 | 1 | 0 | 0 | 1 | 0.4 |
| Consistency and standards | 0 | **3** | 0 | 0 | 0 | 3 | 0.6 |
| Error prevention | 0 | 0 | **3** | **3** | 0 | 3 | 1.2 |
| Recognition rather than recall | 0 | 0 | 0 | 2 | 0 | 2 | 0.4 |
| Flexibility and efficiency of use | 0 | 0 | 2 | 0 | 0 | 2 | 0.4 |
| Aesthetic and minimalist design | 0 | 2 | 0 | 0 | 0 | 2 | 0.4 |
| Help users recognize, diagnose and recover from errors | 1 | 0 | 0 | 0 | 0 | 1 | 0.2 |
| Help and documentation | 1 | 1 | 0 | 0 | 1 | 1 | 0.6 |

Of the 50 ratings, 31 were 0, 10 were 1, 6 were 2, 3 were 3 and none was 4 (mean 0.62).

**Major problems (severity 3).**
- **Consistency and standards:** two refresh buttons of the same shape on 홈, with no visible difference in what they do.
- **Error prevention:** the backend failed for the first few minutes of the session, and the evaluators had to wait until it was healthy again.
- **Error prevention:** a garment that is in the laundry or at the cleaner's cannot be set aside; it keeps being recommended unless it is deleted.

**Minor problems (severity 2).**
- Visibility: the meaning of 되돌리기 in chat is unclear, and first-time users get too little guidance before the app collects their information.
- Match with the real world: outfits follow the current temperature only, not the day's minimum and maximum.
- Recognition rather than recall: an outfit worn on the same weekday last week can be recommended again.
- Flexibility: there are no shortcuts between key pages.
- Aesthetic design: the registration screen does not show clearly whether the front or the back photo comes first, or whether a worn photo is allowed.
- Additional comments: signing in before onboarding felt awkward, and chat buttons that cannot be chosen together (brighter and darker) could be grouped.

**What worked.** Evaluators named the quick buttons above the chat input (brighter, darker, cooler) as a good accelerator, and the fit and length terms (노멀, 롱, 루즈) as familiar from shopping apps.

The per-evaluator reasons and suggestions are in the HE sheet (`team14-iter3-he.xlsx`).

### 6.2 Issues noted by the team during HE

| Area | Issue found | Related heuristic | Planned fix |
|---|---|---|---|
| 홈 | Two refresh buttons (top and floating) with no clear difference | Consistency and standards | Keep one refresh button |
| 홈 | The floating button can move below the visible screen | Visibility of system status | Keep the button inside the screen |
| 옷장 | Camera registration cannot use a worn photo (only gallery can) | Flexibility and efficiency of use | Allow the worn-photo flow from the camera too |
| 옷장 | One value shown in two spellings ("노말" / "노멀") | Consistency and standards | Use one label per value |
| 옷장 | The delete icon looks like a pencil (edit) | Match between system and the real world | Use a standard trash icon |
| 대화로 수정하기 | An outfit saved to the 코디북 cannot be undone from the chat | User control and freedom | Add undo after saving |
| 대화로 수정하기 | No auto-scroll when a new message or garment appears | Visibility of system status | Scroll to the newest message |
| 대화로 수정하기 | Trip or plan requests ("다음 주 도쿄") are not understood | Flexibility and efficiency of use | Handle destination weather and occasion |
| Account | The 코디북 seems to disappear after logging out and back in | Visibility of system status | Reload the 코디북 for the account after login |

### 6.3 Requests from the TA and the professor

- **Keep learning:** update the user's taste as likes, saves and wear history accumulate.
- **Schedule-aware recommendation:** remember what was worn for an event and suggest something different next time.
- **Laundry mode:** set a worn garment aside for a while instead of deleting it.

### 6.4 Follow-up

The fixes above and the three requests were planned for Iteration 4 and reviewed in the 11/04 TA meeting (Meeting Log). The severity of each issue per evaluator is recorded in the HE sheet. Implementation results and unresolved issues are recorded in §6.6, with regression evidence in §6.7.

### 6.5 User flow review

After HE, the whole user flow was walked through again with the Iteration 3 demo build (`iteration-3-demo`, demo video in the README) and checked against the app code. The flow is: sign up → onboarding (style, optional body analysis, optional first garments) → 홈 → 대화로 수정하기 → 옷장 (matching items, deletion, worn-photo registration) → 코디북.

| Step | What happens now | Why it is a problem | Improvement |
|---|---|---|---|
| Onboarding → 홈 | Body analysis can be skipped in onboarding, but 홈 then shows only "체형 정보가 필요해요"; recommendations and chat need a body profile | A user who skips reaches a dead end on the main tab, and US-O4 says recommendations work without a body profile | Recommend without a body profile (body/fit score left neutral) and suggest body analysis as an upgrade |
| Onboarding → 홈 | A new account has an empty wardrobe, so 홈 asks for more garments ("옷을 조금 더 등록해 주세요") | The first recommendation needs several garments, and AR registration takes several steps per garment | Offer worn-photo registration in the onboarding wardrobe step (up to three garments per photo), and say how many more garments 홈 needs |
| 홈 | Each outfit shows a single score ("어울림 75점") with the reasons below | The score is hard to read and does not say what lowered it (TA feedback) | Show up to three strengths and three weaknesses, each with the reason points were taken off |
| 홈 | A refresh icon at the top and a refresh button at the bottom | Two controls for one action (HE) | Keep one refresh control |
| 홈 | Weather is always for Seoul | Users elsewhere get the wrong temperature band | Use the device location, with Seoul as the fallback |
| 대화로 수정하기 | Eight quick-reply chips and the keyboard take most of the screen; new replies do not scroll into view | The revised outfit and the reply are hidden while typing (HE) | Collapse the chips into one row, scroll to the newest message, keep the current outfit visible |
| 대화로 수정하기 | Saving to the 코디북 has no undo | User control (HE) | Show an undo snackbar after saving |
| 어울리는 옷 찾기 | The result is a dialog titled "분석 완료!" with attribute names and probabilities in text | The predicted item is hard to picture, and the title does not say what was found | Title it as a matching result, show the owned matches as thumbnails first, then the predicted attributes, then the shopping link |
| 어울리는 옷 찾기 | Reached only from 옷장 | From an outfit on 홈 the user cannot ask what else would go with it | Add the entry to each garment on 홈 and in the 코디북 |
| 옷장 deletion | A small delete mark on every card in the grid | Easy to tap by mistake while scrolling, and it was read as an edit icon (HE) | Move delete into the garment detail (or a long press), with a trash icon |
| 착용 사진으로 등록 | Analysis, then a confirmation dialog before images are generated, then a review screen with every attribute open | Three waits and a long dialog for one task | Start generation without the extra dialog, show progress per garment, and fold the attributes the user rarely changes |
| Across tabs | Features are split over 홈, 옷장 and the chat screen, with no hint where to go next | New users do not find matching items or worn-photo registration on their own | Add short next-step prompts (for example, after registering garments, "오늘의 코디 보기") |

The UAT tasks in §4 follow this flow. These findings informed the pre-UAT priorities; implemented changes and remaining work are recorded in §6.6.

### 6.6 HE improvements and unresolved issues

This table closes the loop from the findings in §6.1–6.5 to the implementation and evidence. Severity 3 items are listed first. The table records current implementation and remaining user checks; regression results are in §2.2 and §6.7.

Sources: [PR #72](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/72), [PR #74](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/74), [PR #82](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/82), the PR #82 validation record linked in §6.7, and the [11/09 scope decisions](Meeting-Log#20261109). Additional UAT findings and the corresponding follow-up checks are in §4.7.

| Original issue / priority | Change made and evidence | Result / unresolved reason and follow-up |
|---|---|---|
| **Two indistinguishable refresh buttons**; consistency, max severity **3**; floating action could leave the screen | One labelled 새로 추천 action is placed above the outfit and follows the selected look; retained-content failures expose a retry banner. | **Implemented and regression checked.** Recheck discoverability during beta. |
| **Backend unavailable at the start of HE**; error prevention, max severity **3** | PR #72 adds clearer errors/retry, retained recommendations on refresh failure and weather caching. CI verifies the production image, model loading and health endpoint. §2.3 records deployment restart/load checks on its specified older configuration. | **Mitigated, not proven eliminated.** Those checks do not demonstrate uptime on the later deployment or during every class session. Repeat device-to-school-server health and core-flow checks before the next session and record failures and recovery. |
| **No way to set aside laundry/cleaning items**; error prevention, max severity **3** | No laundry/availability state was added to the reviewed garment model. | **Deferred by the explicit 11/09 scope decision.** The agreed workaround is to lock the other items and replace the unavailable garment through chat. This does not provide persistent exclusion; do not report the original request as implemented. |
| **Unclear chat undo, no undo after saving and no auto-scroll**; visibility/control, severity up to **2** and team findings | PR #72 adds save toggling; PR #82 distinguishes saved/unsaved states and revision history. `ChatViewModel.toggleSave` supports unsaving; `ChatScreen` follows new results while respecting the user's scroll position. Chat UI/ViewModel regressions are recorded in §6.7. | **Implemented and regression checked.** Undoing an outfit revision and removing it from Codi Book are separate actions; their discoverability should be checked in the next participant run. |
| **Crowded or conflicting chat chips and keyboard-hidden results**; visibility/aesthetic issues, severity up to **2** | Grouped conditions, clearer locks/changed items, a bounded or collapsible outfit preview and an independent latest-message action were added in PR #82. Small-screen, keyboard-focus and large-text tests are recorded in its validation log. | **Implemented and regression checked.** Full TalkBack behaviour remains outside the recorded checks. |
| **Little first-use guidance, awkward login/onboarding and a dead end after skipping body analysis**; visibility, severity up to **2**, plus §6.5 | PR #72 supports recommendations without a body profile. PR #82 retains unfinished onboarding drafts, skips repeated onboarding for existing accounts and provides an optional body-analysis prompt. | **Partly addressed.** The reviewed app still requires login before entering account features; it does not implement a new guest-first flow. Do not describe the login-order concern as resolved by the repeat-onboarding fix. Retest the first-use path under the current requirements. |
| **Unclear garment-photo order/source and camera/gallery inconsistency**; aesthetic/flexibility, severity up to **2**, plus registration waits in §6.5 | Capture guidance and retained picker inputs cover standalone/worn photos. Up to five source photos have independent progress/retry; replacement confirmation protects drafts and saved work. | **Implemented with regression coverage.** Review real-photo quality and registration completion times during beta. |
| **Inconsistent normal-length/fit spellings; delete looked like edit and was easy to hit**; team findings | Garment labels retain consistent 보통 wording. Details expose a direct 옷 삭제 action and the management menu; photo/name confirmation protects deletion. | **Implemented and regression checked.** Beta checks discovery and confirmation. |
| **Weather considers only the current temperature; Home fixed to Seoul**; real-world match, severity **2**, plus §6.5 | PR #74 adds destination/day forecasts with daily minimum and maximum values for chat context. PR #72 adds manual Home-region selection and weather reloads. | **Partly addressed.** Home still uses current weather; a full-day Home recommendation and automatic device-location choice are not established by these changes. Keep the broader daily-temperature/location request open. |
| **Repeat outfits on the same weekday; schedule-aware memory requested**; recognition, severity **2**, and TA/professor request | Calendar occasion context and dated/place-specific chat requests are implemented and tested in PR #72/#74. | **Partly addressed.** Occasion context is not a wear-history rule. No persistent same-weekday/event outfit-exclusion behaviour was verified in the reviewed implementation. Recommendation similarity and unchanged refresh results also remain open (§4.7). |
| **No shortcuts between key pages; matching items hard to discover or picture**; flexibility, severity **2**, and §6.5 | PR #82 separates details, editing and matching, and displays owned-match photos with links to details before the external-shopping action. `GarmentDetailFlowTest` covers matching and navigation. | **Partly addressed.** The thumbnail change is implemented; participant confirmation and the proposed direct matching entry from Home/Codi Book are not established by the recorded tests. Retest discovery and identification rather than assuming that clearer layout completes all shortcut requests. |
| **Codi Book appears lost after logout/login**; team finding | Account-scoped repositories, loading/error handling, selection preservation and Codi Book regressions are recorded in §6.7 and PR #82. Its physical-device smoke record reports that the existing session/data and saved outfits loaded. | **Regression evidence improved; original re-login complaint needs explicit retest.** Loading an existing session is not the same as logging out, logging back in and checking account isolation. Record that exact sequence in the next run. |
| **Trip/plan requests not understood**; team finding | PR #74 implements place/date parsing, destination forecasts and fallback notes. The 11/12 record in §2.2 includes API tests and **33/34 fixed chat-evaluation cases**, unchanged from the prior score. PR #82 additionally preserves clarification context and explicit outerwear additions. | **Implemented with recorded regression coverage.** The failed fixed case and later real-user chat interpretation reports require follow-up; implementation does not imply perfect natural-language understanding. |
| **Keep learning from likes, saves and wear history**; TA/professor request | User-specific taste recalculation from feedback is covered by existing outfit/chat feedback tests; PR #82 preserves feedback and saved-state behaviour. | **Partly addressed.** Shared-model retraining was explicitly excluded on 11/09 because realistic multi-user evaluation was infeasible within the course. The reviewed evidence does not establish learning from wear history. Retain that distinction in future evaluation. |
| **A single score does not explain what is wrong with an outfit**; §6.5 and later UAT feedback | Home hides compatibility stars. Styled looks, owned-garment information and per-slot chat reasons support explanation. | **Implemented.** Beta checks whether users understand and trust the result; the original feedback is retained in §4.7. |

For unresolved items, the next result must include the changed revision, the repeated scenario and observed outcome. Laundry mode and shared-model retraining remain documented scope decisions; other open items require reproduction or participant evaluation. This table does not mark an issue resolved solely because its replacement UI is present.

### 6.7 Functional and integration validation (2026-11-19)

[PR #82](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/82) merged the UI and user-flow improvements into `develop` as `5e414fa`. Its head was `e4e4674`. The subsequent promotion [PR #83](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/83) ran CI with branch head `5e414fa` checked out as the temporary merge commit **`48f19bd6a0031b3460164cbbc04ccd5da1a94263`**; the CI results below belong to that checked-out revision. The [validation record at that head](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/e4e4674bb41ee2c2498a2bbce50c9fc664b5b946/docs/login/VALIDATION.md) and the CI runs below provide the evidence. These are recorded executions, not tests newly run for this documentation update.

| Evaluation | Method, environment and scope | Recorded result | Evidence |
|---|---|---|---|
| Backend functional regression | GitHub-hosted Ubuntu, Python 3.12; pytest with coverage on the PR #83 temporary merge `48f19bd` | **321 passed, 1 skipped**. The optional real-pose smoke test requires a downloaded model; skips are not counted as passes. | [Backend CI test job](https://github.com/snuhcs-course/swpp-2026-project-team-14/actions/runs/44511664333/job/135517167917) |
| API ↔ database integration | Django test client, isolated SQLite and mocked external responses; users, wardrobe, outfits and fittings | **254 tests, OK**; migration check: **no changes detected** | Same Backend CI test job |
| Production-image integration | Build the Docker image; load the pose and recommendation models; run garment-landmark inference; check server health | All image/model/health steps passed | [Backend CI image job](https://github.com/snuhcs-course/swpp-2026-project-team-14/actions/runs/44511664333/job/135517167464) |
| Android repository and ViewModel regression | JUnit, MockWebServer and coroutine tests; account state, drafts, requests, errors and retries | **375 JVM tests passed** in the final PR validation; CI unit tests, coverage collection and debug APK build also passed | PR #82 validation record; [Frontend CI](https://github.com/snuhcs-course/swpp-2026-project-team-14/actions/runs/44511664341/job/135517168125) |
| Core-screen integration and usability regression | Targeted Compose UI tests across chat, Codi Book, registration/editing, onboarding, MY and account/tab-specific drafts; includes 320 dp width and 200% text | **56 distinct cases passed across the recorded runs**. Three initially failing cases were corrected for the changed account location, weather labels, server ratings and missing fake responses, then passed on rerun. | PR #82 validation record |
| Virtual-fitting UI ↔ background worker | Dedicated CI emulator, Android API 35; `PhotoFittingTest`, `FittingWorkerTest`, `FittingFlowTest` with coverage | **39 tests completed**, no failed or skipped cases; fitting coverage report uploaded. The local API 37 rerun also recorded 39/39 passes. | [Fitting device-test job](https://github.com/snuhcs-course/swpp-2026-project-team-14/actions/runs/44511664341/job/135517168466); PR #82 validation record |
| Android static checks | `lintDebug` after moving region initialization out of a Unit-returning `remember` | **0 errors, 39 warnings, 1 hint**; the earlier `RememberReturnType` error was resolved | PR #82 final validation record |
| Limited physical-device smoke check | Galaxy S22, Android 13, as recorded in PR #82; existing session/data, wardrobe, Codi Book, weather/recommendations, worn-photo recognition, try-off and fitting | Existing data loaded; **two try-off generations** and a virtual fitting completed. One local process returned `SEGMENTATION_FAILED`; the same images succeeded after restarting the unchanged backend. | PR #82 Test Result and validation limits |

The local subsets (241 Django tests and 195 recommendation pytest tests in the PR record), integrated CI suites, 56 core-screen cases and 39 fitting cases have different or overlapping scopes. Their counts must not be added to claim a larger number of unique tests.

**Regression boundaries.** The added checks exercise screen → ViewModel → repository behaviour, HTTP request/response contracts, account-scoped drafts and saved state, and the API → database boundary. External-provider responses are replaced in automated API tests, so passing them does not establish live AI reliability or recommendation usefulness. Build success is recorded separately from test execution.

**Reproduction.** Use the environment and dependency setup in §2.1. For the integrated backend suite, run from `backend/`:

```bash
python -m pytest -q --cov --cov-report=
python manage.py makemigrations --check --dry-run --settings=config.test_settings
python -m coverage run --append manage.py test apps.users apps.wardrobe apps.outfits apps.fittings apps.usage apps.fittings --settings=config.test_settings --noinput
```

From `frontend/`, use `./gradlew --no-daemon createDebugUnitTestCoverageReport assembleDebug` for JVM tests and the debug build, and `./gradlew --no-daemon lintDebug` for lint. The fitting job linked above contains the exact emulator setup and class-filtered device-test/coverage command. Other UI cases require their supported device environment and the class selection described in the validation record.

**Results against success criteria and remaining work.** The recorded regression suites and build checks passed, and lint has no errors. Existing component coverage targets in §2.1 are unchanged; these test counts do not establish that every architectural layer meets its coverage target. Current-head integrated coverage, physical-device AR, a new live body-analysis run and full TalkBack behaviour were not verified in the PR #82 final checks. Live generation used only a few sample photos and does not close the UAT generation-failure report (§4.7). Repeat the affected user scenarios after each fix, then remeasure relevant coverage and reliability rather than carrying historical results forward to a new revision.
