# Greenshell™ Mussel Processing Calculation Audit

**Status:** Audited calculation trail — Version 1
**Audit date:** 18 August 2026

## 1. Purpose and interpretation boundary

This file reproduces every quantitative step in the seafood report. It calculates an opener-equivalent labour-activity base for selected manual-addressable shares of a rounded national production denominator.

The model is not a forecast or business case:

```text
addressable activity/cost base
≠ achievable robotic savings
≠ RDF project return
```

Source identifiers refer to [sources.md](sources.md).

## 2. Input and classification register

| Parameter | Value | Unit | Classification | Source | Calculation role |
| --- | ---: | --- | --- | --- | --- |
| Rounded national production basis | 90,000 | greenweight tonnes/year | Externally sourced fact — rounded retrospective estimate | [S1] | Denominator for the scenario |
| Market-ready adult mussels corresponding to the production basis | 1,780,000,000 | mussels/year | Externally sourced fact — rounded retrospective estimate | [S1] | Converts greenweight tonnes to average mussel count |
| Human opening productivity estimate | 11,000 | mussels/worker-day | Externally sourced fact — employer recruitment estimate | [S5] | Converts mussel count to opener-days |
| Worker-day duration paired with that estimate | 8.5 | hours/worker-day | Externally sourced fact — employer recruitment estimate | [S5] | Converts opener-days to opener-hours |
| Treatment of worker-day duration | Full 8.5 hours treated as wage-paid opener-equivalent time | hours/worker-day | Modelling assumption | [S5] provides the day length only | Permits application of an hourly wage anchor |
| Adult minimum wage from 1 April 2026 | 23.95 | NZ$/hour | Externally sourced fact — statutory wage floor | [S23] | Lower direct-wage-equivalent input |
| Talley’s estimated actual opener earnings | over 28.00 | NZ$/hour | Externally sourced fact — employer recruitment estimate | [S5] | Establishes an opener-specific comparison above NZ$28/hour |
| Conservative opener-specific comparison benchmark | 28.00 | NZ$/hour | Externally sourced employer recruitment estimate / conservative modelling benchmark | [S5] | Higher direct-wage-equivalent input; exact value used conservatively against a source stating “over” NZ$28/hour |
| Historical Talley’s processing share | about 30% | share of national harvest reported in 2022 | Externally sourced historical company fact | [S4] | Empirical anchor for the central scenario |
| Historical operation described as hand-opening raw mussels | Yes | operating description reported in 2022 | Externally sourced historical company fact | [S4] | Establishes why the historical 30% can anchor a manual-addressable scenario |
| Central manual-addressable share | 30% | share of rounded production basis | Modelling assumption — historically anchored scenario | [S4] | Headline addressable-activity case |
| Alternative manual-addressable shares | 50%, 70% | share of rounded production basis | Structural sensitivity | None; explicit assumptions | Tests sensitivity to addressable scale |
| Manual-equivalent ceiling | 100% | share of rounded production basis | Structural sensitivity ceiling | None; explicit assumption | Audit-only upper structural comparison |
| Illustrative reduction applied to central case | 50% | share of modelled activity base | Modelling assumption | None; explicit assumption | Arithmetic illustration only |

### Input qualifications

- The 90,000-tonne and 1.78-billion-adult inputs are mutually consistent rounded estimates from the same peer-reviewed source. They are not exact current-year observations.
- The 11,000/8.5-hour productivity input is a 2023 Talley’s recruitment estimate, not a peer-reviewed time-and-motion benchmark or national mean. The model treats the full 8.5 hours as wage-paid opener-equivalent time; the source does not separate breaks or non-opening activity.
- The official 2026 adult minimum wage is a transparent statutory lower direct-wage anchor, not a typical mussel-opener wage [S23].
- The Talley’s recruitment source states estimated actual earnings of over NZ$28 per hour. Using exactly NZ$28.00 per hour is a conservative opener-specific point benchmark, not an upper wage bound or national average [S5].
- Sanford’s 2026 multi-role starting range and MPI’s 2021 inquiry evidence are retained as contextual order-of-magnitude cross-checks only. They are not calculation inputs [S7, S9].
- The 30% central case is historically anchored. It is not a current national manual share, an observed 2026 industry share or a proven lower bound.
- The 50% and 70% shares and the 50% reduction have no claimed observational status.

## 3. Derived per-tonne calculation chain

### 3.1 Mussels per greenweight tonne

```text
1,780,000,000 mussels/year
÷ 90,000 greenweight tonnes/year
= 19,777.7777778 mussels/greenweight tonne
```

Reported working value: **19,777.78 mussels per greenweight tonne**.

Optional mass cross-check:

```text
1,000,000 grams/tonne ÷ 19,777.7777778 mussels/tonne
= 50.5618 grams average greenweight per mussel
```

The implied mass is only a consistency check. Individual mussels vary and the source totals are rounded.

### 3.2 Opener-days per tonne

```text
19,777.7777778 mussels/tonne
÷ 11,000 mussels/opener-day
= 1.797979798 opener-days/tonne
```

Reported working value: **1.79798 opener-days per tonne**.

### 3.3 Opener-hours per tonne

```text
1.797979798 opener-days/tonne
× 8.5 hours/opener-day
= 15.282828283 opener-hours/tonne
```

Reported working value: **15.28283 opener-hours per tonne**.

Equivalent hourly opening-rate cross-check:

```text
11,000 mussels/day ÷ 8.5 hours/day
= 1,294.117647 mussels/hour

19,777.777778 mussels/tonne ÷ 1,294.117647 mussels/hour
= 15.282828283 hours/tonne
```

### 3.4 Direct wage-equivalent activity per tonne

Lower endpoint:

```text
15.282828283 hours/tonne × NZ$23.95/hour
= NZ$366.023737/tonne
```

Higher comparison point:

```text
15.282828283 hours/tonne × NZ$28.00/hour
= NZ$427.919192/tonne
```

Reported range: **NZ$366.02–427.92 per greenweight tonne**.

This is a direct wage-equivalent activity estimate. It does not include employer on-costs, capital, maintenance, energy, supervision, sanitation, downtime, integration, remaining labour or deployment costs.

## 4. Manual-addressable share scenarios

The common formulas are:

```text
addressable tonnes = 90,000 tonnes × modelled share
addressable mussels = 1.78 billion mussels × modelled share
opener-days = addressable tonnes × 1.797979798 days/tonne
opener-hours = addressable tonnes × 15.282828283 hours/tonne
lower activity = opener-hours × NZ$23.95/hour
higher comparison activity = opener-hours × NZ$28.00/hour
```

| Share | Classification | Tonnes | Mussels | Opener-days | Opener-hours | Lower-anchor activity | Higher-comparison activity |
| ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 30% | Historically anchored scenario | 27,000 | 534,000,000 | 48,545.45 | 412,636.36 | NZ$9,882,640.91 | NZ$11,553,818.18 |
| 50% | Structural sensitivity only | 45,000 | 890,000,000 | 80,909.09 | 687,727.27 | NZ$16,471,068.18 | NZ$19,256,363.64 |
| 70% | Structural sensitivity only | 63,000 | 1,246,000,000 | 113,272.73 | 962,818.18 | NZ$23,059,495.45 | NZ$26,958,909.09 |
| 100% | Structural ceiling; audit only | 90,000 | 1,780,000,000 | 161,818.18 | 1,375,454.55 | NZ$32,942,136.36 | NZ$38,512,727.27 |

### 4.1 Central 30% historically anchored scenario

```text
90,000 tonnes × 30%
= 27,000 tonnes

27,000 tonnes × 19,777.7777778 mussels/tonne
= 534,000,000 mussels

27,000 tonnes × 1.797979798 opener-days/tonne
= 48,545.454545 opener-days

27,000 tonnes × 15.282828283 opener-hours/tonne
= 412,636.363636 opener-hours
```

Lower endpoint:

```text
412,636.363636 hours × NZ$23.95/hour
= NZ$9,882,640.91/year
```

Higher comparison point:

```text
412,636.363636 hours × NZ$28.00/hour
= NZ$11,553,818.18/year
```

Headline rounded range: **NZ$9.9–11.6 million per year of opener-equivalent labour activity**.

The range reflects only the statutory lower anchor and the conservative opener-specific comparison point. The comparison point is not an upper wage bound; the resulting range is not a confidence interval and not observed national expenditure.

### 4.2 Structural sensitivity summary

```text
30% historically anchored scenario  = NZ$9.883–11.554 million/year
50% structural sensitivity          = NZ$16.471–19.256 million/year
70% structural sensitivity          = NZ$23.059–26.959 million/year
100% audit-only ceiling              = NZ$32.942–38.513 million/year
```

Report-level rounding:

- 30%: **NZ$9.9–11.6 million/year**;
- 50%: **NZ$16.5–19.3 million/year**;
- 70%: **NZ$23.1–27.0 million/year**; and
- 100% audit-only ceiling: **NZ$32.9–38.5 million/year**.

The 50%, 70% and 100% cases are structural assumptions, not observed shares.

## 5. Illustrative 50% reduction of the central case

The illustrative reduction is applied only after calculating the central activity base.

Lower endpoint:

```text
NZ$9,882,640.909091 × 50%
= NZ$4,941,320.454545/year
```

Higher comparison point:

```text
NZ$11,553,818.181818 × 50%
= NZ$5,776,909.090909/year
```

Equivalent hour reduction:

```text
412,636.363636 opener-hours × 50%
= 206,318.181818 opener-equivalent hours
```

Headline rounded arithmetic result: **NZ$4.9–5.8 million/year**.

This is not predicted savings, an expected project return, a demonstrated effect size, worker displacement or an RDF deliverable. It is an illustrative arithmetic scenario conditional on later validation, integration and adoption.

## 6. Export product-mix cross-check

This cross-check uses Seafood New Zealand’s official product-type reports for calendar 2024 and 2025 [S2, S3]. The denominator is the reported total for the three frozen mussel formats: half-shell, meat and whole. Weight is finished export product weight, not greenweight harvest weight.

### 6.1 Calendar 2025

Source totals:

| Frozen format | Weight | FOB value |
| --- | ---: | ---: |
| Half-shell, 45+ per kg | 2,313,097 kg | NZ$29,322,505 |
| Half-shell, other | 20,214,165 kg | NZ$251,307,572 |
| **Half-shell subtotal** | **22,527,262 kg** | **NZ$280,630,077** |
| Meat | 1,351,419 kg | NZ$17,598,614 |
| Whole | 3,458,558 kg | NZ$26,752,206 |
| **Total frozen mussels** | **27,337,239 kg** | **NZ$324,980,897** |

Half-shell share of frozen weight:

```text
22,527,262 ÷ 27,337,239
= 82.4050%
≈ 82.4%
```

Half-shell plus meat share of frozen weight:

```text
(22,527,262 + 1,351,419) ÷ 27,337,239
= 87.3485%
≈ 87.3%
```

Half-shell plus meat share of frozen value:

```text
(NZ$280,630,077 + NZ$17,598,614) ÷ NZ$324,980,897
= 91.7681%
≈ 91.8%
```

### 6.2 Calendar 2024 corroboration

Source totals:

| Frozen format | Weight | FOB value |
| --- | ---: | ---: |
| Half-shell, 45+ per kg | 8,933,278 kg | NZ$112,245,650 |
| Half-shell, other | 12,609,899 kg | NZ$155,475,370 |
| **Half-shell subtotal** | **21,543,177 kg** | **NZ$267,721,020** |
| Meat | 1,042,240 kg | NZ$11,573,459 |
| Whole | 2,626,504 kg | NZ$20,908,637 |
| **Total frozen mussels** | **25,211,921 kg** | **NZ$300,203,116** |

```text
half-shell weight share
= 21,543,177 ÷ 25,211,921
= 85.4484%
≈ 85.4%

half-shell plus meat weight share
= (21,543,177 + 1,042,240) ÷ 25,211,921
= 89.5823%
≈ 89.6%

half-shell plus meat value share
= (NZ$267,721,020 + NZ$11,573,459) ÷ NZ$300,203,116
= 93.0352%
≈ 93.0%
```

The 2024 figures corroborate the same limited conclusion: opening-dependent product forms dominated the reported frozen product mix. Neither year provides a manual-processing share. Differences in shell and meat yield prevent direct conversion from finished-product weight to greenweight harvest share.

## 7. Rounding protocol

- Intermediate calculations retain at least six decimal places.
- Mussel counts are displayed as whole mussels where needed; worker-days and hours are shown to two decimal places in tables.
- Per-tonne wage equivalents are shown to the nearest cent.
- Exact scenario outputs are shown to the nearest cent in the audit table.
- Report-level headline amounts are rounded to one decimal million dollars.
- Percentages from export statistics are rounded to one decimal percentage point.

## 8. Exclusions from the model

No allowance is made for:

- the unknown current national manual-versus-automated share;
- variation in mussel count per tonne;
- variation in worker productivity, piece rates, breaks or paid/non-opening time;
- employer on-costs, leave, training, overhead or shift premiums;
- capital expenditure, financing or depreciation;
- food-safe engineering, sanitation or compliance;
- installation, integration, reconfiguration or commissioning;
- maintenance, consumables, energy, downtime or supervision;
- product damage, yield, quality, reject or rework effects;
- remaining worker tasks or workforce redeployment; or
- any probability of technical validation, operational adoption or impact.

Accordingly, the calculations cannot be interpreted as net savings, return on investment or expected RDF impact.
