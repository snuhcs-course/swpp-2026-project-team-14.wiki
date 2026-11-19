# Design Documentation

## Document Revision History

| Version | Date | Author | Changes |
|---|---|---|---|
| 0.1 | 2026-10-06 | Dongkun Moon | Created the page: overall system architecture, and the body analysis design (P9, P10): architecture, external libraries, decisions, API, data structures and algorithms. |
| 0.1 | 2026-10-06 | KiHwan Kim | Added contents about the GitOps deployment infrastructure: GitHub Actions, GHCR, Argo CD, k3s, and namespace configuration (P6, P7, P15). |
| 0.2 | 2026-10-07 | Hyeon U Jeong | Added the wardrobe architecture, API contract, data model and measurement pipeline; moved Design Patterns to section 4. |
| 0.3 | 2026-10-16 | Hyeon U Jeong | Added login/onboarding architecture, authentication/session APIs, User/token/limit models, account ownership, local storage and manual imports; aligned existing storage/API descriptions with PR #26 and moved Design Patterns to section 5. |
| 0.4 | 2026-10-19 | Dongkun Moon | Iteration 2: marked outfit recommendation and the 코디북 as implemented (PR #25), keeping conversational editing and product recommendation as the outstanding items; added the recommendation architecture (§1.7) and a Design Details section for it (§5: APIs, Outfit/OutfitItem model, garment labelling, scoring pipeline, the K-Fashion models with their FITB measurements and the P21 retraining comparison); replaced the Azure VM deployment description with the SNU course CPU server and the added `infra/apps` manifests (PR #27); corrected the Gemini model version; moved Design Patterns to section 6. |
| 0.5 | 2026-10-20 | Dongkun Moon | Iteration 2: brought the login/onboarding design in line with the login-required app of PR #27. Removed `POST /api/wardrobe/analyze-preview/` from the §3.1 API table and recorded that every wardrobe route now needs an owner token; rewrote the guest descriptions in §1.1, §1.6 (text, diagram and architectural decisions), §2.2, §3.4, §4.2, §4.5 and §4.7; retitled §4.6 as the import of the legacy device snapshot, which is the only guest data the app still reads. Named the branch wherever `origin/main` and `origin/develop` differ. |
| 0.6 | 2026-10-21 | Ki Hwan Kim | Remove old API Information. |
| 0.7 | 2026-10-22 | Dongkun Moon | Removed member names from the section headings. Redrew the five body analysis and outfit recommendation diagrams (overall architecture, body analysis architecture and class diagram, outfit recommendation architecture and data model) with hand-placed layouts and right-angle connectors, as light PNG images with SVG sources. The overall and body analysis architectures now also show the account API (`apps/users`) and where the body profile is saved; the chat feature is marked as in progress (PR #28). |
| 0.8 | 2026-10-22 | Juhyeon Choi | Marked conversational editing as implemented; added the chat API and §5.7 design covering garment locks, text interpretation, outfit previews, saving and error handling. |
| 0.9 | 2026-11-01 | Ki Hwan Kim | Added the matching-item/search-link architecture and API (PR #36), chat feedback persistence and satisfaction aggregation (PR #37), and evaluation/test tooling for chat interpretation and ViewModels (PR #39, #41). |
| 1.0 | 2026-11-05 | Dongkun Moon | Iteration 3: described the random pick order that makes each 홈 refresh return different outfits (PR #58) in §5 step 5, and why the exploration pool alone did not vary results for small wardrobes. |
| 1.1 | 2026-11-05 | Ki Hwan Kim | Fixed a typo in §1.7, formatted the chat-feedback API paths, and listed the error responses of the matching (PR #36) and chat-feedback (PR #37) APIs. |
| 1.2 | 2026-11-05 | Dongkun Moon | Added the 어울림 점수 formula and its components to §5.4, the finding that the colour (H) and taste (T) components barely vary, and the planned Iteration 4 transform that spreads them. |
| 1.3 | 2026-11-05 | Juhyeon Choi | Added §3.5 for the PR #49 OpenRouter vision integration: shared request/response handling, configuration, separate inference limits, provider errors and skirt-over-trousers candidate validation. |
| 1.4 | 2026-11-05 | Hyeon U Jeong | Added virtual-fitting architecture, the investigation of 2D/API and 3D candidates, Nano Banana selection, API/job lifecycle, privacy and deployment limits (issue #33, PR #66). |
| 1.5 | 2026-11-05 | Dongkun Moon | Filled §6 Design Patterns with the patterns used in the code (Strategy, Repository, MVVM, constructor injection, Decorator, lazy singleton, bounded job queue). |
| 1.6 | 2026-11-12 | Dongkun Moon | Iteration 4: §5.4 now describes how the shown 어울림 점수 is calibrated (quantile knots from 3,000 recommended outfits, flat taste left out, shown as half-step stars, a typical pick at 4.5; PR #72) and records that the planned g(x) transform for H and T was not adopted. |
| 1.7 | 2026-11-12 | Ki Hwan Kim | Iteration 4: added §5.11 wardrobe gap analysis (PR #76). |
| 1.8 | 2026-11-12 | Dongkun Moon | Iteration 4: added §5.12 (days and places in chat, the phone calendar, the home weather region, recommending without a body profile, error messages, latency) for PR #72 and PR #74; updated the §1.7 libraries and decisions (three outfits swiped side by side, calendar on the device), the §5.1 API (`body` optional, weather cache, day and place in chat) and the §5.6 weather row. |
| 1.9 | 2026-11-19 | Juhyeon Choi | Iteration 4: documented the shared Android UI and interaction design in PR #82 (§8), including reusable presentation components, account-scoped tab and edit state, separate garment screens, home/Codi Book selection, keyboard-aware chat and recoverable input flows. Updated standalone garment-photo validation (§3.5), MY and onboarding orchestration (§4.7), chat clarification and explicit outerwear additions (§5.7), matching/gap-analysis entry points (§5.9, §5.11), calendar controls (§5.12) and fitting notification timing (§7.6). |

---

## 1. System Architecture

### 1.1 Overall

StyleMate is a **client–server** system: one Android app and one Django backend, deployed with a GitOps pipeline. Each feature is a separate Django app with its own API under `/api/`, and a separate screen package in the Android app.

![Overall system architecture](images/system-architecture.png)

<sub>Diagram source: [system-architecture.svg](images/system-architecture.svg). The virtual-fitting extension through the same backend is shown in §7.3.</sub>

| Component | Status | Notes |
|---|---|---|
| Body profile (app + `apps/body_profiles` + `body_analysis`) | implemented | Stateless: body photos are analysed in memory and never stored. Details in §1.2–§2. |
| Wardrobe (app + `apps/wardrobe`) | implemented | AR capture with ARCore. HRNet proposes garment points, the app computes cm on the floor plane. Gemini suggests name, category and colour and, since PR #25, the subcategory, styles and design details; tops and outerwear add a front photo because they are measured from the back. The user confirms the attributes and the recommendation labels and saves. Details in §1.5, §3 and `docs/wardrobe/`. |
| MySQL | implemented | Users and authentication tokens; garment attributes, measurements, memos, photo paths and recommendation labels; outfits and their members. |
| Image storage | server file storage | Garment photos live on a `local-path` PersistentVolumeClaim (`infra/apps/storage.yaml`) that survives Pod replacement. S3-compatible object storage remains an option, not a commitment. |
| Outfit recommendation and 코디북 (app + `apps/outfits` + `recommendation`) | implemented (PR #25) | Outfits are built only from the user's saved garments, using the body profile and today's weather; three are returned per request, with like/dislike feedback and saving to the 코디북. Garment registration now also computes the recommendation labels. Details in §1.7 and §5. |
| Conversational editing (chat) | implemented on `develop` & merged to `main` | The home screen opens chat for the current outfit. `POST /api/outfits/chat/` previews a revision with tapped locks and text or direction inputs; an explicit `POST /api/outfits/` with `source=chat` saves it. |
| Matching-item recommendation and external shopping search | implemented in PR #36 | The existing masked model predicts matching attributes, ranks up to three owned garments, and generates a Musinsa search shortcut. Details in §5.9. |
| Virtual fitting (Android + apps/fittings) | implemented (PR #66) | Nano Banana 2.1 through OpenRouter; person plus original garments, background work, private result cache and completion alerts. Details in §1.8 and §7. |

**Login/onboarding integration (PR #26, PR #27):** app-specific ID/password authentication, the eight-step onboarding and style-profile editing are implemented. On `origin/main` the app shows only the login or registration screen until a session exists, and every `/api/` route other than `auth/register/`, `auth/login/` and `/healthz/` requires a Bearer token. MySQL stores User, AuthToken and AuthRateLimit records and account-owned garments and outfits; the device holds only a per-account cache, the onboarding draft and the recommendation taste weights. A snapshot left by a pre-PR #27 build is still importable by hand (§4.6) and is the only guest data the app reads. See §1.6 and §4.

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
| Backend workload | `infra/apps/backend.yaml` defines the backend Deployment and ClusterIP Service on port `8000`, a `migrate` init container, startup/readiness/liveness probes on `/healthz/`, and the garment-photo volume mount. |
| Configuration | `infra/apps/config.yaml` is a ConfigMap with the non-secret backend settings (allowed hosts, MySQL host/port/database/user, media root). Credentials stay in cluster Secrets (`backend-secret`, `mysql-secret`, `ghcr-secret`), which are not in the repository. |
| Database | `infra/apps/mysql.yaml` runs MySQL 8.4 (utf8mb4) in the cluster as a Deployment with a ClusterIP Service and `mysqladmin ping` probes. |
| Persistence | `infra/apps/storage.yaml` claims two 8 GiB `local-path` volumes, `mysql-data` and `wardrobe-media`, in the same sync wave as the workloads that consume them. |
| External access | `infra/apps/ingress.yaml` publishes the backend through the cluster's Traefik ingress on the course server's sslip.io host. |
| Runtime | k3s runs on the **SNU course CPU server**. Deployment moved there from the Azure for Students VM in PR #27 (2026-10-18): the VM had to be shut down outside working hours to control cost, which the course server does not require. |

Argo CD automatically reconciles the desired state in Git with the k3s cluster. The current codebase has no separate Argo CD Application or namespace for `develop`; only `main → team14` is configured.

**Team-level decisions:**

| Decision | Rationale |
|---|---|
| Native Android (Kotlin + Compose) instead of a responsive web app | Camera, AR (ARCore) and gallery access, and testing on the target devices (Galaxy S23). |
| One Django backend, one app per feature | Shared deployment and configuration; features can be developed and tested independently. |
| Models run on the server, external LLM only where needed | Pose and garment-landmark models are bundled in the image (no per-request cost). Gemini is used for open-ended description of garments. |
| GitOps (GHCR + Argo CD) | Every merge to `main` is deployed the same reproducible way; the cluster state is versioned in `infra/`. |

### 1.2 Body analysis

A **client–server** design. The Android app uses **MVVM**: Compose screens observe a ViewModel, which calls a `BodyAnalyzer` interface. The server is a Django endpoint that delegates to a framework-independent Python package, `body_analysis`.

![Body analysis architecture](images/body-analysis-architecture.png)

<sub>Diagram source: [body-analysis-architecture.svg](images/body-analysis-architecture.svg)</sub>

Deployment (team infrastructure): GitHub Actions builds the backend Docker image and pushes it to GHCR. Argo CD deploys it to k3s on the SNU course CPU server (an Azure for Students VM until PR #27, 2026-10-18). The pose model is downloaded into the image at build time and checked against a checksum.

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

### 1.5 Wardrobe

The wardrobe uses the shared Android app and Django backend. Compose screens and ViewModels manage browsing, analysis and editing. A separate capture activity manages the AR session and frozen camera frame.

![1.5 Wardrobe](images/wardrobe-architecture.png)

<details><summary>Mermaid source</summary>

```mermaid
%%{init: {"theme":"base","flowchart":{"curve":"stepBefore","nodeSpacing":36,"rankSpacing":55,"htmlLabels":true},"themeVariables":{"darkMode":false,"background":"#ffffff","primaryColor":"#f6f8fa","primaryTextColor":"#1f2328","primaryBorderColor":"#57606a","lineColor":"#57606a","secondaryColor":"#f6f8fa","tertiaryColor":"#f6f8fa","textColor":"#1f2328","clusterBkg":"#fafbfc","clusterBorder":"#d0d7de","edgeLabelBackground":"#ffffff","fontFamily":"Arial","fontSize":"16px","secondaryTextColor":"#1f2328","tertiaryTextColor":"#1f2328","secondaryBorderColor":"#57606a","tertiaryBorderColor":"#57606a","titleColor":"#1f2328","mainBkg":"#f6f8fa","nodeBorder":"#57606a","nodeTextColor":"#1f2328","classText":"#1f2328","attributeBackgroundColorOdd":"#f6f8fa","attributeBackgroundColorEven":"#ffffff","relationColor":"#57606a","relationLabelColor":"#1f2328","relationLabelBackground":"#ffffff"}}}%%
flowchart LR
  subgraph App["Android app (Kotlin, Jetpack Compose)"]
    UI["Wardrobe screens + ViewModels<br/>list · analysis · editor"]
    CAP["MeasurementActivity<br/>MeasurementCamera · ARCore"]
    GEO["MeasurementGeometry<br/>plane-based cm calculation"]
    NET["Wardrobe API clients<br/>HttpURLConnection"]

    CAP -->|"calculate"| GEO
    UI --> NET
    CAP -->|"detect points"| NET
  end

  subgraph Server["Django backend"]
    API["Wardrobe API<br/>apps/wardrobe"]
  end

  subgraph AI["Models and services"]
    HR["GarmentIQ HRNet<br/>ONNX Runtime · on backend"]
    GM["Gemini API<br/>name · category · colors"]
  end

  subgraph Storage["Storage"]
    DB[("MySQL<br/>garment records")]
    FS[("File storage<br/>garment photos")]
  end

  NET -->|"REST"| API
  API -->|"detect landmarks"| HR
  API -->|"analyze photo"| GM
  API -->|"read / write"| DB
  API -->|"read / write"| FS

  classDef default fill:#f6f8fa,stroke:#57606a,color:#1f2328
  style App fill:#fafbfc,stroke:#d0d7de,color:#1f2328
  style Server fill:#fafbfc,stroke:#d0d7de,color:#1f2328
  style AI fill:#fafbfc,stroke:#d0d7de,color:#1f2328
  style Storage fill:#fafbfc,stroke:#d0d7de,color:#1f2328
  linkStyle default stroke:#57606a,color:#1f2328
```

</details>

#### External libraries and services

| Library / service | Where | Used for |
|---|---|---|
| Jetpack Compose, Material 3, Lifecycle, Kotlin Coroutines | Android | Shared UI, state and asynchronous requests |
| Google ARCore | Android | Camera tracking and a metric floor plane |
| Android `HttpURLConnection` | Android | Image uploads and wardrobe REST requests |
| Django, mysqlclient | Backend | API handling, validation and MySQL persistence |
| Pillow, NumPy, ONNX Runtime | Backend | Image preparation, coordinate processing and CPU inference |
| GarmentIQ HRNet, pretrained on DeepFashion2 | Backend | Garment landmark heatmaps |
| Gemini `gemini-3.5-flash-lite` | External service | Suggested name, category and representative colours, and the suggested subcategory, styles and design details used for the recommendation labels (§5.3) |
| PyTorch and ONNX | Docker build only | Exporting pretrained weights to the runtime model |

#### Architectural decisions

| Decision | Rationale |
|---|---|
| **AR geometry on the phone; landmark detection on the server** | ARCore provides the camera pose and metric plane for the captured frame. The server runs the existing garment model without requiring its weights on the phone. |
| **Separate measurement from description** | HRNet locates image points, ARCore supplies metric geometry, and Gemini describes visible attributes. Gemini is not asked to invent measurements or material properties. |
| **REST requests for analysis and point detection** | Each request has a bounded input and response. One in-flight preview request avoids an accumulating frame queue. |
| **Reuse the team app and backend** | The wardrobe shares navigation, theme, server configuration and deployment instead of maintaining a separate prototype application. |
| **Structured garment data in MySQL, photos in file storage** | Editable attributes and measurements remain queryable through Django, while image bytes stay outside database rows. S3 integration is not implemented yet. |

---

### 1.6 Login and onboarding

Authentication is part of the existing Android/Django system and, since PR #27, its entry point: `StyleMateApp` renders the login or registration screen whenever `AuthRepository.account()` is `null`, and builds the service ViewModel store only for a signed-in account. Compose screens observe account-aware ViewModels; every repository request carries that account's Bearer token, and device storage is scoped by account UUID. Onboarding reuses the body-analysis and wardrobe flows instead of introducing another service or database.

![1.6 Login and onboarding](images/login-architecture.png)

<details><summary>Mermaid source</summary>

```mermaid
%%{init: {"theme":"base","themeVariables":{"darkMode":false,"background":"#ffffff","primaryColor":"#f6f8fa","primaryTextColor":"#1f2328","primaryBorderColor":"#57606a","lineColor":"#57606a","secondaryColor":"#f6f8fa","tertiaryColor":"#f6f8fa","textColor":"#1f2328","edgeLabelBackground":"#ffffff","fontFamily":"Arial","fontSize":"16px","secondaryTextColor":"#1f2328","tertiaryTextColor":"#1f2328","secondaryBorderColor":"#57606a","tertiaryBorderColor":"#57606a","titleColor":"#1f2328","mainBkg":"#f6f8fa","nodeBorder":"#57606a","nodeTextColor":"#1f2328","classText":"#1f2328","clusterBkg":"#fafbfc","clusterBorder":"#d0d7de","attributeBackgroundColorOdd":"#f6f8fa","attributeBackgroundColorEven":"#ffffff","relationColor":"#57606a","relationLabelColor":"#1f2328","relationLabelBackground":"#ffffff"},"flowchart":{"curve":"stepAfter"}}}%%
flowchart TB
    UI["Login / registration screen<br/>마이프로필 · OnboardingRoute"]
    VM["AuthViewModel<br/>BodyProfileViewModel<br/>GuestImportViewModel"]
    AUTH["AuthRepository<br/>AccountAccess"]
    IMPORT["GuestImportRepository<br/>(legacy snapshot only)"]
    LOCAL["LocalUserStore<br/>per-account scope"]
    KEY["KeystoreSessionStore<br/>encrypted session"]
    UI --> VM
    VM --> AUTH
    VM --> IMPORT
    VM --> LOCAL
    IMPORT -->|"snapshot + import receipts"| LEGACY
    IMPORT -->|"account-bound requests"| AUTH
    AUTH --> KEY
    API["users: authentication / profile / import<br/>wardrobe and outfits: protected account APIs"]
    ANALYSIS["Existing body / garment analysis<br/>reused during optional onboarding"]
    DB[("MySQL<br/>User / AuthToken / AuthRateLimit<br/>Garment / Outfit / OutfitItem")]
    FILES[("Server garment photos")]
    DEVICE[("App-private per-account cache<br/>onboarding draft · taste weights")]
    LEGACY[("Legacy guest snapshot<br/>(pre-PR #27, read on import only)")]
  AUTH -->|"Bearer token"| API
  VM --> ANALYSIS
  API -->|"owner-scoped access"| DB
  API --> FILES
  LOCAL --> DEVICE
  classDef default fill:#f6f8fa,stroke:#57606a,color:#1f2328
  linkStyle default stroke:#57606a,color:#1f2328
```

</details>

#### External libraries and services

| Component | Purpose |
|---|---|
| Jetpack Compose, Lifecycle ViewModel and StateFlow | Render profile/authentication/onboarding state and bind it to the current identity. |
| OkHttp and Kotlin coroutines | Execute account API requests, propagate failures and cancel stale work. |
| Android Keystore, AES-GCM and AtomicFile | Encrypt and atomically store the login session outside backup/device transfer. |
| Django authentication primitives and ORM | Hash/check passwords, model owners/tokens, and perform transactional updates. |
| MySQL and existing server photo storage | Persist accounts, tokens, garment/outfit ownership and imported photos. |

Body analysis, garment landmarks and Gemini analysis retain their existing roles. This feature does not add a separate authentication service or change their algorithms.

#### Architectural decisions

| Decision | Rationale |
|---|---|
| **Account required for every feature** | PR #26 made the account optional; PR #27 made it mandatory, because two storage paths for the same data (device and account) doubled the state to reason about and the tests to write, and because the user-facing value of the app — a wardrobe that survives a lost phone — needs the server copy anyway. The cost is that a first-time user must register before seeing anything. |
| **One local store, scoped per account** | `LocalUserStore` keeps the existing local data model under `<account UUID>/`, as a cache and as onboarding/taste state rather than as the system of record. No parallel legacy database or migration-only compatibility layer was added. |
| **DB-backed opaque Bearer tokens** | The existing Django/MySQL stack supports expiration, per-token logout and shared validation without adding another session service. |
| **Account-bound request handles** | Each `AccountAccess` is tied to the session that created it. An old request cannot overwrite or invalidate a newer login. |
| **Explicit imports, kept after PR #27** | Login loads account data. Copying the legacy device snapshot requires a separate user action and a conflict choice, so making the account mandatory does not silently upload or discard what a user recorded as a guest. |
| **Reuse body/wardrobe UI** | Optional setup uses the existing analyzers, editor and capture flow while keeping independent onboarding completion state. |

---

### 1.7 Outfit recommendation

Outfit recommendation (PR #25) reuses the shared Android app and Django backend. The home tab asks the
backend for today's outfits; the backend reads the user's saved garments, calls a Django-independent
`recommendation` package, and stores the outfits it produced so that feedback and 코디북 (lookbook)
saving can refer to them by id. The app stores taste weights on the device and sends them with recommendation requests. The feedback backend also stores an account-specific baseline and feedback records so that chat rating changes and cancellations can recalculate taste consistently.

![Outfit recommendation architecture](images/recommendation-architecture.png)

<sub>Diagram source: [recommendation-architecture.svg](images/recommendation-architecture.svg)</sub>

Conversational editing connects `HomeScreen(onChat = …)` to the chat screen on `develop`.
The chat API returns revised outfit previews. Explicit saving persists a preview through `POST /api/outfits/` with `source=chat`. PR #37 also persists chat feedback by creating or reusing a source=chat outfit row; feedback-only rows use saved=false.

#### External libraries and services

| Library / service | Where | Used for |
|---|---|---|
| Jetpack Compose, Material 3, Lifecycle ViewModel, Kotlin Coroutines / StateFlow | Android | 오늘의 코디 and 코디북 screens, state and asynchronous requests |
| ONNX Runtime (CPU) | Backend | Running the masked attribute transformer (`masked_model.onnx`, 1.8 MB) |
| NumPy | Backend | Vectorised combination scoring (one array per outfit template) |
| Django, mysqlclient | Backend | Outfit/OutfitItem persistence and the recommendation APIs |
| Open-Meteo forecast API (free, no key) | External service | Apparent temperature and precipitation for the weather context; the daily forecast for a day and place named in chat (§5.12) |
| Android `CalendarContract` (`READ_CALENDAR`) | Android | Today's events from the calendars already on the phone (Google, Samsung, Outlook), without any account sign-in (§5.12) |
| AI Hub K-Fashion dataset | Offline only | Training the compatibility statistics and the masked model (§5.5); no image or label data ships |
| PyTorch, scikit-learn | Offline only | Training and ONNX export (`backend/scripts/kfashion/`, `requirements-ml.txt`); not in the server image |

#### Architectural decisions

| Decision | Rationale |
|---|---|
| **`recommendation` is a pure Python package with no Django imports** | Like `body_analysis`, the same code runs in the API, in the local demo pages (`python -m recommendation.demo`) and in `pytest`. Django only validates requests and persists rows. |
| **Our own small models on the server, not an LLM, choose the outfit** | The recommendation must be grounded in garments the user owns and repeatable. Aggregated statistics plus a 1.8 MB ONNX model run on the course CPU server. Free-text chat uses Gemini or OpenRouter to structure requests, while direction buttons call no language model; outfit selection still uses the recommendation engine. |
| **Recommended outfits are persisted rows, not transient JSON** | Like/dislike and "save to 코디북" need a stable id, and a saved outfit must survive the session. `source` distinguishes `recommended`, `user` and `chat` outfits in one table. |
| **Three outfits per request, diversified with MMR, swiped side by side** | The TA's 10/07 feedback asked for variety rather than a single "best" answer. Since Iteration 4 (PR #72) the three outfits are cards in one horizontal pager, each with its own star rating, so they can be compared at a glance; 새로 추천 replaces the whole set. This replaced a 1/3 counter that HE evaluators found confusing. |
| **The calendar is read on the phone, not through an account** | The 11/09 meeting allowed calendar context only without social login or account changes. Android's calendar provider already holds the Google and Samsung calendars, so one runtime permission is enough; event titles never leave the device, only the occasion word (§5.12). |
| **REST, not WebSocket** | One request produces one set of outfits (≈ tens of milliseconds of engine time); there is no streaming or server push. Each chat edit also uses a REST request. |
| **Labels are computed on the server but confirmed by the user** | The measurements come from the phone's AR session and the body profile from a photo estimate, so both can be wrong. The user sees each label with its basis and corrects it before the garment is saved (§5.3). |

---

### 1.8 Virtual fitting

Virtual fitting is implemented by the Android `data/tryon` and `ui/tryon` packages and Django `apps/fittings`. The CPU backend calls Nano Banana 2.1 through OpenRouter. Authentication and garment storage reuse the existing services; fitting adds no database tables or school GPU dependency. Detailed design and model selection are in §7.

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

![Body analysis class diagram](images/body-analysis-uml.png)

<sub>Diagram source: [body-analysis-uml.svg](images/body-analysis-uml.svg)</sub>

- **`MeasurementType`**: 16 values with a group (length / circumference), a Korean label and a base confidence. The server uses the same keys (`shoulder_width`, `chest`, …).
- **`Confidence`**: `high` / `medium` / `low`. It is lowered for measurements under a detected loose garment and for low landmark visibility. *Iteration 1 only shows it in the UI; it will stay internal later.*
- **Server types** (`body_analysis/types.py`) mirror these: `AnalysisInput`, `Measurement`, `AnalysisResult`, `ClothingAssessment`, `AnalysisError` (code → Korean hint).
- **Storage:** confirmed body data is cached per account through `LocalBodyProfileStore` / `LocalUserStore` and saved to `User.body_profile`. Since PR #27 there is no unauthenticated path that analyses or stores a body profile. Fit/mood/color preferences are stored separately from body data, and onboarding completion does not require a body profile (§4.4–§4.7).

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
| **Memory** | ~340 MiB per process after the first analysis. |
| **Non-ASCII paths** | The model is loaded from bytes (`model_asset_buffer`), because MediaPipe's loader cannot open paths with Korean characters. |
| **Photo handling in the app** | Photos are decoded at most 1280 px on the long side and rotated upright using EXIF, then re-encoded as JPEG, which drops metadata such as location. They are cleared from the ViewModel as soon as the analysis succeeds. A photo that cannot be read keeps the previous one and shows a message instead of crashing. |
| **Network** | OkHttp timeouts: 10 s connect, 60 s read and write (the first request loads the model). |
| **Error contract** | The server owns all user-facing retake hints (Korean `hint` in 422 responses), so new rejection reasons need no app update. |
| **Model files** | Learned models are versioned JSON in the repository (`clothing-1`, `ridge-2`). The pose model is downloaded and checksum-pinned at image build time. `pipeline_version` records which models produced a result. |

---

## 3. Design Details (wardrobe)

### 3.1 API

All routes are under `/api/wardrobe/`.

| Method and route | Input | Result |
|---|---|---|
| `POST landmarks/?garment={type}` | Owner Bearer token; raw JPEG / PNG / WebP, ≤1 MiB and ≤1 million pixels | Model identifier, garment type, normalized points, suggested measurement paths and processing time |
| `POST analyze/` | Owner Bearer token; raw JPEG / PNG / WebP, ≤5 MiB and ≤12 million pixels | Creates an owner-linked analysis draft; returns `id`, `model`, `attributes` |
| `GET options/` | Owner Bearer token | Allowed codes, Korean labels, color palette and measurement definitions |
| `GET items/` | Owner Bearer token; optional `after` cursor | Owner's saved items, newest first, with `next` pagination (§4.5) |
| `GET items/{id}/` | Owner Bearer token; garment UUID | Current garment record, including a draft when its ID is known |
| `PUT items/{id}/` | Owner Bearer token; JSON: `attributes`, `dimensions`, `notes`; ≤16 KiB | Replaces the editable values and marks the same record as saved |
| `DELETE items/{id}/` | Owner Bearer token; garment UUID | Deletes the owned garment and all of its linked outfits in one transaction; `200 {"deleted_id": "UUID"}` |
| `GET items/{id}/image/` | Owner Bearer token; saved garment UUID | Stored JPEG |

Image requests use raw image bytes, not multipart forms. Invalid input, rejected photos, busy services, missing configuration and timeouts produce error responses that the app maps to messages.

Every route requires a valid Bearer token (PR #27). `analyze/`, item reads/updates and stored-photo reads additionally need an owner-scoped database record. Missing, expired or revoked credentials return `401`; a foreign item ID returns `404`.

`requestAnalysis` in the app now always calls `analyze/`. The wardrobe is read and written only through the account API, and `LocalUserStore` holds a cache of it (§4.5).

#### Confirmed garment deletion

Each wardrobe card exposes an upper-right delete icon. The dialog uses 예 / 아니요 and states that outfits containing the garment will also be deleted. Cancelling sends no request. The ViewModel exposes pending/error/success state, blocks overlapping refresh/save/delete requests, and removes the card only after server acknowledgement.

`DELETE items/{id}/` authenticates the owner and takes the same user-row lock used by outfit creation/imports. A database transaction deletes all owner outfits referencing the garment and then the garment, including its dependent rows. Failure rolls the transaction back. Unknown or foreign IDs return `404 GARMENT_NOT_FOUND`; missing credentials follow the existing `401` flow. Existing GET/PUT contracts are unchanged, and no schema migration or seed-data reset is required.

After success, the repository removes the garment and linked outfits from the account cache. A retry receiving `GARMENT_NOT_FOUND` clears stale local data as an already-completed deletion. Other failures preserve local data. A deletion revision invalidates the home recommendations; Codibook also clears its old state before its entry reload so a failed reload cannot redisplay deleted outfits.

#### Photo cleanup after deletion

`backend/apps/wardrobe/media.py` handles the physical files. Storage cannot roll back with the database, so deleting a file before commit could leave a restored garment without its photo. The existing DELETE transaction therefore uses this order:

1. Collect `Garment.image` and the related `WornGeneration.original`, `segmented` and `candidate` names before their rows are removed.
2. Delete the garment and dependent generation. Remove its `WornPhoto` source record only when no other generation still uses it; saved garments and unsaved drafts both count. Include the removed source image in the cleanup set.
3. Register a `transaction.on_commit` callback. After commit, check every account's `Garment.image`, `WornPhoto.image` and all three generation image fields again. Delete each collected name once, and only if no reference remains. This also protects shared photos left from the HE demo wardrobe.

Rollback discards the callback and preserves the files. A missing file is harmless; other cleanup failures are logged and do not turn an already-committed deletion into a failed API response. Processing continues for the remaining files. Cleanup is best effort: there is no automatic retry queue, recovery after a process stops between commit and cleanup, or sweep of files orphaned before this fix.

The DELETE response, Android flow, database schema and deployment settings are unchanged; no migration or replacement APK is required. Implementation: [PR #62](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/62), promoted to main through [PR #63](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/63).

### 3.2 Key data structures

The diagrams show the main classes and modules used by the wardrobe. Nullability and secondary members are omitted; the database and API constraints are specified below.

#### Registration and persistence

![Registration and persistence](images/wardrobe-registration-uml.png)

<details><summary>Mermaid source</summary>

```mermaid
%%{init: {"theme":"base","themeVariables":{"darkMode":false,"background":"#ffffff","primaryColor":"#f6f8fa","primaryTextColor":"#1f2328","primaryBorderColor":"#57606a","lineColor":"#57606a","secondaryColor":"#f6f8fa","tertiaryColor":"#f6f8fa","textColor":"#1f2328","edgeLabelBackground":"#ffffff","fontFamily":"Arial","fontSize":"16px","secondaryTextColor":"#1f2328","tertiaryTextColor":"#1f2328","secondaryBorderColor":"#57606a","tertiaryBorderColor":"#57606a","titleColor":"#1f2328","mainBkg":"#f6f8fa","nodeBorder":"#57606a","nodeTextColor":"#1f2328","classText":"#1f2328","clusterBkg":"#fafbfc","clusterBorder":"#d0d7de","attributeBackgroundColorOdd":"#f6f8fa","attributeBackgroundColorEven":"#ffffff","relationColor":"#57606a","relationLabelColor":"#1f2328","relationLabelBackground":"#ffffff"}}}%%
classDiagram
  direction LR
  %% Key members only. Nullability is omitted from this structural summary.

  class WardrobeViewModel {
    +state: StateFlow~WardrobeState~
    +refresh()
    +save(id, payload)
  }
  class WardrobeState {
    +records: List~JSONObject~
    +catalog: JSONObject
    +loading: Boolean
    +saving: Boolean
  }
  class WardrobeRepository {
    <<object>>
    +json(path, body) JSONObject
    +thumbnail(path) ImageBitmap
  }
  class GarmentAnalysisViewModel {
    +state: StateFlow~AnalysisState~
    +select(photo)
    +analyze(context, photo)
  }
  class AnalysisState {
    +photo: String
    +busy: Boolean
    +result: JSONObject
  }
  class GarmentAnalysisModule["GarmentAnalysis.kt"] {
    <<module>>
    requestAnalysis(context, photo) JSONObject
  }
  class WardrobeViews["apps/wardrobe/views.py"] {
    <<module>>
    analyze(request)
    items(request)
    item(request, item_id)
    item_image(request, item_id)
  }
  class Garment {
    <<Django model>>
    +id: UUID
    +image: FileField
    +attributes: JSON
    +dimensions: JSON
    +notes: Text
    +saved: Boolean
  }

  WardrobeViewModel --> WardrobeState : maintains
  WardrobeViewModel ..> WardrobeRepository : uses
  GarmentAnalysisViewModel --> AnalysisState : maintains
  GarmentAnalysisViewModel ..> GarmentAnalysisModule : calls
  WardrobeRepository ..> WardrobeViews : REST
  GarmentAnalysisModule ..> WardrobeViews : POST analyze
  WardrobeViews ..> Garment : creates / queries / updates
```

</details>

#### Capture and measurement

![Capture and measurement](images/wardrobe-capture-uml.png)

<details><summary>Mermaid source</summary>

```mermaid
%%{init: {"theme":"base","themeVariables":{"darkMode":false,"background":"#ffffff","primaryColor":"#f6f8fa","primaryTextColor":"#1f2328","primaryBorderColor":"#57606a","lineColor":"#57606a","secondaryColor":"#f6f8fa","tertiaryColor":"#f6f8fa","textColor":"#1f2328","edgeLabelBackground":"#ffffff","fontFamily":"Arial","fontSize":"16px","secondaryTextColor":"#1f2328","tertiaryTextColor":"#1f2328","secondaryBorderColor":"#57606a","tertiaryBorderColor":"#57606a","titleColor":"#1f2328","mainBkg":"#f6f8fa","nodeBorder":"#57606a","nodeTextColor":"#1f2328","classText":"#1f2328","clusterBkg":"#fafbfc","clusterBorder":"#d0d7de","attributeBackgroundColorOdd":"#f6f8fa","attributeBackgroundColorEven":"#ffffff","relationColor":"#57606a","relationLabelColor":"#1f2328","relationLabelBackground":"#ffffff"}}}%%
classDiagram
  direction LR
  %% Key members only. Nullability is omitted from this structural summary.

  class MeasurementSnapshot {
    +bitmap: Bitmap
    +geometry: MeasurementGeometry
    +point(u, v) MeasurePoint
  }
  class MeasurementGeometry {
    -inverseViewProjection: FloatArray
    -planeOrigin: MeasurePoint
    -planeNormal: MeasurePoint
    +point(u, v) MeasurePoint
  }
  class MeasurePoint {
    +x: Float
    +y: Float
    +z: Float
  }
  class GarmentLandmarks {
    <<object>>
    +detect(bitmap, garment) LandmarkResult
  }
  class LandmarkResult {
    +suggestions: Map~String, LandmarkPath~
  }
  class LandmarkPath {
    +points: List~LandmarkPoint~
  }
  class LandmarkPoint {
    +x: Float
    +y: Float
  }

  MeasurementSnapshot --> MeasurementGeometry : contains
  MeasurementGeometry ..> MeasurePoint : uses / creates
  GarmentLandmarks ..> LandmarkResult : creates
  LandmarkResult --> LandmarkPath : suggestions
  LandmarkPath --> LandmarkPoint : points
```

</details>

#### Database and data contract

Django stores one garment per row in `wardrobe_garment`.

| Column | Type | Purpose |
|---|---|---|
| `id` | UUID, primary key | Stable garment identifier |
| `user_id` | Required foreign key to User | Owning account; item and photo APIs enforce this scope |
| `image` | FileField | Relative JPEG path |
| `attributes` | JSON | Current garment attributes |
| `dimensions` | JSON, nullable | Measurements and their sources |
| `notes` | Text | User memo; API limit 2,000 characters |
| `saved` | Boolean, indexed | `false` for an analysis draft; `true` after confirmation |
| `created_at`, `updated_at` | DateTime | Creation and update timestamps |

`attributes` contains:

| Field | Contract |
|---|---|
| `name` | Required; 1–80 characters after trimming |
| `category` | `top`, `bottom`, `outerwear`, `shoes` |
| `colors` | Distinct uppercase `#RRGGBB` values; AI suggests 1–2, user saves 0–5 |
| `subcategory` | Applicable type code or `null` |
| `styles` | Up to three allowed style codes |
| `fit_type` | Optional garment design fit |
| `leg_shape`, `rise_type`, `skirt_shape` | Optional, category-dependent details |

Pattern, relative length, material and wearing properties are not stored as attributes.

`dimensions` uses cm and stores each available measurement with its source and method. For example:

```json
{
  "unit": "cm",
  "shoulder_width": {
    "value": 45.32,
    "source": "arcore_assisted",
    "method": "flat_shoulder_seam_to_seam",
    "reference": null
  }
}
```

This is a payload example, not an accuracy result.

| Garment group | Measurements |
|---|---|
| Tops / outerwear | Shoulder width, half chest width, total length, sleeve length, half hem width, cuff width, straight armhole length |
| Trousers / shorts | Half waist, hip and thigh widths; front rise; inseam; total length; single-leg hem width |
| Skirts | Half waist width, half hip width, total length |
| Shoes | No clothing measurements |

Values must be finite and positive and are rounded to two decimal places. Missing measurements are omitted; an empty measurement set becomes `null`. Widths are not circumferences.

Sources distinguish automatic-point AR measurement, manual-point AR measurement and user-entered numbers. Editing a number changes its source to `user_measured`. The schema also accepts `product_chart`, but importing product size charts is not implemented.

Only the current attributes are stored; there is no separate copy of the original AI result. Image bytes, landmark coordinates, camera matrices and body profiles are not stored in the garment row.

### 3.3 Measurement and analysis pipeline

1. **Track the floor.** ARCore estimates the camera pose and a horizontal plane. The user lays the garment flat and keeps it within the frame. No fixed capture height is required.
2. **Find image points.** The backend resizes the image with aspect ratio preserved and runs pretrained GarmentIQ HRNet through ONNX Runtime on CPU. The selected garment type determines the landmark channels and measurement paths.
3. **Restore coordinates.** Model coordinates are mapped back to the original image. Low-confidence or missing points may leave some measurements unavailable. Some endpoints are derived from predicted contours rather than directly predicted landmarks.
4. **Calculate cm on the phone.** The app freezes the image and its AR camera and plane data together. A ray through each image point is intersected with the plane. Distances between intersections, or sums along a multi-point path, are converted from meters to centimeters.
5. **Review and describe.** The user checks or replaces points. After photo confirmation, Gemini suggests the name, category and colors.
6. **Edit and save.** The app combines the suggested attributes with compatible measurements and user edits, then saves the record.

HRNet is used without additional training or fine-tuning. It predicts landmark locations, not exact seam segmentation. The measurement assumes the garment lies on the tracked plane; folds, thickness, tracking errors and misplaced points can affect the result.

### 3.4 Persistence and implementation decisions

| Decision | Implementation |
|---|---|
| **Draft before confirmation** | Analysis stores a normalized JPEG and an owner-linked row with `saved=false`. Only confirmed `saved=true` records appear in the active wardrobe. |
| **Update the same record** | Confirmation and edits use an authenticated `PUT` with the existing UUID. Repeating a save does not create another garment. Repeating analysis can create another draft. |
| **Keep image handling explicit** | EXIF orientation is applied, metadata is removed, and the image is stored as a JPEG with a maximum long edge of 1536 pixels. |
| **Bound preview work** | The app allows one in-flight landmark request and discards results older than 1.2 seconds or inconsistent with the current camera pose. |
| **Bound server inference** | Landmark detection and Gemini analysis share one process-local semaphore. A busy process returns `429` instead of accumulating requests. The ONNX session is loaded lazily and reused. |
| **Bundle the model reproducibly** | The Docker build downloads pinned source and weights, verifies checksums, exports ONNX and includes the model, manifest and license in the final image. PyTorch is used only during the build. |
| **Keep secrets on the backend** | Gemini and MySQL credentials come from backend environment configuration. They are not embedded in the Android app. |

Abandoned drafts are not automatically expired or deleted. User ownership is enforced for every garment record and stored photo. Manual imports of the legacy device snapshot use version checks to detect changes after review (§4.6); ordinary garment edits do not provide general version-based conflict resolution. Confirmed garment deletion is described in §3.1. Server photo storage must persist independently of disposable application containers.

### 3.5 Garment vision analysis through OpenRouter

[PR #49](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/49) moves ordinary garment-photo analysis and worn-photo analysis from the direct Gemini API to OpenRouter. This section records the current routing and concurrency design for those paths, updating the earlier descriptions in §1.5 and §3.4. The vision model still describes the original photo; flat-lay image generation uses its separate image-model setting. No database migration is introduced by this change.

#### Request and response flow

1. **Enter through the account API.** `POST /api/wardrobe/analyze/` and `analyze-worn/` call `analysis.analyze_image`; `POST /api/wardrobe/worn-photos/` calls `worn_detection.detect`. Each route requires the owner's Bearer token.
2. **Prepare the original image.** The backend validates JPEG / PNG / WebP input, applies EXIF orientation and normalizes it to JPEG with a maximum long edge of 1536 pixels. The existing 5 MiB / 12-million-pixel input limits apply. Worn-photo prompts isolate each target and exclude hidden or uncertain garment features.
3. **Build one shared vision request.** `analysis._build_vision_request` sends a base64 image data URL, prompt and JSON Schema to `https://openrouter.ai/api/v1/chat/completions`. The server key is sent only in the Authorization header. Requests use strict structured output, `require_parameters=true` and `allow_fallbacks=false`.
4. **Validate the response.** `_response_json` accepts one complete, non-refused result with `finish_reason=stop` and parses its JSON text. Existing garment attribute, detail and target checks then run. Malformed or incomplete output becomes `AI_INVALID_RESPONSE`; rejected photos and unclear targets retain their specific `IMAGE_*` errors. The HTTP read is bounded to 256 KiB plus one byte so oversized responses can be rejected.
5. **Return the existing feature result.** Ordinary analysis creates an owner-linked garment draft; worn-photo detection returns independently selectable candidates through the existing photo-state response. The response's `model` field uses the configured vision model. User review and explicit saving remain separate from analysis.

#### Configuration and inference limits

| Setting / resource | Default | Purpose |
|---|---|---|
| `OPENROUTER_API_KEY` | Empty; required on the backend | Reuses the server's existing OpenRouter credential for vision analysis. These paths do not use `GEMINI_API_KEY`. |
| `OPENROUTER_VISION_MODEL` | `google/gemini-3.5-flash-lite` | Selects the vision model for ordinary analysis, selected worn-garment analysis and worn-photo candidate detection. |
| `OPENROUTER_IMAGE_MODEL` | `google/gemini-2.5-flash-image` | Selects the separate flat-lay generation model; changing the vision model does not change this setting. |
| `WARDROBE_ANALYSIS_CONCURRENCY` | 2, clamped to 1–4 | Sizes the process-local `ANALYSIS_SLOTS` semaphore shared by the vision-analysis routes. |
| CPU landmark inference | 1 request per process | Uses a separate `LANDMARK_SLOTS` semaphore, so an external analysis does not occupy the CPU inference slot. |

Semaphore acquisition is non-blocking: exhausted capacity returns `429 AI_BUSY` instead of adding a queue. Slots are released in `finally`. These are per-process limits, not a distributed quota across workers. Provider requests use a 30-second socket timeout, reject HTTP redirects, and make no automatic retry or fallback call. Android garment analysis uses 5-second connection and 45-second read timeouts.

#### Provider errors and Android guidance

Both HTTP errors and error objects embedded in an OpenRouter response use the same normalization. The table shows the resulting `AnalysisError` codes and HTTP statuses for direct analysis responses. Worn-photo detection instead records a provider failure as `status=failed` with the normalized `error` code in its photo-state response; capacity rejection still returns `429 AI_BUSY`.

| Failure | Normalized code / HTTP status | Android handling |
|---|---|---|
| Missing server key; provider 401 / 403 | `AI_NOT_CONFIGURED` / 503; `AI_AUTH_FAILED` / 503 | Ask for the server API key or configuration to be checked. |
| Provider 402 | `AI_CREDITS_REQUIRED` / 503 | Explain that analysis credit is exhausted and ask the user to contact the administrator for a top-up. |
| Provider 429; local capacity exhausted | `AI_RATE_LIMITED` / 429; `AI_BUSY` / 429 | Ask the user to try again later. |
| Provider 400 | `AI_REQUEST_INVALID` / 502 | Show analysis configuration or server-error guidance. |
| Provider 404; empty model setting | `AI_MODEL_UNAVAILABLE` / 503 | Ask for the server's analysis API configuration to be checked. |
| Socket timeout; provider 408 / 504 | `AI_TIMEOUT` / 504 | Explain that analysis timed out and offer another attempt. |
| Other provider failure | `AI_PROVIDER_ERROR` / 502 | Show a generic analysis-service failure message. |

Provider messages and credentials are not returned to the app. Android maps the normalized codes to Korean messages; the analysis adapter does not repeat the paid request.

#### Distinct garments in layered photos

`worn_detection.detect` accepts zero or one visible person and at most three garments after PR #82. It permits at most one top and one outerwear item. Bottom candidates are grouped as skirt, trousers or unknown: a visibly distinct skirt and trousers may coexist even though both have `category=bottom`; repeated or ambiguous bottom groups are rejected. Each accepted candidate receives its own UUID, bounds, attributes and details, allowing the existing prepare/save flow to keep them as separate garments.

For a photo with no person, the revised prompt requests unknown wearing observations and the server sets each candidate's `wearing` value to `None`, even if the model supplies wearer observations. This prevents an unworn garment from producing wearer-based fit, length or body estimates.

The provider's normalized `box_2d` order is `[ymin, xmin, ymax, xmax]`; the server validates the bounds and converts them to the `[xmin, ymin, xmax, ymax]` order used by Android. Candidate crops contain original pixels only. Validation warnings record a fixed stage name without photo data, provider output or keys.

---

## 4. Design Details (login and onboarding)

This section documents the implemented account integration, including session ownership, local caching, the import of a legacy device snapshot and onboarding state. It describes `origin/main` after PR #27, where an account is required. Body and garment analysis algorithms remain in §§2–3.

### 4.1 Authentication and profile API

Requests use JSON except garment-photo imports. Release builds keep cleartext traffic disabled; HTTP is enabled only in the debug manifest for local development. Protected routes require `Authorization: Bearer <token>`. Missing, expired, revoked or inactive-account credentials return `401`; another owner's detail ID returns `404`.

| Method and route | Input | Result |
|---|---|---|
| `POST /api/auth/register/` | `username`, `password`, `password_confirmation` | `201`: token, expiry and public user data; registration also logs in. |
| `POST /api/auth/login/` | `username`, `password` | `200`: token, expiry and public user data. |
| `POST /api/auth/logout/` | Current Bearer token | `204`: revoke only this token. |
| `GET /api/users/me/` | Current Bearer token | `200`: public user data. |
| `PATCH /api/users/me/` | Any subset of `body_profile`, `preferred_fits`, `preferred_styles`, `favorite_colors` | Update supplied profile fields and return public user data. Identity and password cannot be changed here. |

- IDs accept lowercase ASCII letters, digits and underscores, 4–20 characters. Password input is 8–64 characters; confirmation must match. Passwords are hashed with Django's password facilities and never included in public user responses.
- Authentication/profile JSON is limited to 8 KiB. Unknown fields, duplicate keys, non-finite numbers and invalid nested body fields are rejected.
- Profile lists contain distinct allowed values: up to five fits, six moods and eight colors. Empty confirmed fits become `["regular"]`; empty moods/colors are valid. Colors are normalized to uppercase `#RRGGBB`.
- `body_profile` is nullable and accepts `height_cm`, `weight_kg`, `gender`, `measurements`, `clothing`, and `reference`. Measurements use the existing 16 type codes, a positive finite cm value, optional confidence and a user-edited flag. Body photos are not stored in this field. The existing input screen accepts height 100–220 cm; profile API validation permits 100–230 cm.
- Error codes include `INVALID_CREDENTIALS`, `USERNAME_TAKEN`, `PASSWORD_MISMATCH`, `INVALID_PROFILE` and `BODY_TOO_LARGE`. Unknown IDs and wrong passwords share `INVALID_CREDENTIALS`.

### 4.2 Session lifecycle and request limits

1. Generate a cryptographically random 256-bit token on successful registration/login. Return its URL-safe text once; store only its SHA-256 hash, owner and expiration on the server.
2. Persist the app session in `noBackupFilesDir/auth-session.enc`, encrypted with an Android Keystore AES-256-GCM key. The session contains the token, expiry and cached public profile, not the password.
3. Bind account requests to an `AccountAccess` for that session. Validate the token on every protected server request and apply owner filters.
4. Restore the local session at app startup and check the profile on foreground entry. Local expiry or a protected `401` clears that session and returns the app to the login screen, since no screen can be shown without an account. Network/server failure alone keeps the session.
5. Logout revokes the current server token before clearing the local session. A failed logout remains retryable. Other issued tokens remain valid until their own logout or expiration.

Tokens expire 30 days after issuance; there is no sliding expiry or refresh-token endpoint. `AuthRateLimit` shares counters in the DB: five failed logins for an ID within five minutes block that ID for five minutes; registration/login requests share a 20-per-minute IP limit. A successful login clears that ID's failure counter. `429` responses provide `Retry-After` and `retry_after`.

The IP limit uses `REMOTE_ADDR` and does not trust client-supplied forwarded headers. Proxy address handling must be checked in the deployment environment so unrelated users do not share one proxy-address limit.

### 4.3 Key data structures

Only principal members are shown. The diagrams distinguish interfaces and classes; nullable/secondary members are omitted from the structural view.

#### Authentication and session ownership

![Authentication and session ownership](images/login-auth-uml.png)

<details><summary>Mermaid source</summary>

```mermaid
%%{init: {"theme":"base","themeVariables":{"darkMode":false,"background":"#ffffff","primaryColor":"#f6f8fa","primaryTextColor":"#1f2328","primaryBorderColor":"#57606a","lineColor":"#57606a","secondaryColor":"#f6f8fa","tertiaryColor":"#f6f8fa","textColor":"#1f2328","fontFamily":"Arial","fontSize":"16px","secondaryTextColor":"#1f2328","tertiaryTextColor":"#1f2328","secondaryBorderColor":"#57606a","tertiaryBorderColor":"#57606a","titleColor":"#1f2328","mainBkg":"#f6f8fa","nodeBorder":"#57606a","nodeTextColor":"#1f2328","classText":"#1f2328","clusterBkg":"#fafbfc","clusterBorder":"#d0d7de","edgeLabelBackground":"#ffffff","attributeBackgroundColorOdd":"#f6f8fa","attributeBackgroundColorEven":"#ffffff","relationColor":"#57606a","relationLabelColor":"#1f2328","relationLabelBackground":"#ffffff"}}}%%
classDiagram
  direction TB
  class AuthViewModel {
    +state: StateFlow~AuthUiState~
    +submit(username, password, confirmation)
    +refreshSession()
    +logout()
  }
  class AuthRepository {
    +status: StateFlow~AuthStatus~
    +restore()
    +authenticate(username, password, confirmation)
    +verify()
    +logout()
    +account() AccountAccess
  }
  class AccountAccess {
    +userId: String
    +json(method, path, data) JSONObject
    +list(path, key) JSONArray
    +patchProfile(data)
    +upload(path, metadata, image)
  }
  class AuthSessionStore {
    <<interface>>
    +read() String
    +write(value)
    +clear()
  }
  class KeystoreSessionStore {
    +read() String
    +write(value)
    +clear()
  }
  class AuthSession {
    +expiresAt: Instant
    +user: AccountUser
  }
  class AccountUser {
    +id: String
    +username: String
    +body: JSONObject
    +style: StyleProfile
  }
  AuthViewModel --> AuthRepository
  AuthRepository --> AuthSessionStore
  AuthSessionStore <|.. KeystoreSessionStore
  AuthRepository --> AuthSession
  AuthRepository ..> AccountAccess
  AccountAccess --> AuthSession : bound to login
  AccountAccess --> AuthRepository
  AuthSession --> AccountUser
```

</details>

#### Onboarding, local storage and imports

![Onboarding, local storage and imports](images/login-data-uml.png)

<details><summary>Mermaid source</summary>

```mermaid
%%{init: {"theme":"base","themeVariables":{"darkMode":false,"background":"#ffffff","primaryColor":"#f6f8fa","primaryTextColor":"#1f2328","primaryBorderColor":"#57606a","lineColor":"#57606a","secondaryColor":"#f6f8fa","tertiaryColor":"#f6f8fa","textColor":"#1f2328","fontFamily":"Arial","fontSize":"16px","secondaryTextColor":"#1f2328","tertiaryTextColor":"#1f2328","secondaryBorderColor":"#57606a","tertiaryBorderColor":"#57606a","titleColor":"#1f2328","mainBkg":"#f6f8fa","nodeBorder":"#57606a","nodeTextColor":"#1f2328","classText":"#1f2328","clusterBkg":"#fafbfc","clusterBorder":"#d0d7de","edgeLabelBackground":"#ffffff","attributeBackgroundColorOdd":"#f6f8fa","attributeBackgroundColorEven":"#ffffff","relationColor":"#57606a","relationLabelColor":"#1f2328","relationLabelBackground":"#ffffff"}}}%%
classDiagram
  direction TB
  class BodyProfileViewModel {
    +onboarding: StateFlow~OnboardingProgress~
    +moveOnboarding(step)
    +confirmOnboardingFits()
    +startOnboardingGarment(category, id)
    +skipSetup()
  }
  class BodyProfileStore {
    <<interface>>
    +load() BodyProfile
    +save(profile)
    +saveStyle(style)
    +saveOnboarding(progress)
  }
  class LocalBodyProfileStore
  class LocalUserStore {
    +style() StyleProfile
    +onboarding() OnboardingProgress
    +garments() List~JSONObject~
    +saveGarment(id, payload) JSONObject
    +recordImport(accountId, key, fingerprint, status)
  }
  class OnboardingProgress {
    +step: Int
    +completed: Boolean
    +draft: String
  }
  class GuestImportViewModel {
    +state: StateFlow~GuestImportState~
    +open()
    +confirm()
    +decide(replace)
    +retry()
  }
  class GuestImportRepository {
    +snapshot() GuestImportSnapshot
    +preview(snapshot) GuestImportPlan
    +importRecord(record, plan, replace) String
  }
  class AccountAccess
  BodyProfileViewModel --> BodyProfileStore
  BodyProfileStore <|.. LocalBodyProfileStore
  LocalBodyProfileStore --> LocalUserStore
  BodyProfileViewModel --> OnboardingProgress
  LocalUserStore ..> OnboardingProgress
  GuestImportViewModel --> GuestImportRepository
  GuestImportRepository --> LocalUserStore : legacy snapshot + receipts
  GuestImportRepository --> AccountAccess : authenticated imports
```

</details>

`StyleMateApp` creates a separate ViewModel store for each active identity and disposes the previous one on a switch. `BodyProfileStore` is an interface: its local implementation adapts `LocalUserStore`; its in-memory implementation is used in tests/previews. `OnboardingProgress(step, completed, draft)` is local state independent of `BodyProfile`.

### 4.4 Database changes and data contract

![4.4 Database changes and data contract](images/login-database.png)

<details><summary>Mermaid source</summary>

```mermaid
%%{init: {"theme":"base","themeVariables":{"darkMode":false,"background":"#ffffff","primaryColor":"#f6f8fa","primaryTextColor":"#1f2328","primaryBorderColor":"#57606a","lineColor":"#57606a","secondaryColor":"#f6f8fa","tertiaryColor":"#f6f8fa","textColor":"#1f2328","fontFamily":"Arial","fontSize":"16px","secondaryTextColor":"#1f2328","tertiaryTextColor":"#1f2328","secondaryBorderColor":"#57606a","tertiaryBorderColor":"#57606a","titleColor":"#1f2328","mainBkg":"#f6f8fa","nodeBorder":"#57606a","nodeTextColor":"#1f2328","classText":"#1f2328","clusterBkg":"#fafbfc","clusterBorder":"#d0d7de","edgeLabelBackground":"#ffffff","attributeBackgroundColorOdd":"#f6f8fa","attributeBackgroundColorEven":"#ffffff","relationColor":"#57606a","relationLabelColor":"#1f2328","relationLabelBackground":"#ffffff"}}}%%
erDiagram
  User ||--o{ Garment : ""
  User ||--o{ Outfit : ""
  Outfit ||--o{ OutfitItem : ""
  Garment ||--o{ OutfitItem : ""
  User ||--o{ AuthToken : ""
  User {
    UUID id PK
    string username UK
    string password
    JSON body_profile
    JSON preferred_fits
    JSON preferred_styles
    JSON favorite_colors
  }
  Garment {
    UUID id PK
    UUID user_id FK
    string image
    JSON attributes
    JSON dimensions
    JSON labels
    bool saved
  }
  Outfit {
    UUID id PK
    UUID user_id FK
    string source
    bool saved
  }
  OutfitItem {
    bigint id PK
    UUID outfit_id FK
    UUID garment_id FK
    string slot
    string note
  }
  AuthToken {
    string key_hash PK
    UUID user_id FK
    datetime expires_at
  }
  AuthRateLimit {
    string key PK
    int count
    datetime window_started
    datetime blocked_until
  }
```

</details>

#### User and authentication tables

| Table / field | Type | Purpose |
|---|---|---|
| `users_user.id` | UUID, PK | Internal account identity. |
| `username` | Char(20), unique | Exact app login ID. |
| `password` | Char(128) | Django-encoded password hash, not plaintext input. |
| `last_login` | DateTime, nullable | Most recent successful login. |
| `body_profile` | JSON, nullable | Existing body measurement structure without photos. |
| `preferred_fits` | JSON list | `oversized`, `wide`, `regular`, `tapered`, `slim`; default `["regular"]`. |
| `preferred_styles` | JSON list | `minimal`, `cityboy`, `casual`, `street`, `classic`, `sporty`; default `[]`. |
| `favorite_colors` | JSON list | At most eight distinct uppercase HEX colors; default `[]`. |
| `is_active` | Boolean | Whether the account may authenticate. |
| `created_at`, `updated_at` | DateTime | Account creation/update timestamps. |
| `users_authtoken` | `key_hash` Char(64) PK; `user_id` FK; `created_at`; indexed `expires_at` | Per-login server credential record. |
| `users_authratelimit` | `key` Char(64) PK; nonnegative `count`; `window_started`; nullable `blocked_until` | Hashed scope/identifier keys for shared request and failure counters. |

#### Existing wardrobe/outfit relations

- `wardrobe_garment.user_id` and `outfits_outfit.user_id` are required foreign keys to User. Garment attributes, measurements, labels and photo paths retain their existing structures.
- `outfits_outfititem` continues to connect an Outfit and a Garment with `slot` and `note`. Its `(outfit_id, slot)` unique constraint is retained. Current slots are top, bottom and optional outerwear; shoes remain registrable garments rather than outfit members.
- Neither User nor Outfit stores garment/outfit IDs as a replacement array. Small preference arrays stay in User JSON fields; relational ownership and membership use foreign keys.
- API code enforces ownership and one top/one bottom with optional outerwear. Foreign-key existence and unique outfit slots are DB constraints; cross-record category/ownership validation is application logic.
- Garments referenced by any stored outfit, including an unsaved recommendation, cannot change category. Ordinary saves and import replacements return `409 GARMENT_CATEGORY_IN_USE`; same-category edits remain allowed. Garment/category updates and outfit creation use the same user-row transaction lock. Recommendation results are rechecked before persistence in case a garment changed while calculating.
- Django deletion policies cascade account removal to its garments, outfits and tokens; there is no account-deletion UI/API in this feature.

**Migration:** add the User/token/limit tables, add garment/outfit owner foreign keys, remove legacy unowned garment/outfit rows, and make the foreign keys required. This intentionally approved one-time cleanup preserves owned records; it is not an ongoing deletion policy for new user data.

### 4.5 Local persistence and account caching

`LocalUserStore` saves private metadata under `filesDir/local-users/<account UUID>/data.json`. The file holds the cached body/style data, the onboarding progress and editor draft, the recommendation taste weights and the cached garment/outfit metadata of that one account. `LocalUserStore.forContext` requires an account UUID; the `guest` directory of the PR #26 build is reachable only through `legacyGuestForContext`, which only the import flow calls (§4.6). It is the sole remaining location of device-held garment photos, under `garments/<UUID>.jpg`, together with that snapshot's import receipts.

Writes use a temporary file, flush/sync and atomic replacement. Reading malformed data reports an error instead of resetting the file. The implementation uses the new store directly; it does not preserve an incompatible old database through a second storage layer.

The account cache is a cache, not a system of record: every save goes to the server, and account photos and saved outfits are read online. What the cache alone can still show offline is the profile, the wardrobe metadata of the last complete fetch and the garment-editor options. Body/garment analysis, recommendation and any save require the backend and a valid token.

Account garment and saved-outfit lists use `next` and `?after=<next>`. Each page contains at most 20 records and at most 128 KiB of serialized item data, leaving room under the Android 256 KiB response limit. The URL-safe cursor carries the account/list scope and the page boundary's timestamp/ID; queries always remain owner-filtered. The boundary does not move if the previous page's last record is edited or unsaved. This is not a transaction-wide snapshot of every record during concurrent edits.

The app treats the cursor as opaque, validates its length/character set and rejects repeated cursors. Only a complete successful wardrobe fetch replaces its cache. `OutfitRepository` now calls `/api/outfits/recommend/`. The taste weights stay on the device and are sent per request, as §5 describes.

### 4.6 Explicit import of the legacy device snapshot

These routes were added in PR #26 so that a guest's data could be moved into a new account. PR #27 kept them unchanged while removing guest use of the app, so they now serve one case: a device that ran a build older than PR #27 still holds a `local-users/guest/` snapshot, and the signed-in user can copy it into their account from 마이프로필. Nothing writes to that snapshot any more, and a device that never ran such a build has nothing to import.

| Method and route | Input | Result |
|---|---|---|
| `POST /api/users/me/import/preview/` | Profile candidates and snapshot garment/outfit UUIDs; up to 100 IDs of each kind per batch | Existing-record conflicts and current versions. |
| `PUT /api/users/me/import/profile/{body\|style}/` | `value`, `replace`, `expected` | Keep, confirm unchanged or import body/style. |
| `POST /api/users/me/import/garments/{snapshot UUID}/` | Multipart JSON `metadata` and `image` | Import a garment and normalized photo. |
| `PUT /api/users/me/import/outfits/{snapshot UUID}/` | `value`, `replace`, `expected` | Import an outfit after mapping its garments to the account. |

1. Snapshot the explicit candidates from the legacy store: confirmed body/style data, saved garments/photos and saved outfits. Neither login nor registration starts this operation.
2. Preview conflicts and versions in bounded batches. Keep account values by default; selected conflicts opt into replacement.
3. Map each snapshot garment/outfit UUID to a deterministic server UUID using UUIDv5 over the account UUID, record kind and source UUID. Equal names are not identity, and two accounts cannot share the imported row.
4. Import profile sections and garments before outfits. Validate that every outfit member resolves to a saved garment owned by this account with the correct category/slot.
5. Lock the user/target row in a transaction and compare the expected version. A changed account value returns `409 IMPORT_CHANGED` instead of overwriting the reviewed data. Repeating the same value after a lost response returns an unchanged result.
6. Record successful `imported`, `unchanged` or `kept` receipts and content fingerprints locally. Failures remain pending, source data is retained, and profile-refresh failure after a successful upload can be retried without uploading it again. A later manual import may revisit records previously kept.

Import JSON is bounded to 32 KiB per operation. Photos are JPEG/PNG/WebP, at most 5 MiB and 12 million pixels, and pass through the existing image-normalization path. Account-linked garments retain the category-change restriction above. Imports create no extra DB model and do not recompute recommendation results.

### 4.7 Onboarding orchestration and interaction decisions

| Step | State / action | Persistence and transition |
|---|---|---|
| 1 Welcome | Start, skip. Reached only with a session. | Start → 2; skip completes this account's setup. |
| 2 Fit | Multiple choices, including an empty draft. | Persist the draft independently; next/skip confirms regular only if empty, then → 3. |
| 3 Mood | Multiple mood choices. | Save style independently of body data; next/skip → 4. |
| 4 Body input | Existing photo/height/optional weight/gender input. | Save numbers, never body photos. Analyze → 5; skip → 6. |
| 5 Results | Existing result review and measurement edits. | Confirm saves the body profile and → 6 without completing onboarding. |
| 6 Wardrobe setup | Three equal-width counts with vertical dividers; top/bottom/optional outerwear actions. | Add/edit → 7; next/skip → 8. Suggested counts are not gates. |
| 7 Garment registration | Reuses the garment capture, photo-analysis and editor flow for the setup categories. | Persist editor draft; save/cancel/skip → 6. Restore analyzed local photos; retake if a temporary capture was removed. |
| 8 Completion | Summary of preferences, garment count and saved body-profile state; 홈으로 가기. | Mark this account's completion before entering the main app. |

Onboarding runs inside the signed-in account, and its progress and editor draft are stored under that account's directory, so a second account on the same device starts its own setup. The shared header has back, StyleMate and one upper-right skip action. There is no duplicate lower skip action. MY separates the overview from a combined fit/mood editor, body details and account settings. `ProfilePreferencesViewModel` owns the original values, draft selections, saving flag and error state. An explicit save uses the existing profile API; success refreshes the account profile and closes the editor, while failure retains the draft. Changed input requires a continue/discard choice on back navigation, and pending saves block duplicate saving and back navigation. The account ID and logout confirmation are in account settings. These screens use the shared presentation components described in §8.

PR #82 also resolves existing-account setup before repeating onboarding. `BodyProfileViewModel` checks saved progress and established profile data, while preserving a draft in progress. A new account's default regular fit alone does not establish completion. At the welcome step, `OnboardingRoute` checks the account wardrobe; existing garments complete setup, a pending lookup shows progress and a failed lookup offers retry. Later setup steps retain their drafts instead of being skipped because some information was saved.

The first recommendation uses the existing feature: missing body information shows its analysis-required guidance, and missing suitable top/bottom garments shows its registration guidance. Onboarding stores preferences in User after account save/import, but this change does not add new recommendation rules for those fields.

### 4.8 Failure handling and implementation boundaries

| Condition | Handling |
|---|---|
| Duplicate authentication/import submission | Busy state blocks duplicate actions. |
| Token expires or an old session responds late | Clear only the matching session; a newer identity is retained. |
| Offline login/account save/import | Show a retryable error; preserve session/input/source data as applicable. |
| Bad local snapshot | Report the read failure and retain the existing file. |
| Invalid garment UUID or foreign garment in outfit creation | Return `400 INVALID_OUTFIT`; do not create an outfit. |
| Category change would invalidate an outfit | Return `409 GARMENT_CATEGORY_IN_USE`; do not partially modify metadata/photo. |
| Import review becomes stale | Return `409 IMPORT_CHANGED`; require review again. |
| Account list page fails | Retain the prior cache rather than publishing a partial list. |

The feature uses the existing backend, MySQL connection configuration and photo-storage deployment. Its new deployment-specific checks are applying the added migrations and verifying proxy IP handling for the new authentication request limit. Local USB forwarding is a development connection method, not a production requirement. Social authentication, password recovery, continuous device/account synchronization and new outfit/chat algorithms are outside this change.

## 5. Design Details (outfit recommendation)

This section documents the recommendation feature as implemented in PR #25: the garment labels created
during registration, the outfit data model, the scoring pipeline, and the models behind it with the
measurements that led to choosing them. Test plans and test results are **not** in this page; they are in
the Testing Documentation page. The Korean working notes are in `docs/recommendation/README.md` and
`docs/recommendation/api.md`.

### 5.1 API

| Method and route | Input | Result |
|---|---|---|
| `POST /api/wardrobe/labels/` | Owner Bearer token; JSON ≤16 KiB: `attributes`, `dimensions`, optional `body`, optional AI `details`, optional `garment_type` | Suggested recommendation labels with the basis for each; nothing is stored. `null` for shoes |
| `PUT /api/wardrobe/items/{id}/` | The existing editor payload plus an optional `labels` object | Saves the labels the user confirmed (`confirmed: true`). Omitting the key keeps the stored labels; changing the category to shoes clears them |
| `POST /api/outfits/recommend/` | Owner Bearer token; JSON ≤64 KiB: `body` (optional since PR #72: missing, or only `preferred_fit` and `preferred_styles`, means no body profile, §5.12), `weather` or `temp` (required), optional `pref_fit`, `styles`, `preference`, `seen_keys`, `anchor_id`, `count` (1–5, default 3), `occasion` | `count` outfits built only from the owner's saved garments, each with a 0–100 score, its five score components, Korean reasons, the weather band and the request context. The outfits are stored with `source=recommended` |
| `POST /api/outfits/chat/` | Owner Bearer token; current `garment_ids`, `body` (optional, as above), `weather` or `temp`, user-tapped `locked_ids`, and at least one of `directions` or `text`; optional `history`, `preference`, `seen_keys`, `pref_fit`, `styles` | A revised outfit preview or a clarification, unlock confirmation, or unchanged response. The preview is not stored; see §5.7. A day and place in `text` switch the weather to that day's forecast there (§5.12) |
| `GET /api/outfits/` | Owner Bearer token; optional `after` cursor | The owner's saved outfits (코디북), most recently updated first, 20 per page with a `next` cursor |
| `POST /api/outfits/` | `{garment_ids, source: "user"｜"chat", name?, context?}`; chat saves include `context.chat_save_id` | Saves an outfit assembled in the app or in chat. Exactly one saved top and one saved bottom are required, outerwear is optional. Repeating a chat save with the same ID returns the existing outfit |
| `GET｜PUT /api/outfits/{id}/` | `PUT {saved?, name?}` | One outfit; `PUT` toggles 코디북 membership and renames it |
| `POST /api/outfits/{id}/feedback/` | `{feedback: "liked"｜"disliked"｜null, preference}` | The updated outfit and the recomputed taste document, which the app stores back on the device |
| `GET /api/weather/?lat=&lon=` | Optional coordinates (Seoul by default; the app sends the region picked on 홈) | Current Open-Meteo weather and its season band. Fresh for 10 minutes, then served for up to an hour while one background refresh runs (§5.12); `502 WEATHER_UNAVAILABLE` on failure |
| `POST /api/outfits/match-external/` | Owner Bearer token and a saved garment's `garment_id` | Matching attributes, headline, reason, Musinsa search URL and up to three matching owned garments |
| `POST /api/outfits/chat/feedback/` | Owner Bearer token; `garment_ids`, `feedback` (`liked`, `disliked` or null), and `preference` | Persisted chat feedback, the outfit record and updated taste weights |
| `POST /api/outfits/chat/feedback/state/` | Owner Bearer token and `garment_ids` | Returns the garment-combination key and its saved in-chat rating. An unrated combination returns feedback=null. |

Every route requires a valid Bearer token and is scoped to the owner; a foreign outfit id returns `404`.
Recommendation errors are returned as `{"error", "hint"}` with a Korean hint: `422 WARDROBE_TOO_SMALL`
(no top and bottom that fit the body), `422 ANCHOR_NOT_FOUND`, `422 ANCHOR_TOO_SMALL`, `422 NO_MATCH`,
`409 GARMENT_CATEGORY_CHANGED` (a garment's category changed while the outfits were being scored),
`400 INVALID_REQUEST`, `413 BODY_TOO_LARGE`, `415 JSON_REQUIRED`.

The matching API (PR #36) returns `400 INVALID_EXTERNAL_REQUEST`, `404 EXTERNAL_GARMENT_NOT_FOUND`
(not a saved garment of the signed-in account), `422 UNSUPPORTED_EXTERNAL_CATEGORY` (shoes and other
categories without a target slot) and a retryable `503 EXTERNAL_MODEL_UNAVAILABLE`. The chat-feedback
APIs (PR #37) return `400 INVALID_FEEDBACK` and `404 CHAT_FEEDBACK_NOT_FOUND`. Both also use
`413 BODY_TOO_LARGE` and `415 JSON_REQUIRED`.

### 5.2 Data model

![Recommendation data model (ER diagram)](images/recommendation-data-model.png)

<sub>Diagram source: [recommendation-data-model.svg](images/recommendation-data-model.svg)</sub>

| Design decision | Rationale |
|---|---|
| **`UniqueConstraint(fields=["outfit", "slot"], name="one_garment_per_slot")`** | An outfit is a set of garments with at most one per slot. The constraint makes "two tops in one outfit" impossible in the database rather than only in the API, and it matches the engine, which scores one candidate per slot per combination. |
| **`key` = the sorted garment ids (`w:<id>+w:<id>`)** | The same combination must be recognisable across requests so that 다른 코디 보기 can send `seen_keys` and get different outfits, and so duplicates are visible in the 코디북. |
| **Recommended outfits are stored, not only returned** | Feedback and saving address an outfit by id. `saved=false` rows are the recommendation history; only `saved=true` rows appear in the 코디북. |
| **`score`, `components`, `reasons` and `context` are stored with the outfit** | The explanation shown in the app ("이 코디를 고른 이유") and the weather/preferences the outfit was made for stay attached to it, so a saved outfit still explains itself later even though the weather has changed. |
| **Slots are the wardrobe category codes** | `outerwear`, `top`, `bottom` are the same codes the wardrobe uses, so no mapping table is needed between the two apps. The engine's internal Korean slots (아우터·상의·하의·원피스) are translated at the API boundary. |
| **Delete complete outfits containing a removed garment** | The owner-scoped garment DELETE endpoint removes each referencing outfit in the same transaction before deleting the garment; the foreign-key cascade removes dependent outfit items. An outfit must never show a garment the user no longer owns. Changing a saved garment's category is refused with `409 GARMENT_CATEGORY_IN_USE` while it is part of an outfit, because the slot would no longer match. |

**Why shoes are not outfit members.** `shoes` is a wardrobe category and can be registered and browsed,
but `OutfitItem.Slot` has no shoe slot and the engine's slots stop at outerwear/top/bottom. The
compatibility statistics and the masked model are both trained on AI Hub K-Fashion, whose outfit labels
contain no footwear, so any shoe pairing would be a guess with no data behind it and no way to evaluate
it. Shoes are also excluded from the measurement pipeline (no garment dimensions). The TA's 10/07
advice was to keep the search space small (one top, one bottom, outerwear optional), which this follows.
A one-piece slot (원피스) exists in the engine and in the K-Fashion vocabulary but has no wardrobe
category yet, so in `mode="wardrobe"` it never produces an outfit.

PR #37 adds two feedback-related tables:

| Model | Fields and relationship | Purpose |
|---|---|---|
| FeedbackTaste | One-to-one User relation; baseline JSON | Stores the account's taste document before its first recorded feedback event. |
| FeedbackRecord | User, channel, key, feedback, garments JSON and rated_at | Stores one current chat rating per account and garment combination, plus home/Codi Book taste-learning events. |

FeedbackRecord has a unique constraint on (user, channel, key). For channel=chat, key is the sorted garment-combination key. For channel=outfit, each learning event has its own key. The garments field preserves the attribute snapshot used for taste calculation.

### 5.3 Garment labels from measurements and the body profile

K-Fashion garments come with expert labels; the user's own garments do not. `recommendation/labeling.py`
derives the labels the recommender needs by comparing the AR-measured garment dimensions (flat half
widths in cm) with the user's body measurements, and takes the purely visual attributes from the Gemini
analysis that the wardrobe already performs. For tops and outerwear the measurement photo is the back of
the garment, so PR #25 added a **front photo** whose only purpose is this analysis (neckline, pattern,
visible details) and the wardrobe thumbnail.

| Label | Computed from | Bands |
|---|---|---|
| `fit` (top, outerwear) | chest ease = garment half chest × 2 − body chest | 0–6 타이트, 6–12 노멀, 12–20 루즈, 20+ 오버사이즈 (outerwear: each bound +6 cm) |
| `fit` (trousers) | hem ÷ thigh width, hip ease | > 1.0 벨보텀; ≥ 0.85 or ease ≥ 12 와이드; < 0.6 and ease < 6 스키니; otherwise 노멀 |
| `fit` (skirt) | hip ease | < 2 스키니, > 12 루즈, otherwise 노멀 |
| `too_small` | ease < 0, or waist half × 2 < body waist − 2 | The garment is excluded from recommendations and the reason is shown |
| `length` | top total ÷ torso length; outerwear total ÷ height; trousers inseam ÷ inner leg; skirt total ÷ outer leg | top < 1.15 크롭, > 1.7 롱; outerwear 0.30 / 0.42 / 0.52 / 0.62; trousers 0.25 / 0.55 / 0.85 / 1.05; skirt 0.42 / 0.55 / 0.8 |
| `sleeve` | sleeve length ÷ arm length | 0.08 / 0.2 / 0.5 / 0.85 → 민소매 · 캡 · 반팔 · 7부 · 긴팔 |
| `drop_shoulder` | garment shoulder width > body shoulder + 4 cm | — |
| `season` | warmth score of category, material, sleeve and length (`masked.season_token`) | 여름 · 간절기 · 겨울 |
| `kf_colors`, `kf_category` | the first two registered `#RRGGBB` colours mapped to the nearest of the 21 K-Fashion colour names by CIELab distance; subcategory mapped to a K-Fashion category | — |
| `prints`, `neckline`, `collar`, `design_details`, `materials` | the `details` object of the existing Gemini call (no extra request); only K-Fashion values are accepted | ≤2 prints, ≤3 details, ≤2 materials |

| Design decision | Rationale |
|---|---|
| **The user confirms the labels before the garment is saved** | Three estimates feed each label: AR measurements, a photo-estimated body profile and an AI description. Every label is shown with its basis ("가슴 여유 20 cm · 가슴둘레 84 cm 기준") so a wrong number is visible and correctable; a user edit always wins. `confirmed: true` records that the stored labels were reviewed. |
| **Labels are stored on the garment, not recomputed per request** | They depend on the body profile at registration time and on the user's corrections, and recomputing them for every recommendation would also mean re-deriving them from numbers the user had already fixed. A garment saved before labels existed is labelled on the fly during recommendation and that result is deliberately **not** stored, because the user has not reviewed it. |
| **One place to choose the fit** | The old wardrobe fit fields (`attributes.fit_type`, `leg_shape`) are hidden and cleared on save; the label section is the only fit control, so the garment cannot carry two conflicting fits. |
| **The flow degrades instead of blocking** | Without a body profile the fit, length and "too small" labels stay empty and the user picks the fit, with the previously chosen wardrobe fit and the capture type (반팔/긴팔) as defaults. Saving is blocked while labels are being computed; if the computation fails the user can retry or confirm manual values (수동 입력 완료). |
| **Missing body measurements fall back to height ratios** | Torso 0.26, arm 0.34 and outer leg 0.6 of height, so one missing measurement does not void every length label. |

### 5.4 Recommendation pipeline (algorithm)

`recommendation/search.py` with `mode="wardrobe"` is the path the app uses: it builds outfits only from
the user's own garments. The request may pin one owned garment with `anchor_id`, and every outfit then
contains it (`422 ANCHOR_TOO_SMALL` / `ANCHOR_NOT_FOUND` when it cannot); the home screen does not expose
this yet. The other modes (`new`, `anchor`) pick K-Fashion catalog garments and are used only by the
local demo pages.

1. **Per-garment filters.** Garments that are too small for the body, marked "다시 보지 않기", or wrong for
   today's weather band are dropped. If a required slot would end up empty, the weather filter is relaxed
   with a 0.25 penalty and a note explains it. Unlike catalog garments, the user's own garments are never
   dropped for gender or for the opposite preferred fit — they only score lower.
2. **Per-garment scores.** `body` = 0.6 × preferred-fit match + 0.4 × body-shape silhouette rules
   (`fit.py`, table-driven rules with sources in `rules/body_shapes.json`); `taste` = 0.65 × learned
   attribute weights + 0.35 × profile style match (a garment whose K-Fashion styles match a profile chip
   scores 1.0 against 0.3 for one that does not). The top 36 candidates per slot plus 8 random others
   (exploration) go forward. A wardrobe with no more than 36 garments in a slot has no exploration pool, so
   this step alone does not vary the result for small wardrobes; step 5 adds the variation (PR #58).
3. **Combination scoring.** For each outfit template of the weather band (top+bottom, outer+top+bottom, …)
   all remaining combinations are scored as NumPy arrays:
   `total = 0.30 compat + 0.25 body/fit + 0.15 colour + 0.15 season + 0.15 taste`, minus penalties.
   `compat` is the mean of the PMI pair score and the masked model's pair score, each converted into
   "the share of real K-Fashion outfits this pair beats" so that two different scales can be averaged
   (§5.5). `season` is a Gaussian on the distance between the outfit's total warmth and the band's target.
4. **Colour harmony.** Each template keeps its best 150 combinations, and the best 450 of those overall
   are re-scored with the colour rules in `color.py`: neutrals (including denim blue) go with anything, at most one or two accents, accents
   should be analogous in hue or muted, tone-on-tone reads as intentional — checked against the
   colour-pair PMI learned from K-Fashion. Rain and snow penalise materials such as suede and linen.
5. **Diversity.** Outfits already shown (`seen_keys`) lose 0.5, and MMR (λ = 0.5) picks the final three so
   that they differ from each other; similarity counts shared garments fully and the same kind or colour
   of garment partly. Each request draws a new random seed, and MMR orders the candidates by
   `rank = total + U(0, 0.05)` instead of `total` (`Request.jitter`, `PICK_JITTER = 0.05` in
   `apps/outfits/views.py`, PR #58). Near-tied outfits therefore come out in a different order on each
   refresh, while `total` and the reasons shown to the user stay unchanged. In 40 simulated requests on the
   45-item HE wardrobe the first outfit took 9 different values, and the mean score of the picked outfits
   fell by about 0.18 points out of 100. A jitter of 0 keeps results deterministic (used in the tests).
6. **Explanation.** `explain.py` turns the winning components into Korean lines ("이 코디를 고른 이유") and
   each item gets a note describing how it fits this body. Wording about the body is styling-only by
   policy: no weight or health judgements.

With a six-garment wardrobe one request takes about 10 ms of engine time on a laptop CPU
(onnxruntime, models loaded once per process via `lru_cache`). End-to-end latency on the course server
has not been benchmarked.

**The 어울림 점수 shown on 홈.** Outfits are ranked by the combination score of step 3, the raw total

raw = clip₀,₁(0.30 C + 0.25 B + 0.15 H + 0.15 S + 0.15 T − P)

and each outfit card shows it as a calibrated score, 어울림 점수 = round(f(raw)), drawn as 0.5–5 stars in half steps (stars = round(score / 10) / 2, at least 0.5). f is described below the table.

| Symbol | Component | How it is computed |
|---|---|---|
| C | Compatibility | Mean of the K-Fashion PMI score and the masked transformer score (§5.5) |
| B | Body and fit | Per garment 0.6 × preferred-fit match + 0.4 × body-shape rules, averaged over the outfit |
| H | Colour harmony | 0.65 × colour rules + 0.35 × colour-pair PMI (step 4) |
| S | Season | Distance between the outfit's total warmth and the warmth the current temperature needs |
| T | Taste | Per garment 0.65 × feedback-based taste + 0.35 × preferred-style match, averaged over the outfit |
| P | Penalties | Outfits already shown, garments included only by relaxing the weather band, materials unsuitable for rain or snow, and similar |

**Finding: H and T hardly vary.** In the HE wardrobe, C and S spread widely across outfits, but H stays at about 70–75 and T at about 50–67.5. Because these two components barely change, they add almost the same amount to every outfit, so they do little to rank outfits and make the scores of different outfits look alike.

**Why the raw total looked low.** C is a percentile against real K-Fashion outfits, so an ordinary real outfit already scores only 0.5 on it, and the card showed round(100 × raw). In the 11/04 HE the shown scores bunched at 64–68, and two cards next to each other often differed by one point or not at all.

**Shown-score calibration (Iteration 4, PR #72).** f is a piecewise-linear map through quantile knots of a reference distribution, not an offset or a stretch around the mean:

| Percentile of the reference raw totals | Raw total | 어울림 점수 | Stars |
|---|---|---|---|
| — (lower end) | 0.000 | 0 | 0.5 |
| 5th | 0.474 | 70 | 3.5 |
| 25th | 0.559 | 85 | 4.5 |
| 50th | 0.624 | 90 | 4.5 |
| 75th | 0.683 | 95 | 5.0 |
| 95th | 0.759 | 98 | 5.0 |
| — (upper end) | 1.000 | 100 | 5.0 |

- **Reference distribution:** the raw totals of 3,000 outfits that `recommend` returned for 600 random wardrobes of saved garments, across 4 bodies, 6 temperatures (0–29 °C) and 4 style choices. Two runs with different seeds agreed within 0.01 at every knot, while their minimums differed by 0.07.
- **Robust to outliers:** the knots are percentiles, so a few extreme outfits do not move the scale. Outfits outside the 5th–95th range are still mapped, linearly to the fixed ends 0 and 100.
- **Ranking unchanged:** f is strictly increasing, so it changes only the number on the card, never which outfits are picked or their order.
- **Flat taste left out of the shown score:** with no feedback and no style choices, T is 0.5 for every outfit and carries no information. The shown score then uses the other four weights renormalised (C 0.35, B 0.29, H 0.18, S 0.18). Ranking is unaffected, because a constant T adds the same amount to every outfit.
- **Effect:** a typical recommended outfit reads 4.5 stars, the top quarter 5, and only the weakest tenth (wrong for the weather, clashing colours) 3.5 or less. For the test account without style choices, 58 of 60 home outfits read 4.5 or 5 stars (scores 82–98, median 88; 65–73 before the calibration).
- The response keeps the uncalibrated value as `raw_total` for evaluation. Tests: `tests/recommendation/test_display_score.py` (monotone, fixed ends, flat taste left out).

**Not adopted: the g(x) transform for H and T.** Iteration 3 proposed spreading H and T with g(x) = 100 · x² / (x² + (100 − x)²) around the request median. The HE feedback was about the score looking low and alike on the card, which the calibration above addresses without changing the ranking. Changing H and T would change which outfits are picked, which needs the recommendation evaluation again, so it stays open. The finding that H and T barely vary still holds.

### 5.5 Models and why these models

The TA asked on 2026-10-07 that the models we use and the reasoning behind them be recorded here.

**The alternative we started from.** The team compared a *slot-based* baseline — group garments into
slots, let the user lock items, fill the empty slots and score the combination with hand-written rules —
against a *data-driven* approach that learns what goes together from real outfits. The baseline is
simple and predictable, but every "what matches what" judgement would be our own opinion, it has no
answer for garments the rules do not mention, and it cannot be measured against anything. We kept its
structure (slots, templates, locking, hand-written fit/colour/weather rules, which are explainable and
cheap) and replaced only the compatibility judgement with two models learned from data, so that part can
be evaluated numerically and improved.

**Data.** AI Hub K-Fashion: about 1.2 million photos with expert labels (category, fit, style); each
photo is one outfit styled by a shopping mall. Mostly women's wear, and it carries no numeric garment
dimensions, only fit classes such as 루즈 — which is why the user's own garments need the labelling step
in §5.3. After de-duplication (product file name without the cut number, plus the per-slot category,
colour and fit) about 352,000 training and 95,000 validation outfits remain. A rule-based season token is
added per garment from category, material, sleeve and length. The dataset contains no footwear, hence
§5.2.

| Model | What it is | Why |
|---|---|---|
| **PMI compatibility statistics** (`compat.py`, `models/stats.json`, 277 KB) | For every slot pair and attribute pair, a shrunk pointwise mutual information from co-occurrence across the training outfits, plus a logistic regression over the averaged pair features, trained on real outfits versus outfits with one garment swapped. This applies the Style2Vec idea to attributes instead of photos. | Transparent, tiny, no inference cost, and it covers rare combinations gracefully. "Same value" pairs are capped (`SETUP_CAP = 0.3`) because malls sell matching sets, which would otherwise make set-ups crowd out every styled combination. |
| **Masked attribute transformer** (`masked.py`, `models/masked_model.onnx`, 1.8 MB) | A garment is a set of `[slot, key, value]` tokens; an outfit is the union of its garments' tokens plus one `[스타일, value]` token. Each token is a 128-d vector (slot + key + value embeddings), and a 2-layer, 4-head Transformer encoder **without positional encodings** (an outfit is a set, not a sequence) predicts masked values among the values of that token's key. Vocabulary: 5 slots, 13 attribute keys, 221 values; fixed input length 64. Training masks 15 % of value tokens in half the multi-garment outfits and one whole slot in the other half — the second case is exactly "fill the empty slot". | It models a garment's attributes jointly and in context, which the pairwise statistics cannot do, and the whole-slot masking objective is the recommendation task itself. Serving it as ONNX on CPU keeps it free per request. |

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

`models/` contains aggregated statistics, weights and vocabulary only; no K-Fashion image or label data
is in the repository or the deployed image, which AI Hub's terms require. Recommendation requests carry
body numbers but no photos.

### 5.6 Implementation decisions

| Decision | Implementation |
|---|---|
| **Models are loaded once per process** | `lru_cache` around `Catalog.load_models()`; the ONNX session and the PMI tables are shared by all requests in the worker. |
| **The wardrobe is read twice per recommendation** | Scoring runs outside the transaction for latency, then the owner row is locked and the garments are re-read. If a garment's category changed in between, the request fails with `409 GARMENT_CATEGORY_CHANGED` instead of storing an outfit whose slots no longer match. |
| **Request limits are explicit** | 64 KiB body, `count` ≤ 5, ≤ 100 `seen_keys`, ≤ 1,000 taste weights, each clipped to the allowed range, so a device-held taste document cannot grow without bound or skew scores. |
| **Unknown vocabulary is tolerated** | Values outside the model vocabulary are logged and ignored rather than raising; whitespace (including NBSP) is normalised before lookup. |
| **Weather is a separate endpoint** | `GET /api/weather/` is cached on the server (fresh for 10 minutes, stale for up to an hour, §5.12) and its result is passed back into the recommendation request, so a weather outage degrades to a plain temperature instead of blocking recommendations. |
| **Feedback history supports reproducible taste recalculation** | The backend stores a per-account baseline and feedback attribute snapshots. Chat rating changes replace the corresponding contribution, and cancellation removes it before replaying the remaining records with the existing taste algorithm. The updated taste document is returned to the app and persisted in TasteStore. |

Shoe recommendation and occasion-aware scoring (`occasion` is recorded only) are
outside this recommendation iteration. Conversational editing is described separately in §5.7.

### 5.7 Conversational outfit editing

The home screen opens chat with its current outfit. The Android `ChatViewModel` keeps one session per
home outfit while the app process is alive: the current preview, conversation turns, user-tapped locks,
earlier outfit snapshots for undo, and save state. Navigation away and screen rotation keep that session;
process termination does not restore it. The preview request keeps the revised outfit in app memory. Explicit saving or submitting satisfaction feedback creates or reuses a persistent outfit row.

| Step | Design |
|---|---|
| Request | `ChatRepository` sends the current garment IDs, body profile, weather, directions, optional text, current locks and at most six user/assistant history messages to `POST /api/outfits/chat/`. The history selection preserves unresolved clarification context. Only saved garments owned by the signed-in account can participate. |
| Interpret | Grouped conditions become constraints without a language-model call. Free text is converted to a bounded JSON intent by Gemini or OpenRouter, selected on the server. The schema covers changed and kept slots, styling directions, colours, named wardrobe garments, outerwear removal, undo and clarification. The prompt resolves short clarification answers against the unresolved request and supplied wardrobe, including saved sleeve labels. The model does not choose the final outfit. |
| Enforce constraints | The server validates the intent and applies `locked_ids` from the UI as fixed garments. A keep request in text applies to this edit only; neither the model nor the response can add a persistent lock. A request to change a locked slot returns `status=unlock` and the affected IDs. The app removes those locks and retries only after the user confirms. An explicit slot change also keeps unrequested slots for that edit. |
| Choose and preview | The existing recommendation engine searches the owner's eligible wardrobe with the fixed garments and requested directions. The response has `status`, `message`, `outfit`, `changed_ids`, `locked_ids`, `unlock_ids`, `notes`, and `parsed_by`. An `updated` outfit has `source=chat`, `saved=false`, and `score=null`; it becomes the basis of the next turn without creating a database row. |
| Save | The user explicitly saves a preview through `POST /api/outfits/` with `source=chat` and a client-generated `context.chat_save_id`. Reusing that ID after a lost response returns the existing saved outfit instead of creating a duplicate. |

The new `ChatViewModel.conversationHistory` normally selects the last three completed turns. If more than three consecutive turns remain in `clarify`, it retains the first unresolved turn and the last two clarification turns, still within six messages. The revised intent prompt combines short answers such as “anything” with the unresolved request; a new edit after completion does not inherit that request's keep/change constraints.

For an explicit outerwear addition, `chat.process` computes the requested slots missing from the current outfit, keeps unrequested current garments fixed, and passes the added slot through `Request.required_slots`. The search filters templates to include the required slots and uses a complete top/bottom/outerwear template when the weather templates omit one. If no eligible outerwear exists, it returns `unchanged` without unlocking or replacing the current garments. Existing scoring weights and taste calculations are retained.

`clarify` asks a short question and `unchanged` explains why the wardrobe cannot satisfy the request;
both leave the current outfit intact. `undo` restores a prior snapshot in the app. Invalid requests,
missing current garments, a busy server, model failure, and network failure leave the current outfit
and locks available for correction or retry. A model failure returns `503 CHAT_MODEL_UNAVAILABLE`;
there is no silent fallback interpretation of free text. The full request and response contract is in
`docs/recommendation/api.md`.

### 5.8 In-chat satisfaction feedback

| Component | Responsibility |
|---|---|
| ChatScreen | Displays recommendation reasons and feedback controls. Loads the persisted chat rating before enabling the controls and provides retry after lookup failure. |
| ChatViewModel | Tracks loaded/loading ratings, pending submissions and messages per outfit key. Prevents duplicate requests and preserves state on submission failure. |
| ChatRepository | Sends ratings to `POST /api/outfits/chat/feedback/` and retrieves saved ratings through `POST /api/outfits/chat/feedback/state/`. |
| chat_feedback_view | Validates ownership and outfit composition, creates or reuses the chat outfit, and updates the account's combination-specific chat rating. |
| FeedbackTaste / FeedbackRecord | Persist the baseline taste and feedback attribute snapshots used for recalculation. |
| chat_satisfaction command | Aggregates scoped in-chat ratings and applies the minimum-sample and satisfaction thresholds. |

The combination key is built from sorted garment IDs. Saving a rated chat outfit reuses the existing outfit row and preserves save-retry tokens.

Chat ratings use channel=chat and are unique per account and garment combination. Changing a rating replaces its contribution. Cancelling stores null and recalculates taste from the baseline and remaining feedback records. Repeating the same rating preserves its timestamp and does not add another learning event.

The satisfaction metric uses current, non-null channel=chat records within the specified period and participant allowlist. Home and Codi Book ratings are excluded.

Satisfaction = liked / (liked + disliked).

At least 20 valid ratings are required. A rate of 50% or higher produces PASS; a lower rate produces FAIL. Fewer than 20 ratings produce INCOMPLETE.

### 5.9 Matching-item recommendation and shopping search

| Stage | Implementation |
|---|---|
| Entry | A wardrobe card opens read-only garment details. 어울리는 옷 찾기 opens a separate matching-result screen; editing is a separate action (PR #82). |
| Input | POST /api/outfits/match-external/ receives the selected saved garment ID and verifies the signed-in owner. |
| Conversion | Existing wardrobe-to-model conversion maps stored garment attributes and labels to the trained vocabulary. |
| Target | Top → bottom; bottom or outerwear → top. |
| Context | A supported account style preference is used; the garment style provides the fallback. |
| Prediction | The existing masked transformer predicts category, colour, fit and optional pattern. Category and fit candidates are restricted to the target slot. |
| Explanation | The response contains the predicted attributes, a headline and colour/fit probabilities normalized among allowed candidates. |
| Owned matches | Saved garments in the target slot are ranked by mean log-probability across category, colour and fit; up to three are returned. |
| Search URL | Colour, fit, optional pattern and category form the URL-encoded Musinsa search keyword. Plain patterns are omitted from the keyword. |
| Navigation | Matching owned garments are shown before the optional shopping-search section. Selecting one opens its garment details. The existing validated external search link is exposed through the separate shopping action. |
| State handling | Loading, success, error, retry and back navigation are managed explicitly. Leaving or replacing a request cancels it and protects against late responses. |

The response probabilities describe the model's distribution over allowed attribute candidates; the current matching screen shows the recommended attributes and owned matches without displaying percentage values.

Owned-item ranking averages category, colour and fit scores across all three attributes. A missing, unknown or unscorable value receives the lowest valid model score for that attribute minus 1. Items with no usable attributes are excluded.

Model loading and prediction errors are handled separately. Expected file, JSON and ONNX loading failures and ExternalModelUnavailable return a retryable 503. Recognised ONNX inference failures are converted to ExternalModelUnavailable. Unexpected programming errors propagate to the standard server error handler.

### 5.10 Evaluation and test tooling

| Tool | Responsibility |
|---|---|
| backend/eval/chat/cases.json | Stores 34 fixed chat-intent cases and a shared 14-item wardrobe. |
| backend/eval/chat/RUBRIC.md | Defines automatic scoring, critical errors, error classification and pass criteria. |
| backend/scripts/eval_chat.py | Calls the actual intent model, evaluates outputs and saves per-case results and the overall verdict. |
| RoutedServer / MockWebServer | Supplies controlled HTTP responses and records requests for Android JVM tests. |
| kotlinx-coroutines-test | Controls coroutine execution for ViewModel state-transition tests. |

Evaluation measurements and coverage results are recorded in Testing Documentation.

The service and evaluation runner share chat_intent.model_config() for provider and model selection. Production serving uses OpenRouter, while internal testing uses the Gemini API directly. OPENROUTER_CHAT_MODEL selects the production model.

The runner records the resolved provider, model and temperature. --show-config displays configuration metadata without calling a model or exposing API keys. --expected-provider and --expected-model stop evaluation before model calls when the configuration differs from the expected deployment settings.

ChatModelError carries explicit kind and code fields. Format errors count as failed cases; infrastructure errors are retried and produce INCOMPLETE if unresolved.

---

### 5.11 Wardrobe gap analysis

| Stage | Implementation |
|---|---|
| Entry | The 옷장 분석 action shares the bottom action row with 등록하기 and opens the existing analysis popup (PR #82). The analysis algorithm and API are retained. |
| Input | GET /api/outfits/wardrobe-gaps/ reads the signed-in user's saved garments. |
| Size check | At least one top, one bottom and four tops, bottoms and outerwear in total. Otherwise `too_few` is returned without loading the model. |
| Votes | Each top, bottom and outerwear uses the matching prediction of §5.9 (top → bottom; bottom or outerwear → top) and votes for its three most likely category–colour pairs. |
| Filter | Pairs with fewer than two votes, and pairs whose category and colour match an owned garment, are dropped. For a male body profile, women-only categories and colours (skirt, blouse, pink and others) are also dropped, with the same rule as the home recommendation (`vocab.is_unisex`). |
| Ranking | Up to three pairs, by vote count and then by mean probability. The fit is the first saved preferred fit that applies to the slot (top: oversized, regular, slim; bottom: wide, regular, slim), otherwise the one the voting garments prefer most. |
| Response | Title, vote count, reason, the voting garments with photos, and the Musinsa search URL built as in §5.9. `garment_count` is the number of analysed tops, bottoms and outerwear. `enough` when no pair is left. |
| Failure | Model loading and prediction errors return a retryable 503. |

The vote count and the garments shown to the user are the actual voters. Dresses and shoes are not analysed.

### 5.12 Context and robustness (Iteration 4)

PR #74 lets chat recommend for a day and a place, and PR #72 adds the phone calendar, the home weather
region, recommendations without a body profile, clearer error messages and lower latency.

**Days and places in chat (PR #74).** `recommendation/trip.py` reads the day, the place and the occasion
from the request text with fixed rules, so a named day never depends on the language model and the model
call is unchanged.

| Part | Design |
|---|---|
| Day | Absolute dates ("11월 15일", "11/15"; a past date means next year), "N일 뒤", weekdays ("토요일", "다음 주 월요일"), weekends and relative words (오늘, 내일, 모레, …), in Korea time. |
| Place | 50 cities and common destinations with coordinates (서울, 부산, 제주, 강릉, 경주, …). An unknown place keeps the current weather. |
| Forecast | `weather.daily()` asks Open-Meteo for that day only (minimum and maximum temperature and apparent temperature, the day's maximum chance of rain, the weather code), cached for 30 minutes. The middle of the day's apparent range selects the season band; rain counts from a 60 % chance. |
| Notes | The answer states the forecast ("내일 부산 최저 9° · 최고 18° · 맑음 날씨에 맞춰 골랐어요") and adds "겉옷을 챙기세요" when the range is 10 °C or more. A day beyond the 16-day horizon, or a failed forecast, keeps the current weather and says so. |
| Occasion | A named occasion (출근, 데이트, 운동, 여행, 모임) becomes a styling direction unless the request asks for the opposite, and it is stored in the outfit context with the day and place. |

**Phone calendar (PR #72; controls reorganized in PR #82).** MY exposes the 캘린더 연동 switch directly, per account on the device
(`CalendarConnection`, kept in `LocalUserStore`). Turning it on asks for `READ_CALENDAR`; when the
permission was denied, the card links to the app settings. `DeviceCalendar` reads today's events through
`CalendarContract`, and `EventOccasion` keeps only events whose title names an occasion (for example
"팀 회의" → 출근; "택배 받기" is dropped). 홈 shows the next one ("오늘 17:33 팀 회의 · 본사 3층"); only
the occasion word goes with the recommendation request and into the outfit context. Home scoring does
not use the occasion yet.

**Home weather region (PR #72).** The region in the weather line opens a list of 15 cities
(`HomeRegion`, city-hall coordinates). The choice is kept per account on the device, and only its
coordinates go to `GET /api/weather/`. Changing it clears the old weather before loading the new one, so
another city's temperature never shows under the new name; chat reuses the same weather.

**Recommending without a body profile (PR #72).** When body analysis was skipped, the app sends only
the preferred fit and styles as `body`. The server turns a missing body, or one without height and
measurements, into an `UnknownBody`:
- No garment is filtered out as too small, and no silhouette rule fires.
- Garment labels are not derived from its placeholder height.
- The body/fit component rests on the preferred fit alone.
- Like flat taste, the body component is left out of the shown 어울림 score (§5.4), so skipping the analysis does not read as a worse outfit.
- 홈 shows one row that starts the body analysis.

**Error messages (PR #72).** `ErrorMessages` in the app maps a failed outfit or chat call to what
happened and what to do next:

| Case | Shown |
|---|---|
| No connection | Check Wi-Fi or mobile data and try again |
| Slow response (chat timeout) | The server is slow, requests may have piled up; try again in about 30 s |
| `429` or busy | The server is busy; try again in about 30 s |
| `503` or `*_UNAVAILABLE` | The feature is not ready, the server may be restarting; try again in about a minute |
| Other `5xx` | A server problem; the wardrobe and saved outfits are safe; try again shortly |
| Unreadable response | Update the app and try again |

A 4xx with its own wording keeps it. A failed refresh while outfits are on screen shows the reason in a
snackbar (long messages stay longer) instead of nothing.

**Latency (PR #72).**
- *Weather cache.* Open-Meteo took about 1.4 s per call (mostly the TLS handshake), and 홈 waited for it on every load. `weather.cached_current()` keeps each reading fresh for 10 minutes. It then serves the reading for up to an hour while one background thread refreshes it. Measured locally: 1.4 s for the first call, then about 20 ms.
- *More gunicorn threads.* Gunicorn ran 1 worker with 2 threads, so one garment analysis (tens of seconds on the vision model) and one chat call left every other user waiting. This matches the HE report of an unresponsive server. It now has 8 threads. Heavy work keeps its own locks and semaphores, so the extra threads only make room for light requests (images, lists, weather).
- *Load test.* The load test in Testing Documentation §2.3 was measured before this change.

## 6. Design Patterns

| Pattern | Where | Why we use it |
|---|---|---|
| **Strategy** | Backend: `body_analysis/pose.py` defines the `PoseEstimator` protocol; `MediaPipePoseEstimator` is the real one and the tests use `FakeEstimator` and `FakeDetector`. Android: the `BodyAnalyzer` interface with `RemoteBodyAnalyzer` (calls the server) and `FakeBodyAnalyzer` | The pipeline and the screens depend only on the interface, so the pose model or the server can be replaced, and unit tests run without MediaPipe or a network |
| **Repository** | Android `data/`: `AuthRepository`, `OutfitRepository`, `ChatRepository`, `WardrobeRepository`, `FittingRepository`, `GuestImportRepository` | ViewModels ask for data without knowing whether it comes from the server or the per-account cache; HTTP, tokens and error codes stay in one layer |
| **MVVM with observable state** | Every screen has a ViewModel (`HomeViewModel`, `ChatViewModel`, `WardrobeViewModel`, …) that exposes a `StateFlow`; Compose screens collect it and send user actions back | Screen state survives recomposition and rotation, and each ViewModel can be tested with `kotlinx-coroutines-test` without the UI (Testing Documentation §2) |
| **Dependency injection through constructors** | ViewModels and repositories take their collaborators as parameters with production defaults, e.g. `BodyProfileViewModel(analyzer = …)` and `AuthRepository(baseUrl, storage: AuthSessionStore)` with `KeystoreSessionStore` in the app and in-memory stores in tests | Tests pass fakes and a `MockWebServer` URL without a DI framework |
| **Decorator** | Django views are wrapped with `@require_auth` (23 views) and `@require_database` from `apps/users/auth.py` | Authentication, the 401 response and the database check are written once and applied to every service API |
| **Lazy singleton** | `@lru_cache(maxsize=1)` on the recommendation models (`apps/outfits/views.py`), the clothes segmentation model (`apps/wardrobe/worn.py`) and the body-shape rules; `get_jobs()` in `apps/fittings/views.py` creates one job queue under a lock | Models load once per process on first use, so start-up stays fast and requests share one copy |
| **Bounded producer–consumer queue** | `apps/fittings/jobs.py`: `Jobs` accepts at most 20 waiting or running jobs, runs `FITTING_CONCURRENCY` (2) at a time and expires results after 15 minutes | Limits paid image-generation calls and memory, and returns a clear "busy" error instead of overloading the server |

## 7. Design Details (virtual fitting)

### 7.1 Scope and final decision

Issue #33 and PR #66 deliver photo-based 2D outfit previews. The input is a person photo plus original wardrobe photos for a top, bottom and optional outerwear. Attribute JSON identifies the outfit and photo sources; the final image generator receives garment photos.

The selected model is `google/gemini-nano-banana-2.1`, requested at 2K and 2:3 through OpenRouter's image API. The person and all garments are supplied in one request. The final path does not use sequential FASHN passes or mask compositing.

### 7.2 Model investigation and selection

The investigation changed direction in three stages:

1. **Balance speed and memory.** Test 3D approaches and smaller 2D models, optimize FASHN resolution/precision/steps, and try the recurring free Cloudflare allowance. The school GPU allocation queue also affected availability.
2. **Prioritize quality over a short wait.** Relax the ten-second deadline, run FASHN at 50 steps, and move generation to the background. More steps did not remove clipped sleeves, shoulders and front panels caused by the outerwear compositing pipeline.
3. **Use a paid image editor for outerwear.** Compare Nano Banana, GPT Image and Seedream using garment photos, including a seated person already wearing a coat. Nano Banana and GPT produced usable coat-removal/replacement results in the four tested cases; Nano Banana was selected for the final integration.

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

### 7.3 Components and data flow

~~~mermaid
flowchart LR
    A["Today's Outfit / Codi Book"] --> B["Fitting dialog"]
    B --> C["Gallery photo or bundled virtual model"]
    C --> D["FittingWork / FittingWorker"]
    D --> E["Django apps/fittings"]
    E --> F["Bounded in-memory Jobs queue"]
    F --> G["OpenRouter / Nano Banana 2.1"]
    G --> F
    F --> E
    E --> D
    D --> H["Private account result cache"]
    H --> B
    D --> I["Completion notification"]
    I --> B
~~~

`FittingRepository` validates current garment ownership and returns the garment records. `FittingWorker` retrieves their original photos, maps worn crops to `model` and other photos to `flat-lay`, builds the garment list, and delegates the HTTP lifecycle to `TryOnClient`. The backend prompt assigns a distinct role to each reference, preserves person/pose/background where possible, and requests removal or replacement of existing outerwear. The API accepts `open_front`; the current app defaults outerwear to open.

### 7.4 API contract

All fitting routes require a Bearer account token. Job status, image and deletion also require `X-Fitting-Token`.

| Route | Request or response |
| --- | --- |
| POST /api/fittings/jobs/ | `consent=true`, base64 `person`, and 1–3 `garments`; returns HTTP 202 with job `id`, capability `token` and status. |
| GET /api/fittings/jobs/{id}/ | Status, queue position, elapsed/generation seconds, `inputs_deleted`, public error and optional provider-reported cost. |
| GET /api/fittings/jobs/{id}/image/ | Completed JPEG; HTTP 409 while not ready, 404 for unavailable or unauthorized jobs. |
| DELETE /api/fittings/jobs/{id}/ | Cancel/remove the job and release held inputs/results; HTTP 204. |
| GET /api/fittings/health/ | Configuration status, model, resolution, concurrency, capacity and TTL. This checks configuration, not a paid provider generation. |

Each garment contains `category` (`tops`, `bottoms`, `outerwear`), base64 `image`, `photo_type` (`flat-lay` or `model`) and optional Boolean `open_front`. Outerwear requires ordered top, bottom and outerwear references. Each input image is limited to 4 MiB and the request body to 24 MiB.

### 7.5 Queue and retry behavior

The process owns one queue with two provider calls by default, 20 active-job slots, at most 40 total entries, and a 900-second TTL. Jobs move through queued, running and completed/failed states; deletion or expiry removes them.

The worker persists an acknowledged job ID/token before polling. A temporary polling interruption can resume the same job. A failed provider call or ambiguous first submission is not automatically repeated, avoiding accidental extra charges. Queue saturation returns HTTP 429 with a retry hint. Provider failures are converted to public error codes; redirects do not forward credentials.

### 7.6 Device storage and notifications

The result key hashes the generation revision, account, outfit ID, garment slots/IDs/image URLs and photo source. Virtual model sources also identify the model revision. Results remain in the account's private device storage; Save publishes a copy to the gallery.

The 24 model assets approximate gender, height and body-build combinations. They are representative images, not measured reconstructions. A shared account preference defaults alerts to ON and retains explicit OFF. In PR #82, only explicitly enabling the pre-generation notification control can request Android 13+ permission; denial persists OFF. A completed result has image actions without an alert-setting control or another permission request. Notification payloads identify the account and result; another account cannot display that image.

### 7.7 Photo handling and ownership

The server validates consent and image metadata, stores fitting bytes only in process memory, and checks account plus capability token on every job access. Inputs are cleared after completion/failure and on cancellation/expiry. The app deletes a received server job; abandoned results expire. Temporary device input photos are removed after acknowledged submission, while completed previews remain private until the user saves them.

The photo notice names OpenRouter and Google. StyleMate cleanup does not establish immediate deletion by an external provider. API keys, user input photos, generated test results and raw K-Fashion data are excluded from Git.

### 7.8 Deployment and operating limits

Use the existing backend deployment with `OPENROUTER_API_KEY` and optional `FITTING_CONCURRENCY` (1–4). Run one Gunicorn process and one backend instance: the queue is not shared across processes and does not survive restarts. The updated APK must point to the deployed backend. There is no fitting-specific migration, GPU pod, local inference package or database compatibility layer. Body/garment landmark models and their existing dependencies belong to their respective features.

The local real-API test and passing CI establish the implemented flow; a school-server deployment still needs its own provider-key, outbound-network and end-to-end check. Completion of the feature and PR is not a claim of unlimited concurrency, exact physical fit or a fixed production latency.

## 8. Shared UI and interaction design

[PR #82](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/82) consolidates Android presentation and improves navigation, input preservation and recovery. It reuses the existing account repositories and API contracts. The chat changes in §5.7 add context and slot constraints around the existing recommendation scoring.

### 8.1 Shared presentation components

`StyleMateTheme` defines one Material color scheme, typography and shape set for authentication, onboarding and service screens. `WardrobeStyle` refers to those shared values rather than defining another theme. Native system bars and capture-activity resources use the same light presentation.

| Component or role | Implementation | Design purpose |
|---|---|---|
| Theme | `ui/theme/Theme.kt`: white `#FFFFFF`, black `#000000`, muted text `#5D5D5D`, subtle containers `#F5F5F5`, borders `#DDDDDD`; error `#B3261E` | Keep photos and current actions prominent. Photos and meaningful AR overlays retain their own colors. |
| Typography and shapes | Main titles 26sp/34sp, body 16sp/24sp and supporting body 14sp/20sp; common small shapes 4dp and larger groups/modals 10dp | Use the same hierarchy across features. |
| Page headers | `PageHeader` in `ScreenComponents.kt`; tab titles 26sp/700, child titles 20sp/600 with 28sp line height, and 48dp back targets | Distinguish a tab from a child page while aligning the visible arrow with the 20dp content edge. |
| Primary actions | `ScreenScaffold` and `PrimaryActionBar`; minimum 48dp button height with shared spacing and disabled styling | Keep the next action reachable while the body scrolls. |
| Outfit presentation | `OutfitBoard`, `StarRating` and `OutfitFeedbackButtons` | Share outfit composition across home and Codi Book, and separate the read-only rating from interactive feedback. |
| Garment choices | `GarmentChoiceField`: a minimum 48dp outlined field opening a scrollable sheet | Use radio selection and immediate closing for single values, and checkboxes, existing selection limits and a completion action for multiple values. Display labels continue to map to the existing stored codes. |

### 8.2 Tab state and fit/mood edits

PR #82 wraps the existing tab switch in the new `AccountTabContent`. Its `rememberSaveableStateHolder` uses a provider key of `<account ID>:<tab>`, so removing one tab from composition does not discard its saved UI state. This uses the existing authenticated subtree and ViewModel store described in §1.6; their authentication lifecycle is not changed here.

```mermaid
flowchart TB
    Tabs["New AccountTabContent"] --> Saved["SaveableStateProvider<br/>account ID and tab key"]
    Saved --> Screens["Retained tab UI state"]
    Preferences["New ProfilePreferencesViewModel"] --> Draft["Fit/mood draft and pending save"]
    Draft --> Editor["Combined fit/mood editor"]
```

| State | Owner and lifetime | Save or recovery |
|---|---|---|
| Tab route, selection and scroll | Account/tab saveable-state provider | Restored when returning to the tab within the authenticated subtree. |
| Fit/mood edit and pending save | `ProfilePreferencesViewModel` in the account ViewModel store | Explicit saving commits changes; an error retains the draft. Leaving with changes offers continue/discard. |
| Garment edit | Existing wardrobe edit state now retained by the account/tab provider | Tab changes retain input. General garment editing does not promise restoration after process termination. |

The MY overview opens combined fit/mood editing, body details and account settings. The calendar switch is on the overview; the account ID and confirmed logout are in account settings. The existing legacy-import entry is shown at the bottom when applicable. Body details display saved values on the bundled reference figure, identified as an example rather than a reconstruction.

### 8.3 Separate garment details from editing and matching

The wardrobe photo card opens `GarmentDetailScreen`. Its actions lead to `GarmentEditor` or `GarmentMatchScreen`; deletion is in the details more menu. This keeps browsing read-only until the user explicitly edits and keeps matching results available on their own screen.

```mermaid
flowchart LR
    List["Wardrobe photo grid"] --> Details["Garment details"]
    Details --> Editor["Information editor"]
    Editor -->|"Successful save"| Details
    Details --> Match["Matching garments"]
    Match -->|"Owned garment"| Details
    Match -->|"Optional search"| Search["Musinsa search"]
    Details --> Confirm["Delete confirmation"]
```

`estimatedMeasurementText` replaces the previous representative-value-plus-range display with one read-only range per field, or one approximate value when a valid range is unavailable. This is a display change to the existing estimate data. The photo-source badge opens an explanation. The revised deletion entry identifies the garment by photo and name and keeps failures in the confirmation for retry.

Wardrobe loading, initial failure, an empty collection and an empty category have separate presentations. Existing garments remain visible when refreshing fails. Photo-grid columns adapt to available width and text size; photo fitting preserves the full garment. Category filtering keeps existing shoe records reachable while hiding an empty shoe filter.

### 8.4 Outfit selection and Codi Book

Home replaces the previous per-screen outfit layout with the shared `OutfitBoard` and rearranged actions. Selection changes from observing `currentPage` during a swipe to observing `settledPage`. The new readiness gate includes pager movement and pending actions; `HomeViewModel.select` also rejects selection during loading or another action. Fitting, chat, save and feedback use that settled selection. The rating moves below the photos and page indicators as a read-only row, followed by the selected outfit's reasons and warnings. Existing recommendation scores and star conversion are retained.

`CodiBookScreen` uses the shared `OutfitBoard` in slide and list modes. Saved state holds the selected outfit ID and its last index: an existing ID survives reordering; after removal, the index is clamped to a nearby outfit. A list selection opens that outfit in slide mode. Previous/current-total/next controls have a fixed number of elements instead of one indicator per saved outfit.

`CodiBookViewModel` separates list errors from removal errors, prevents duplicate removal and cancels an older list load before unsaving so its late result cannot restore the removed item. Cancellation in the confirmation sends no unsave request.

Fitting labels come from the account's local task state and cached results through `FittingWork` and `FittingRepository`. They distinguish available generation, pending work, a ready result and recovery. Switching views only changes presentation; it does not submit a generation request.

### 8.5 Chat controls and keyboard layout

The existing revision-history and save actions move to the header, with an outlined/filled star for the current outfit's save state. Garment lock controls change to open/closed icons with a 48dp target. The changed-garment badges and feedback icons are restyled separately. Grouped conditions replace or clear the active condition in the same group; selecting them does not send a request. The underlying chat save API and retry identifier are unchanged.

`ChatScreen` uses IME padding and a compact layout when the keyboard is visible or the available height is small relative to text size. In that compact layout, outfit photos start collapsed and can expand within a bounded inline viewport. Expanding or collapsing them preserves the message input and its focus. A separate photo sheet is not created; conditions and revision history retain their own sheets.

### 8.6 Input cancellation and processing feedback

Body-photo picker cancellation and a round trip to the capture guide retain existing input. Deleting a photo is a separate action that affects only that view. Unreadable-photo and permission errors provide recovery, while cancellation returns without an error message. The bundled `body_capture_guide.png` is an AI-generated fictional adult capture example, not a user photo or an accuracy result.

Photo registration uses one non-dismissible `WornBusyOverlay` for detection, generation or saving, with one stage message and spinner. This replaces competing progress indicators on individual cards and buttons while keeping the existing cost confirmation, image review and explicit save flow. Loading and failures do not publish unsaved garments as completed records.

Implementation references: `docs/wardrobe/design.md`, `docs/wardrobe/architecture.md`, `docs/login/README.md` and `docs/recommendation/README.md` in the PR #82 source tree. Validation results and execution limits are recorded separately in `docs/login/VALIDATION.md`.
