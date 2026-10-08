# AI Collaboration Report

## Document Revision History

| Version | Date | Author | Changes |
|---|---|---|---|
| 0.1 | 2026-10-06 | Dongkun Moon | Created the page with the Iteration 1 report for body analysis (P9, P10). |
| 0.1 | 2026-10-06 | KiHwan Kim | Add content for infrastructure & gitops deployment (P6, P7, P15). |
| 0.2 | 2026-10-07 | Hyeon U Jeong | Added the Iteration 1 wardrobe report: AI-assisted development, Korean prompts, human corrections and reflection. |

---

# Iteration 1 — Planning and Prototyping

## Team summary

> **TODO (team):** which AI tools the team used, for which deliverables, and shared lessons.

---

## Body analysis (P9 screen, P10 AI integration) — Dongkun Moon

| | |
|---|---|
| **Scope** | P9 body analysis screen · P10 body analysis AI integration |
| **Tool / model** | Claude Code (Anthropic), Claude Opus 5.5, used as a coding agent in the local repository |
| **Period** | 2026-09-23 ~ 2026-10-06 |
| **Merged work** | PR #12, #15, #17 |
| **Full prompt log** | [[Iteration 1 – Prompt Log]] |

### a) Where AI was used

| Area | Files | Evidence |
|---|---|---|
| Measurement pipeline: MediaPipe pose + mask, geometric measurement, quality checks | `backend/body_analysis/pipeline.py`, `pose.py`, `measurer.py` | 715887e, aa76d1d (PR #12) |
| Synthetic benchmark, learned correction, loose-clothing detector | `backend/scripts/synthetic_benchmark.py`, `train_clothing_detector.py`, `backend/body_analysis/regressor.py`, `clothing.py` | 79a72b5, cd3fbac, 005160d |
| REST API `POST /api/body-profile/analyze/` | `backend/apps/body_profiles/views.py` | 0a4e754 |
| Android screens: capture guide, photo input, results, My Profile | `frontend/app/src/main/java/com/swpp/stylemate/ui/profile/` | daa1cf8, faa6fc8, 960da7c |
| Photo input fixes, benchmark accuracy display | `pose.py`, `pipeline.py`, `reference.py`, `PhotoInputScreen.kt` | PR #15, PR #17 |
| CI and Docker | `.github/workflows/backend-ci.yaml`, `frontend-ci.yaml`, `backend/Dockerfile` L22–24 | 3c6f084 |
| Documents | `docs/body-analysis/01`–`07`, `iteration-1-demo` README | e1ad3f4, 817a8f9 |

**Deliberately not done by AI**
- **Product decisions:** both photos required, no clothing question, neutral insight wording, photos deleted after analysis.
- **Final checks:** I checked every screen on the emulator myself.
- **Publishing:** I approved every issue and PR text before it was posted, and merged the PRs myself.
- **Team agreements:** for example, the backend memory limit was agreed with Kihwan before it was changed.

### b) Prompt history

Representative prompts, as recorded in the [[Iteration 1 – Prompt Log]]:

| Date | Stage | Prompt |
|---|---|---|
| 09-23 | Design | "Context: `[app description and tech stack]`. Our wiki will later need requirements (user stories, wireframes, non-functional requirements, constraints) and design documents (architecture, APIs, data models, class diagrams). Task: design my part, the body profile analysis in My Profile. Ask me about any decision you cannot infer." |
| 09-24 | Model | "Task: (a) replace the Android fake analyzer with calls to the backend pipeline; (b) improve the body analysis model as far as the evidence supports. Output: before/after accuracy on the benchmark and a list of changes." |
| 10-01 | Debugging | "Context: a teammate reports that analysis keeps failing for some gallery photos, apparently depending on the image's pixel size. Task: reproduce it, find the root cause and fix it. Output: the cause, the fix and evidence that it works." |

### c) What AI did well

| Case | Evidence | Effect |
|---|---|---|
| **Root-caused a teammate's crash.** MediaPipe kills the server when the image width is not a multiple of 4 (`image_frame.cc:415`). The width is now padded, with a regression test that fails without the fix. | `backend/body_analysis/pose.py` L81–92; b0b1186 (PR #15) | About 20 minutes from report to verified fix |
| **Stress-tested every input in one pass.** It tried 11 image formats, sizes from 30×40 to 6000×8000, and concurrent requests. It found 4 more bugs: an upside-down photo gave a 176 cm chest, an empty file returned 500, an unreadable photo crashed the app, and a blank gender returned 400. | 29346bf, b62d1c8 (PR #15) | Each bug fixed with a regression test, in about 20 minutes |
| **Made accuracy measurable without real ground truth.** It built a benchmark of synthetic 3D bodies whose true measurements come from the mesh, then trained a correction on top. | `docs/body-analysis/05-learned-correction.md` L62; `07-accuracy-report.md` L13 | Held-out error −40–90 %; mean accuracy 98.7 % on synthetic bodies |
| **Found deployment-only bugs before deploying.** Inside the container, every analysis returned 500 (missing `libEGL`), and the server ran out of memory at 256 Mi. | `backend/Dockerfile` L22–24; 3c6f084 | `backend-ci.yaml` now builds the image and loads the model on every PR |
| **Asked before guessing.** Before showing an accuracy %, it asked what the number should be based on. | Prompt Log, 10-02 | No baseless number reached the screen |

### d) Hallucinations and errors

| What the AI asserted | Why it was wrong | How it was caught | Cost |
|---|---|---|---|
| "Once #15 is merged and its branch deleted, GitHub retargets #16 to `develop` automatically." | #16 was merged 19 seconds after #15, before any retarget, and landed in `13-fix-photo-input`. | The agent's later check of the repository | Reopened as PR #17: one extra PR and CI run |
| The app's downscaling makes measurements "3 cm worse" (it changed the code). | The two runs used different gender settings. Under equal conditions the difference was under 1 cm. | The agent's own re-run | Change reverted before any PR |
| Lengths are not affected by clothing. | Loose trousers hide the gap between the legs, so the inseam came out 13 cm short. | Clothing benchmark (09-24) | Loose-clothing warnings added (faa6fc8) |
| The measurement code was correct, and its unit tests passed. | The neck was measured across the trapezius (+26.7 cm), and arms were found for only 15 % of bodies. | Synthetic benchmark (`04-synthetic-benchmark.md` L92–94, `05-learned-correction.md` L92) | Fixed in aa76d1d |
| The test suite covered photo input. | Every sample photo was 960 px wide, so the width crash never appeared in tests. | A teammate, with real gallery photos | Fix and regression test in PR #15 |

### e) Prompt revisions

**1. Accuracy display**

| | Prompt | Result |
|---|---|---|
| **Before** (10-02) | "Show the measurement accuracy as a percentage." | The agent had nothing to compare against; one option it offered was fixed percentages with no basis. |
| **After** (10-02) | "Base it on the benchmark bodies' known measurements: show a per-measurement accuracy % only when one of our benchmark photos is analyzed." | Accuracy shown only for marked benchmark photos (91a8f75, PR #17) |

**Why it worked:** it named the ground truth and limited where the number appears, so the percentage means something.

**2. Results screen**

| | Prompt | Result |
|---|---|---|
| **Before** (09-23) | "Build the Android prototype for this design and update the design documents to match." | A plain list of measurements and a clothing selector |
| **After** (09-28) | "Context: feedback after testing the results screen on the emulator. Task: (1) replace the plain list with a friendly body figure: tapping a highlighted part shows its measurement, and key measurements are always visible; (2) add body-shape insights; (3) do not ask users what they wear: detect it … and warn them when loose clothing is detected; (4) …" | Tappable body figure and insight cards (960da7c); automatic loose-clothing detection (005160d) |

**Why it worked:** it described concrete screen behaviour and named what to remove, instead of leaving the design to the agent.

### f) Manual fixes and why

I did not edit code by hand this iteration. Every change could be checked by tests, benchmarks or the emulator, so prompting with that evidence was always faster than editing myself. My manual work was overriding the AI's design where the decision was mine to make:

| What I changed | Why |
|---|---|
| Removed the optional front-only mode; the side photo is required (aa76d1d) | Circumferences need body depth. The benchmark showed front-only chest values 12.3 cm too small. |
| Removed the clothing selector (005160d) | On the emulator, I saw users would answer it carelessly. Detection is more reliable. |
| Neutral insight wording (no "비만"-type labels) | Insights are styling hints, not judgements. A test now fails if any insight contains 비만, 뚱뚱, 체중 or 몸무게. |
| Accuracy % kept to benchmark photos, labelled as synthetic | A number on screen must not overstate real-photo accuracy. |

**AI-generated code markers:** not added yet. The AI-written files are listed in a); header markers such as `# AI-generated with Claude Code, 2026-09-24, reviewed by Dongkun Moon` will be added in Iteration 2.

### Takeaways for Iteration 2

- **Reproduce before fixing:** report the symptom with the failing photo attached. The reported condition ("multiples of 4") was the opposite of the real one.
- **Test with real phone photos early:** synthetic and sample data hid the width crash.
- **Avoid stacked PRs,** or retarget them before merging.
- **Mark AI-generated code** in the same commit that adds it.

---

## Infrastructure and GitOps deployment (P6, P7, P15) — Kihwan Kim

| | |
|---|---|
| **Scope** | P6 architecture · P7 application and infrastructure setup · P15 integrated flow test |
| **Tool** | Codex (OpenAI) |
| **Period** | 2026-09-24 |
| **Merged work** | PR #2, #4, #5, #7, #8, #10 |
| **Full prompt log** | [[Iteration 1 – Prompt Log]] |

### a) Where AI was used

| Area | Files | Evidence |
|---|---|---|
| Kubernetes and Argo CD manifests | `infra/apps/namespace.yaml`, `infra/apps/backend.yaml`, `infra/argocd/team14.yaml` | 3260866, 38c8a23, 5fb809f (PR #2) |
| Test Django server with a ClusterIP Service | `backend/app.py`, `backend/Dockerfile` | 5fb809f (PR #2) |
| Build-and-deploy CI | `.github/workflows/backend-release.yaml` | 46bbae0 (PR #2); simplified in PR #4, #5 |
| Image pull secret and test-server fixes | `infra/apps/backend.yaml`, `backend/app.py` | PR #7, #8, #10 |

**Deliberately not done by AI**
- **Directory and namespace design:** `frontend` / `backend` / `infra` and the `team14` namespace were my decisions.
- **Namespace setup on the cluster (PR #2):** shell work that was faster by hand.
- **P15 integrated flow test:** tested manually end to end.

### b) Prompt history

Representative prompts; all six are in the [[Iteration 1 – Prompt Log]].

| Date | Stage | Prompt |
|---|---|---|
| 09-24 | Design | "내가 현재 구축한 azure VM 위에 k3s 설치하고 main 브랜치 대상으로 ArgoCD 배포하려고 함. 각 구성 요소가 구체적으로 어떤 역할을 하는지, 그리고 지금 상황에서 Image 레지스트리는 어떤걸 사용하는게 좋을지 선택지들 구현 난도 측면에서 설명해줘." |
| 09-24 | Manifests | "디렉토리는 기본적으로 frontend, backend, infra로 나누고 기본 배포 네임스페이스는 team14로 정함. 이 구조를 기준으로 k3s와 ArgoCD 설정 yaml 파일 작성해주고, 이 파일들은 infra 폴더 내에서 작업하도록 해. …" |

### c) What AI did well

| Case | Evidence | Effect |
|---|---|---|
| **Wrote the deployment YAML from a structure I chose.** | `infra/apps/`, `infra/argocd/team14.yaml`; 3260866, 38c8a23, 5fb809f | YAML writing was automated, while the directory and namespace design stayed mine |
| **Explained the deployment flow.** GitHub Actions builds and pushes the image and updates the tag; Argo CD syncs the manifests to Kubernetes. It also compared registry options by implementation effort. | Prompt Log, 09-24 (first prompt) | GHCR chosen; helped me understand how the deployment components connect |

### d) Hallucinations and errors

| What the AI produced | Why it was wrong | How it was caught | Cost |
|---|---|---|---|
| A pre-deploy CI with API endpoint checks I had not asked for (46bbae0) | The checks kept failing; the endpoint was called before the container had fully started | Repeated CI failures on `main` | Two follow-up PRs (#4, #5) to cut the workflow back |
| k3s and Argo CD setup instructions | It mixed up commands for my local machine and the Azure VM, although I had described both environments | The instructions did not match the environment | I finished the setup by hand |

### e) Prompt revisions

**1. CI validation flow**

| | Prompt | Result |
|---|---|---|
| **Before** (09-24) | "서버 deploy 전에 main에서 검증하는 CI 짜줘" | Build plus endpoint checks that kept failing (46bbae0) |
| **After** (09-24) | "CI는 컨테이너 환경에서 빌드했을때 서버가 정상적으로 healthy하게 뜨는지만 확인 후 정리하면 충분해" | Endpoint checks removed; build, push and deploy steps only (501cd9c, 6c60a6d; PR #4, #5) |

**Why it worked:** "verify before deploy" left the scope open, so Codex added extra tests. The follow-up named the one check that mattered: the container builds and the server starts.

### f) Manual fixes and why

Although I had given Codex the cloud and CLI environment details, it kept mixing up commands for my local machine and the Azure VM, so its setup instructions were inconsistent. I stopped prompting and installed and configured k3s and Argo CD by hand.

---

## Wardrobe — Hyeon U Jeong

### 1. Development process

I used **Codex** (OpenAI), an AI coding agent, through the desktop app with access to my local repository. It helped inspect code, compare existing models, implement Android and Django components, run checks, and prepare documentation and pull requests.

I developed the wardrobe through repeated implementation and device feedback. After trying each version on a phone, I asked Codex to revise the connected frontend and backend code. These iterations changed several parts of the design: I removed the fixed capture-height requirement, reduced Gemini output to name, category and colors, and integrated the personal prototype into the team application. I reviewed the visible behavior and decided which changes to keep.

Gemini and HRNet are components of the application. Codex was the development tool used to build and revise their integration.

### 2. Main contributions

**Measurement and capture.** Codex helped adapt pretrained GarmentIQ HRNet to garment measurement paths and connect its 2D points to ARCore geometry. It also implemented the capture, point review and manual-selection flow.

**Registration and editing.** It connected Gemini analysis to editable attributes, measurements, color selection and notes, then implemented validation, analysis drafts and MySQL persistence.

**Integration and setup.** It helped move the feature into the shared app and Django structure, reuse the body-analysis UI components, and prepare the model during the Docker build. It also assisted with API and geometry checks, device execution and demo documentation.

### 3. Representative requests and outcomes

The following prompts summarize the requests in Korean. They are condensed examples, not verbatim transcripts.

#### A. Reference-free garment measurement

> 기준 물체 없이 옷의 치수를 계산하고 싶다. 기존 모델로 어깨·가슴·소매 등의 측정점을 자동으로 표시하고, 사용자가 확인하거나 직접 수정하게 해줘. 촬영 높이는 30cm로 고정하지 말고 ARCore로 길이를 계산해.

**Outcome:** HRNet inference on the backend, garment-specific measurement paths, and plane-based cm calculation on the phone. Manual point selection remained available when automatic points were missing or unsuitable.

#### B. A smaller, editable analysis result

> 사진만으로 확인하기 어려운 소재·촉감 같은 정보는 빼고, Gemini는 이름·category·color만 제안하게 해줘. pattern과 상대 기장도 제거해. 분석 후 사용자가 값을 수정하고, 색상표나 사진에서 색을 추가하고, 마지막에 메모를 남길 수 있게 해줘.

**Outcome:** A smaller Gemini response contract, consistent frontend and backend validation, editable results, palette and photo-pixel color selection, and notes.

#### C. Integration with the team application

> 기존 테스트용 local-dev는 제거하고 develop의 frontend·backend 구조에 옷장 기능을 통합해줘. 체형 분석 화면의 폰트·여백·카드·버튼을 참고해서 공통 디자인을 사용하고, 불필요한 설명과 중복 촬영 버튼은 정리해.

**Outcome:** The wardrobe moved into the shared project and reused navigation, screen components, theme and server configuration. Device feedback led to shorter labels and a single capture entry.

#### D. Model setup during the Docker build

> 모델 가중치를 Git에 직접 올리지 않고 Docker 빌드 때 다운로드해서 준비하도록 해줘. 소스와 가중치 버전을 고정하고 체크섬으로 검증한 뒤 ONNX로 변환해. 최종 이미지 안에서 실제 추론이 되는지도 확인해.

**Outcome:** Pinned downloads, checksum verification, ONNX export and a bundled runtime model and license. PyTorch is a build dependency, while inference uses ONNX Runtime.

### 4. Decisions that needed my review

**What the image can support.** The early schema included material and wearing properties that a photo could not reliably establish. I challenged those assumptions and removed fields that had no dependable input.

**What the user actually needs.** Trying the app exposed verbose explanations, duplicated capture paths and inconsistent layout. I asked for a single capture flow, shorter labels and the same visual language as body analysis. I also required the separate prototype setup to be replaced by the team structure.

**What counts as a measurement result.** A plausible point overlay and a cm value do not prove that the correct seam or physical length was measured. I kept point review and editable values. The feature works end to end, but comparison with tape measurements remains outstanding.

### 5. Reflection

AI was most useful when a change had to be carried through several layers: camera behavior, geometry, API contracts, editing and storage. It shortened the path from an idea to something I could try on a phone. The more important product improvements often came from reducing scope after that trial.

This experience made my responsibility clearer. I needed to define which inputs were credible, check whether the interaction made sense, and distinguish an implemented calculation from a validated measurement. In the next iteration, I will agree on the minimum data contract earlier and compare real garments with known dimensions from the start.

---

## Other members

> **TODO (owners):** each member's tasks, representative prompts and outputs, verification, reflection.
