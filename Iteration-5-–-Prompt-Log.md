# Iteration 5 – Prompt Log

Selected prompt log for the [[AI Collaboration Report – Iteration 5]] (2026-11-21 ~ 2026-12-04). Dates and times are KST.

- Outcomes are retrospective summaries. A cited commit can include corrections made in subsequent turns.
- Omitted: one-word confirmations, routine commit/push commands, account/credential values, personal file paths and general concept questions.

---

## Ki Hwan Kim — Claude Code (Claude Opus 5.5), issues #103 and #106

Prompts in this section are edited for brevity; outcomes are retrospective summaries.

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
