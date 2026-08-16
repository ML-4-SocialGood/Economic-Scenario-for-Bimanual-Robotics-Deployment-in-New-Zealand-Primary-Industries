# Calculations

## Classification

### Externally sourced facts

| Input | Value |
| --- | ---: |
| 2026 New Zealand kiwifruit harvest | approximately 225 million trays |
| New Zealand kiwifruit packing facilities | approximately 39 |
| Reported automated tray-packing benchmark | 22 trays/minute |
| New Zealand adult minimum wage from 1 April 2026 | NZ$23.95/hour |

### Explicit modelling assumptions

| Assumption | Value or status |
| --- | ---: |
| Operating season | 90 days |
| Operating time | 16 hours/day |
| Continuous monitoring | one worker per operating workstation-equivalent |
| Wage basis | NZ$23.95/hour wage floor |
| Adaptation parameters | Provisional; to be audited and documented in the next evidence layer |
| Illustrative reduction | 50% |

Workstation-equivalents are throughput-normalisation constructs, not a census of installed robots. The reported 22 trays/minute benchmark is not an industry-wide average, and the wage floor is not a typical packhouse wage.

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
≈ NZ$4.08 million/season
```

### Addressable recurring cost base

```text
Continuous-monitoring labour cost                      ≈ NZ$4.08 million/season
Provisional adaptation cost                            ≈ NZ$0.47–0.54 million/season
Current combined addressable recurring cost base       ≈ NZ$4.56–4.63 million/season
Proposal-level rounded figure                          ≈ NZ$4.6 million/season
```

The combined range is retained from the current central calculations. The provisional adaptation assumptions will be audited next; until their unrounded inputs are documented, the combined range should not be reconstructed from the displayed rounded components alone.

### Illustrative reduction

```text
Illustrative reduction                                 = 50%
Current illustrative result                            ≈ NZ$2.28–2.31 million/season
Proposal-level rounded figure                          ≈ NZ$2.3 million/season
```

The 50% reduction is illustrative, not a predicted RDF outcome.
