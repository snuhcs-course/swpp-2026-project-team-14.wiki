# Design Documentation

## Document Revision History

| Version | Date | Author | Changes |
|---|---|---|---|
| 0.1 | 2026-10-06 | Dongkun Moon | Created the page: overall system architecture, and the body analysis design (P9, P10): architecture, external libraries, decisions, API, data structures and algorithms. |
| 0.1 | 2026-10-06 | KiHwan Kim | Added contents about the GitOps deployment infrastructure: GitHub Actions, GHCR, Argo CD, k3s, and namespace configuration (P6, P7, P15). |

---

## 1. System Architecture

### 1.1 Overall

StyleMate is a **client–server** system: one Android app and one Django backend, deployed with a GitOps pipeline. Each feature is a separate Django app with its own API under `/api/`, and a separate screen package in the Android app.

```mermaid
flowchart LR
  subgraph Phone["Android app (Kotlin, Jetpack Compose)"]
    BP["Body profile<br/>onboarding · results · My Profile"]
    WR["Wardrobe<br/>list · AR capture · garment editor"]
    PL["Home · outfit recommendation ·<br/>conversational editing · products<br/>(planned)"]
  end

  subgraph Backend["Django backend (one service)"]
    BA["apps/body_profiles<br/>POST /api/body-profile/analyze/"]
    WA["apps/wardrobe<br/>analysis draft · save · edit · list"]
    RA["recommendation / chat apps<br/>(planned)"]
  end

  subgraph AI["AI models and services"]
    MP["MediaPipe Pose<br/>(on server)"]
    HR["HRNet garment landmarks<br/>(ONNX, on server)"]
    GM["Gemini API<br/>(name, category, color)"]
  end

  DB[("MySQL<br/>garments, measurements, memos")]
  FS[("Server file storage<br/>garment photos")]

  BP -- "HTTPS (REST, multipart)" --> BA
  WR -- "HTTPS (REST)" --> WA
  PL -.-> RA
  BA --> MP
  WA --> HR
  WA --> GM
  WA --> DB
  WA --> FS
```

| Component | Status (Iteration 1) | Notes |
|---|---|---|
| Body profile (app + `apps/body_profiles` + `body_analysis`) | implemented | Stateless: body photos are analysed in memory and never stored. Details in §1.2–§2. |
| Wardrobe (app + `apps/wardrobe`) | implemented | AR capture with ARCore. HRNet proposes garment points, the app computes cm on the floor plane. Gemini suggests name, category and color; the user edits and saves. Details in `docs/wardrobe/`. |
| MySQL | implemented for the wardrobe | Garment attributes, measurements, memos and photo paths. |
| Image storage | server file storage | S3-compatible object storage is planned. |
| Outfit recommendation, conversational editing, product recommendation | planned | Will read body measurements and wardrobe items through the APIs above. |

**Deployment:**  
The current repository defines one GitOps deployment path for the backend:

```text
main branch
→ GitHub Actions backend release workflow
→ GHCR backend image
→ Argo CD Application
→ k3s workload in team14 namespace
```

| Layer | Current configuration |
|---|---|
| CI | Backend and Android CI workflows run from `.github/workflows/`. |
| Release | `.github/workflows/backend-release.yaml` releases backend changes from `main`. |
| Image registry | The backend Docker image is published to GitHub Container Registry (GHCR). |
| GitOps controller | Argo CD runs in the `argocd` namespace. |
| Argo CD Application | `infra/argocd/team14.yaml` tracks `main` and reads manifests from `infra/apps`. |
| Application namespace | Argo CD deploys the application resources to the `team14` namespace. |
| Backend workload | `infra/apps/backend.yaml` defines the backend Deployment and ClusterIP Service on port `8000`. |
| Runtime | k3s runs on the Azure VM (2 vCPU, 8 GiB). |

Argo CD automatically reconciles the desired state in Git with the k3s cluster. The current codebase has no separate Argo CD Application or namespace for `develop`; only `main → team14` is configured.

**Team-level decisions:**

| Decision | Rationale |
|---|---|
| Native Android (Kotlin + Compose) instead of a responsive web app | Camera, AR (ARCore) and gallery access, and testing on the target devices (Galaxy S23). |
| One Django backend, one app per feature | Shared deployment and configuration; features can be developed and tested independently. |
| Models run on the server, external LLM only where needed | Pose and garment-landmark models are bundled in the image (no per-request cost). Gemini is used for open-ended description of garments. |
| GitOps (GHCR + Argo CD) | Every merge to `main` is deployed the same reproducible way; the cluster state is versioned in `infra/`. |

### 1.2 Body analysis (owner: Dongkun Moon)

A **client–server** design. The Android app uses **MVVM**: Compose screens observe a ViewModel, which calls a `BodyAnalyzer` interface. The server is a Django endpoint that delegates to a framework-independent Python package, `body_analysis`.

```mermaid
flowchart LR
  subgraph App["Android app (Kotlin, Jetpack Compose)"]
    UI["Screens<br/>CaptureGuide · PhotoInput · Analyzing<br/>Review · MyProfile · BodyFigure"]
    VM["BodyProfileViewModel<br/>SetupState / AppState (StateFlow)"]
    IF[["BodyAnalyzer (interface)"]]
    RA["RemoteBodyAnalyzer<br/>(OkHttp)"]
    FA["FakeBodyAnalyzer<br/>(previews, tests)"]
    UI -- "user events" --> VM
    VM -- "state" --> UI
    VM --> IF
    IF -.-> RA
    IF -.-> FA
  end

  subgraph Server["Django backend"]
    V["apps/body_profiles<br/>views.analyze: validation, size limit"]
    S["services: one pipeline per process,<br/>lock around analysis"]
    V --> S
  end

  subgraph Pkg["body_analysis package (pure Python)"]
    D["decode_image<br/>(OpenCV, ≤ 1280 px)"]
    R["ReferenceSet<br/>benchmark marker"]
    P["MediaPipePoseEstimator<br/>landmarks + person mask"]
    Q["check_quality<br/>retake hints"]
    M["measure<br/>widths × depths → cm"]
    C["ClothingDetector<br/>loose top / bottom"]
    K["MeasurementCorrector<br/>learned ridge correction"]
    D --> R --> P --> Q --> M --> C --> K
  end

  RA -- "HTTPS multipart POST<br/>front, side, height, weight?, gender?" --> V
  S --> D
  K -- "measurements, warnings,<br/>clothing, reference (JSON)" --> RA
```

Deployment (team infrastructure): GitHub Actions builds the backend Docker image and pushes it to GHCR. Argo CD deploys it to k3s on an Azure VM (2 vCPU, 8 GiB). The pose model is downloaded into the image at build time and checked against a checksum.

### 1.3 External libraries (body analysis)

| Library | Where | Used for |
|---|---|---|
| Jetpack Compose, Material 3 | app | UI, including the Canvas-drawn body figure |
| AndroidX Lifecycle (ViewModel), Kotlin Coroutines / StateFlow | app | MVVM state, background work |
| OkHttp 4.12 | app | multipart upload to the API |
| AndroidX ExifInterface | app | rotating camera photos upright before upload |
| Django 5.2, gunicorn | server | REST endpoint, production server |
| MediaPipe 1.0 — Pose Landmarker (heavy) | server | 33 body landmarks and a person segmentation mask per photo |
| OpenCV, NumPy | server | image decoding and resizing, mask geometry, model inference |
| Anny (NAVER, Apache 2.0), trimesh, PyTorch, scikit-learn | offline only | synthetic 3D bodies and their true measurements, model training (not in the server image) |

### 1.4 Architectural decisions

| Decision | Rationale |
|---|---|
| **Analysis on the server, not on the phone** | One Python pipeline that we can benchmark and improve without app releases. The heavy pose model and learned models stay off the phone. On-device pose extraction remains an option if privacy rules require it. |
| **`body_analysis` is a pure Python package with no Django imports** | The same code runs in the API, the benchmark and training scripts, and tests. Each stage sits behind a small interface (`PoseEstimator`), so it can be replaced or faked. |
| **Photos are never stored** | They may show underwear. Uploads are read into memory, analysed and dropped. There is no image storage or third-party API on this path, which also removes a dependency on the storage service. |
| **REST with a single multipart request** | Analysis is one request and one response (≈ 0.5 s); there is nothing to stream, so no WebSocket. Multipart sends both photos and the form fields together. |
| **Numbers are the contract** | Other features (recommendation, conversational editing) read measurements and derived ratios, never photos. |
| **The client depends on the `BodyAnalyzer` interface** | The UI was built against `FakeBodyAnalyzer` before the server existed, and switching to `RemoteBodyAnalyzer` needed no UI changes. Tests use the fake or a mock server. |
| **Both front and side photos are required** | Circumferences need the body's depth, which only the side photo shows. |
| **Clothing is detected, not asked** | Users answered the clothing question carelessly, and one answer cannot say which garment is loose. A detector per region (top / bottom) is more reliable. |

---

## 2. Design Details (body analysis)

### 2.1 API

`POST /api/body-profile/analyze/` · `multipart/form-data`

| Field | Required | Value |
|---|---|---|
| `front_photo`, `side_photo` | yes | JPEG / PNG / WebP …, ≤ 8 MB each |
| `height_cm` | yes | 100–220 |
| `weight_kg` | no | 30–200 |
| `gender` | no | `female` / `male` / `unspecified` (default) |

Responses:

| Status | Body | When |
|---|---|---|
| `200` | `analysis_id`, `inputs`, `pipeline_version`, `measurements[]` (`type`, `value_cm`, `confidence`), `derived` ratios, `warnings[]`, `clothing` (`top`/`bottom`: `fitted`/`loose` + probabilities), `reference` (true measurements, benchmark photos only, else `null`) | analysis succeeded |
| `422` | `error`, `photo` (`front`/`side`), `hint` (Korean retake hint) | `invalid_image`, `no_person`, `multiple_people`, `body_cropped`, `not_frontal`, `not_side_view`, `not_upright`, `front_photo_required`, `side_photo_required` |
| `400` | `error: invalid_field`, `field`, `hint` | height, weight or gender out of range |
| `413` | `error: photo_too_large` | a photo over 8 MB |

Warning codes: `loose_top`, `loose_bottom`, `no_weight`, `arms_touching_body`, `crotch_not_found`. The app maps each to a Korean message.

### 2.2 Key data structures

```mermaid
classDiagram
  direction LR
  class BodyAnalyzer {
    <<interface>>
    +analyze(input, photos) AnalysisResult
  }
  class RemoteBodyAnalyzer {
    +parseResponse(status, body) AnalysisResult
  }
  class FakeBodyAnalyzer
  BodyAnalyzer <|.. RemoteBodyAnalyzer
  BodyAnalyzer <|.. FakeBodyAnalyzer

  class AnalysisInput {
    heightCm: Int
    weightKg: Int?
    gender: Gender
  }
  class AnalysisResult {
    measurements: List~BodyMeasurement~
    warnings: List~String~
    clothing: DetectedClothing
    reference: ReferenceMeasurements?
  }
  class BodyMeasurement {
    type: MeasurementType
    valueCm: Double
    confidence: Confidence
    editedByUser: Boolean
  }
  class DetectedClothing {
    topLoose: Boolean
    bottomLoose: Boolean
    affects(type) Boolean
  }
  class ReferenceMeasurements {
    body: String
    heightCm: Double
    values: Map
    accuracyPercent(m) Double?
  }
  class BodyProfile {
    input: AnalysisInput
    measurements: List~BodyMeasurement~
    preferredFit: PreferredFit
    preferredStyles: List~String~
    clothing: DetectedClothing
  }
  class BodyProfileViewModel {
    setup: StateFlow~SetupState~
    app: StateFlow~AppState~
    analyze()
    editMeasurement(type, cm)
    confirmProfile()
  }
  BodyAnalyzer ..> AnalysisResult
  AnalysisResult *-- BodyMeasurement
  AnalysisResult *-- DetectedClothing
  AnalysisResult o-- ReferenceMeasurements
  BodyProfile *-- AnalysisInput
  BodyProfile *-- BodyMeasurement
  BodyProfileViewModel --> BodyAnalyzer
  BodyProfileViewModel --> BodyProfile
```

- **`MeasurementType`**: 16 values with a group (length / circumference), a Korean label and a base confidence. The server uses the same keys (`shoulder_width`, `chest`, …).
- **`Confidence`**: `high` / `medium` / `low`. It is lowered for measurements under a detected loose garment and for low landmark visibility. *Iteration 1 only shows it in the UI; it will stay internal later.*
- **Server types** (`body_analysis/types.py`) mirror these: `AnalysisInput`, `Measurement`, `AnalysisResult`, `ClothingAssessment`, `AnalysisError` (code → Korean hint).
- **Storage:** the confirmed `BodyProfile` is the structure handed to the backend and storage integration. Its database model is owned by that component.

### 2.3 Measurement pipeline (algorithm)

1. **Decode** each photo in memory and shrink it to at most 1280 px on the long side.
2. **Benchmark check:** if both photos carry the marker of one of our 8 synthetic benchmark bodies, keep that body's true measurements for the response and paint the marker out (§2.6).
3. **Pose and mask:** MediaPipe Pose Landmarker (heavy) gives 33 landmarks and a person mask per photo. Images are padded to a width that is a multiple of 4, because MediaPipe aborts the process on other widths when reading the mask.
4. **Quality gate:** reject photos with no person, several people, a body that is not upright, the wrong orientation (shoulder spread), or a cut-off body. Each case gets its own hint.
5. **Geometry:**
   - **Scale:** entered height ÷ mask height in pixels.
   - **Lengths:** from landmarks and landmark-defined rows (waist = narrowest torso row, crotch, floor).
   - **Circumferences:** front width × side depth at the same relative body height, as an ellipse perimeter, times a per-measurement calibration factor.
6. **Clothing detector:** two logistic regressions (loose top, loose bottom) on scale-free silhouette features.
7. **Learned correction:** one ridge regression per measurement, on the same features plus height, BMI (if weight is given) and gender. It predicts measurement ÷ height. It is skipped for measurements under a detected loose garment, and the bicep is left out entirely under a loose top.
8. **Confidence, warnings and derived ratios** (shoulder/hip, waist/hip, torso/leg) are added.

Both models were trained on 240 synthetic bodies rendered from the Anny 3D body model, with ground truth sliced from the mesh. They are exported as small JSON files and run with NumPy only, so the server needs no ML framework.

### 2.4 Insight rules (app)

`buildInsights` (`data/BodyAnalyzer.kt`) turns measurements into cards:
- **Body type:**
  - 하체 볼륨형: hip/chest ≥ 1.10
  - 상체 볼륨형: chest/hip ≥ 1.10
  - 허리 라인형: waist/hip ≤ 0.70
  - 일자형: waist/hip ≥ 0.80
- **Leg proportion:** inseam/height ≥ 0.47 or ≤ 0.45.
- **Shoulders:** shoulder/height ≥ 0.265.

Each threshold has a margin about the size of the measurement error, so nothing is shown near it. A rule is skipped when a measurement it uses comes from a region with detected loose clothing, unless the user edited that value.

### 2.5 Body figure (app)

`BodyFigureGeometry.kt` is pure Kotlin and unit-tested. It holds:
- the figure proportions per gender
- the hotspot of each measurement (a band, a line or a point)
- tap hit-testing: the nearest hotspot within about 26 dp

`BodyFigure.kt` draws the figure with Compose Canvas, pins the 5 key values as chips with leader lines, and shows the tapped measurement in a detail card.

### 2.6 Benchmark accuracy display

For demos and validation, the app can show real accuracy ("정확도 98.7 %" = 100 − relative error) for our benchmark bodies:
- `scripts/export_benchmark_reference.py` renders the 8 bodies with a small marker in the top-left corner: a magenta start block, 5 bits for the body number and view, and a parity block. It also writes their true measurements to `models/benchmark_reference.json`.
- The server returns `reference` only when both photos carry markers of the same body. Ordinary photos never get an accuracy.

A marker was chosen over image matching because two benchmark bodies differ by only a few centimetres. After the app's JPEG compression and downscaling, their images were closer to each other than two copies of the same photo. The marker is painted out before analysis, so it changes no measurement.

### 2.7 Implementation decisions

| Topic | Decision |
|---|---|
| **Concurrency** | MediaPipe's landmarker is not thread-safe. Each process holds one pipeline, created on first use (the model takes ~1 s to load), and analyses run under a lock. |
| **Memory** | ~340 MiB per process after the first analysis. The Kubernetes limit is 1 Gi (it was OOM-killed at 256 Mi). |
| **Non-ASCII paths** | The model is loaded from bytes (`model_asset_buffer`), because MediaPipe's loader cannot open paths with Korean characters. |
| **Photo handling in the app** | Photos are decoded at most 1280 px on the long side and rotated upright using EXIF, then re-encoded as JPEG, which drops metadata such as location. They are cleared from the ViewModel as soon as the analysis succeeds. A photo that cannot be read keeps the previous one and shows a message instead of crashing. |
| **Network** | OkHttp timeouts: 10 s connect, 60 s read and write (the first request loads the model). The base URL comes from `BuildConfig.BODY_API_BASE_URL`. |
| **Error contract** | The server owns all user-facing retake hints (Korean `hint` in 422 responses), so new rejection reasons need no app update. |
| **Model files** | Learned models are versioned JSON in the repository (`clothing-1`, `ridge-2`). The pose model is downloaded and checksum-pinned at image build time. `pipeline_version` records which models produced a result. |

---

## 3. Design Patterns *(Iteration 5)*

> **TODO (team).** Candidates in body analysis: Strategy (`PoseEstimator` / `BodyAnalyzer` interfaces with real and fake implementations) and a lazily created shared pipeline in `services.py`.
