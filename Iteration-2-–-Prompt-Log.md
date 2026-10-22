# Iteration 2 – Prompt Log

Selected prompt log for the [[AI Collaboration Report – Iteration 2]] (2026-10-07 ~ 2026-10-22). Dates and times are KST.

- Korean prompts are edited summaries of actual messages: spelling, informal wording and long attachments are normalized or shortened while preserving the technical intent. They are not verbatim transcripts.
- Outcomes are retrospective summaries. A cited commit can include corrections made in subsequent turns.
- Omitted: one-word confirmations, routine commit/push commands, account/credential values, personal file paths, unlock replies, general concept questions and drafts of team-chat messages.

---

## Hyeon U Jeong — Codex (OpenAI), login and onboarding

The following 16 selected entries focus on requirements, implementation and real-device feedback. Entry IDs retain their original numbering after selection. Times are taken from the original session record; all dates are in 2026. Codex had repository/terminal access and could operate the connected Android app. I supplied product decisions and device feedback, approved the visual direction, and decided when work could be published.

### Planning and schema

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| L01 | 10-14 11:48 | 소셜 로그인 없이 회원가입·기존 계정 로그인을 제공하고, 사용자 정보는 최소한으로 수집해주세요. 가능하면 앱을 다시 열어도 로그인 상태를 유지하도록 해주세요. | Set the initial scope. Later design used app-specific ID/password accounts and a fixed 30-day session; this message did not itself implement authentication. |
| L02 | 10-16 02:58 | 마이프로필에서 로그인 버튼을 누르면 아이디·비밀번호·로그인 버튼이 있는 창을 열고 회원가입 링크를 제공해주세요. 비로그인은 안내문을 표시하고 로컬에 저장하게 해주세요. | Defined the guest/account entry flow and local-only guest persistence. Recovery/social login and extra required personal information were excluded in the following clarification. |
| L04 | 10-16 03:08 | 기존 로컬 저장과 신규 DB가 충돌하면 신규 구현을 우선해주세요. 기존 DB 호환성만을 위해 불필요한 파일이나 이중 저장 구조를 추가하지 마세요. | Recorded the priority in feature instructions; the resulting guest/account snapshot store did not introduce a parallel legacy compatibility store. |
| L06 | 10-16 03:17 | 기존 데이터는 보존할 필요가 없습니다. 로컬 데이터를 가져오고, 계정과 겹치면 교체 여부를 확인하도록 해주세요. | Authorized the transition cleanup and conflict-review direction. The implementation removes legacy unowned rows during migration; this is not a policy to delete newly created user data. |

### Onboarding scope and style profile

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| L07 | 10-16 03:23 | 참고 화면처럼 8페이지 온보딩을 로컬 저장에 연결하고 로그인은 사용자가 원할 때 하도록 해주세요. 마이프로필에는 스타일 프로필을 표시하고 체형 분석은 버튼을 눌러 별도 화면에서 보게 해주세요. | Added optional onboarding to this feature's scope and separated its completion/style data from the existence of body measurements. It was implemented later in [ea4bbb4](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/ea4bbb4). |
| L08 | 10-16 03:26 | 자주 입는 컬러는 처음에 비워두고 사용자가 저장한 값만 DB에 저장해주세요. 체형 정보는 체형 밸런스 참고에서 열도록 해주세요. | Confirmed empty initial colors and the body-details entry. No sample colors or wardrobe-derived palette were prefilled. |

### Authentication and local persistence

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| L10 | 10-16 04:10 | 입력 검증과 로그인 시도 제한을 추가해주세요. 5회 이상 실패하거나 짧은 시간에 반복할 때 제한하고, 프로필 요청의 입력 가짓수도 제한해주세요. | Implemented five failures in five minutes → five-minute ID lock, shared authentication IP limits, bounded JSON and allowed profile values; [81ca2f5](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/81ca2f5). |
| L12 | 10-16 04:44 | 연결한 폰에서 확인할 수 있도록 서버와 DB를 실행하고 로컬 테스트 데이터를 넣어주세요. | Applied the local setup and populated disposable sample data for phone verification. These test records were not committed as application data. |
| L15 | 10-16 05:25 | 비밀번호 확인 오류를 고친 뒤 가입하면 로그인 응답을 읽지 못한다고 나옵니다. 다시 가입하면 이미 존재하는 아이디라고 하고 로그인도 되지 않습니다. 원인을 확인하고 수정해주세요. | Reproduced successful account creation followed by an app parsing failure. Replaced the expiry parser with offset-aware parsing and added real-response-format regression checks; [7715550](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/7715550). |

### Manual imports and profile interaction

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| L17 | 10-16 06:20 | 로그인할 때 가져오기 창을 자동으로 띄우지 말고, 로그인한 뒤 사용자가 필요할 때 직접 눌러 가져오도록 바꿔주세요. | Changed the trigger to a separate manual action. Account data loads on login; guest upload waits for explicit consent. |
| L18 | 10-16 06:26 | 가져오기 아이콘을 로그아웃 아래에 두고, 누르면 개수와 취소·가져오기가 있는 팝업을 표시해주세요. 핏·무드·컬러의 중복 취소 버튼도 정리해주세요. | Added the count/consent interaction and simplified editor controls. The requested icon placement was subsequently moved beside the My Profile title. |

### Eight-step onboarding and phone feedback

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| L21 | 10-16 07:24 | 테스트 사진을 갤러리에 넣은 뒤, 현재 연결된 테스트 DB와 앱을 초기화해서 온보딩부터 확인할 수 있게 해주세요. | Prepared a first-run device test with explicit reset authorization. This did not authorize automatic deletion of later production user data. |
| L22 | 10-16 07:29 | Step 1은 시작하기 위·로그인 아래로 배치해주세요. Step 2는 처음부터 레귤러를 강제 선택하지 말고 자유롭게 선택하게 하되, 아무것도 고르지 않고 다음을 누르면 레귤러를 적용해주세요. 이번 작업 부분의 폰트와 디자인도 시안에 맞춰주세요. | Persisted an empty fit draft, applied regular on continue, and aligned selection marks, typography and the bold StyleMate login wordmark; [ea4bbb4](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/ea4bbb4). |

### Step 6 layout feedback

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| L26 | 10-16 09:01 | Step 6 옷장 등록 현황의 진행바를 제거해주세요. 서버 연결과 측정점 서버 오류도 확인해주세요. | Distinguished the extra wardrobe progress bar from the shared step indicator. Investigated local USB/server connectivity; the count-layout correction followed in L27–L28, without redesigning landmark inference. |
| L27 | 10-16 09:10 | 내 옷장 전체 개수 제목을 없애고 상의·하의·신발의 현재 개수와 목표를 한 줄에 보여주세요. | Removed the total-count heading and retained category-level counts; the visual separator/width feedback followed in L28. |
| L28 | 10-16 09:13 | 구분자는 문자로 넣지 말고 시각적인 선으로 표시하며, 세 항목이 가로 화면을 넓게 사용하도록 해주세요. | Used equal-width columns and actual vertical dividers. Updated the existing onboarding assertions and checked the final phone layout; [490fcab](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/490fcab). |

---

## Dongkun Moon — Claude Code (Claude Opus 5.5), outfit recommendation (P20, P21) and testing (P29)

The 63 entries below cover the recommendation work, the real-phone test for the demo video, the documentation, and the end-of-iteration work: branch clean-up, wiki diagrams, code reviews, and the coverage tooling with the Testing Documentation (P29). The groundwork on 10-07 and 10-08 is included because it fed directly into P20 and is not part of the Iteration 1 report. Claude Code worked in the local repository: it could read and edit files, run tests and scripts, build the app, and drive the emulator and my phone over USB. It drafted every issue and PR, and I read each one before it was posted.

> **Note:** Each row matches one prompt I sent at that time; the request and the outcome are unchanged. Also omitted: questions about the schedule sheet and the midterm slides, and the API key I configured.

### Groundwork (10-07 – 10-08, before Iteration 2)

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| R01 | 10-07 17:12 | "Propose a database schema for the app. Start from the existing table and add what the coming features (body profile, outfits) need. Treat it as a proposal for the team; do not change any code." | Proposal for user, garment and outfit tables, with the gaps to close first (e.g. garments had no owner). No code changed. |
| R02 | 10-07 18:48 | "Context: the team may not build the chat feature. Task: (1) review the whole `develop` branch; (2) using our body analysis model, work out how the app should recommend clothes for a given body, and look for related models." | Review of `develop`; body-profile fixes on a local branch (profile kept on the device, crash and upload fixes), later shipped in PR #25 as [6d2924a](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/6d2924a) |
| R03 | 10-07 19:28 | "Undo the change that maps the preferred styles and fit to the wardrobe's codes; I have a different approach in mind. Keep the other fixes." | Reverted; the other three fixes stayed |
| R04 | 10-08 00:27 | "Context: the inputs are the user's body measurements, fit preference (regular, slim, …) and the clothes they own; the K-Fashion dataset (AI Hub) will be the garment database. Task: decide what criteria each garment should be scored on, and find out whether a model that produces such scores already exists." | No public model covers body, fit, wardrobe and season together (OutfitTransformer and ViBA-Net reviewed); plan to combine rules with compatibility learned from K-Fashion outfits |
| R05 | 10-08 01:06 | "Here are the downloaded K-Fashion files. Inspect all of them and report what we can use." | 1,088,781 photos and 1.73 M labelled garments; about 580,000 outfits with two or more garments; almost no men's clothing |
| R06 | 10-08 01:37 | "Show one example of the final recommendation screen a user would see." | A home-tab mock-up ("오늘의 코디") with real K-Fashion garments, scores and reasons |
| R07 | 10-08 02:02 | "Now solve these problems yourself and build one local test page to try the solution." | Local engine and test page on K-Fashion data: cut-out cleaning, de-duplication, PMI compatibility (FITB 44 %, chance 25 %), size advice from fit labels, weather rules; kept out of git |

### Recommendation design (10-10 – 10-12)

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| R08 | 10-10 23:49 | "Context: `[생략: TA notice — gemini-3.5-flash allows 5 requests per minute and 20 per day on the free plan; use a flash-lite model]`. Task: tell me what we need to change." | Nothing to change: chat parsing already used `gemini-3.1-flash-lite`; image generation (try-on) has no free quota at all |
| R09 | 10-10 23:52 | "When I give feedback in the test page's chat, do the garment scores change in real time?" | Taste weights change at once; scores are recomputed on the next request |
| R10 | 10-11 00:53 | "Context: a teammate shared a Jev demo (choosing clothes from a user's wardrobe and virtual try-on); another proposed a masked-token model over the K-Fashion labels `[생략: preprocessing proposal]`; I suggest rules for body shape, outfit compatibility, real-time weather and colour. Task: first research Jev and use as much of its approach as possible; then combine these ideas into a local test page and explain the method. Also suggest anything we have not considered." | `/stylist` test page with Jev-style per-slot decisions, 45 body-shape rules with sources, live weather, and the teammate's masked transformer trained on 352,673 outfits (FITB: PMI 44.8 %, masked 45.4 %, both 50.1 %) |
| R11 | 10-12 14:14 | "How does Jev's algorithm work?" | Public facts separated from guesses: a decision-only model with calibrated probabilities over fixed options; the architecture is not published |
| R12 | 10-12 15:59 | "Explain how the garment labels were preprocessed into tokens." | Seven-step explanation: cleaning, de-duplication, season token, tokens, vocabulary, masking |
| R13 | 10-12 16:02 | "Export the JSON right after preprocessing." | `export_preprocessed.py`: a step-by-step sample and the full train/val files (352,673 / 95,070 outfits), kept outside git |
| R14 | 10-12 16:11 | "Explain how the chat feature's prompt to Gemini works." | Gemini only turns a message into structured taste events (JSON schema); our engine does the scoring |
| R15 | 10-12 16:42 | "List the outfit rules we currently apply (colour, design, …)." | Rules for colour harmony, learned co-occurrence, body shape, fit and weather |

### Integration into the app (P20, P21)

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| R16 | 10-12 16:49 | "Context: Iteration 2 has started (PM: Kihwan; Hyeon U: login and onboarding; me: the recommendation system and retraining on outfits that have both a top and a bottom; Juhyeon: chat). Database: a user table for the body profile; a clothes table whose fit is computed from the garment's measurements and the user's body and can be corrected before saving; an outfit table, schema up to you. Task: move the model from our test server into the app on a new branch. Constraints: K-Fashion is training data only; recommendations come from the garments the user has registered; label each new garment from its measurements and the body profile and let the user review the labels before saving; reuse Hyeon U's registration screen; follow the attached mock-up's style; leave chat out (Juhyeon builds it on a separate page)." | Branch with 5 commits: garment labels, outfit tables and API, home "오늘의 코디" and 코디북, retraining comparison (48.5 % vs 48.8 %, existing model kept), docs |
| R17 | 10-12 22:04 | "Correction: recommending from the user's own wardrobe was always the goal; I had misread it. Recommending outside garments is a later, optional feature. Update only the issue text. Question: does Hyeon U's garment-measurement flow need changes too? Which attributes (colour, design, style, …) should be checked when the photo is taken?" | Issue text corrected; the measurement points need no change; list of attributes and where each can come from |
| R18 | 10-12 23:05 | "Must the user enter all of these attributes by hand, or can we detect them when the photo is taken?" | Most can come from the same Gemini call, but the back photo hides necklines, prints and details; blend, thickness and stretch cannot be seen |
| R19 | 10-12 23:14 | "How far has Hyeon U implemented the wardrobe?" | Summary of the merged wardrobe flow (AR capture, HRNet points, Gemini name/category/colour, editor) and what is missing |
| R20 | 10-12 23:28 | "Context: `[생략: my two proposals to Hyeon U about the duplicated fit field and the AR garment type]`. Explain what they mean; I don't follow them." | Two fit controls could show different values; the AR garment type was discarded after measuring |
| R21 | 10-12 23:33 | "Implement now and tell Hyeon U afterwards: (1) add a front photo; (2) let the same Gemini call suggest the subcategory, styles and details; (3) merge the two fit controls into one; (4) pass on the garment type chosen during AR capture instead of discarding it; (5) finally, verify the whole app for errors." | After three clarifying questions: front photo for tops and outerwear, Gemini suggestions incl. visible materials, one fit control, AR type passed on ([eefd936](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/eefd936), [3982c35](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/3982c35)); 135 pytest, 54 Django, 60 Android unit and 23 UI tests passed |
| R22 | 10-13 00:39 | "Create the issue, push the branch and open the PR as drafted." | [Issue #24](https://github.com/snuhcs-course/swpp-2026-project-team-14/issues/24), [PR #25](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/25) |
| R23 | 10-13 00:52 | "Check the CI results and fix any failure." | All three CI jobs passed |
| R24 | 10-13 00:58 | "Context: `[생략: Iteration 2 schedule]`; P20 and P21 are my tasks. Task: align the issue and the PR with them." | Titles and sections split into P20 and P21, following the team's P-number format |
| R25 | 10-13 03:33 | "Context: Hyeon U replied `[생략: keep the front photo, skip care-label photos; are terms such as X스트랩 and 니트꽈베기 K-Fashion labels?]`. Task: suggest an answer and anything we should change." | Both terms are K-Fashion labels (278 and 3,721 uses); found the 하운즈 투스 no-break-space mismatch; suggested display names |
| R26 | 10-13 03:38 | "Check whether Hyeon U has already pushed fixes on GitHub." | He had: [28942eb](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/28942eb) fixed five label/model mismatches, and PR #25 was merged into `develop` |
| R27 | 10-13 03:40 | "Skip the display names; close issue #24 and update my local branch." | Issue #24 closed; local `develop` at [b3acbc5](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/b3acbc5) |

### Men's training data (10-13)

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| R28 | 10-13 03:44 | "Context: our model is trained only on women's clothing. Task: as a separate test, check whether men's clothing can be learned from labelled data in the same way. First check whether crawling, preprocessing and labelling Musinsa data is feasible; if not, find another source of men's clothing data our model can learn from." | Musinsa ruled out (robots.txt blocks crawlers; terms and database rights). AI Hub "연도별 패션 선호도" (40,868 men's photos) chosen, with Gemini labelling checked against K-Fashion labels first. Scripts kept outside git; waiting for the AI Hub application |

### Real-phone test for the demo video (10-17)

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| R29 | 10-17 16:40 | "I want to test the current GitHub repository locally to record a demo video. How do I do this?" | Setup steps; the missing database and Gemini key identified |
| R30 | 10-17 16:41 | "Set up the local SQLite settings, start the backend and the emulator, and install the app." | Backend on an empty SQLite database (settings outside the repo); app installed on the emulator |
| R31 | 10-17 16:58 | "Tell me which photos and values to enter at each step of the demo." | Inputs per screen; AR capture needs a real phone |
| R32 | 10-17 17:04 | "I will register clothes on my real phone; connect the phone to the server instead." | Galaxy S22 connected over USB, latest debug build installed |
| R33 | 10-17 17:05 | "Context: Kihwan asks whether guest and login code are mixed, with one extra API each, and plans to delete the guest APIs before deploying. Task: check the code." | Both paths were intended in PR #26; the app called the guest APIs before login |
| R34 | 10-17 17:08 | "What should I enter for weight?" | Leave it empty: the synthetic demo bodies have no true weight (correcting its earlier "55 kg" suggestion) |
| R35 | 10-17 17:14 | "Garment analysis takes too long; find out why." | HRNet model missing locally (it is created at Docker build); Gemini taking 11–30 s or timing out |
| R36 | 10-17 17:48 | "Install the HRNet model and restart the server; increase the Gemini timeout." | Model installed (1.4 s per image); timeout 30 → 40 s in local settings only |
| R37 | 10-17 17:57 | "Analysis keeps failing; what is the problem?" | Gemini "high demand" (503) and timeouts; app, server, key and connection fine |
| R38 | 10-17 18:06 | "Switch only the local dev settings to `gemini-3.5-flash-lite` and restart the server." | 1.6 s per analysis; team code unchanged |
| R39 | 10-17 18:07 | "Can garments be analysed without the Gemini key, using only our local code?" | Three options (rule-based, CLIP, trained classifier) with their effort; Gemini kept for now |
| R40 | 10-17 18:09 | "Only the shoulder width is filled in automatically and I type the rest. Is that expected?" | No: the phone had not reached the server during those captures; HRNet fills a measurement only when all its points are confident |
| R41 | 10-17 18:14 | "I added a garment with 촬영하기. Check the server log and the points HRNet found." | Automatic measurement worked; one value (cuff 81 cm) flagged as wrong |
| R42 | 10-17 18:15 | "Create test pictures for my wardrobe that look like what I captured, as many garments as possible, and put them in my phone's gallery as well." | 50 test garment photos added to the phone's gallery (local only) |
| R43 | 10-17 20:42 | "I don't see the clothes in my 옷장." | The photos had only been copied to the gallery; 49 garments then registered through the API (51 in total) |
| R44 | 10-17 21:24 | "Is the app still analysing the clothes? I see none." | The server had stopped and the USB link had reset; both restored |

### Documentation (10-19 – 10-20)

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| R45 | 10-19 15:59 | "Context: `[생략: course guidelines, lecture notes, our iteration folders and the team chat export]`. Task: organise this material for the project, then compare it with the repository and list what is still missing for Iteration 2." | Status review; the Requirements and Design pages were then updated (Requirements 0.5–0.6, Design 0.4–0.5) |
| R46 | 10-20 13:16 | "Why do we need to back-merge `main` into `develop`? Did you check what the team agreed in our chat?" | It had relied on a note an earlier session wrote, not on a team decision; the proposal was dropped |
| R47 | 10-20 13:20 | "Is PR #27 what you are describing? That is my teammate's work, not mine; do not change anything there." | Confirmed PR #27 is Kihwan's; nothing of his was changed |
| R48 | 10-20 13:30 | "`[생략: the agent's note that the §6.4 wireframes still show the earlier optional-login flow]` What is the problem with this?" | Four mismatches with the current flow; the §6.4 caption corrected |
| R49 | 10-20 15:08 | "Change Hyeon U's section of the report to match my layout: the section headings, 'Edited prompt' renamed to 'Prompt', the errors table under my heading and the closing heading." | Both sections in the same layout; Hyeon U's wording unchanged (report 0.3) |
| R50 | 10-20 15:11 | "`[생략: AI Collaboration Report guideline v1.1]` Does our report match this guideline?" | All six items present; the page length and the team summary left until every member has written their part |

### End of the iteration: branches, wiki, reviews and testing (10-21 – 10-22)

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| R51 | 10-21 21:37 | "Iteration 2 is wrapping up and I want to clean up the branches. List every branch we no longer need and who created it." | Merged branches listed with their authors; mine deleted on GitHub and on my PC, teammates' only after they agreed |
| R52 | 10-21 21:54 | "Do we have to delete the branches? Is there a way to keep them organised instead?" | Not required: keep them, archive them as tags or rename them; merged branches deleted because their PRs can restore them, `feature/chat` kept while PR #28 is open |
| R53 | 10-21 21:59 | "Create the `iteration-2-demo` branch." | Created from `main` (`0a3a216`) |
| R54 | 10-21 22:13 | "Context: `[생략: team chat export, course guidelines and the TA feedback of 10-21]`. Task: remove every member name from the wiki section headings; redraw all diagrams so that they read on a white background and attach PNGs; from the team chat, draft code reviews for my teammates in a short, natural tone, written in the past tense because the PRs are already merged; draft the schedule rows that follow from the feedback." | Names removed and the diagrams redrawn (wiki ed2e4f3); review drafts for six PRs; schedule rows drafted for the PM |
| R55 | 10-22 01:31 | "`[생략: Testing Documentation guideline and the testing lectures]` Post the code reviews in English. Then complete my wiki parts and the remaining Iteration 2 work, starting with testing according to these guidelines." | 12 review comments on PR #2, #18, #20, #26, #27 and #28; coverage.py and JaCoCo added; backend, JVM and emulator tests measured; a failing device test traced to a wrong label in the test ([#29](https://github.com/snuhcs-course/swpp-2026-project-team-14/issues/29)) |
| R56 | 10-22 02:10 | "Post the issue and the PR once they are in English. Fill the TO FILL cells that belong to me and revise my Testing Documentation to the guideline." | [PR #30](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/30) opened; Testing Documentation filled with targets, results and screenshots (wiki 2b9200c) |
| R57 | 10-22 02:20 | "Did I make all of the original diagrams?" | No: `git blame` showed that 5 of the 12 were mine and 7 were Hyeon U's |
| R58 | 10-22 02:25 | "Keep today's redraw only for my diagrams and put Hyeon U's back as they were, so that he can change them himself." | Hyeon U's seven diagrams and PNGs restored exactly (wiki abfc59c) |
| R59 | 10-22 02:31 | "My redrawn diagrams look unprofessional and unnatural, especially the lines. Check them properly and redraw them." | Hand-placed SVG layouts with right-angle connectors that do not cross; the overall and body analysis architectures updated to the current `main` (wiki b4fc1c4) |
| R60 | 10-22 15:58 | "`[생략: team chat with Kihwan's fixes to PR #30 and the proposed merge order]` Summarise again what I have to do." | Order: PR #30 into `develop`, then the chat PR updated and merged, then `develop` → `main` and the demo branch |
| R61 | 10-22 18:53 | "Leave a closing comment on PR #30, change its base to `develop`, merge it and close the issue. Update the AI report in our format, write the meeting log from yesterday's feedback, and make the coverage screenshots look like real screenshots." | PR #30 merged into `develop` as [bc54db0](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/bc54db0) with a merge commit; #29 closed; this log, the report and the Meeting Log updated; coverage screenshots retaken as browser-window captures of the merged `develop` |
| R62 | 10-22 19:12 | "Isn't test coverage done with the Test Coverage button on the right side of VS Code, not from HTML?" | Same tool: the button runs pytest with coverage.py, but it cannot include the 110 Django tests or the Android device tests, so the HTML reports stay as the evidence |
| R63 | 10-22 19:14 | "Then just use the coverage images we used before." | The first screenshots restored, with a note that the Android device-test and merged images come from the first run |

---

## Ki Hwan Kim — Codex (OpenAI), Claude Code (Claude Opus 5.5) infrastructure (PR #27) and testing follow-up (PR #30)

Codex was used for the PR #27 infrastructure and the PR #30 test fixes. On 10-22 the Codex session ran out of tokens, and the work continued in Claude Code.

### Infrastructure

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| K01 | 10-17 | "학교 서버에 K3s랑 ArgoCD 설치하는 명령어 알려줘." | Asked for hardware details first and sent inspection commands |
| K02 | 10-17 | "아니 자꾸 왜 서버 사양을 확인하려 하는거야... 텅빈 서버인데 k3s / argoCD 연동하는 명령어만 알려줘. 서버 사양 확인하는 명령어 말고, 설치하는 명령어만 줘." | Still mixed in inspection commands; I stopped and installed by hand |

### Testing Follow-Up
| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| K03 | 10-22 11:00 | "현재 추가된 Testing Coverage 관련 항목을 재실행해서 수치 맞는지 확인해주고, 또 카톡으로 담당자가 애뮬레이터로 기기 테스트를 돌려보니 OnboardingTest가 라벨 차이(키 (cm) *)라서 실패한다고 하는데, 이러한 테스트 충돌 부분에 대해서 알려주고 어떻게 재구성하면 될지 파일 수정 후 변경사항 나에게 보고해. 내가 보고 커밋할게." | Label `키 (cm) *` with `performScrollTo()`; `updated_at` set explicitly in the import test; exact-name filter for `R`/`BuildConfig`; committed as [bfe69cd](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/bfe69cd) (Codex) |
| K04 | 10-22 13:19 | "코드리뷰에서 backend-ci.yaml을 어떻게 수정하길 바라는거야?""모든 별개의 step으로 분류하라는 내용이야? 그렇다면, 새로운 backend-ci.yaml 을 적절한 job의 분리로 다시 구성해줘." | One `test` job kept (pytest and Django share one coverage file); tests and report split into steps with `!cancelled()` conditions; pushed as [886a814](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/886a814) |
| K05 | 10-22 13:30 | "28번 PR이랑 30번PR(맞나?) 둘이 origin 상태가 다른것 같은데, 맞아? 확인해주고 어떻게 해결해야 할지 알려줘." | Yes: PR #28 from the old `develop` (#26), PR #30 from `main` after #27; 4 conflicting files and a leftover guest path; merge order PR #30 → `develop`, sync #28, `develop` → `main` |

## Juhyeon Choi — Codex (OpenAI), conversational outfit editing (PR #28)

The following 16 selected entries cover preparation, interaction design, natural-language interpretation, implementation, real-use feedback, integration and testing for conversational outfit editing. Dates follow the approximate order of work in KST; exact message times were not available for this section. Codex could inspect and edit the repository and run local commands. I defined the interaction rules for conversational editing, decided how explicit UI locks and natural-language constraints should interact, tested the implemented behavior, reported mismatches between the intended and actual behavior, and directed the integration with the updated `develop` branch.

### Preparation and integration design

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| C01 | 10-18 | "채팅 UI와 Gemini 프롬프트 작업을 맡았습니다. 현재 추천 API, 코디 저장 방식과 홈 화면을 훑어보고 제가 연결해야 할 부분을 찾아주세요." | Reviewed the recommendation contract in `docs/recommendation/api.md`, the outfit save API and the home entry point. This was a review, not an implementation request. |
| C02 | 10-19 | "채팅 기능을 직접 확인할 수 있도록 로컬 데이터베이스에 샘플 옷과 체형 정보를 넣어주세요." | Prepared disposable local data for trying recommendations and chat edits. The sample records were not application data committed to the repository. |
| C03 | 10-19 | "현재 추천 시스템이 코디를 어떤 형태로 반환하고 저장하는지 확인해주세요. 채팅에서 코디를 수정할 때 별도 추천 로직을 만들지 않고 기존 추천 엔진을 재사용하려면 어떤 정보를 넘겨야 하는지도 정리해주세요." | Traced the existing recommendation flow and identified the current outfit, wardrobe and edit constraints as the main integration points. The chat feature would reuse the recommendation engine rather than introduce a separate recommendation algorithm. |

### Conversational editing design

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| C04 | 10-20 | "‘대화로 수정하기’ 버튼이 보이지 않습니다. 홈에서 현재 코디를 채팅으로 가져오는 흐름을 확인하고, 채팅 UI를 어떻게 구성할지 자세히 계획해주세요." | Defined the home-to-chat flow and the display of the current outfit, conversation, revised outfit, loading, errors and retry. |
| C05 | 10-20 | "유지하고 싶은 옷은 사용자가 직접 터치해서 잠그게 해주세요. 타이핑할 내용은 최대한 줄이고, 채팅으로도 수정할 수 있어야 합니다." | Established tap-to-lock as the persistent keep control and added quick editing choices alongside free text in the chat design. |
| C06 | 10-20 | "채팅 요청을 바로 새로운 코디로 생성하지 말고 기존 추천 시스템이 사용할 수 있는 조건으로 해석해주세요. ‘상의만 밝게’, ‘바지는 그대로’, ‘출근용으로 바꿔줘’처럼 수정 대상, 유지 대상, 스타일 조건이 다른 요청을 구분할 수 있어야 합니다." | Defined structured edit intents for target garments, keep constraints and style or taste conditions. The language model interprets free text, while the existing recommendation engine remains responsible for selecting garments. |
| C07 | 10-20 | "버튼으로 명확하게 고른 수정 방향까지 매번 모델에 보낼 필요는 없을 것 같습니다. 버튼 선택은 바로 추천 조건으로 사용하고, 자유롭게 입력한 문장만 모델이 해석하도록 분리할 수 있는지 확인해주세요." | Separated deterministic quick actions from free-text interpretation. Button-only edits can be converted directly into recommendation constraints without a model request. |
| C08 | 10-20 | "화면에서 직접 잠근 옷은 다음 대화에서도 유지하되, ‘바지는 그대로’처럼 채팅에서 말한 유지 요청은 그 수정에만 적용되게 해주세요. 직접 잠근 상태와 대화에서 나온 일회성 조건을 구분해야 합니다." | Defined persistent UI locks separately from per-request natural-language keep constraints so that conversational instructions would not automatically become persistent UI state. |

### Implementation and real-use feedback

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| C09 | 10-21 | "앞서 정한 흐름을 채팅 화면에 반영해주세요. 직접 잠근 옷은 유지하고, 버튼으로 선택한 수정 방향과 자연어 요청은 기존 추천 엔진에 전달할 수정 조건으로 사용해주세요." | Connected the Android chat screen, structured Gemini/OpenRouter intent extraction and the existing wardrobe recommendation engine; [aa5d2ea](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/aa5d2ea), [6c578e2](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/6c578e2), [a6477af](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/a6477af). |
| C10 | 10-21 | "API 키가 없을 때 기본 표현만 해석하는 별도 경로는 신경 쓰지 않아도 됩니다. 대신 모델 요청이 실패했을 때 현재 코디를 잃지 않고 다시 시도할 수 있게 해주세요." | Kept free-text interpretation on the configured model path; model failures produce a retryable error, while button-only requests do not require a model call. |
| C11 | 10-21 | "지금 구현된 채팅을 실제 사용 흐름처럼 여러 번 이어서 확인해주세요. ‘상의만 밝게’ → ‘바지는 그대로’ → 잠금 해제 → 다른 수정 요청처럼 이전 대화가 다음 수정에 잘못 영향을 주는 경우가 있는지도 봐주세요." | Multi-turn editing exposed a state problem in which a previous keep instruction could affect later edits even after the visible lock had been removed. |
| C12 | 10-21 | "하의를 잠그라고 한 적이 없는데 계속 잠깁니다. 잠금을 풀고 다음 대화를 넣어도 다시 잠기니, 실제 대화 내용을 보고 원인을 확인해주세요. 이전 메시지가 현재 잠금 상태를 다시 덮어쓰면 안 됩니다." | Revised the distinction between a tapped lock and a text instruction. Only the current UI lock state persists; “바지는 그대로” applies to that edit, and earlier messages cannot restore an unlocked garment. |

### Integration with `develop`

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| C13 | 10-22 | "최신 `develop`에서 로그인과 wardrobe 데이터 흐름이 바뀌었으니 바로 합치기 전에 제 채팅 기능과 충돌할 부분을 확인해주세요. 특히 현재 코디와 사용자의 옷장을 가져오는 경로를 봐주세요." | Reviewed the updated authentication and wardrobe paths before integration and identified account/guest data handling that required adjustment in the chat branch. |
| C14 | 10-22 | "PR #30이 들어간 최신 `develop`을 제 PR #28 브랜치에 반영해주세요. 로그인한 사용자의 옷장에서 추천을 불러오고 채팅으로 수정하는 흐름이 기존 기능과 함께 동작하는지도 확인해주세요." | Updated the chat branch against `develop` and adjusted account and guest wardrobe handling; [84689d3](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/84689d3), [PR #28](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/28). |

### Testing and documentation

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| C15 | 10-22 | "채팅 테스트와 coverage 결과를 Testing Documentation에 적을 수 있게 정리해주세요. 각 결과가 어떤 테스트 범위에서 나온 것인지도 구분해주세요." | Added the chat testing and coverage section to the Testing Documentation, with the scope of each reported result stated separately. |