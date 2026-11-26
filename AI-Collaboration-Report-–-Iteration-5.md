# AI Collaboration Report – Iteration 5

## Document Revision History

| Version | Date | Author | Changes |
|---|---|---|---|
| 0.1 | 2026-11-26 | Ki Hwan Kim | Added the server alerting and recovery (issue #103) and in-app satisfaction ratings (issue #106) sections, based on the [[Iteration 5 – Prompt Log]] entries A01–A08 and R01–R05. |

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
