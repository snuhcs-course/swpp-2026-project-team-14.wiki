# Server Alerting and Recovery

How the course-server deployment detects failures, notifies the team on KakaoTalk, backs up data and is restored. Issue [#103](https://github.com/snuhcs-course/swpp-2026-project-team-14/issues/103). Manifests: `infra/apps/backup.yaml`, `infra/apps/mysqld-exporter.yaml`, `infra/monitoring/` and `infra/argocd/monitoring.yaml`; the full runbook is `docs/deployment/monitoring.md`. Source: [deployment runbook](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/859f3fe8b0bd041f32f3dcb57595bc032bf8a078/docs/deployment/monitoring.md).

```text
exporters → Prometheus (1-hour retention, emptyDir) → Alertmanager → kakao-notifier → KakaoTalk "send to me"
```

## 1. Metrics and why

Only metrics that decide whether the service is down, or is about to go down, are collected. The alert rules look back at most 15 minutes, so Prometheus keeps one hour of data.

| Alert | Condition | Why this metric |
|---|---|---|
| **NodeNotReady** | K3s node not Ready for 1 min | Everything runs on one node; when it is down, every other alert is suppressed and only this one is sent. |
| **BackendDown** | No backend Pod passing `/healthz/` for 1 min | There is one backend replica, so zero available Pods means the API is unavailable. |
| **MySQLDown** | `mysql_up == 0` for 1 min | `/healthz/` does not check the database, so a database failure is invisible to the probes. |
| **TraefikDown** | No available Traefik replica for 1 min | All external requests enter through Traefik. |
| **TargetDown** | A scrape target is down for 2 min | If collection stops, the other rules have no data and stay silent. |
| **Backend5xxHigh** | 5xx ratio > 5 % for 5 min, with at least 20 requests in 5 min | The backend can be alive but failing requests: thread exhaustion, the 60 s Gunicorn timeout or an AI provider outage. The minimum avoids alerts from one or two failures at low traffic. |
| **BackendRestarting** | More than 2 backend restarts in 15 min | A restart loop (OOM or liveness failure) can pass `BackendDown` between restarts. |
| **NodeDiskLow** | Less than 15 % free on the node root filesystem for 10 min | The MySQL, photo and backup volumes share one 40 GiB disk without quotas; a full disk stops MySQL writes and triggers Pod eviction. |
| **BackupFailed** | A backup CronJob has not succeeded for 2 days | Detects backups that stopped running. |
| **BackupJobFailed** | A backup Job failed after the latest successful Job of the same backup type and namespace | Catches first-run and retained failures; a newer successful scheduled or manual retry clears only that backup type. |

Alerts are grouped by name and repeated every 4 hours; a `[복구]` message is sent on recovery. Sources: kube-state-metrics, node-exporter, mysqld-exporter (app account, `mysql_up` only) and the bundled Traefik metrics.

## 2. Recovery logic

**Failover is not possible.** There is one node, the school blocks traffic between servers A and B, MySQL is a single instance, and the release APK accepts only the fixed school host. The plan is therefore automatic recovery for process failures and backup plus manual restore for data failures.

| Failure | Recovery |
|---|---|
| Crashed or hung container | Automatic: liveness probe restart, Deployment controller and Argo CD `selfHeal` |
| Bad deployment | Automatic: `maxUnavailable: 0` keeps the old Pod until the new one is Ready. Manual: `git revert` the `deploy: backend sha-…` commit on `main`. |
| Data corruption or deletion | Manual restore from the backup below |
| Full disk | Manual: `sudo k3s crictl rmi --prune`, then check volume usage |
| Node or server down | Ask the school to restart the server; local-path data stays on the disk |

**Backup** (CronJobs in `team14`, stored on the `backup-data` PVC, `timeZone: Asia/Seoul`):

| Target | Schedule | Kept | Check before replacing the previous backup |
|---|---|---|---|
| MySQL `stylemate` (all tables) | daily 04:00 | 7 | The dump's last line is `-- Dump completed on …` |
| `wardrobe-media` photos | daily 04:30 | 1 | `tar -tzf` reads the whole archive |

Data loss is at most one day. Backups share the node disk, so they cover corruption, accidental deletion and bad migrations, not loss of the server. To cover a dead node or a lost server as well, an operator can copy the latest backups to their own machine with `kubectl cp` (from a Pod that mounts `backup-data`), and the same restore steps below are run from that copy on the recovered or new server.

**Restore**
1. Scale the backend to 0 replicas to stop writes.
2. DB: load the chosen dump with `mysql` inside the MySQL Pod. Photos: extract the archive into `wardrobe-media`.
3. Scale the backend back to 1 replica.

## 3. Secret to add to the K3s cluster

Only **`kakao-secret`** in the `monitoring` namespace is new. MySQL access for the backups and the exporter reuses the app account in the existing `mysql-secret`, so no root password is used. Never commit the values; create the Secret on the server.

| Key | Value |
|---|---|
| `KAKAO_REST_API_KEY` | REST API key of the Kakao app |
| `KAKAO_REFRESH_TOKEN` | Refresh token of the account that receives alerts (`talk_message` consent) |
| `KAKAO_CLIENT_SECRET` | Only if Client Secret is enabled in the Kakao app |

**Getting the values on [Kakao Developers](https://developers.kakao.com)** (once, by the person who will receive alerts)
1. **REST API key:** 내 애플리케이션 → 애플리케이션 추가 → copy the REST API key from 앱 키.
2. **Kakao Login settings:** enable 카카오 로그인, register `https://localhost` as the Redirect URI, and turn on the "카카오톡 메시지 전송" consent item.
3. **Authorization code:** open the URL below in a browser, log in and agree. The page then fails to load `https://localhost?code=…`; copy the `code` value from the address bar and use it within a few minutes.
   ```text
   https://kauth.kakao.com/oauth/authorize?client_id=<REST API key>&redirect_uri=https://localhost&response_type=code&scope=talk_message
   ```
4. **Refresh token:** exchange the code and copy `refresh_token` from the JSON response.
   ```bash
   curl -X POST https://kauth.kakao.com/oauth/token \
     -d grant_type=authorization_code -d client_id=<REST API key> \
     -d redirect_uri=https://localhost -d code=<code>
   ```

**Adding the Secret and the Argo CD Application**
```bash
sudo k3s kubectl create namespace monitoring
sudo k3s kubectl -n monitoring create secret generic kakao-secret \
  --from-literal=KAKAO_REST_API_KEY=<REST API key> \
  --from-literal=KAKAO_REFRESH_TOKEN=<refresh token>
sudo k3s kubectl apply -f infra/argocd/monitoring.yaml
```

At runtime kakao-notifier exchanges the refresh token for a short-lived access token and calls the "send to me" API. Alerts therefore reach **only the token owner's "나와의 채팅"**, who shares them with the team. Refresh tokens expire after about two months; replace `kakao-secret` before then.
