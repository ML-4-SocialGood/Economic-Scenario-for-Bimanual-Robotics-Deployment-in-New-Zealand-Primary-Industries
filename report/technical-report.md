# Economic Scenario for Bimanual Robotics Deployment in New Zealand Primary Industries: Assumptions, Evidence, Sensitivity and Pathways to Impact

**Technical Report supporting the University of Auckland 2026 Research Development Fund proposal**

**Status:** Draft technical report — Phase 1 evidence mapping
**Date:** August 2026

## Executive Summary

- The scenario uses New Zealand kiwifruit packing as the primary-industry deployment context.
- The 2026 New Zealand kiwifruit harvest is approximately 225 million trays.
- Approximately 39 packing facilities are used in the New Zealand kiwifruit industry.
- A reported New Zealand automated tray-packing benchmark is 22 trays/minute.
- The monitoring calculation uses the NZ$23.95/hour adult minimum-wage floor.
- The adaptation calculation uses the NZ$102,115/year Automation Engineer salary anchor.
- The continuous-monitoring component is NZ$4.082m/season.
- The facility-scaled adaptation component is approximately NZ$0.16m/season.
- The workstation-scaled adaptation component is approximately NZ$0.48m/season.
- The combined addressable recurring cost scenario is approximately NZ$4.24–4.57m/season.
- The proposal-level rounded range is approximately NZ$4.2–4.6m/season.
- The illustrative 50% case is approximately NZ$2.1–2.3m/season.
- The Objective 2 demonstration-collection benefit is not monetised.
- The scenario is not observed sector expenditure.
- The 50% case is not a predicted RDF outcome.
- Realised benefit requires downstream validation, integration and adoption.

[PHASE 2: Convert the audited headline points above into a 250–350 word Executive Summary without strengthening any claim.]

## 1. Purpose and Scope

- This report supports the University of Auckland 2026 RDF proposal.
- It presents a scenario, not an economic forecast.
- Kiwifruit packing is the New Zealand primary-industry deployment context.
- Workstation-equivalents are throughput-normalisation constructs.
- They are not a census of installed robots.
- The scenario is not observed nationwide robotics expenditure.
- It is not a forecast of RDF returns.
- The 22 trays/minute rate is a throughput-normalisation benchmark, not an industry-wide average.

Workstation-equivalents are throughput-normalisation constructs, not a census of installed robots.

[PHASE 2: Develop these scope boundaries into approximately 2–3 concise paragraphs.]

## 2. Scenario Definition

**Table 1. Scenario parameters and classifications**

| Category | Parameter | Value | Classification |
| --- | --- | --- | --- |
| Sector context | 2026 New Zealand kiwifruit harvest | approximately 225 million trays | externally sourced fact |
| Sector context | Packing facilities | approximately 39 | externally sourced fact |
| Throughput | Automated tray-packing benchmark | 22 trays/minute | externally sourced fact |
| Labour cost | Adult minimum wage | NZ$23.95/hour | externally sourced fact |
| Engineering cost | Automation Engineer salary | NZ$102,115/year | central salary input |
| Operations | Operating season | 90 days | explicit modelling assumption |
| Operations | Operating time | 16 hours/day | explicit modelling assumption |
| Monitoring | Continuous monitoring | 1 worker/workstation-equivalent | explicit modelling assumption |
| Engineering cost | Salary-equivalent workdays | 250/year | explicit modelling assumption |
| Adaptation | Adaptation frequency | 2 events/season/scaling unit | illustrative modelling assumption |
| Adaptation | Engineering effort | 5 engineer-days/event | illustrative modelling assumption |
| Adaptation | Adaptation scaling | facility-equivalent and workstation-equivalent | structural sensitivity |
| Reduction | Reduction case | 50% | illustrative scenario |

## 3. Evidence Base

### 3.1 Sector throughput

- **Audited value:** Approximately 225 million trays in the 2026 New Zealand kiwifruit harvest.
- **Source organisation:** New Zealand Kiwifruit Growers Incorporated (NZKGI).
- **Exact role in analysis:** Sector-throughput numerator used to derive sector-wide workstation-equivalents.
- **Existing limitation/interpretation:** The published value is approximate, with only small volumes remaining on orchards at publication.

### 3.2 Packing facilities

- **Audited value:** Approximately 39 packing facilities used in the New Zealand kiwifruit industry.
- **Source organisation:** New Zealand Kiwifruit Growers Incorporated (NZKGI).
- **Exact role in analysis:** Denominator used to derive workstation-equivalents per facility-equivalent and scaling unit for the facility-scaled adaptation scenario.
- **Existing limitation/interpretation:** The facility count is approximate.

### 3.3 Automated packing throughput benchmark

- **Audited value:** 22 trays/minute.
- **Source organisation:** Farmers Weekly, published by AgriHQ Ltd.
- **Exact role in analysis:** Throughput-normalisation benchmark used to calculate seasonal throughput per workstation-equivalent.
- **Existing limitation/interpretation:** The value is a reported New Zealand robotic-packer benchmark, not an industry-wide average.

### 3.4 Monitoring wage floor

- **Audited value:** NZ$23.95/hour from 1 April 2026.
- **Source organisation:** Employment New Zealand.
- **Exact role in analysis:** Wage-floor input for the continuous-monitoring cost scenario.
- **Existing limitation/interpretation:** The value is a transparent wage floor, not a typical packhouse wage.

### 3.5 Automation-engineering salary anchor

- **Audited value:** NZ$102,115/year average advertised Automation Engineer salary in the Engineering category.
- **Source organisation:** SEEK New Zealand.
- **Exact role in analysis:** Central adaptation calculation input used to derive engineer-day cost.
- **Existing limitation/interpretation:** SEEK states that its salary insights are based on full-time salary ranges disclosed by employers in SEEK job advertisements.

### 3.6 Engineering-salary contextual cross-check

- **Audited value:** Most-common annual pay range of NZ$68,000–109,000 and an upper pay figure of NZ$135,000 for mechatronics engineer, with related titles including robotics engineer and automation engineer.
- **Source organisation:** Tahatū Career Navigator, Tertiary Education Commission Te Amorangi Mātauranga Matua.
- **Exact role in analysis:** Contextual corroboration for the central engineering-salary input.
- **Existing limitation/interpretation:** This evidence is not a second calculation input.

## 4. Calculation Method

### 4.1 Seasonal throughput per workstation-equivalent

`22 × 60 × 16 × 90 = 1,900,800 trays/workstation-equivalent/season`

### 4.2 Sector-wide workstation-equivalents

`225,000,000 ÷ 1,900,800 = 118.37 workstation-equivalents`

### 4.3 Workstation-equivalents per facility-equivalent

`118.37 ÷ 39 = 3.04`

### 4.4 Continuous-monitoring component

`118.37 × 16 × 90 × NZ$23.95 = NZ$4.082m/season`

The monitoring calculation represents an explicit one-to-one continuous-monitoring scenario; it does not assert that this staffing configuration is current industry practice.

### 4.5 Engineer-day cost

`NZ$102,115 ÷ 250 = NZ$408.46/engineer-day`

### 4.6 Adaptation component

Facility scaling:

`39 × 2 × 5 × NZ$408.46 = NZ$159,299 ≈ NZ$0.16m/season`

Workstation scaling:

`118.37 × 2 × 5 × NZ$408.46 = NZ$483,494 ≈ NZ$0.48m/season`

These are alternative scaling scenarios, not a confidence interval.

## 5. Results and Sensitivity

**Table 2. Seasonal scenario results**

| Component | Scenario | Seasonal value |
| --- | --- | ---: |
| Continuous monitoring | Central | NZ$4.082m |
| Adaptation | Facility-scaled | approximately NZ$0.16m |
| Adaptation | Workstation-scaled | approximately NZ$0.48m |
| Combined addressable recurring cost | Alternative scaling | approximately NZ$4.24–4.57m |
| Proposal-level combined range | Rounded | approximately NZ$4.2–4.6m |
| Illustrative reduction | 50% | approximately NZ$2.1–2.3m |

### 5.1 Structural sensitivity

- The range is driven by alternative adaptation scaling units.
- It represents structural sensitivity to the adaptation scaling unit.
- It does not represent statistical uncertainty.
- It is not a confidence interval.
- Neither scaling rule is claimed to be observed industry-wide practice.

## 6. Interpretation of the Economic Scenario

- Approximately NZ$4.2–4.6m is an illustrative addressable recurring supervision-and-adaptation cost base.
- It is not observed sector expenditure.
- Approximately NZ$2.1–2.3m is an illustrative 50% scenario.
- It is not predicted RDF savings.
- Objective 1 contributes the adaptation pathway.
- Objective 3 contributes the monitoring pathway.
- Objective 2 offers a separate demonstration-collection pathway.
- Objective 2 is not monetised.

[PHASE 2: Explain the distinction between addressable cost base and realised economic benefit.]

## 7. Commercial and Translation Context in New Zealand Agricultural Automation

### 7.1 LeaderBrand LaserTech Project

- The Ministry for Primary Industries lists NZ$489,375 of public funding.
- Co-investment is NZ$734,064.
- Total project investment is NZ$1,223,439.
- The project runs for two years.
- It trials AI-enabled laser-weeding technology in Gisborne.
- It collects performance, cost and return-on-investment information to inform future adoption decisions.

### 7.2 Yamaha Motor and Robotics Plus

- The acquisition was completed in April 2025.
- Robotics Plus is a Tauranga-based agricultural-automation company.
- Yamaha Motor obtained 100% of voting rights after the acquisition.
- The acquisition cost was ¥9.052 billion.
- Cash consideration was ¥4.152 billion, stated as NZ$47.6 million.
- The fair value of Yamaha Motor's pre-existing equity interest was ¥4.900 billion.

### 7.3 Interpretation

- These examples provide contextual evidence of investment and translation activity in New Zealand agricultural automation.
- They are not calculation inputs.
- They do not establish project-specific market demand.
- They do not establish adoption or commercial returns for the proposed bimanual robotics research.

## 8. Pathway from RDF Research Outputs to Economic Benefit

```text
RDF research outputs
↓
Methods, datasets, runtime detector, hardware evidence, publications, benchmark assets
↓
Subsequent field validation
↓
Systems integration with production hardware and workflows
↓
Operational and cost validation
↓
Industry adoption
↓
Potential operating outcomes:
- reduced policy-updating/adaptation burden
- reduced continuous-monitoring burden
- reduced robot-specific demonstration-collection burden
↓
Potential realised economic impact:
- released labour and engineering capacity
- reduced realised operating expenditure
- productivity benefit
```

- Direct RDF outputs are within the project team's control.
- Later translation may require external funding, industry collaboration and/or suitable translation mechanisms.
- Field validation, systems integration and adoption are downstream, not guaranteed RDF deliverables.
- Control and attribution diminish downstream.
- Realised benefit depends on technical validation, integration, deployment configuration, actual staffing and adaptation requirements, and adoption.

## 9. Translation, Knowledge Mobilisation and Commercialisation

- Publications can support dissemination.
- Selected research assets can support reproducibility and knowledge mobilisation.
- Release decisions for outputs that may have translational or commercial potential should be made with appropriate University advice.
- These decisions should preserve suitable options for research translation, commercialisation and future industry collaboration.

## 10. Limitations

- Workstation-equivalents are throughput-normalisation constructs.
- The 22 trays/minute benchmark is not an industry-wide average.
- NZ$23.95/hour is a wage floor, not a typical packhouse wage.
- The 90-day operating season is an assumption.
- The 16-hour operating day is an assumption.
- One worker per workstation-equivalent is a scenario assumption.
- The 250 workdays/year basis is a modelling assumption.
- Two adaptation events per season per scaling unit is illustrative.
- Five engineer-days per event is illustrative.
- Facility-equivalent versus workstation-equivalent scaling is structural sensitivity.
- The scaling scenarios are not a confidence interval.
- The 50% reduction is illustrative.
- Objective 2 is not monetised.
- Reconfiguration-time examples are contextual only and do not substantiate the 5-engineer-day assumption.
- Commercial examples are contextual only.
- No industry adoption is predicted.
- No realised saving is predicted.
- Approximately NZ$4.2–4.6m is not observed sector expenditure.

## 11. Conclusion

1. The scenario establishes an auditable recurring supervision-and-adaptation cost base under explicit assumptions.
2. Realised benefit requires downstream validation, integration and adoption.
3. The value of the scenario is its line-of-sight between research-targeted deployment problems and the scale of recurring operating burdens that successful later translation could potentially address.

[PHASE 2: Convert these points into a concise three-paragraph conclusion.]

## References

1. New Zealand Kiwifruit Growers Incorporated (NZKGI). *New Zealand’s largest ever kiwifruit harvest now complete*. 18 June 2026. https://www.nzkgi.org.nz/new-zealands-largest-ever-kiwifruit-harvest-now-complete/
2. New Zealand Kiwifruit Growers Incorporated (NZKGI). *Organisations*. Undated; accessed 16 August 2026. https://www.nzkgi.org.nz/organisations/
3. Farmers Weekly, published by AgriHQ Ltd. *New tech boosts pack house output*. 4 June 2019. https://www.farmersweekly.co.nz/news/new-tech-boosts-pack-house-output/
4. Employment New Zealand. *Minimum wage rates and types*. Published 1 March 2024; last modified 1 April 2026. https://www.employment.govt.nz/pay-and-hours/pay-and-wages/minimum-wage/minimum-wage-rates-and-types
5. SEEK New Zealand. *Automation Engineer salary*. Undated; accessed 16 August 2026. https://www.seek.co.nz/career-advice/role/automation-engineer/salary
6. Tahatū Career Navigator, Tertiary Education Commission Te Amorangi Mātauranga Matua. *Mechatronics engineer*. Undated; accessed 16 August 2026. https://tahatu.govt.nz/work/explore-career-ideas/occupation/T00189-mechatronics-engineer
7. International Journal of Computer Integrated Manufacturing, Taylor & Francis. *A Digital Twin-based paradigm for programming and control of cooperating robots in reconfigurable production systems*. Published online 15 November 2024. https://doi.org/10.1080/0951192X.2024.2428683
8. Mitsubishi Electric Automation, Inc. *Southie Autonomy Achieves Code-Free Task Changeover in Minutes*. First released December 2023. https://us.mitsubishielectric.com/fa/en/resources/case-studies/assets/southie-autonomy/
9. Ministry for Primary Industries, New Zealand Government. *Primary sector investment projects / LeaderBrand LaserTech Project*. Project start 20 February 2026. https://www.mpi.govt.nz/funding-rural-support/sustainable-food-fibre-futures/primary-sector-investment-projects
10. Yamaha Motor Co., Ltd. *Business Results for the Fiscal Year Ended December 31, 2025*. FY2025 report; acquisition completed 1 April 2025. https://global.yamaha-motor.com/ir/library/report/pdf/2025/2025report-e.pdf

## Appendix A. Evidence Register

| Ref. | Evidence item | Exact role in analysis | Classification |
| ---: | --- | --- | --- |
| 1 | Approximately 225 million trays in the 2026 New Zealand kiwifruit harvest | Sector-throughput numerator used to derive sector-wide workstation-equivalents | calculation input |
| 2 | Approximately 39 packing facilities | Denominator for workstation-equivalents per facility-equivalent and facility-scaled adaptation unit | calculation input |
| 3 | 22 trays/minute automated tray-packing benchmark | Throughput-normalisation input | calculation input |
| 4 | NZ$23.95/hour adult minimum wage | Wage-floor input for the continuous-monitoring component | calculation input |
| 5 | NZ$102,115/year Automation Engineer salary | Central salary input used to derive engineer-day cost | calculation input |
| 6 | Mechatronics-engineer pay range and related titles | Cross-check for the engineering-salary anchor; not a second calculation input | contextual corroboration |
| 7 | Workstation reconfiguration of around two weeks and downtime of 1–2 days in the proposed scenario | Context for adaptation-time uncertainty; does not substantiate the 5-engineer-day assumption | contextual adaptation-time evidence |
| 8 | Robot task changeover in ten minutes or less in the reported case | Context for adaptation-time uncertainty; does not substantiate the 5-engineer-day assumption | contextual adaptation-time evidence |
| 9 | LeaderBrand LaserTech Project funding and adoption-oriented field evaluation | Context for deployment-oriented co-investment and translation activity | contextual commercial/translation evidence |
| 10 | Yamaha Motor acquisition of Robotics Plus | Context for strategic corporate investment and translation activity | contextual commercial/translation evidence |
