<div align="center">

**How well StyleMate recommends outfits, measured against criteria fixed before each run.**

![Rule compliance](https://img.shields.io/badge/rule_compliance-95.0%25_PASS-2ea44f?style=flat-square)
![Bad outfits avoided](https://img.shields.io/badge/bad_outfits_avoided-95%25_PASS-2ea44f?style=flat-square)
![Fill in the blank](https://img.shields.io/badge/fill--in--the--blank-48.8%25-1f6feb?style=flat-square)
![Latency](https://img.shields.io/badge/p95-77_ms-8250df?style=flat-square)

[Scorecard](#scorecard) · [Method](#method) · [A · Rules](#a--rule-compliance) · [B · Bad outfits](#b--avoiding-clearly-bad-outfits) · [Model comparison](#model-comparison-fill-in-the-blank) · [Speed](#speed) · [Next](#next-steps)

</div>

<table>
<tr>
<td align="center" width="25%"><h1>95.0%</h1><b>Rule compliance</b><br/><sub>342 / 360 outfits · target ≥ 95 %</sub></td>
<td align="center" width="25%"><h1>95%</h1><b>Bad outfits avoided</b><br/><sub>95 / 100 pairs · target ≥ 90 %</sub></td>
<td align="center" width="25%"><h1>+11.0 pt</h1><b>Over an LLM</b><br/><sub>same 300 questions: 50.0 % vs 39.0 %</sub></td>
<td align="center" width="25%"><h1>77 ms</h1><b>p95 latency</b><br/><sub>24 req/s · 0 failures</sub></td>
</tr>
</table>

> [!IMPORTANT]
> **Both pass/fail evaluations passed on the first recorded run.** The rubric and the cases were committed before the run ([9cbd9a8](https://github.com/snuhcs-course/swpp-2026-project-team-14/commit/9cbd9a8)), so the criteria could not be tuned to the results. The full record is at the top of [[Testing Documentation]].

## Scorecard

| | Evaluation | Question it answers | Result | Target | Verdict |
|:-:|---|---|:-:|:-:|:-:|
| **A** | Rule compliance | Does every recommended outfit follow the rules a user relies on? | **95.0 %** | ≥ 95 % | ✅ PASS |
| **B** | Clearly bad outfits | Is a real outfit scored above the same outfit with one rule broken? | **95.0 %** | ≥ 90 % | ✅ PASS |
| **C** | Human preference | Do people prefer our outfit to a baseline from the same wardrobe? | not run yet | > 50 % | ⏳ pending |
| — | Fill-in-the-blank | Can it pick the real missing garment among 4? | **48.8 %** | none (comparison) | 📊 exploratory |
| — | Latency | How fast is one recommendation on the course server? | **p95 77 ms** | ≤ 10 s | ✅ PASS |

```mermaid
%%{init: {'theme':'neutral'}}%%
xychart-beta
    title "Result (bars) against target (line), %"
    x-axis ["A · Rule compliance", "B · Bad outfits avoided"]
    y-axis "%" 80 --> 100
    bar [95.0, 95.0]
    line [95, 90]
```

> [!NOTE]
> A and B are pass/fail tests with thresholds fixed in advance. Fill-in-the-blank had no threshold before it was run, so it is reported as a comparison only.

## Method

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    subgraph Fixed["① Fixed before any run · 9cbd9a8"]
        R["RUBRIC.md<br/>criteria · thresholds"]
        C["cases.json<br/>40 wardrobes · 100 pairs"]
    end
    subgraph Run["② Run · run.py"]
        E["recommend()<br/>shipped models, CPU"]
        A["A · rule checks<br/>own measurements"]
        B["B · real vs broken<br/>same conditions"]
    end
    subgraph Out["③ Recorded · 6b13f0d"]
        J["results/*.json<br/>same numbers on rerun"]
    end
    R --> C --> E
    E --> A --> J
    E --> B --> J
```

| Principle | How it is applied |
|---|---|
| **Independent checks** | Part A does not trust the engine's filters. It recomputes every rule from the case's garment measurements and a fixed weather table. |
| **Same path as the app** | Garments are created in the app's format (attributes and AR measurements) and labelled by `labeling.label`, as at registration. |
| **No licensed data in git** | Part B uses real K-Fashion validation outfits, but only their line numbers are stored. |
| **Reproducible** | A second run gives the same numbers. The checkers have their own unit tests. |

## A · Rule compliance

40 synthetic wardrobes cover 4 bodies, 9 temperatures from −3 to 30 °C, 3 preferred fits and 4 style choices. Each wardrobe has 5–8 tops, 3–6 bottoms, 0–5 outer layers and two garments **6 cm smaller than the body**. Each is asked three times (first request, 새로 추천 with the outfits already shown, and a locked top), giving **360 outfits**.

| Rule | Counts as a violation | Violations |
|---|---|:-:|
| R1 · Only my garments | any garment not in the wardrobe | **0** |
| R2 · Too-small garments excluded | chest, hip or waist smaller than the body | **0** |
| R3 · Fits the weather | e.g. outerwear at 23 °C+, short sleeves under 5 °C, no outerwear under 9 °C | 17 |
| R4 · Locked garment kept | the locked top missing | **0** |
| R5 · No repeats | an outfit already shown, or two equal ones in one answer | **0** |
| — · Answer size | fewer than 3 outfits when 3 were possible | 1 |

```mermaid
%%{init: {'theme':'neutral'}}%%
pie showData title 360 outfits checked
    "Followed every rule" : 306
    "Disclosed exception (no suitable garment, said so)" : 36
    "Violation" : 18
```

> [!TIP]
> A **disclosed exception** means the wardrobe really had no garment that fits the weather, so the engine used the closest one and said so on screen. The requirements specify exactly this behaviour. The runner checks that no fitting garment existed before accepting it.

<details>
<summary><b>Where the 18 failures come from</b></summary>
<br/>

- **17 × no outerwear under 9 °C.** Below 9 °C the engine drops outerwear with warmth under 2.0 (jackets, cardigans). When a wardrobe has only such outerwear, it recommends top + bottom and says no outerwear fits. The rubric's weather table accepts a jacket at that temperature, so these count as violations.
- **1 × two outfits instead of three** for a locked-top request in a small wardrobe.

The first run counted the 17 as disclosed exceptions, because the runner did not yet check the rubric's condition that no fitting garment existed. The runner was fixed before the recorded run; the rubric and the cases did not change.
</details>

## B · Avoiding clearly bad outfits

100 pairs of a **real K-Fashion outfit** and the same outfit with **one rule broken**, scored under the same conditions with the same calculation as the 홈 rating.

```mermaid
%%{init: {'theme':'neutral'}}%%
xychart-beta
    title "Pairs where the real outfit scored higher (of 25)"
    x-axis ["Winter + shorts", "Winter + sleeveless", "Summer + padding", "Classic + joggers"]
    y-axis "pairs" 0 --> 25
    bar [25, 25, 25, 20]
```

| Broken rule | Temperature | Passed | Median score gap |
|---|:-:|:-:|:-:|
| Winter outfit with shorts | 2 °C | **25 / 25** | 0.31 |
| Winter outfit with a sleeveless top | 2 °C | **25 / 25** | 0.36 |
| Summer outfit with a padded jacket | 29 °C | **25 / 25** | 0.57 |
| Classic outfit with joggers or leggings | 16–27 °C | 20 / 25 | 0.21 |

<details>
<summary><b>Why 5 style pairs were missed</b></summary>
<br/>

In all 5, the real outfit already had a low compatibility score (C 4–33 out of 100). The swapped sporty bottom also suited the temperature better, so the break changed two things at once. All weather-breaking pairs (75 / 75) were caught.
</details>

## Model comparison (fill-in-the-blank)

5,000 questions from K-Fashion validation outfits: hide the top or the bottom, and pick the real one among 4 of the same kind.

```mermaid
%%{init: {'theme':'neutral'}}%%
xychart-beta
    title "Fill-in-the-blank accuracy, %"
    x-axis ["Chance", "Untrained 5000", "LLM 300", "Masked 5000", "PMI 5000", "Our app 5000"]
    y-axis "accuracy %" 0 --> 60
    bar [25, 24.3, 39.0, 42.8, 44.5, 48.8]
```

| Model | Accuracy |
|---|:-:|
| **Our app** (PMI statistics + masked transformer) | **48.8 %** |
| PMI statistics only | 44.5 % |
| Masked transformer only | 42.8 % |
| LLM (Gemini Flash Lite, attributes as text; first 300 questions, where our app scored 50.0 %) | 39.0 % |
| Untrained transformer | 24.3 % |
| Chance | 25 % |

- **Our app beats the LLM by 11.0 percentage points on the same 300 questions** (50.0 % vs 39.0 %), using attributes only. On the 500-question image-model comparison set, the app scores 49.0 % and the public image model 53.2 %.
- The same question form built from **training** outfits gives 49.6 %, close to the validation result of 48.8 %.

## Speed

| Load (course server, PR #78) | Requests | Failed | p50 | p95 |
|---|:-:|:-:|:-:|:-:|
| 1 → 8 req/s | 2,809 | 0 | 58 ms | 72 ms |
| 3 → 24 req/s | 8,429 | 0 | 54 ms | 77 ms |

The recommendation calculation itself takes about **9 ms**; the rest is network and database access. Latency did not rise up to 24 requests per second.

The **2026-11-30 alpha** completed all **20/20 scenarios** and recorded **78.8 mean SUS** and **4.5/5** for helping testers choose what to wear. The current implementation includes the resulting registration, saving, body-information and fitting-reference improvements; scenario results are in [[Testing Documentation]] §5.5.

## Next steps

- [x] Rule compliance with fixed cases (A)
- [x] Clearly bad outfits with fixed pairs (B)
- [x] Chat request interpretation on the current model: 57 / 58 across both sets ([[Testing Documentation]] §3.11)
- [x] Rotating the lead outfit on 새로 추천 without changing scores
- [ ] Human preference with beta testers (C); retain the declared pairwise criterion
- [ ] Light outerwear under 9 °C with a note, the cause of 17 of A's 18 failures

<details>
<summary><b>Reproduce</b></summary>
<br/>

```bash
cd backend
python eval/recommendation/run.py              # A and B (B needs the K-Fashion dataset locally)
python eval/recommendation/run.py --part rules # A only
python -m pytest tests/recommendation/test_eval_recommendation.py
```

Recorded run: `backend/eval/recommendation/results/20261112-172339.json` · rubric: `backend/eval/recommendation/RUBRIC.md`
</details>
