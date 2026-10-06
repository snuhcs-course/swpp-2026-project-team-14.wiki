# AI Collaboration Report

## Document Revision History

| Version | Date | Author | Changes |
|---|---|---|---|
| 0.1 | 2026-10-06 | Dongkun Moon | Created the page with the Iteration 1 report for body analysis (P9, P10). |
| 0.1 | 2026-10-06 | KiHwan Kim | Add content for infrastructure & gitops deployment (P6, P7, P15). |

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

The prompts below are condensed and rephrased into a structured form (context, task, constraints, expected output). They show the requests I gave the agent at four stages of the iteration.

**(1) Planning and design**
> *Prompt:* "Context: I own P9 (body analysis screen) and P10 (body analysis AI integration) of StyleMate, an Android (Kotlin, Jetpack Compose) app with a Django REST backend. Task: design this feature for Iteration 1. Constraints: the user provides photos and their height; weight and gender are optional; photos must be deleted after analysis; the result must be editable by the user. Output: user stories with acceptance criteria, the measurement set, the API contract and the data model, plus a comparison of candidate measurement approaches with a recommendation. Ask me about any decision you cannot infer."

*Output:* the agent first asked the decisions it needed: platform, inputs, and photo retention. It then produced a design document with user stories, acceptance criteria, a measurement table, an API contract and a data model. It also wrote a research brief comparing three measurement approaches.

*My part:* I answered the questions and chose the approach. I later rejected the optional "front-only mode" in the design and made both photos required, because circumferences need body depth.

**(2) Improving accuracy (prototyping)**
> *Prompt:* "Context: the geometric pipeline works end to end, but we have no ground-truth measurements to judge its accuracy. Task: (a) switch the app from the fake analyzer to the real backend; (b) build an evaluation with known true measurements and improve the measurement accuracy as far as the evidence supports. Constraints: keep a held-out set that is never used for training or tuning; the server must stay CPU-only with no extra ML runtime. Output: a benchmark report per measurement (before and after), and the changes made."

*Output:*
- A synthetic benchmark: 3D bodies from the Anny model, with true measurements sliced from the mesh.
- A learned correction model exported as a small JSON file. On held-out bodies, errors fell by 40–90 % per measurement.
- The benchmark also exposed bugs in the AI's own code: the waist row was too high, the neck was measured across the trapezius, and arm detection failed for most bodies.

**(3) Redesigning the results screen from user feedback (prototyping)**
> *Prompt:* "Context: after testing the results screen on the emulator, I found it too plain, and the clothing question (underwear / tight / loose) burdens the user. Task: (a) replace the plain list with a friendly body figure whose body parts can be tapped to show their measurement, with the key measurements always visible and body-shape insights directly below; (b) remove the clothing question and detect loose clothing automatically, warning the user when it is detected. Constraints: neutral, styling-only wording for insights; a figure per gender; apply the same components to My Profile. Output: the updated screens, the detection model with its evaluation, and updated tests and documents."

*Output:*
- A Canvas-drawn body figure per gender, with 5 pinned values and tappable parts.
- Body-shape insight cards.
- A loose-clothing detector trained on the synthetic data, evaluated on held-out bodies, which replaced the question.

**(4) Debugging a teammate's report (verification)**
> *Prompt:* "Context: a teammate reports that, in their local setup, analysis repeatedly fails for certain photos selected from the gallery, apparently related to the image's pixel dimensions. Task: reproduce the failure through both the server and the app, identify the root cause, and fix it. Constraints: the fix must not change measurement results; add a regression test that fails without the fix. Output: the root cause, the fix, and evidence that it works."

*Output:* the agent reproduced it and found the root cause: MediaPipe aborts the whole server process when the image width is not a multiple of 4. It padded images, confirmed that the measurements did not change, and added a regression test that fails without the fix. A follow-up full check (stress test) then found and fixed four more input problems.

### 4. What worked well

- **Speed with evidence.** A working end-to-end prototype was ready within the iteration: app, API, AI pipeline, CI and documents. Results came with numbers (tests, benchmark tables, CI runs) instead of "it should work".
- **Research depth.** The agent turned "is it accurate?" into a measurable question with a synthetic benchmark and held-out evaluation. Without real tape-measure data, I could not have done this alone in the time.
- **Root-cause debugging.** For the teammate's report, it reproduced the failure, narrowed it to a single condition (width not a multiple of 4), and proved the fix with a test that fails without it.
- **Asking before guessing.** On open-ended requests (the design, the accuracy display), it asked the decisions it needed rather than inventing them.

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

## Infrastructure and GitOps deployment(main branch - P6, P7, P15) — KiHwan Kim

### How AI tools were used

I used Codex to inspect the current infrastructure code and document the GitOps deployment flow. I configured and verified the Azure VM/K3s/Argo CD environment myself.

### Current deployment flow

```text
main branch
→ GitHub Actions backend release
→ GHCR backend image
→ Argo CD sync
→ K3s workload in team14 namespace
```

- Argo CD runs in the `argocd` namespace.
- The project backend runs in the `team14` namespace.
- `infra/argocd/team14.yaml` defines the Argo CD Application.
- It watches `main` (`targetRevision: main`) and deploys `infra/apps`.
- `infra/apps/backend.yaml` defines the backend Deployment and Service on port `8000`.
- `.github/workflows/backend-release.yaml` builds the backend image for `main` and publishes it to GHCR.

### AI contribution and my verification

| Task | AI contribution | My verification |
|---|---|---|
| Infrastructure inspection | Traced Argo CD, Kubernetes manifests, and GitHub Actions workflows. | Checked the actual VM/K3s/Argo CD state. |
| Namespace clarification | Distinguished `argocd` from `team14`. | Confirmed Argo CD and application workloads are separated. |
| Deployment analysis | Identified that only `main → team14` is currently configured. | Verified this against the repository and deployment setup. |
| Troubleshooting | Helped separate local Android/backend/database errors from cluster deployment issues. | Checked logs and runtime behavior directly. |

### Reflection

The current codebase contains one automated GitOps deployment path: `main → team14`. Argo CD is managed separately in `argocd`. I used AI to analyze and document the configuration, but verified deployment status directly in the Azure VM and K3s cluster.

## Other members

> **TODO (owners):** each member's tasks, representative prompts and outputs, verification, reflection.
