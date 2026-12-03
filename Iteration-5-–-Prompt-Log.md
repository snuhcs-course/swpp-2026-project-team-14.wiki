# Iteration 5 – Prompt Log

Selected prompt log for the [[AI Collaboration Report – Iteration 5]] (2026-11-21 ~ 2026-12-04). Dates and times are KST.

- Outcomes are retrospective summaries. A cited commit can include corrections made in subsequent turns.
- Omitted: one-word confirmations, routine commit/push commands, account/credential values, personal file paths and general concept questions.

---

## Ki Hwan Kim — Claude Code (Claude Opus 5.5), issues #103 and #106

### Issue #103 · Server alerting and recovery

| ID | Date | Prompt (edited) | Outcome |
|---|---|---|---|
| A01 | 11-26 | "코드만 읽고, 장애 자동 복구가 가능한지와 Prometheus–Alertmanager–카카오톡 흐름에서 어떤 인프라에 어떤 메트릭으로 alert를 걸지 검토해줘." | Read `infra/apps` and the backend: one node, one backend replica, `/healthz/` without a DB check, Gunicorn thread exhaustion leading to liveness restarts. Proposed rules across seven layers (too broad, see A02). |
| A02 | 11-26 | "모든 메트릭이 아니라 장애 판단에 필수인 것만 추려줘." | Reduced to external availability, 5xx ratio, `mysql_up` and node disk, with the purpose of each. |
| A03 | 11-26 | "Prometheus는 클러스터 내부에서 수집하는 거 아니야? 각 인프라 생존 여부 + 필수 메트릭으로 다시." | The AI had planned to probe the public URL from inside the cluster (hairpin). Switched to in-cluster sources: 5 liveness rules and 3 essential rules, no blackbox exporter. |
| A04 | 11-26 | "failover가 가능하면 만들고, 아니면 백업 주기 + 알람 + restore 수준으로 구상해줘." | Failover ruled out (single node, A–B traffic blocked, fixed app host). Proposed daily backups and a restore runbook; the external Watchdog was dropped because there is no external server. |
| A05 | 11-26 | "사진 백업은 1개, 주기는 하루, Prometheus 보관은 1시간. MySQL은 앱 계정 재사용." | Final scope: DB dump kept 7, photo archive kept 1, 1-hour retention in emptyDir, no root password. |
| A06 | 11-26 | "구현하고 무엇을 바꿨는지 보고해줘." | Backup CronJobs, exporters, Prometheus rules, Alertmanager, kakao-notifier, Argo CD Application and runbook; checked with kubeconform, promtool, amtool and rule unit tests. [05d2a77](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/05d2a77). |
| A07 | 11-26 | "로직을 다시 점검해줘. 코드는 고치지 말고." | Found three of its own errors: CronJob schedule assumed UTC, `BackupFailed` cannot fire before a first success, `mountPropagation` fails on LXC. Fixed after approval with `timeZone: Asia/Seoul` and `BackupJobFailed`. [004e19a](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/004e19a). |
| A08 | 11-26 | "카톡 전송 때 어떤 시크릿이 어떤 API에 쓰이는지 알기 쉽게 정리해줘." | Explained the REST API key → refresh token → access token → "send to me" flow and the single-recipient limit; written up in [[Server Alerting and Recovery]]. |

### Issue #106 · In-app satisfaction ratings

| ID | Date | Prompt (edited) | Outcome |
|---|---|---|---|
| R01 | 11-26 | "홈 코디추천·의상등록·이미지생성 때 가끔 대기시간·완성도·편의성(0~5점) 별점 창을 띄우고, userId/작업명/별점을 CSV로 받아보고 싶어. userId FK를 가진 추천 메트릭 테이블을 생각 중인데, 코드는 짜지 말고 설계만 해줘." | Read the backend and Android code and found the teammate's unmerged usage-telemetry branch (#99, later merged as #100: `UsageEvent`, the usage upload queue and `export_usage`). Proposed a `TaskRating` table in `apps/usage` linked to `UsageEvent.attempt_id`, so the measured duration of the same task could be joined to the wait score; a client-side first-use/probability/cooldown rule (30–100 %, 6–12 h); and a management-command CSV export with no HTTP read endpoint. Listed open decisions: 0–5 or 1–5, whether 이미지생성 meant virtual fitting, and whether the CSV should include login names. |
| R02 | 11-26 | "그럼 팀원 PR을 먼저 머지해야 해? 왜 머지가 먼저 필요하고, 그 PR의 어떤 정보가 필요한 거야?" | Listed the parts it would reuse (`apps/usage` and its migration `0001`, `attempt_id`, the collection API and validator, `UsageQueue`/WorkManager upload, the success points in the wardrobe and fitting code) and the risks of building on an unmerged branch (a second `0001` migration, mixed diffs, rebases). Drafted a message asking for the merge. After the design was simplified (R03–R05), the user pointed out that the new tables and decision logic were independent of #100; only the reused event API and queue remained. |
| R03 | 11-26 | "DB는 Metrics(userId FK, 작업명, 별점, 평가한 시각)와 NoSeen(userId FK, 작업명)으로 둬. 작업은 3개, 별점은 0~5 double, 탈퇴해도 Metrics 행은 남게. 별 5개를 드래그해서 0.5점 단위로. 작업할 때마다 (user_id, 작업명) 인덱스로 최근 평가를 조회해서, 지났으면 NoSeen을 보고 없으면 띄워줘. 체크박스 '같은 평가 다시 보지 않기'를 누르면 NoSeen에 넣어." | Restated the design and flagged what would not work as written: the period was given as both 12 and 24 hours (12 chosen); one score column for three scores (split into `wait_score`, `quality_score`, `convenience_score`); a database FK cannot keep rows of a deleted user (proposed `db_constraint=False` with `DO_NOTHING`, and `CASCADE` for NoSeen); a skip without a stored row would prompt again on every action (proposed a NULL-score row at prompt time); and the server-side check in each API would not match the asynchronous fitting result (proposed a separate prompt endpoint). |
| R04 | 11-26 | "같은 사용자가 여러 번 평가하면 각각 행으로 쌓아야 하니 인덱스는 (user_id, 작업명, timestamp)로. NoSeen을 먼저 확인하면 불필요한 NULL이 안 생기잖아? 그리고 체크박스 없이 건너뛴 건 다음에도 보겠다는 뜻이야. NoSeen은 UNIQUE 대신 (user_id, task)를 PK로 하면 안 돼?" | Agreed that ratings are appended and that `(user_id, task, rated_at)` serves the 12-hour range query. Explained that checking NoSeen first does not remove NULL rows, since they come from skips without the checkbox; with the user's rule that such a skip means "ask again", nothing is stored on a skip and NULL rows disappear. Clarified that the UNIQUE constraint applied only to `no_seen`, not to repeated ratings in `metrics`, and confirmed that Django 5.2's `CompositePrimaryKey` supports `(user_id, task)` as the PK (no FK may reference it; no admin support). |
| R05 | 11-26 | "이 API를 새로 만들겠다는 거야? 새로 만들 필요 없이 기존 서비스 로직을 수정하면 되잖아." | Dropped the proposed `GET /api/ratings/prompt` and `POST /api/ratings`. The decision is returned as `rating_prompt` in four existing responses (recommendation, garment save, worn-photo batch save, completed fitting job), and answers are sent as a `task_rating` event through the existing `POST /api/usage/events/` and the device's usage queue, which already provide authentication, offline retry and account separation. Noted the trade-off that the fitting flag is decided when the job completes, which can be hours before the user opens the result. |

---

## Dongkun Moon — Claude Code (Claude Opus 5.5), PR #94–#140

The 46 entries below cover the Iteration 5 feature feedback (#93, #95, #97), the 홈 save fix (#101), the wardrobe rail, stored cutouts and styled looks (#105, #108, #110), the virtual-fitting flow (#113), hold to spread and the region picker (#124), the alpha session and its follow-up (#129, #131, #133, #139). Claude Code worked in the local repository: it could read and edit files, run tests and scripts, run the local backend, build the app and drive the emulator and my phone over USB. It drafted every issue, PR, message and wiki change, and I read each one before it was posted. Account passwords, quiz-preparation questions and one-word confirmations are omitted.

### Setup and Iteration 5 feedback (11-21 – 11-24)

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| D01 | 11-21 16:26 | "My phone is connected. Install the current version of our app." | Installed over USB with the dummy wardrobe |
| D02 | 11-21 16:57 | "This zip is our One Store release. Reinstall from it and check that it works on its own, without the PC." | Release APK installed; checked on mobile data against the school server |
| D03 | 11-23 20:25 | "Iteration 5 has started. My items: login-only, a deeper look at the slowest flow (pipelining for fitting), chat validation, reasons after a chat edit, the refresh that keeps the same first outfit, fitting progress, no duplicate 코디북 saves, and emphasis in the recommendation evaluation document." | Issues #93, #95, #97; PRs [#94](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/94), [#96](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/96), [#98](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/98) |
| D04 | 11-23 20:51 | "Why did we have the guest import feature? What can it do?" | Explained it was the last guest-era path; removed in #96 |
| D05 | 11-24 02:59 | "Are we allowed to have a separate Recommendation Evaluation page in the wiki? Check what could be better, then draft a team message in paragraphs." | Page kept and linked from Testing §3.9; message drafted |
| D06 | 11-24 03:01 | "How did you do #94? Did you just add more randomness?" | No randomness: a small rank cost on the previous set's garments; scores unchanged |
| D07 | 11-24 13:24 | "Check the code reviews on my PRs, and double-check each PR against our app in the local environment." | Reviews answered; found the stale 홈 save state |
| D08 | 11-24 13:52 | "That 저장됨 bug is older than my PRs. I think the colour differs, so it may be fine, but check once more." | Same colours confirmed; fixed in [#102](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/102) |
| D09 | 11-24 14:32 | "Double-check the whole Testing Documentation and the Recommendation Evaluation so they look correct and professional." | Wiki 1c151bf, 255d3ec |

### Wardrobe rail, cutouts and styled looks (11-26)

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| D10 | 11-26 15:09 | "Check CI on all my open PRs and merge them." | #94, #96, #98, #102 merged |
| D11 | 11-26 15:34 | "Read this hand-off file first. I let another AI redesign the wardrobe UI in a copy without git. Port only that work into our repository; do not copy the whole folder." | Rail ported from the copy ([#107](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/107)) |
| D12 | 11-26 17:32 | "Also store a background-removed photo when a garment is first registered, by every path, with the same model we use for photo registration. The rail then loads it directly, and hanger fitting happens only when the rail loads. Plan the whole flow and build it." | [#109](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/109) |
| D13 | 11-26 18:37 | "The ivory slacks say the background cannot be removed, and the full-body photo is not analysed at all." | SegFormer label fix for lone garments and tolerant colour validation (5028157) |
| D14 | 11-26 20:24 | "I want the outfits on 홈 and in 코디북 to look like this too. Show me a few ideas as images." | Three mock-ups (A, B, C) |
| D15 | 11-26 21:38 | "Both B. Fix the proportions: the trousers are too big and the tee too small." | First rescaling |
| D16 | 11-26 21:54 | "The proportions are still very wrong. Look at it yourself: these are not clothes one person would wear." | One real scale per look from garment lengths (2c7d662, a6b0ca1, 4bdd588) |
| D17 | 11-26 22:50 | "Tilt outerwear, top and bottom slightly so it looks natural. And use a nicer notification sound; this one is irritating." | 8d47eda; a soft two-note chime generated for the app ([#112](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/112), [#114](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/114)) |

### Virtual-fitting flow (11-26 – 11-27)

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| D18 | 11-26 21:32 | "Design a modern fitting loading screen. Look up references for fitting and loading screens first, then show me options." | Three options shown on the emulator |
| D19 | 11-26 23:07 | "A finished fitting should show on its button, also in 코디북; saving during a fitting must not conflict. Could the scan line dress the person live as it comes down? Order the steps top, outer, bottom, or drop them for text." | Fitting status on both screens; a first live-dressing animation |
| D20 | 11-27 00:49 | "The live dressing looks terrible. I meant: the finished picture above the line, the picture before fitting below it. But first, can our fitting AI generate from top to bottom at all?" | It cannot (one image at once), so the finished image is revealed by a wipe (9953d69, fac4b29) |
| D21 | 11-27 01:39 | "Handle two or more fittings at once." | Card counts several fittings; at most 3 per account (3e2a67f) |
| D22 | 11-27 01:48 | "Let the finished card be swiped away, and show the latest result as its icon." | 74f6037 |
| D23 | 11-27 02:08 | "With 내 갤러리에서 고르기 nothing works: no card, and the photo behind the scan line is a garment photo. Also allow fitting again with another photo or person." | Private preview copy and 다른 사진이나 모델로 입혀보기 (f436af2) |
| D24 | 11-27 02:26 | "The old full-body photo shows behind the result, and a photo with no person produced a stranger. Fitting should not run without a person." | One shared frame; person check before paid calls (1aae24e, a22308e) |
| D25 | 11-27 02:40 | "The fitting owner agreed. Make the change, and update the #33 tests." | Results shared by garments (91a8819) |
| D26 | 11-27 02:53 | "Check CI, and try other bugs and odd garments." | Deleted garments and outfits with nothing to dress get their own messages |

### Hold to spread and the region picker (11-27)

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| D27 | 11-27 15:07 | "Check the merge order. Some garment details are hidden on 홈 and 코디북: spread the garments out when one is held, like the old version." | Hold to spread (069ad7b) |
| D28 | 11-27 15:32 | "Show a small, modern tip now and then on a screen the user stays on, without hiding anything. Also redesign the weather region picker; show some technical depth." | Tip and map picker (0170480, f7229c7) |
| D29 | 11-27 15:54 | "Look for existing models or services for places: more detailed locations, shown exactly on the map." | Nominatim search down to neighbourhoods and the real coastline (77639b5, f20f0c5) |
| D30 | 11-27 16:29 | "That initial-consonant example is a Korean swear word; use another and avoid slang. Enable Korean input on my emulator so I can test." | 416fd3d; Gboard 두벌식 on the emulator ([#125](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/125)) |

### Alpha session and follow-up (11-28 – 12-03)

| ID | Date · KST | Prompt | Outcome |
|---|---|---|---|
| D31 | 11-28 01:04 | "Learn the course's alpha-testing material first. Then fill in the notes of our alpha sheet as the course expects; tell me, without editing, if a scenario is missing." | Notes filled in; no scenario added |
| D32 | 11-30 15:38 | "Create tester1 to tester10 on the server as copies of our test account, with the whole dummy wardrobe, and easy passwords." | Ten accounts cloned for the alpha session |
| D33 | 11-30 17:11 | "A tester's chest came out at 106 cm instead of the mid-60s. Find who analysed between 15:43 and 17:00 and why." | The loose top was measured; another tester's profile save had been refused 26 times |
| D34 | 11-30 17:15 | "Build the fix, and ask gender, height and weight before the photos in the onboarding style. Find more ways to raise the accuracy, including open-source code." | Size estimate from BodyM and a real-people silhouette model (closed [#130](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/130)) |
| D35 | 12-01 13:03 | "From the alpha: chat should support '코디북 저장해줘'; tell the frame type (straight, wave, natural); reduce body-analysis errors; emphasise that body photos are deleted. Design them to fit our app." | Closed [#132](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/132) |
| D36 | 12-01 18:08 | "Check everything again. The tester's real chest is about 60.7 cm. Did you use BodyM in the app, and how? In #130 a 160 cm / 80 kg woman gets a 21 cm torso. Keep the original body-analysis screens, and make the offline screens clean." | Extrapolation fixed; screens restored; [#134](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/134) |
| D37 | 12-01 22:10 | "Height and weight should help the photo analysis, not only stand in when the photo is unreliable." | Silhouette model evaluated on BodyM; not deployed |
| D38 | 12-01 23:55 | "Users won't think to type 저장해줘. Add a way to save the chat outfit directly, without removing the typed request." | Save card under chat outfits (later removed, D40) |
| D39 | 12-02 16:27 | "We decided not to change the body-analysis model; the submission is too close. Put only the chat PR on the emulator." | Model unchanged |
| D40 | 12-02 22:05 | "The chat screen already has the star, so remove our save button and keep only saving by asking. Confirm the app still uses the original body model. Drop the body PR and carry over what can be kept, without redoing the testing or wiki." | #130 and #132 closed; [#137](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/137) and [#138](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/138) |
| D41 | 12-02 22:20 | "Analyse the HE, UAT and alpha sheets per stage: how much HE feedback we accepted and fixed, and how we responded to the alpha feedback." | Summary for the poster and Testing §5.5 |
| D42 | 12-02 23:17 | "Don't block users with strict measurement ranges; refuse only negative or absurd values. Very thin, large, short and tall people exist." | Wider ranges (98caaf9) |
| D43 | 12-02 23:31 | "Research which frame types exist besides straight, wave and natural, and add the frame-type insight and the deletion emphasis." | [#140](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/140) (294be06, 5e96587) |
| D44 | 12-03 00:44 | "Add the silhouette shape to the card too." | 4a30226 |
| D45 | 12-03 00:53 | "Smooth the outline into curves. On the photo input screen only, remove the 전송 – 치수 분석 – 즉시 삭제 steps; keep them on the capture guide." | 4d3876f |
| D46 | 12-03 01:42 | "Write all of our Iteration 5 parts in the wiki." | This report section, the prompt log and the Requirements, Design and Testing updates |

---

## Juhyeon Choi — OpenAI Codex, PR #136 and #151

Selected exchanges from 2026-11-30 to 2026-12-03. Korean prompts are edited for readability while preserving their original intent. Dates use the work-period range because individual message timestamps are unavailable. Outcomes summarize the resulting implementation, including follow-up corrections.

PR #136 established multiple-photo registration with per-photo review and recovery. The exchanges below document the requests and subsequent workflow refinements supported by the available conversation. Earlier prompts are not reconstructed from commit descriptions.

### Multiple-photo registration and combined processing

| ID | Date | Prompt (edited) | Outcome |
|---|---|---|---|
| J01 | 11-30–12-03 | “사진을 여러 장 선택해서 옷을 등록할 수 있도록 해 주세요.” | Established the multi-photo requirement. PR #136 provided selection of up to five photos with separate analysis results, selections, errors and saved state. This initially remained a per-photo review and registration flow. |
| J02 | 11-30–12-03 | “사진별 결과를 탭으로 나누지 말고 하나의 세로 목록에서 확인할 수 있게 해 주세요. 선택한 옷은 사진마다 생성 버튼을 누르지 않고 한 번에 생성할 수 있어야 합니다.” | Expanded the requirement to combined review and processing. Codex added `photos()`, `generateAll()` and `saveAll()` around the existing photo drafts and operations. Item actions in the combined list locate the owning photo through `focusItem()`. [`091aa51`](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/091aa51). |
| J03 | 11-30–12-03 | “온보딩의 옷 등록 단계에서는 단순히 다음으로 넘어가는 대신, 옷을 추가하는 동작으로 이어지도록 해 주세요.” | Changed the onboarding action toward actual registration. Subsequent revisions embedded the shared registration screen directly in onboarding instead of retaining a separate category-count introduction. The implementation reused the existing registration model. [`a98fe85`](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/a98fe85), [`dabe8ab`](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/dabe8ab). |
| J04 | 11-30–12-03 | “‘등록할 옷을 골라주세요’ 화면의 문구와 구성을 객관적으로 검토하고, 사용자가 다음 행동을 쉽게 이해할 수 있도록 개선해 주세요.” | After review and approval, Codex added direct photo selection, previews and removal before an explicit analysis action. An interaction test checks that selecting a photo causes no upload until analysis is requested. [`dabe8ab`](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/dabe8ab). |

The recovery details were Codex’s implementation contribution, not separate technical requirements dictated in these prompts. Batch operations retain photo-level state. A regression test makes the second photo’s save fail, retries, and checks that the first photo is not saved again. Existing item-level recovery remains necessary for partially generated results; batch generation does not automatically regenerate every failed item.

### Reusing existing design and reviewing the implemented flow

| ID | Date | Prompt (edited) | Outcome |
|---|---|---|---|
| J05 | 11-30–12-03 | “체형 결과에는 새로운 인체 도식 대신 MY 화면에서 이미 사용하는 참고 이미지를 재사용해 주세요.” | Codex reused `BodySummaryFigure` while retaining measurement review and editing. The image remains a reference rather than a reconstruction of the user. [`a98fe85`](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/a98fe85). |
| J06 | 11-30–12-03 | “체형 촬영 가이드와 온보딩 화면의 헤더 패딩과 정렬을 통일해 주세요.” | Updated shared header presentation and capture guidance. Reviewing the later screens revealed that consistency still needed to include the welcome screen’s reserved header space, addressed in J07. |
| J07 | 11-30–12-03 | “온보딩 첫 화면과 이후 단계의 상단 영역을 같은 위치에 맞추고, 모든 단계에서 건너뛰기와 나중에 하기를 제거해 주세요. 진행 표시는 이전 형식으로 돌려 주세요.” | Reserved the same header space on the welcome screen, removed Skip/Later actions and restored the `STEP 01 / 08` format. Added a UI check for consistent progress-indicator position across all eight steps. [`091aa51`](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/091aa51). |
| J08 | 11-30–12-03 | “홈의 새로 추천 버튼이 왜 위로 이동했는지 확인하고, 원래 위치로 옮겨 주세요.” | Checked the earlier layout change rather than attributing it to the current edit without evidence. Restored the action below `OutfitInformation`. [`091aa51`](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/091aa51). |
| J09 | 11-30–12-03 | “옷 이미지 생성 중에는 같은 안내 문구만 계속 표시하지 말고, 10초마다 문구가 하나씩 바뀌도록 해 주세요.” | Added four rotating generation messages while retaining the actual progress count. The rotation does not represent new backend stages or delay completion and errors. [`1fb7649`](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/1fb7649). |
