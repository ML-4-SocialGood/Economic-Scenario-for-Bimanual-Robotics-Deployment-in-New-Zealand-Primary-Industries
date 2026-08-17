# Kiwifruit Economic Scenario Calculation Audit

**Status:** Audited calculation trail — Version 1

## Classification

### Externally sourced facts

| Input | Value |
| --- | ---: |
| 2026 New Zealand kiwifruit harvest | approximately 225 million trays |
| New Zealand kiwifruit packing facilities | approximately 39 |
| Reported automated tray-packing benchmark | 22 trays/minute |
| New Zealand adult minimum wage from 1 April 2026 | NZ$23.95/hour |
| SEEK average advertised Automation Engineer salary, Engineering category | NZ$102,115/year |

SEEK states that its salary insights are based on full-time salary ranges disclosed by employers in SEEK job advertisements. The SEEK figure is the central salary input. Tahatū Career Navigator provides contextual corroboration for mechatronics engineer and related titles, including robotics engineer and automation engineer, but is not a second calculation input.

### Explicit modelling assumptions

| Assumption | Value or status |
| --- | ---: |
| Operating season | 90 days |
| Operating time | 16 hours/day |
| Continuous monitoring | one worker per operating workstation-equivalent |
| Wage basis | NZ$23.95/hour wage floor |
| Salary-equivalent workdays | 250 days/year |
| Adaptation events | 2 events per season per scaling unit |
| Engineering effort | 5 engineer-days per event |
| Adaptation scaling basis | facility-equivalent and workstation-equivalent scenarios |
| Illustrative reduction | 50% |

Workstation-equivalents are throughput-normalisation constructs, not a census of installed robots. The reported 22 trays/minute benchmark is not an industry-wide average, and the wage floor is not a typical packhouse wage. The 2-event and 5-engineer-day assumptions are illustrative and are not presented as observed New Zealand industry averages.

## Derived calculation chain

### Seasonal throughput per workstation-equivalent

```text
22 trays/minute × 60 minutes/hour × 16 hours/day × 90 days/season
= 1,900,800 trays per workstation-equivalent per season
```

### Sector-wide workstation-equivalents

```text
225,000,000 trays ÷ 1,900,800 trays per workstation-equivalent
= 118.37 sector-wide workstation-equivalents
```

### Workstation-equivalents per facility-equivalent

```text
118.37 workstation-equivalents ÷ 39 facility-equivalents
= 3.04 workstation-equivalents per facility-equivalent
```

### Continuous-monitoring labour cost

```text
118.37 workstation-equivalents × 16 hours/day × 90 days/season × NZ$23.95/hour
= NZ$4.082 million/season
```

### Engineer-day cost

```text
NZ$102,115/year ÷ 250 salary-equivalent workdays/year
= NZ$408.46 per engineer-day
```

### Adaptation scaling sensitivity

#### Facility-equivalent scenario

```text
39 facility-equivalents
× 2 adaptation events/season
× 5 engineer-days/event
× NZ$408.46/engineer-day
= NZ$159,299/season
≈ NZ$0.16 million/season
```

#### Workstation-equivalent scenario

```text
118.37 workstation-equivalents
× 2 adaptation events/season
× 5 engineer-days/event
× NZ$408.46/engineer-day
= NZ$483,494/season
≈ NZ$0.48 million/season
```

These are alternative scaling scenarios, not a confidence interval. The analysis does not assume that either scaling rule is an observed industry-wide practice.

### Addressable recurring cost scenario

```text
Continuous-monitoring component                         = NZ$4.082 million/season
Facility-scaled adaptation scenario                     ≈ NZ$0.16 million/season
Workstation-scaled adaptation scenario                  ≈ NZ$0.48 million/season

Combined scenario range                                 ≈ NZ$4.24–4.57 million/season
Proposal-level rounded range                            ≈ NZ$4.2–4.6 million/season
```

The combined range reflects the alternative adaptation scaling assumptions. It is not observed industry expenditure.

### Illustrative reduction

```text
50% of combined scenario range                          ≈ NZ$2.12–2.28 million/season
Proposal-level rounded range                            ≈ NZ$2.1–2.3 million/season
```

The 50% reduction is illustrative, not a predicted RDF outcome.

## Contextual evidence not used as calculation inputs

Published examples report substantially different robotic reconfiguration times for different systems and tasks. These sources provide context for adaptation-time uncertainty only. They do not substantiate the illustrative 5-engineer-day assumption and are not used in the calculations above.
