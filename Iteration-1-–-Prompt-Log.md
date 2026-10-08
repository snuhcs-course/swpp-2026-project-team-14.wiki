# Iteration 1 – Prompt Log

Full prompt log for the Iteration 1 [[AI Collaboration Report]] (2026-09-21 ~ 2026-10-09). Dates are KST.

- Each member lists the prompts they sent, with the date and the outcome.
- Personal information is removed, and long pasted blocks are shortened to `[생략]`.
- Omitted: one-word confirmations ("yes", "continue"), git/GitHub housekeeping, questions about the course, and drafts of team-chat messages.

---

## Dongkun Moon — Claude Code (Claude Opus 5.5), body analysis (P9, P10)

All work was done in one Claude Code session in the local repository. Claude Code could read and edit files, run tests, build the app and drive the emulator. It prepared every issue and PR, and I read each one before it was posted.

> **Note:** my prompts below are rewritten in a structured form (context, task, constraints, output). Each row matches one prompt I sent on that date; the request and the outcome are unchanged. The original wording is kept in the Claude Code session record.

### Planning and design

| Date | Prompt | Outcome |
|---|---|---|
| 09-23 | "Context: I am on team 14 (StyleMate). Attached are Team Exercise 3, our Issue/PR format and the Iteration 1 task table; I own P9 (body analysis screen) and P10 (body analysis AI integration). Task: study them and summarize my role. Constraint: we share one GitHub repo, so follow the team's Issue/PR format." | Summary of my role (P9, P10) and the team's Issue/PR format |
| 09-23 | "Context: `[생략: app description and tech stack]`. Our wiki will later need requirements (user stories, wireframes, non-functional requirements, constraints) and design documents (architecture, APIs, data models, class diagrams). Task: design my part, the body profile analysis in My Profile. Ask me about any decision you cannot infer." | Claude asked about platform, inputs and photo retention first, then wrote `docs/body-analysis/01-model-research.md`, `02-design.md` and `03-benchmark-plan.md` |
| 09-23 | "Before we continue: how can I check what has been built so far, and how can I evaluate how accurately the analysis measures a body?" | Pointed me to the three documents; proposed an inspection tool and a benchmark |
| 09-23 | "Context: users should wear underwear or tight clothing so the body can be measured as precisely as possible; loose clothing must still work, with a warning that accuracy is lower. Task: (a) define the measurement set, e.g. neck, shoulder width, chest, waist, hip, armhole, bicep, sleeve, thigh, inseam and outseam; (b) show me how to view the current screens in Android Studio. Constraint: no inspection tool for now." | 16-measurement set; Android Studio instructions |
| 09-23 | "Build the Android prototype for this design and update the design documents to match." | Compose prototype with a fake analyzer (daa1cf8, e51b125) |

### Body analysis AI (P10)

| Date | Prompt | Outcome |
|---|---|---|
| 09-24 | "Start P10, the body analysis AI integration. Install the GitHub CLI first so issues and PRs can be prepared from the terminal." | Baseline pipeline: MediaPipe pose + mask, geometric measurement (715887e) |
| 09-24 | "Keep every change local for now; do not commit or push. I have no front or side test photos yet, so suggest how to get test images." | Three options for test photos |
| 09-24 | "Use option 3: synthetic 3D bodies with known measurements as the benchmark." | Synthetic benchmark: 8 Anny 3D bodies, true values sliced from the mesh (`backend/scripts/synthetic_benchmark.py`, `docs/body-analysis/04-synthetic-benchmark.md`) |
| 09-24 | "Explain what front-only mode is and how it affects accuracy." | Explained that the design let users skip the side photo, with depth guessed from ratios |
| 09-24 | "Make the side photo required and remove the option to skip it. Question: if a user wears ordinary clothes, can the app still estimate body proportions and give insights such as lower- or upper-body volume?" | Side photo made required (aa76d1d); clothing test planned |
| 09-24 | "Implement all of the proposed changes." | Clothing test. It showed that Claude's earlier claim "lengths survive clothing" was wrong: loose trousers make the inseam 13 cm short |
| 09-24 | "Also fit the shoulder-width calibration on the benchmark." | Shoulder width error −6.0 → +0.1 cm |
| 09-24 | "Add a threshold margin so an insight is shown only when a ratio is clearly past its threshold." | Insight margins → 0 wrong insights in the benchmark |
| 09-24 | "Task: (a) replace the Android fake analyzer with calls to the backend pipeline; (b) improve the body analysis model as far as the evidence supports. Output: before/after accuracy on the benchmark and a list of changes." | Django API (0a4e754), app connected to the backend (faa6fc8), dataset generator + learned correction (79a72b5, cd3fbac; `05-learned-correction.md` L62: −40–90 % error) |
| 09-24 | "Context: a teammate has added the infra and backend folders to our GitHub repo. Task: test their setup, then summarize what we have built locally so far." | Tested the teammate's backend in Docker; found the `libEGL` 500 and the 256 Mi out-of-memory problem (3c6f084) |
| 09-25 | "Restructure our code to match the directory structure in the wiki." | Directory restructure (705e6f8) |
| 09-25 | "Check whether the backend needs a 1 Gi memory limit; I suspect the current 256 Mi is too low. I will confirm with the infra owner before changing it." | Memory limit change, agreed with Kihwan before merging |

### Results screen and first merge (P9)

| Date | Prompt | Outcome |
|---|---|---|
| 09-28 | "My Android emulator shows only a black screen. Find out whether it is my laptop's performance or a wrong virtual device setting, and suggest a fix." | Diagnosed GPU/RAM settings of the emulator |
| 09-28 | "Context: feedback after testing the results screen on the emulator. Task: (1) replace the plain list with a friendly body figure: tapping a highlighted part shows its measurement, and key measurements are always visible; (2) add body-shape insights; (3) do not ask users what they wear: detect it, tell them underwear or tight clothing is most accurate, and warn them when loose clothing is detected; (4) make the 'AI가 추정한 체형' page modern and simple, with measurements first and insights right below." | Body figure with tappable parts, insight cards (960da7c); clothing question replaced by automatic loose-clothing detection (005160d) |
| 09-28 | "Rebuild the Docker image and check that analysis still works inside it." | Docker image rebuilt and checked |
| 09-29 | "Prepare to merge into `develop`. First inspect the current state of the GitHub repo. Add two notes to the PR: the results screen design is not final and will be discussed with the team, and the accuracy badge is shown on purpose at this stage but will be removed later. `[생략: TA's Iteration 1 notice]`" | Issue #11 and PR #12 drafted; notes added (e1ad3f4) |
| 09-29 | "Post the issue and PR, and add the same notes to `02-design.md`." | PR #12 posted; I merged it after CI passed |

### Bug fix, stress test and accuracy display

| Date | Prompt | Outcome |
|---|---|---|
| 10-01 | "Context: a teammate reports that analysis keeps failing for some gallery photos, apparently depending on the image's pixel size. Task: reproduce it, find the root cause and fix it. Output: the cause, the fix and evidence that it works." | Root cause: MediaPipe aborts when the width is **not** a multiple of 4. Width padding + regression test (b0b1186) |
| 10-01 | "Verify the whole input path of the server and the app, and fix any other problems you find." | 4 more input bugs fixed (29346bf, b62d1c8). Claude's own "3 cm worse" claim turned out to come from an unequal comparison; it reverted the change |
| 10-02 | "Show the measurement accuracy as a percentage." | Claude asked what the % should be based on; its options included fixed numbers for the badges |
| 10-02 | "Base it on the benchmark bodies' known measurements: show a per-measurement accuracy % only when one of our benchmark photos is analyzed." | Accuracy % only for marked benchmark photos (91a8f75). Matching photos by appearance failed (`m_avg` vs `m_heavy`), so it switched to a marker |
| 10-02 | "Split the work into two issues and two PRs, and show me the drafts before posting." | Issues #13, #14 and PRs #15, #16 (stacked) |
| 10-03 | "Using the benchmark photos with known measurements, build a table of accuracy for every measurement and body, compute our model's mean accuracy and include it in the PR. Re-check the whole feature for errors." | `docs/body-analysis/07-accuracy-report.md` (817a8f9): mean 98.7 % in underwear (synthetic); fix for the bicep under loose tops (675e9b7) |
| 10-03 | "Prepare the `iteration-1-demo` branch and its README." | `iteration-1-demo` branch and README |
| 10-03 | "Remove from the README's limitations the note that the profile is lost when the app closes because the DB is not connected; that is outside our part." | README limitation removed |

PR #16 was merged into `13-fix-photo-input` instead of `develop`, so it was reopened as PR #17.

### Documentation

| Date | Prompt | Outcome |
|---|---|---|
| 10-06 | "Attached are the Requirements & Specifications and Design Documentation guidelines. Write my part (body analysis) of both wiki pages following them." | Body analysis parts of [[Requirements and Specifications]] and [[Design Documentation]] |
| 10-06 | "Check this before I write it: 'we fine-tuned MediaPipe because the base model was not accurate enough.'" | Claude corrected me: MediaPipe was used as-is; we trained a separate correction model on top |
| 10-06 | "Draft my part of the AI Collaboration Report, and fill the team summary using everything we have." | First draft of the AI Collaboration Report |

### Preparation for Iteration 2 (local only, not merged)

| Date | Prompt | Outcome |
|---|---|---|
| 10-07 | "Review the whole `develop` branch. We may not build the chat feature. Using our body analysis, research how to recommend clothes for a given body profile: find related models and propose an implementation." | Review of `develop`; local commit ae0826b (body profile kept on the device); research on recommendation models |
| 10-08 | "Context: inputs are the user's body profile, preferred fit and owned clothes; candidate garments come from the AI Hub K-Fashion dataset. Task: define how to score each garment, find existing scoring or compatibility models, and compare a slot-based design with try-on images. Include season and score updates from user feedback. Constraint: do not touch git yet." | Recommendation design (K-Fashion dataset, slots, try-on); will be reported in Iteration 2 |
| 10-08 | "Implement the proposed solution and build one test screen." | Prototype in `backend/recommendation/` (not committed) |

---

## Hyeon U Jeong — Codex (OpenAI), wardrobe (P11, P12)

> **TODO(Hyeon U):** replace the four prompts below with the prompts you actually sent, with their dates. The previous version described them as "condensed examples, not verbatim transcripts".

| Topic | Prompt | Outcome |
|---|---|---|
| Measurement without a reference object | 기준 물체 없이 옷의 치수를 계산하고 싶다. 기존 모델로 어깨·가슴·소매 등의 측정점을 자동으로 표시하고, 사용자가 확인하거나 직접 수정하게 해줘. 촬영 높이는 30cm로 고정하지 말고 ARCore로 길이를 계산해. | HRNet inference on the backend, garment-specific measurement paths, plane-based cm calculation with ARCore; manual point selection kept (daff82c) |
| Smaller, editable analysis | 사진만으로 확인하기 어려운 소재·촉감 같은 정보는 빼고, Gemini는 이름·category·color만 제안하게 해줘. pattern과 상대 기장도 제거해. 분석 후 사용자가 값을 수정하고, 색상표나 사진에서 색을 추가하고, 마지막에 메모를 남길 수 있게 해줘. | Smaller Gemini response, editable results, palette and photo colour picking (77c70b2, cecaa4a) |
| Integration with the team app | 기존 테스트용 local-dev는 제거하고 develop의 frontend·backend 구조에 옷장 기능을 통합해줘. 체형 분석 화면의 폰트·여백·카드·버튼을 참고해서 공통 디자인을 사용하고, 불필요한 설명과 중복 촬영 버튼은 정리해. | Wardrobe moved into the shared app (d96049c, 0aaa127) |
| Model setup in the Docker build | 모델 가중치를 Git에 직접 올리지 않고 Docker 빌드 때 다운로드해서 준비하도록 해줘. 소스와 가중치 버전을 고정하고 체크섬으로 검증한 뒤 ONNX로 변환해. 최종 이미지 안에서 실제 추론이 되는지도 확인해. | Pinned download, checksum, ONNX export (a979d55, PR #20) |

---

## Kihwan Kim — Codex (OpenAI), infrastructure (P6, P7, P15)

### P6, P7: infrastructure and deployment

| Date | Prompt | Outcome |
|---|---|---|
| 09-24 | "내가 현재 구축한 azure VM 위에 k3s 설치하고 main 브랜치 대상으로 ArgoCD 배포하려고 함. 각 구성 요소가 구체적으로 어떤 역할을 하는지, 그리고 지금 상황에서 Image 레지스트리는 어떤걸 사용하는게 좋을지 선택지들 구현 난도 측면에서 설명해줘." | Explained the deployment components and compared registry options; GHCR was selected |
| 09-24 | "디렉토리는 기본적으로 frontend, backend, infra로 나누고 기본 배포 네임스페이스는 team14로 정함. 이 구조를 기준으로 k3s와 ArgoCD 설정 yaml 파일 작성해주고, 이 파일들은 infra 폴더 내에서 작업하도록 해. 헬스체크 등 컨테이너 기본 엔드포인트들은 많이 사용되는 범용 포트 번호로 해도 무방하고, 해당 설정들은 코드 작성 완료 후 나한테 보고해." | Kubernetes and Argo CD manifests under `infra/` with the `team14` namespace (3260866, 38c8a23, 5fb809f; PR #2) |
| 09-24 | "테스트용 Django 서버(hello world 반환하는 간단한 서버)를 만들고 서비스 종류는 clusterIP로 해" | Minimal Django test server and a ClusterIP Service (5fb809f; PR #2) |
| 09-24 | "서버 deploy 전에 main에서 검증하는 CI 짜줘" | CI that builds the container image and checks API responses before deployment (46bbae0; PR #2) |
| 09-24 | "너가 짜준 CI가 계속 실패하는데, 원인이 뭐야? 서버 빌드와 엔드포인트 호출 간에 타이밍 이슈로 인해 서버가 완전하게 빌드가 안된 상태에서 시도해서 CI가 종료되는거 같은데 맞아? 왜 이런 기능까지 넣은거야?" | Investigated the CI failures involving container startup and endpoint checks |
| 09-24 | "CI는 컨테이너 환경에서 빌드했을때 서버가 정상적으로 healthy하게 뜨는지만 확인 후 정리하면 충분해" | Removed the failing endpoint checks and simplified the workflow (501cd9c, 6c60a6d; PR #4, #5) |

P15 (integrated flow test) was done manually, without AI.

---

## Juhyeon Choi — PM (P1–P5, P13–P16)

> **TODO(Juhyeon):** add the prompts you sent (proposal, documents, wireframes, meeting log, …), with their dates and outcomes.

| Date | Prompt | Outcome |
|---|---|---|
| | | |
