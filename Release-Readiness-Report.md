# StyleMate — Release Readiness Report

Team 14 · Prepared: **10 December 2026** · Evidence snapshot: **9 December 2026** · Beta: **7–11 December 2026**

[Download PDF](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-14/reports/team14-release-readiness-report.pdf)

## 1. Executive summary and release decision

**Recommendation: No-Go for a wider public rollout of v0.2.6.** Continue the limited beta. Core workflows and controlled AI evaluations have supporting evidence. Two uncaught pager exceptions, incomplete real-photo validation and operational gaps require follow-up.

| Release scope | Record |
| --- | --- |
| Android | **v0.2.6, versionCode 8**, tag/main [`a227d769`](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/a227d769b7219859fc899c679faab2fd4052725f); [signed APK/AAB](https://github.com/snuhcs-course/swpp-2026-project-team-14/releases/tag/v0.2.6), published 4 December |
| Running backend | Image `sha-bbee0cc4916d7c6b09fe1831b021813e93962971`, checked on 9 December |
| Distribution | [ONE store](https://m.onestore.co.kr/v2/ko-kr/app/0001012451) and signed APK; store availability is separate from this readiness decision |
| Participants | Alpha: **four outside-team participants**, observed 30 November. External beta: **four**, PM-confirmed 9 December, using their own devices |
| Plan update | External participation increased from the original target of three to four. Original thresholds remain unchanged; beta ends 11 December |

Account IDs are omitted. Production telemetry includes possible team tests and does not identify an external-only cohort. Account/installation counts therefore differ from the four confirmed participants. Alpha–beta participant overlap is unknown.

## 2. Alpha results and quantitative telemetry

### 2.1 Acceptance and alpha evidence

[UAT Cycle 1](https://github.com/snuhcs-course/swpp-2026-project-team-14/wiki/Testing-Documentation#45-uat-cycle-1-execution-and-evidence) accepted **65/65 executed cases**, with seven untested. [Cycle 2](https://github.com/snuhcs-course/swpp-2026-project-team-14/wiki/Testing-Documentation#49-uat-cycle-2-scenarios-criteria-and-results) accepted **88/90 (97.8%)**; rejections concerned body-analysis prerequisites and repeated recommendations.

[Alpha, 30 November](https://github.com/snuhcs-course/swpp-2026-project-team-14/wiki/Testing-Documentation#55-alpha-results-2026-11-30-and-follow-up), completed **20/20 scenarios: 14 unaided, six with difficulty**. Difficulties affected registration twice, body analysis twice, recommendation once and chat once. Mean **SUS: 78.8** (90, 90, 65, 70). Ratings were **4.5/5** for choosing clothing, **4.25/5** for fitting fidelity and **3.5/5** for recommendation suitability.

Feedback praised fitting and weather-aware owned-clothing recommendations, while highlighting registration friction, measurement errors, limited variety and mismatched fitting references. Follow-ups implemented five-photo registration/draft protection ([#136](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/136), [#142](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/142), [#156](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/156)), chat saving ([#137](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/137)), measurement validation ([#138](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/138)) and **49 fitting references** ([#143](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/143)). The measurement model was retained; participant confirmation remains outstanding.

### 2.2 Collection and scope

**Data cutoff: 2026-12-09T18:34:52.207927+09:00.** Cumulative data begins 27 November; alpha covers 30 November; beta begins 7 December, all KST.

| Window | Usage rows | Accounts | Ratings | Diagnostic rows |
| --- | --- | --- | --- | --- |
| Cumulative | 210 | 13 | 8 | 19 |
| Alpha date | 126 | 9 | 5 | 5 |
| Beta to cutoff | 38 | 2 | 3 | 4 |

Production MySQL was queried in a **read-only transaction**. Definitions: [usage tracking](https://github.com/snuhcs-course/swpp-2026-project-team-14/wiki/Testing-Documentation#52-usage-data-four-tracked-items), [stability reporting](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/v0.2.6/docs/testing/app-stability.md).

Sources: `usage_usageevent` ([#100](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/100)), `usage_stabilityevent` ([#120](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/120)) and `metrics` ([#111](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/111)).

Attempts are paired internally by account/attempt; rows include multiple phases. Timings use successful, non-null durations: registration ends at confirmed server save; fitting ends at first image draw. Client events include versions; server recommendation/save events and ratings use occurrence dates because they lack build fields. Registration omits garment counts. Skipped prompts are unrecorded; `no_seen` preferences lack timestamps.

Installation diagnostics and in-app ratings extend the original four-measurement plan and are reported separately. The observed ANR target comes from the later stability plan in the Wiki. New crash findings are distinguished from the original planned measurements.

### 2.3 Outcomes and original objectives

| Window / task | Starts | Success | Failure | Cancelled | Incomplete | Successful median (range; seconds) |
| --- | --- | --- | --- | --- | --- | --- |
| Alpha registration | 29 | 19 | 3 | 7 | 0 | 34.1 (0.207–76.491; n=19) |
| Alpha fitting | 8 | 7 | 1 | 0 | 0 | gallery 29.8 (28.924–31.000; n=3); virtual 28.1 (26.809–30.540; n=4) |
| Alpha chat | 8 | 6 | 2 | 0 | 0 | 1.6 (1.347–1.877; n=6) |
| Beta registration | 2 | 2 | 0 | 0 | 0 | 160.7 (142.649–178.788; n=2) |
| Beta fitting | 4 | 4 | 0 | 0 | 0 | 33.4 (24.332–39.866; n=4) |
| Beta chat | 2 | 2 | 0 | 0 | 0 | 1.5 (0.260–2.659; n=2) |

Cumulative registration: **34 starts, 23 successes, three failures, seven cancellations, one incomplete**. Fitting: **14/15 successful**; chat: **9/11**. Registration errors were one each of `IMAGE_MULTIPLE_PEOPLE`, `IMAGE_TARGET_UNCLEAR`, `UNEXPECTED_ERROR`; fitting recorded one `UNEXPECTED_ERROR`. Invalid-input rejection and cancellation remain separate from unintended failures.

Both chat failures were alpha-date `OUTFIT_EDIT_FAILED`, classified as edit failures rather than technical transport/server/timeout failures. Beta client attempts record **0.2.6**. Registration times were wardrobe **178.788s** and worn-photo **142.649s**, with batch sizes unknown.

| Original beta objective | Observation | Assessment |
| --- | --- | --- |
| Zero extra saved rows | One beta save; zero extra rows; no already-saved overlap | Zero observed; repeated-save handling untested |
| Investigate three identical leading recommendations when alternatives exist | 17 beta batches; 46 candidates; four duplicates (**8.70%**) | Required leading-result history unavailable |
| Registration median ≤120s for ≤3 garments | **160.7s, n=2**; garment counts absent | Latency concern; batch-qualified criterion unverified |
| Fitting first-display median ≤90s | **33.4s, n=4** | Observed timing meets target; small sample |
| Technical chat failures ≤10% | **0/2** finished beta requests | Observed 0%; small sample |
| Reviewed edits / per-feature AI quality ≥80% | No linked beta Pass/Fail review set | Unverified |

Cumulative recommendation duplication was **6/189 candidates (3.17%), 71 batches**; alpha-date duplication was **2/67 (2.99%)**. Six cumulative saves recorded zero extra rows. These are descriptive, mixed-version/cohort observations.

The plan's duplication denominator is new requests with preceding results; implemented telemetry divides duplicate candidates by returned candidates. Candidate rates are reported as an additional measure; the original request-level criterion remains unverified. Missing request/leading-card history prevents testing the original rate and three-repeat trigger. No overlapping save requests means duplicate-save reuse was not exercised.

### 2.4 Stability and satisfaction

Cumulative diagnostics contain **16 activity events and three foreground Java crashes**. Beta contains **two activity and two crash records from two installations**, all v0.2.6.

| KST date | Active installations | Crash-affected / active | Observed crash rate | Confirmed ANR / eligible active | Stalls |
| --- | --- | --- | --- | --- | --- |
| 7 December | 1 | 1/1 | 100% | 0/1 | 0 |
| 8 December | 1 | 1/1 | 100% | 0/1 | 0 |

These single-installation daily samples cannot estimate incidence among four participants. ANR reporting requires supported exit history and later launch/upload; missing uploads limit assessment against the **<1% observed ANR-rate target**. Rates remain blank for zero eligible denominators.

| Feature | Cumulative n | Mean wait / quality / convenience | Beta n | Beta wait / quality / convenience |
| --- | --- | --- | --- | --- |
| Registration | 2 | 2.50 / 2.50 / 2.50 | 1 | 5.0 / 5.0 / 5.0 |
| Recommendation | 2 | 3.75 / 4.25 / 4.25 | 1 | 5.0 / 5.0 / 5.0 |
| Fitting | 4 | 2.13 / 2.38 / 2.38 | 1 | 0.0 / 0.0 / 0.0 |

Cumulative ratings comprise **eight submissions from five accounts**; beta has **three from one account**. Stored zeros require respondent follow-up. Ratings use 0–5 in 0.5-point steps; means are rounded to two decimals. The planned **≥80% AI pass rate** requires separate rubric scoring. Prompt skipping and the 12-hour per-feature limit affect sampling. Six current opt-out rows, two per feature, have no period-specific count. The evidence bundle retains full distributions.

## 3. App-specific AI quality evaluation

These historical controlled/exploratory runs retain their original datasets and revisions. Current-release field quality is assessed separately.

| Component | Recorded result / criterion | Limits and failures |
| --- | --- | --- |
| Recommendation rules | **342/360 (95.0%)**, target ≥95%: PASS; 306 strict passes plus 36 permitted exceptions. [Evaluation](https://github.com/snuhcs-course/swpp-2026-project-team-14/wiki/Recommendation-Evaluation#a--rule-compliance) | Forty synthetic wardrobes. Seventeen missing light-outerwear results below 9°C and one short result list. Human preference **>50%** remains unmeasured. |
| Clearly bad outfits | **95/100 pairs**, target ≥90%: PASS. [Results](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/6b13f0d/backend/eval/recommendation/results/20261112-172339.json) | Five style-pair failures were confounded by improved weather suitability. |
| Chat intent | **34/34 base, 23/24 extension**, zero critical/format errors; each meets ≥80% and zero-error criteria. [Evaluation](https://github.com/snuhcs-course/swpp-2026-project-team-14/wiki/Testing-Documentation#311-chat-validation-iteration-5) | Base cases informed prompt tuning. Remaining extension miss safely requested a colour. Beta semantic quality needs review. |
| Single-garment recognition | **45/45 group and kind correct**; targets ≥95% / ≥85%; zero format/unresolved-provider errors; median **1.84s/photo**. [Evaluation](https://github.com/snuhcs-course/swpp-2026-project-team-14/wiki/Testing-Documentation#310-garment-analysis) | Synthetic white-background flat-lays; excludes real worn-photo separation, colour/fit and reconstruction fidelity. |
| Body measurements | Underwear **98.7% / 0.55cm**, tight **98.8% / 0.53cm**, n=112 each; loose **81.5% / 9.84cm**, n=97; loose clothing flagged 8/8. [Report](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/v0.2.6/docs/body-analysis/07-accuracy-report.md) | Accuracy is 100 minus absolute percentage error on eight 3D bodies. Real-photo ratio error ≤0.08, silhouette κ≥0.6 and invalid-photo rejection ≥90% remain unverified. Alpha reported an approximately 40cm measurement error. |
| Virtual try-on | **12/12 jobs returned images**; ten submissions: first **19.8s**, all **105.3s**, two provider calls concurrently. [Experiments](https://github.com/snuhcs-course/swpp-2026-project-team-14/wiki/Testing-Documentation#37-virtual-fitting-model-experiments) | Scope: exploratory integration. Formal image-quality scoring is pending. UAT reported a sleeve/arm defect; API timing excludes app interaction. |
| Worn-photo try-off | [Functional/UAT evidence](https://github.com/snuhcs-course/swpp-2026-project-team-14/wiki/Testing-Documentation#411-cycle-2-findings-and-follow-up) | No formal reconstruction-quality benchmark. Review retained category, colour and shape on real tops, bottoms and outerwear. |

Exploratory FITB scored **48.8% on 5,000 four-choice questions**, chance 25%, without a predefined threshold. Historical fixed-weather October load results were **77ms p95 across 3→24 requests/s**, **88ms at 24 requests/s**; neither replaces current beta latency.

At the data cutoff, a read-only runtime check resolved chat to **openrouter / `google/gemini-3.1-flash-lite`**, disclosing only provider/model names without an AI request. Historical runs retain their recorded configurations. Real-photo body accuracy, try-off reconstruction, fitting fidelity, reviewed chat edits and human recommendation preference remain quality follow-ups.

## 4. Defects, regression evidence and test readiness

### 4.1 Open findings

| Finding | Priority / evidence |
| --- | --- |
| Home pager | **P1 unresolved:** v0.2.6 uncaught `IndexOutOfBoundsException`, **7 Dec 10:30 KST**, [HomeScreen.kt:204](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/v0.2.6/frontend/app/src/main/java/com/swpp/stylemate/ui/home/HomeScreen.kt#L204); interrupts recommendations |
| Codi Book pager | **P1 unresolved:** v0.2.6 uncaught bounds exception, **8 Dec 20:15 KST**, [CodiBookScreen.kt:155](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/v0.2.6/frontend/app/src/main/java/com/swpp/stylemate/ui/home/CodiBookScreen.kt#L155); interrupts saved-outfit browsing |
| Photo/AI quality | **P1:** missing real-photo/rubric evidence; cutout-preview failures and low fitting ratings require retesting |
| Alerting | **P1:** monitoring namespace, Prometheus, Alertmanager and Kakao notifier absent at audit; no delivery history. Configuration exists in [#104](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/104) / [#116](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/116) |
| Transport | **P1 before public rollout:** school-host HTTP exception carries unencrypted API traffic. [Policy](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/v0.2.6/docs/deployment/school-cpu.md) |
| Recovery | **P1:** backups remain on the production node; off-node recovery and restore drill unverified. [Runbook](https://github.com/snuhcs-course/swpp-2026-project-team-14/wiki/Server-Alerting-and-Recovery) |

**Operations cutoff: 2026-12-09T16:36:03+09:00.** DB backup succeeded **04:00:04 KST** (2,098,075 bytes; seven SQL files retained); media backup succeeded **04:30:30 KST** (99,198,507 bytes; one archive retained). Both use same-node storage. No restore drill was performed.

### 4.2 Verified changes

- [PR #161](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/161) / [#162](https://github.com/snuhcs-course/swpp-2026-project-team-14/issues/162) corrected the region-weather snapshot exception through a parent collector, retaining progressive display/cancellation. Its lifecycle regression passed five consecutive local runs and CI.
- [#142](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/142) / [#156](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/156) cover photo drafts, onboarding and save exclusions; [#150](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/150) handles unreadable replies.
- [Release-PR CI](https://github.com/snuhcs-course/swpp-2026-project-team-14/actions/runs/47306496310): **504 JVM, 49 device, three release-policy checks passed**; `9e14b701` has the same Git tree as final `a227d769`. [Final-main CI](https://github.com/snuhcs-course/swpp-2026-project-team-14/actions/runs/47307816193) also passed, confirming 49 device and three policy checks.
- [Backend CI, `bbee0cc`](https://github.com/snuhcs-course/swpp-2026-project-team-14/actions/runs/47298602304): **393 pytest passes, one skip; 365 Django passes**, **758 passes total**.
- [Release checks](https://github.com/snuhcs-course/swpp-2026-project-team-14/releases/tag/v0.2.6) verified certificate, bundle structure and 16KB ZIP/native alignment. Emulator updates retained login and loaded wardrobe, recommendations, weather and region selection.

The pager findings remain open despite successful CI and earlier scoped fixes. [Testing Documentation](https://github.com/snuhcs-course/swpp-2026-project-team-14/wiki/Testing-Documentation) retains individual tests and historical coverage.

## 5. Final assessment and hypothetical post-course plan

**No-Go applies to a wider public rollout of v0.2.6.** Prioritize the two core-screen terminations, then close quality and operational gaps. Store approval and controlled passes remain evidence within their measured scope.

| Owner / priority | Action and verification |
| --- | --- |
| Home/Codi Book owners — **P1** | Reproduce both crashes; keep pager counts, keys and content consistent during list changes. Test shrink/replacement/deletion while scrolling, original flows, fresh/update installation and incoming diagnostics. |
| AI owners — **P1** | Review real registration/try-off, fitting sleeves/identity, body measurements and chat locks/unowned garments. Meet the original **≥80% reviewed-pass criterion per feature**, report samples/failures and rerun affected cases. |
| Backend/operations — **P1** | Deploy monitoring and configure the receiver. Demonstrate failure/recovery notifications in a disposable environment, retain delivery timestamps and verify production configuration without disrupting participants. |
| Deployment owner — **P1** | Provide HTTPS; retain restrictive network policy. Verify certificates and signed-build login/photo/API flows from an external network. |
| Operations — **P1** | Copy backups off-node and restore DB/photos in isolation. Check account ownership and image integrity; record recovery time and data-loss window. |
| PM / feature owners — final analysis | Finish beta; reconcile batch sizes, incomplete attempts, participant feedback and original denominators. Refresh dated exports after late uploads and reconsider readiness on the corrected build. |

## Evidence index

- Wiki baseline: `aedec9e6d3bb45a18df583aca7ee7234c4c486d4`; [AI testing](https://github.com/snuhcs-course/swpp-2026-project-team-14/wiki/Testing-Documentation#3-ai-module-testing), [alpha/beta](https://github.com/snuhcs-course/swpp-2026-project-team-14/wiki/Testing-Documentation#5-alpha--beta-testing), [recommendation evaluation](https://github.com/snuhcs-course/swpp-2026-project-team-14/wiki/Recommendation-Evaluation).
- Original *StyleMate Beta Testing Plan*, **24 November 2026**, is retained in the team's internal evidence bundle. Original thresholds remain unchanged; actual external participation is updated to four. Additional instrumentation and metric-definition differences are documented above.
- Internal evidence: `telemetry-aggregates.json`, `query.py`, `stability-daily.csv` and `operations-snapshot.json`, with the cutoff and cohort definitions preserved. These detailed files remain with the team; the report presents aggregate results without identifying fields.
- Public export definitions: [usage](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/v0.2.6/backend/apps/usage/management/commands/export_usage.py), [stability](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/v0.2.6/backend/apps/usage/management/commands/export_stability.py) and [feature ratings](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/v0.2.6/backend/apps/usage/management/commands/export_metrics.py).
- AI artifacts: [recommendation](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/6b13f0d/backend/eval/recommendation/results/20261112-172339.json), [chat base](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/07cbdc6/backend/eval/chat/results/20261124-024053-013087.json), [chat extension](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/07cbdc6/backend/eval/chat/iteration5/results/20261124-024025-195241.json), [garment](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/5538869/backend/eval/garment/results/20261105-231434.json), [body](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/v0.2.6/docs/body-analysis/07-accuracy-report.md), [fitting](https://github.com/snuhcs-course/swpp-2026-project-team-14/blob/a1af9c2/docs/tryon/model-comparison-2026-10-30.md).
