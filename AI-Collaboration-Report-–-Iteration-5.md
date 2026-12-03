# AI Collaboration Report – Iteration 5

## Document Revision History

| Version | Date | Author | Changes |
|---|---|---|---|
| 0.1 | 2026-11-26 | Ki Hwan Kim | Added the server alerting and recovery (issue #103) and in-app satisfaction ratings (issue #106) sections, based on the [[Iteration 5 – Prompt Log]] entries A01–A08 and R01–R05. |
| 0.2 | 2026-12-03 | Dongkun Moon | Added the feature feedback, garment display, fitting flow and alpha follow-up section (PR #94–#140), based on the [[Iteration 5 – Prompt Log]] entries D01–D46. |

---

## Server alerting and recovery (issue #103) — Ki Hwan Kim

| | |
|---|---|
| **Scope** | Failure metrics and KakaoTalk alerts (Prometheus, Alertmanager, kakao-notifier), daily MySQL and photo backups, recovery runbook and wiki page |
| **Tool / model** | Claude Code (Anthropic, Claude Opus 5.5) |
| **Period** | 2026-11-26 |
| **Work** | Issue [#103](https://github.com/snuhcs-course/swpp-2026-project-team-14/issues/103), branch `103-alert` (commits [05d2a77](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/05d2a77) and [004e19a](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/004e19a) (review fixes)) |
| **Full prompt log** | [[Iteration 5 – Prompt Log]] |

### a) Where AI was used

I used Claude Code to review the deployment for failure points, choose the alert metrics, write the monitoring and backup manifests with a KakaoTalk notifier, check them statically, and draft the runbook, the issue/PR body and the wiki page.

| Area | Files | Evidence |
|---|---|---|
| Failure analysis and metric selection | — (read `infra/apps`, `Dockerfile`, `config/views.py`) | A01–A05 |
| Backups | `infra/apps/backup.yaml` | [05d2a77](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/05d2a77), [004e19a](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/004e19a) |
| Monitoring stack | `infra/monitoring/` (Prometheus and rules, Alertmanager, kube-state-metrics, node-exporter), `infra/apps/mysqld-exporter.yaml`, `infra/argocd/monitoring.yaml` | [05d2a77](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/05d2a77) |
| KakaoTalk notifier | `infra/monitoring/kakao-notifier.yaml` (Python standard library, mounted from a ConfigMap) | [05d2a77](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/05d2a77) |
| Static checks | kubeconform (25 resources), `promtool check config/rules` and rule unit tests, `amtool check-config`, notifier test against a fake server | A06 |
| Documentation | `docs/deployment/monitoring.md`, [[Server Alerting and Recovery]], issue and PR body | A06, A08 |

**Deliberately not done by AI**
- I limited the alerts to metrics that decide a failure, and accepted that a lost node also stops the alerts instead of adding an external heartbeat.
- I set the backup scope (daily; 7 database dumps and 1 photo archive), the one-hour Prometheus retention and the reuse of the app database account.
- Creating `kakao-secret`, deploying and the failure test on the course server are done by hand.

### b) Prompt history

Representative prompts, as recorded in the [[Iteration 5 – Prompt Log]] (A01–A08).

### c) What AI did well

| Case | Evidence | Effect |
|---|---|---|
| Built the monitoring and alerting stack in the existing GitOps layout. | Prometheus, Alertmanager, exporters and the KakaoTalk notifier as plain manifests with an Argo CD Application; static checks passed (25 resources, 10 rules, Alertmanager config, notifier token refresh) | The whole path from metrics to KakaoTalk exists without a new image build or external service. |
| Chose the metrics by type, from the code. | Liveness (node, backend, MySQL, Traefik, scrape targets), essential (5xx ratio, restart loop, node disk) and backup rules; it found that `/healthz/` does not check the database and that thread exhaustion leads to liveness restarts | Each alert has a reason tied to this deployment, e.g. `MySQLDown` is needed because the probes cannot see the database. |
| Reviewed its own manifests before deployment. | A07 found three errors; fixed in [004e19a](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/004e19a) | Backups would otherwise have run at 19:00 KST, `BackupFailed` would have stayed silent and node-exporter might not have started. |

### d) Hallucinations and errors

| What the AI asserted | Why it was wrong | How it was caught | Cost |
|---|---|---|---|
| External availability should be measured by probing the public URL from inside the cluster (blackbox exporter). | Prometheus scrapes inside the cluster; a request from the cluster to its own public address (hairpin) may be blocked by or bypass the school gateway, so the result does not show what users see. | I asked whether Prometheus collects inside the cluster (A03). | The blackbox exporter was removed; backend availability is read from kube-state-metrics. |
| The first alert design covered seven layers with about 20 rules. | The task was to decide failures, not to observe everything; most rules were for diagnosis. | I asked for the essential metrics only (A02). | One more design round. |
| The backup schedule `0 19 * * *` runs at 04:00 KST because CronJobs use UTC; `BackupFailed` covers failed backups; node-exporter needs `mountPropagation`. | K3s interprets the schedule in the server's time zone; the last-success metric does not exist before the first success; the propagation setting can fail on the LXC host. | My no-edit review request (A07). | Fix commit [004e19a](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/004e19a): `timeZone: Asia/Seoul`, a new `BackupJobFailed` rule and no propagation. |

### e) Prompt revisions

**1. Scope of the alerts**

| | Prompt | Result |
|---|---|---|
| **Before** | "Prometheus–Alertmanager–카카오톡으로 갈 건데, 어떤 인프라에 alert 룰을 걸고 어떤 메트릭으로 장애를 판단하는 게 적절해?" | About 20 rules over seven layers, including diagnostic metrics. |
| **After** | "모든 메트릭이 아니라 장애 판단에 필수인 것만. 각 인프라 생존 여부 + 필수 메트릭으로." | Five liveness rules and three essential rules, later two backup rules. |

**Why it did not work:** The first prompt did not separate deciding a failure from monitoring, so the answer maximised coverage.

**2. Failover**

| | Prompt | Result |
|---|---|---|
| **Before** | "서버가 장애 났을 때 자동으로 복구해 주는 툴이 가능해?" | A general survey of recovery options (remediation webhooks, Argo Rollouts, autoscaling) and why most do not fit. |
| **After** | "가능하면 failover, 아니면 백업 주기를 세우고 알람을 받으면 restore 가능한 수준으로 구상해줘." | Failover ruled out with reasons, and a backup and restore plan within the single-node limits. |

**Why it did not work:** Without the fallback goal, the answer described options instead of a plan for this cluster.

### f) Manual fixes and why

| What I did by hand | Why |
|---|---|
| Fixed the backup counts and period, the Prometheus retention and the database account. | Disk use and operating effort on the shared 40 GiB disk are operating decisions. |
| Asked for a separate review pass before deployment. | The manifests could not be run against the course server from the AI environment. |
| Moved the alerting and recovery material into its own wiki page. | The team asked for one short page with the metrics, recovery and the Secret setup. |

### Takeaways for the final iteration
- State the purpose (decide a failure, not observe) and the environment limits (one node, no external server) in the first prompt.
- Ask the AI to review its own infrastructure code without editing it before anything is deployed.

---

## In-app satisfaction ratings (issue #106) — Ki Hwan Kim

| | |
|---|---|
| **Scope** | Star-rating dialog after recommendation, garment registration and virtual fitting; `metrics` / `no_seen` tables, prompt decision, CSV export, tests and wiki updates |
| **Tool / model** | Claude Code (Anthropic, Claude Opus 5.5) |
| **Period** | 2026-11-26 |
| **Work** | Issue [#106](https://github.com/snuhcs-course/swpp-2026-project-team-14/issues/106), branch `106-popup` (commit [d406d84](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/d406d84)) |
| **Full prompt log** | [[Iteration 5 – Prompt Log]] |

### a) Where AI was used

I used Claude Code to review my table design, connect it to the existing APIs and the usage queue, implement the backend and Android parts with tests, and update the Requirements, Design and Testing pages.

| Area | Files | Evidence |
|---|---|---|
| Design review | — | R01–R05 |
| Tables, decision and storage | `apps/usage/models.py`, `apps/usage/ratings.py`, `apps/usage/views.py`, migration `0002_metrics_no_seen.py` | [d406d84](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/d406d84) |
| `rating_prompt` in existing responses | `apps/outfits/views.py`, `apps/wardrobe/views.py`, `apps/wardrobe/worn_photo_views.py`, `apps/fittings/views.py` | [d406d84](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/d406d84) |
| CSV export | `apps/usage/management/commands/export_metrics.py` | [d406d84](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/d406d84) |
| Android dialog and triggers | `RatingPrompts.kt`, `RatingPrompt.kt`, `UsageMetrics.kt`, home, wardrobe, worn-photo and fitting files | [d406d84](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/d406d84) |
| Tests | `test_ratings.py` (15), `RatingPromptsTest.kt` (6) and two extended assertions | Testing Documentation §2.2 |
| Documentation | Requirements §4.7/§5.7, Design §9, Testing §2.2/§5.4, issue and PR body | wiki |

**Deliberately not done by AI**
- I designed the two tables, the 12-hour rule, keeping ratings after account deletion and the star-drag input.
- I decided that a skip without the checkbox means "ask again", that `no_seen` uses `(user_id, task)` as its primary key, and that the existing APIs are extended instead of adding new ones.
- I ran the Android tests and build on my PC; the device check is assigned to a teammate.

### b) Prompt history

Representative prompts, as recorded in the [[Iteration 5 – Prompt Log]] (R01–R05).

### c) What AI did well

| Case | Evidence | Effect |
|---|---|---|
| Found existing code to reuse. | Located the usage-telemetry work of #99/#100 and sent ratings through its event API and device queue | No new endpoint; offline retry and account separation came for free. |
| Checked my schema against the requirements. | R03: three score columns, an FK without a database constraint to keep rows after deletion, and the re-prompt problem of skips | The gaps were fixed in the design, before any code. |
| Implemented both sides with tests. | 15 backend and 6 Android tests; 277 backend and 394 Android JVM tests passed | The feature was ready for review in one pass. |

### d) Hallucinations and errors

| What the AI asserted | Why it was wrong | How it was caught | Cost |
|---|---|---|---|
| A rating feature needs two new endpoints, `GET /api/ratings/prompt` and `POST /api/ratings` (R05). | The flag fits into the existing responses and answers fit into the existing event API. | I asked why new APIs were needed. | One redesign before implementation; no code was discarded. |
| The Android test could use `JSONObject.keySet()`. | Android's `org.json` has only `keys()`; the AI environment could not build Android to notice. | My Gradle build failed with `Unresolved reference 'keySet'`. | One failed build; the main code compiled. |

### e) Prompt revisions

**1. Where the rating logic lives**

| | Prompt | Result |
|---|---|---|
| **Before** | "DB 스키마와 판단 로직, API를 다시 정리해봐." | Two new endpoints for prompting and saving. |
| **After** | "새로 만들 필요 없이 기존 서비스 로직을 수정해." | `rating_prompt` in four existing responses and a `task_rating` event in the existing usage API. |

**Why it did not work:** I had not stated that new endpoints should be avoided, so the AI chose the cleanest separate API.

**2. Skipped ratings**

| | Prompt | Result |
|---|---|---|
| **Before** | "NoSeen을 먼저 체크하면 불필요한 NULL이 안 생기잖아." | The AI explained that NULL rows come from skips, not from the check order. |
| **After** | "체크박스 없이 건너뛴 건 다음에도 보겠다는 뜻이야." | Skips are not stored; only submitted ratings create rows. |

**Why it did not work:** The first prompt changed the order of checks, but the NULL rows came from the meaning of a skip, which only I could decide.

### f) Manual fixes and why

| What I did by hand | Why |
|---|---|
| Decided the table keys, retention after deletion and skip behaviour. | These define what the beta data means. |
| Set `JAVA_HOME` to the Android Studio JDK and ran `testDebugUnitTest assembleDebug` on Windows. | The AI environment could not reach the Google and Gradle repositories. |
| Asked a teammate with a local backend to check the dialog on a device. | The delay, the no-repeat rule and the button-only closing need a running app. |

### Takeaways for the final iteration
- State constraints such as "extend the existing APIs" in the design prompt, not after the design.
- When the AI claims a dependency, ask it to check the claim again after the design changes.

---

## Feature feedback, garment display, fitting flow and the alpha follow-up (PR #94–#140) — Dongkun Moon

| | |
|---|---|
| **Scope** | Iteration 5 feature feedback (refresh rotation, one 코디북 entry per combination, chat reasons, fitting progress, login-only, chat validation and fitting downloads) · 홈 save state · wardrobe rail, stored background-free photos and styled looks · virtual-fitting loading, card and person check · hold to spread and the region picker · alpha accounts, triage and follow-up · wiki |
| **Tool / model** | Claude Code (Anthropic), Claude Opus 5.5, used as a coding agent in the local repository, on the emulator and on my phone over USB. The first wardrobe-rail design was made by another agent (Codex) in a separate copy of the app (D11). |
| **Period** | 2026-11-21 ~ 2026-12-03 |
| **Merged work** | [PR #94](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/94), [#96](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/96), [#98](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/98), [#102](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/102), [#107](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/107), [#109](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/109), [#112](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/112), [#114](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/114), [#125](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/125), [#134](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/134), [#137](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/137), [#138](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/138), [#140](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/140) into `develop`; closed without merging: [#130](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/130), [#132](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/132) |
| **Full prompt log** | [[Iteration 5 – Prompt Log]] (entries D01–D46) |

### a) Where AI was used

| Area | Files | Evidence |
|---|---|---|
| Refresh rotation, one 코디북 entry, chat reasons, fitting progress | `recommendation/search.py`, `chat_reasons.py`, `apps/outfits`, `apps/fittings`, `FittingScreen.kt` | [PR #94](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/94) |
| Login-only: guest-snapshot import removed | `apps/users/imports.py` (deleted), `GuestImport*` (deleted) | [PR #96](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/96) |
| Chat validation set and prompt rules; parallel garment downloads | `eval/chat/iteration5/`, `chat_intent.py`, `FittingWork.kt` | [fec8c07](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/fec8c07) before [07cbdc6](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/07cbdc6) |
| Wardrobe rail ported from another agent's copy | `WardrobeCarousel.kt`, `GarmentHangingGeometry.kt`, `WardrobeCutout.kt` | [PR #107](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/107) |
| Stored background-free photos | `apps/wardrobe/cutouts.py`, migration `0009`, `make_cutouts` | [PR #109](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/109) |
| Styled looks, hold to spread, tip | `OutfitHangers.kt`, `SpreadTip.kt`, `recommendation/sizes.py` | [PR #112](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/112), [PR #125](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/125) |
| Fitting loading, reveal, progress card, shared results, person check | `FittingScanLoading`, `FittingProgressCard`, `FittingRepository`, `apps/fittings/person.py` | [PR #114](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/114) |
| Region map and place search | `RegionPicker.kt`, `assets/map/korea_outline.json`, `recommendation/places.py` | [PR #125](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/125) |
| Alpha: tester accounts, log investigation, sheet analysis | server shell, alpha sheet (not in git) | D32, D33, D41 |
| Alpha follow-up | `ConnectionState.kt`, `chat_save.py`, `profile.py RANGES`, `BodyFrame.kt`, `BodySilhouette.kt`, `CaptureGuideScreen.kt` | PR #134, #137, #138, #140 |
| Body-analysis experiment (not shipped) | `body_analysis/prior.py`, `silhouette.py`, BodyM fitting scripts | closed [PR #130](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/130) |
| Documents | Requirements 1.12, Design §10, Testing §2.2 and §5.5, this report | wiki |

**Deliberately not done by AI**
- **Product and design decisions:** layout B for 홈 and 코디북, the tilt, a reveal instead of fake partial generation, the order of the fitting steps, keeping the body-analysis model unchanged before the submission, and which alpha requests to build.
- **Judging on the screen:** I tested registration, fitting and the region search with my own photos and Korean input on the emulator and my phone; the agent's own screenshots missed the proportion and sound problems.
- **Accounts and publishing:** I chose the test-account passwords and read every issue, PR, review, message and wiki change before it was posted.

### b) Prompt history

Representative prompts, as recorded in the [[Iteration 5 – Prompt Log]]:

| Date | Stage | Prompt |
|---|---|---|
| 11-26 | Cutouts (D12) | "Also store a background-removed photo when a garment is first registered, by every path, with the same model we use for photo registration. The rail then loads it directly … Plan the whole flow and build it." |
| 11-26 | Styled looks (D16) | "The proportions are still very wrong. Look at it yourself: these are not clothes one person would wear." |
| 11-27 | Fitting (D20) | "The live dressing looks terrible. I meant: the finished picture above the line, the picture before fitting below it. But first, can our fitting AI generate from top to bottom at all?" |
| 11-27 | Fitting (D24) | "The old full-body photo shows behind the result, and a photo with no person produced a stranger. Fitting should not run without a person." |
| 12-02 | Scope (D40) | "Drop the body PR and carry over what can be kept, without redoing the testing or wiki." |

### c) What AI did well

| Case | Evidence | Effect |
|---|---|---|
| **Moved repeated work off the view path.** It stored each cut-out once, after the save commits, keyed by photo, category, rules and model, and back-filled old garments. | [PR #109](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/109) | A save returns in 0.02 s; the PNG appears ~1 s later; 47 garments back-filled in 15.6 s; a rule change redoes only stale files |
| **Derived thresholds from data before blocking users.** The person check was set from 71 labelled photos (people ≥ 0.7 % head, non-people ≤ 0.2 %) and checked on 22 full-body photos. | `apps/fittings/person.py`, [PR #114](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/114) | No paid generation for garment photos or screenshots; no real person refused in the set |
| **Tested its own data source and replaced it.** Open-Meteo's place search missed 강남구, 홍대 and 서귀포, so it moved to Nominatim and followed its usage policy. | `recommendation/places.py`, `test_places.py` | Searches down to neighbourhoods with 1 request/s and a 1-day cache |
| **Found the alpha save failure in the server logs.** A tester's profile save had been refused 26 times because the app accepted 5–250 cm while the server saved narrower ranges. | D33, [PR #138](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/138) | One range table for app and server, and a message naming the wrong value |

### d) Hallucinations and errors

| What the AI asserted or built | Why it was wrong | How it was caught | Cost |
|---|---|---|---|
| The styled looks had "corrected proportions". | Each garment was scaled to its own box, so trousers came out larger than the top beside them. | I looked on the emulator twice (D15, D16). | Two more rounds; fixed with one real scale per look from garment lengths |
| A live "dressing" animation under the scan line. | The image model returns the finished picture in one piece, so the animation faked a process that does not happen, and looked poor. | My review (D20) and my question whether top-to-bottom generation was possible. | The animation was replaced by a reveal of the finished image |
| The new fitting flow was done. | It worked only for virtual models; with a gallery photo the card and the loading view showed a garment photo. | My test with a gallery photo (D23). | One fix round (f436af2) |
| The fast colour mask was good enough for real photos. | A dark T-shirt on a light floor passed it and kept floor seams; lone slacks were labelled as an upper garment. | My own phone photos (D13). | 84ab15c, 5028157 |
| An initial-consonant example in the search box. | The chosen consonants are a Korean swear word. | I noticed it on the screen (D30). | 416fd3d |
| Save phrases were read by rules, "so a save is never a guess" ([PR #137](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/137)). | The rules ignored negation: "저장하지 마" and "저장하지 말고 밝게 바꿔줘" were read as a save. The 19 test phrases had no negated request. | Hyeon U's review after the merge. | Fixed by Hyeon U in [PR #142](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/142), with the test phrases extended to 35 |
| The body size estimate improved the tester's values (chest 106.5 → 85.7 cm). | The tester's real chest was about 60.7 cm; the first estimate also extrapolated (a 160 cm / 80 kg woman got a 21 cm torso). | My review of PR #130 and the tester's own number (D36). | About a day and a half of model work; the team then kept the deployed model and closed #130 |

### e) Prompt revisions

**The fitting loading screen**

| | Prompt | Result |
|---|---|---|
| **Before** (11-26, D19) | "Could the scan line dress the person live as it comes down?" | A synthetic animation of garments appearing on the person, which did not match how the model works |
| **After** (11-27, D20) | "I meant: the finished picture above the line, the picture before fitting below it. But first, can our fitting AI generate from top to bottom at all?" | It confirmed the model returns one finished image, and built the reveal on that image |

**Why it worked:** the first prompt described an effect, so the agent invented a process to show it. Describing the exact frame and asking first what the model can do kept the screen honest.

**The body-analysis scope**

| | Prompt | Result |
|---|---|---|
| **Before** (11-30, D34) | "Find more ways to raise the accuracy, including open-source code." | A size estimate and a real-people silhouette model trained on BodyM, with new screens; a large change two days before the submission |
| **After** (12-02, D40) | "Drop the body PR and carry over what can be kept, without redoing the testing or wiki." | Two small PRs (#137 chat save, #138 savable ranges) that fix what the alpha testers hit, with the model unchanged |

**Why it worked:** an open-ended "as much as you can" invites the largest change. Naming what must not change (the model, the documents) made the agent pick the smallest fix for the reported problems.

### f) Manual fixes and why

I did not edit code by hand this iteration. My own work was in the checks and decisions:

| What I did or decided | Why |
|---|---|
| Tested the cut-outs, fitting and region search with my own phone photos and Korean typing | The agent's test photos were too clean, and it could not judge proportions or a sound from code |
| Chose to reveal the finished image instead of showing partial generation | The screen should not suggest a process the model does not have |
| Kept the body-analysis model and closed #130 and #132 | Iteration 5 ends on 12/04; a new model needs its own evaluation and documents |
| Checked the tester's real chest measurement before trusting the replayed values | A replay against the same model cannot show the true error |

### Takeaways for the final iteration

- **Ask what the model can do before designing a screen around it.**
- **Name what must stay unchanged** when asking for "better accuracy" close to a deadline.
- **Test with real phone photos and real input** (Korean typing, gallery photos), not only the agent's samples.
