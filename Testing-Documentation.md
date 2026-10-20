# Testing Documentation

## 1. Test Responsibility & Schedule

### 1.1 Who

| Component | Team member responsible for writing and maintaining tests |
| --- | --- |
| Authentication, profile and legacy-data import | Ki Hwan Kim |
| Wardrobe analysis and labels | Hyeon U Jung, Dongkun Moon |
| Recommendation and outfit APIs | Dongkun Moon |
| Android client | Hyeon U Jung, Juhyeon Choi |

**Policy for new code:** The author of each new feature writes its tests and submits them in the same PR as the implementation. Relevant tests are updated whenever the feature changes.

### 1.2 When

Backend CI runs on PRs affecting backend paths and on pushes to `main` affecting those paths. It runs pytest, Django application tests, a migration check and container/model/health checks.

Frontend CI runs on PRs affecting frontend paths and on pushes to `main` affecting those paths. It runs Android JVM unit tests and builds the debug APK.

**Additional test execution schedule:** Both CI workflows support manual execution through `workflow_dispatch`.

**Tests required before merging a PR:** Should be prepared unit test cases, and also CI workflows.

## 2. Unit Testing & Integration Testing

### 2.1 Plan

#### Frameworks

| Component | Test frameworks / Mocking libraries | Coverage tool |
| --- | --- | --- |
| Authentication, profile and legacy-data import | Django TestCase/TransactionTestCase, unittest.mock | [TO FILL: coverage tool] |
| Wardrobe and outfit APIs | Django TestCase/SimpleTestCase/TransactionTestCase, unittest.mock | [TO FILL: coverage tool] |
| Recommendation logic | pytest 9.1.1, fixtures, monkeypatch | [TO FILL: coverage tool] |
| Android data and presentation layers | JUnit 4.13.2, MockWebServer 4.12.0; AndroidX Test and Compose UI Test for device tests | [TO FILL: coverage tool] |

#### Coverage goals by architectural pattern

| Architectural component / layer | Target | Reason for target |
| --- | --- | --- |
| Backend authentication/profile/import logic | [TO FILL: team target] | [TO FILL: rationale] |
| Backend wardrobe/outfit application logic | [TO FILL: team target] | [TO FILL: rationale] |
| Recommendation business logic | [TO FILL: team target] | [TO FILL: rationale] |
| Android data/repository layer | [TO FILL: team target] | [TO FILL: rationale] |
| Android ViewModels | [TO FILL: team target] | [TO FILL: rationale] |
| Android UI | [TO FILL: team target] | [TO FILL: rationale] |

#### Scope & exclusions

| Component | Test scope |
| --- | --- |
| Authentication, profile and legacy-data import | Registration/login/logout, token validation, account isolation, profile validation and import conflicts/retries |
| Wardrobe and outfit APIs | Garment validation and label persistence; own-wardrobe recommendations, outfit save/list/feedback and error handling |
| Recommendation logic | Label calculation, rules, filtering, search and model-input contracts |
| Android data and presentation layers | Authenticated requests, response handling, account-scoped state, onboarding and changed home/wardrobe flows |

Tests added in this iteration include `backend/apps/users/tests.py`, `test_security.py`, `test_imports.py`, `test_migrations.py`, `backend/apps/outfits/tests.py`, and `backend/tests/recommendation/`. Existing wardrobe/API tests were modified. Android additions include `AuthRepositoryTest.kt`, `BodyProfileStoreTest.kt`, `GuestImportRepositoryTest.kt`, `LocalUserStoreTest.kt` and `OutfitRepositoryTest.kt`. Device-test additions cover authentication, onboarding, home, front-photo and garment-label flows.

**Coverage exclusions and reasons:** [TO FILL: excluded paths and reasons.]

Django application tests use an isolated in-memory SQLite database through `config.test_settings`. Relevant external service calls are patched or replaced with test doubles. Local model contract/inference tests use the required local model files.

**External dependencies replaced in each suite:**

- Wardrobe tests patch `apps.wardrobe.views.analyze_image`, the Gemini HTTP opener and the landmark session where applicable, providing controlled responses or heatmaps instead of paid API requests or live model inference.
- Authentication/security tests patch time for rate-limit behavior and patch analysis/weather services to verify that rejected requests do not invoke them.
- Weather API tests patch `apps.outfits.views.weather.current`.
- Recommendation-rule/search tests use a small hand-made catalog instead of the external K-Fashion dataset. `test_ai.py` replaces `gemini.generate`; model-contract tests load the shipped masked model and exercise actual ONNX inference.
- Android repository tests use MockWebServer, in-memory session stores and temporary directories instead of the production API and persistent account files.
- Regression pipeline tests use synthetic mannequin inputs and fake estimators/detectors where applicable. The MediaPipe model-load smoke test uses the real pose model and is conditionally skipped if that file is absent.

#### Reproducible commands

| Environment item | Value |
| --- | --- |
| Operating system | GitHub-hosted Ubuntu runner (`ubuntu-latest`) |
| Python version | Python 3.12 selected by Backend CI; dependencies are pinned in `backend/requirements-dev.txt` and `backend/requirements.txt` |
| JDK version | Temurin JDK 21 selected by Frontend CI |
| Android SDK / device / emulator | App compile/target SDK 36, minimum SDK 26; Gradle wrapper 9.3.1. Frontend CI executes JVM tests without a device/emulator. |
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

On Windows, use `gradlew.bat` instead of `./gradlew`.

Backend CI first installs `default-libmysqlclient-dev` and `pkg-config` through apt so that the pinned Python dependencies can be built. To include the optional MediaPipe pytest smoke test, download the pose model before running pytest:

```bash
mkdir -p models
curl -L -o models/pose_landmarker_heavy.task https://storage.googleapis.com/mediapipe-models/pose_landmarker/pose_landmarker_heavy/float16/latest/pose_landmarker_heavy.task
```

Frontend CI also runs `./gradlew --no-daemon assembleDebug`. Additional Android checks use `:app:compileDebugAndroidTestKotlin` and `:app:lintDebug`.

**Device-test command and required setup:** [TO FILL: device/emulator setup and execution command.]

**Coverage tool versions, configuration, exact collection commands and report paths:** [TO FILL]

### 2.2 Results

#### Test date, commit hash (or tag), and command used

| Item | Value |
| --- | --- |
| Test date | 2026-10-18, approximately 16:39–16:43 KST (07:39–07:43 UTC) |
| Tested commit hash or tag | `7e905fa71f969d504ca541a74324554e628fdd67` for both Backend CI and Frontend CI |
| Commands used | Backend: `python -m pytest -q`; `python manage.py makemigrations --check --dry-run --settings=config.test_settings`; `python manage.py test apps.users apps.wardrobe apps.outfits --settings=config.test_settings --noinput`. Frontend: `./gradlew --no-daemon testDebugUnitTest`, followed by `./gradlew --no-daemon assembleDebug`. |

Backend tests, container checks, Android JVM unit tests and the debug APK build passed. Container checks included pose-model loading, wardrobe-model inference, recommendation-model loading and server health checks.

- [Backend CI results](https://github.com/snuhcs-course/swpp-2026-project-team-14/actions/runs/39108460228)
- [Frontend CI results](https://github.com/snuhcs-course/swpp-2026-project-team-14/actions/runs/39108460227)

#### Coverage per component compared against the target

| Component / Layer | Target | Actual | Date | Command / Report |
| --- | --- | --- | --- | --- |
| Backend authentication/profile/import logic | [TO FILL: target] | [TO FILL] | [TO FILL] | [TO FILL: report] |
| Backend wardrobe/outfit application logic | [TO FILL: target] | [TO FILL] | [TO FILL] | [TO FILL: report] |
| Recommendation business logic | [TO FILL: target] | [TO FILL] | [TO FILL] | [TO FILL: report] |
| Android data/repository layer | [TO FILL: target] | [TO FILL] | [TO FILL] | [TO FILL: report] |
| Android ViewModels | [TO FILL: target] | [TO FILL] | [TO FILL] | [TO FILL: report] |
| Android UI | [TO FILL: target] | [TO FILL] | [TO FILL] | [TO FILL: report] |

**Coverage report screenshots:** [TO FILL: attach coverage report screenshots.]

#### Test counts, failures/skips, and follow-up actions

**Local test run:**

- Test date: [TO FILL]
- Tested commit: [TO FILL]

| Test suite | Total | Passed | Failed | Skipped | Report / Screenshot |
| --- | --- | --- | --- | --- | --- |
| Django users/wardrobe/outfit suites combined | [TO FILL: total including skips] | 110 | [TO FILL] | [TO FILL] | [Test results](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/0a3a216eadfb9647dfb774c1da2d27bb524217a2/docs/login/VALIDATION.md) |
| Backend pytest | [TO FILL: total including skips] | 142 | [TO FILL] | [TO FILL] | [Test results](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/0a3a216eadfb9647dfb774c1da2d27bb524217a2/docs/login/VALIDATION.md) |
| Android JVM unit tests | 95 | 95 | 0 | 0 | [Test results](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/0a3a216eadfb9647dfb774c1da2d27bb524217a2/docs/login/VALIDATION.md) |
| Android UI/instrumentation tests | Not run | — | — | — | ADB initialization and Gradle-cache permission errors |

**Known failing, skipped or unexecuted tests and reasons:**

- Device UI tests were not run because ADB could not initialize its settings directory and instrumentation packaging encountered a Gradle-cache permission error.
- The MediaPipe model-load smoke test is skipped when the pose model file is absent.
- External Gemini responses and production MySQL were not tested in the mocked/local suite.
- [TO FILL: remaining failing/skipped tests and reasons.]

**Results below the coverage targets, reasons and corrective actions:**  [TO FILL: target shortfalls and corrective actions after measurement.] 아래 문단은 임시로 채운 문단입니다. Coverage measurement is pending. Set component targets, configure coverage collection and exclusions, run the coverage commands, and attach reports/screenshots. Resolve the device-test environment errors and execute the UI tests.

**Changes to previously submitted targets, if any:** [TO FILL: original target, revised target and reason for the change, or None.]
