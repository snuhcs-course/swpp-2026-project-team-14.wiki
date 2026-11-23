# Recommendation Evaluation

![Rule compliance](https://img.shields.io/badge/rule_compliance-95.0%25_·_PASS-2ea44f?style=for-the-badge)
![Clearly bad outfits](https://img.shields.io/badge/bad_outfits_avoided-95%25_·_PASS-2ea44f?style=for-the-badge)
![Fill in the blank](https://img.shields.io/badge/fill--in--the--blank-48.8%25_vs_LLM_39.0%25-1f6feb?style=for-the-badge)
![Latency](https://img.shields.io/badge/p95_latency-77_ms_@_24_req%2Fs-8250df?style=for-the-badge)

How well StyleMate's outfit recommender works, measured against criteria that were written down **before** each run.
This page collects the results in one place; the full records are in [[Testing Documentation]] §2.3 and §3.9.

> [!IMPORTANT]
> **Both pass/fail evaluations passed on the first recorded run.** On 40 fixed wardrobes, 342 of 360 recommended outfits followed every rule (target ≥ 95 %). On 100 real-versus-broken outfit pairs, the engine preferred the real outfit 95 times (target ≥ 90 %). The rubric and cases were committed before the run ([9cbd9a8](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/9cbd9a8)), so the criteria could not be tuned to the results.

---

## Scorecard

| Evaluation | What it asks | Result | Target | Verdict |
|---|---|---|---|---|
| **A · Rule compliance** | Does every recommended outfit follow the rules a user relies on? | **342 / 360 = 95.0 %** | ≥ 95 % | ✅ PASS |
| **B · Clearly bad outfits** | Does the engine score a real outfit above the same outfit with one rule broken? | **95 / 100 = 95.0 %** | ≥ 90 % | ✅ PASS |
| **C · Human preference** | Do people prefer our outfit to a baseline from the same wardrobe? | with UAT | > 50 % | ⏳ pending |
| Fill-in-the-blank (comparison) | Can it pick the real missing garment among 4? | **48.8 %** (LLM 39.0 %, chance 25 %) | — | 📊 exploratory |
| Latency (load test, PR #78) | How fast is a recommendation on the course server? | **p50 54 ms · p95 77 ms** at up to 24 req/s, 0 failures | ≤ 10 s | ✅ PASS |

> [!NOTE]
> A and B are **pass/fail AI-module tests** with thresholds fixed in advance. Fill-in-the-blank had no threshold before it was run, so it is reported as a comparison only.

---

## How the evaluation is built

```mermaid
flowchart LR
    R["RUBRIC.md<br/>criteria and thresholds"] --> C["cases.json<br/>40 wardrobes · 100 pairs"]
    C -->|"commit 9cbd9a8<br/>before any run"| X(("run.py"))
    E["recommend()<br/>shipped models, CPU"] --> X
    X --> A["A · rule checks<br/>own measurements + weather table"]
    X --> B["B · real vs broken<br/>same conditions"]
    A --> J["results/*.json<br/>commit 6b13f0d"]
    B --> J
```

- **Independent checks.** Part A does not trust the engine's own filters. It recomputes every rule from the case's garment measurements and from a fixed weather table, and only then compares.
- **Same path as the app.** Garments are created in the app's own format (attributes plus AR measurements) and labelled by `labeling.label`, exactly as at registration. Requests use the app's settings.
- **No licensed data in git.** Part B uses real K-Fashion validation outfits, but only their line numbers are stored. Labels and images stay local.
- **Reproducible.** A second run gave the same numbers.

---

## A · Rule compliance

40 synthetic wardrobes. Each has 5–8 tops, 3–6 bottoms, 0–5 outer layers and two garments that are **6 cm smaller than the body**. The wardrobes cover 4 bodies, 9 temperatures from −3 to 30 °C, 3 preferred fits and 4 style choices. Each wardrobe is asked three times (a first request, 새로 추천 with the outfits already shown, and a locked top), for 360 outfits.

| Rule | What counts as a violation | Violations |
|---|---|---|
| R1 · Only my garments | any garment not in the wardrobe | **0** |
| R2 · Too-small garments excluded | chest, hip or waist smaller than the body | **0** |
| R3 · Fits the weather | e.g. outerwear at 23 °C+, short sleeves under 5 °C, no outerwear under 9 °C | 17 |
| R4 · Locked garment kept | the locked top missing | **0** |
| R5 · No repeats | an outfit already shown, or two equal ones in one answer | **0** |
| — · Answer size | fewer than 3 outfits when 3 were possible | 1 |

```mermaid
pie showData title 360 outfits checked
    "Followed every rule" : 306
    "Disclosed exception (no suitable garment, said so)" : 36
    "Violation" : 18
```

> [!TIP]
> **Disclosed exception** means the wardrobe really had no garment that fits the weather, so the engine used the closest one and said so on screen. The requirements specify exactly this behaviour, so it counts as correct. The runner checks that no fitting garment existed before accepting it.

<details>
<summary><b>Where the 18 failures come from</b></summary>

- **17 × no outerwear under 9 °C.** Below 9 °C the engine drops outerwear with warmth under 2.0 (jackets, cardigans). When a wardrobe has only such outerwear, it recommends top + bottom and says no outerwear fits. The rubric's weather table accepts a jacket at that temperature, so these count as violations. **Next step:** recommend the light jacket with a note instead of leaving it out.
- **1 × two outfits instead of three** for a locked-top request in a small wardrobe.

The first run counted the 17 as disclosed exceptions, because the runner did not yet check the rubric's condition that no fitting garment existed. The runner was fixed before the recorded run; the rubric and the cases did not change.
</details>

---

## B · Avoiding clearly bad outfits

100 pairs of a **real K-Fashion outfit** and the same outfit with **one rule broken**, scored under the same conditions with the same calculation as the 홈 rating.

```mermaid
xychart-beta
    title "Pairs where the real outfit scored higher (of 25)"
    x-axis ["Winter + shorts", "Winter + sleeveless", "Summer + padding", "Classic + joggers"]
    y-axis "pairs" 0 --> 25
    bar [25, 25, 25, 20]
```

| Broken rule | Temperature | Passed | Median score gap |
|---|---|---|---|
| Winter outfit with shorts | 2 °C | **25 / 25** | 0.31 |
| Winter outfit with a sleeveless top | 2 °C | **25 / 25** | 0.36 |
| Summer outfit with a padded jacket | 29 °C | **25 / 25** | 0.57 |
| Classic outfit with joggers or leggings | 16–27 °C | 20 / 25 | 0.21 |

<details>
<summary><b>Why 5 style pairs were missed</b></summary>

In all 5, the real outfit already had a low compatibility score (C 4–33 out of 100). The swapped sporty bottom also suited the temperature better, so the break changed two things at once. All weather-breaking pairs (75 / 75) were caught.
</details>

---

## Fill-in-the-blank comparison

5,000 questions from K-Fashion validation outfits: hide the top or the bottom, and pick the real one among 4 of the same kind.

```mermaid
xychart-beta
    title "Fill-in-the-blank accuracy (%)"
    x-axis ["Chance", "Untrained", "LLM", "Masked model", "PMI", "Our app"]
    y-axis "accuracy %" 0 --> 60
    bar [25, 24.3, 39.0, 42.8, 44.5, 48.8]
```

| Model | Accuracy |
|---|---|
| **Our app** (PMI statistics + masked transformer) | **48.8 %** |
| PMI statistics only | 44.5 % |
| Masked transformer only | 42.8 % |
| LLM (Gemini Flash Lite, attributes as text; first 300 questions, where our app scored 50.0 %) | 39.0 % |
| Untrained transformer | 24.3 % |
| Chance | 25 % |

- **Our app beats the LLM by about 10 points** and is level with a public fashion image model, while using attributes only. The image model scored 53.2 % (95 % CI 48.8–57.6) on 500 questions, where our app scored 49.0 %.
- The same question form built from **training** outfits gives 49.6 %, so the model is not overfitting: about 50 % is the ceiling of this question form with attributes.

---

## Speed

| Load (course server, PR #78) | Requests | Failed | p50 | p95 |
|---|---|---|---|---|
| 1 → 8 req/s | 2,809 | 0 | 58 ms | 72 ms |
| 3 → 24 req/s | 8,429 | 0 | 54 ms | 77 ms |

The recommendation calculation itself takes about **9 ms**; the rest is network and database access. Latency did not rise up to 24 requests per second.

---

## What is next

- [x] Rule compliance with fixed cases (A)
- [x] Clearly bad outfits with fixed pairs (B)
- [x] Chat request interpretation on the current model: 57 / 58 across both sets ([[Testing Documentation]] §3.11)
- [ ] Rotating the lead outfit on 새로 추천 without changing scores (PR #94, in review)
- [ ] Human preference with UAT testers (C)
- [ ] Light outerwear under 9 °C with a note, the cause of 17 of A's 18 failures

<details>
<summary><b>Reproduce</b></summary>

```bash
cd backend
python eval/recommendation/run.py              # A and B (B needs the K-Fashion dataset locally)
python eval/recommendation/run.py --part rules # A only
python -m pytest tests/recommendation/test_eval_recommendation.py
```

Recorded run: `backend/eval/recommendation/results/20261112-172339.json` · rubric: `backend/eval/recommendation/RUBRIC.md`
</details>
