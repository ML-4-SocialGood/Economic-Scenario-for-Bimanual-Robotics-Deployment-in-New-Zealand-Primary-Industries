# Economic Scenario for Bimanual Robotics Deployment in New Zealand Primary Industries: Assumptions, Evidence, Sensitivity and Pathways to Impact

**Technical Report supporting the University of Auckland 2026 Research Development Fund proposal**

**Status:** Draft technical report — Phase 2 prose draft
**Date:** August 2026

## Executive Summary

This report presents an auditable economic scenario for bimanual robotics deployment in New Zealand primary industries in support of the University of Auckland 2026 Research Development Fund proposal. Kiwifruit packing provides the representative deployment context. The externally sourced inputs are an approximately 225 million-tray 2026 New Zealand kiwifruit harvest, approximately 39 packing facilities, a reported automated tray-packing benchmark of 22 trays/minute, the NZ$23.95/hour adult minimum-wage floor, and a NZ$102,115/year Automation Engineer salary anchor. The throughput benchmark is used for normalisation and is not treated as an industry-wide average.

The scenario combines these inputs with explicit assumptions: a 90-day season, 16 operating hours per day, one paid worker continuously monitoring each operating workstation-equivalent, 250 salary-equivalent workdays per year, two adaptation events per season per scaling unit, and five engineer-days per event. Adaptation is evaluated using alternative facility-equivalent and workstation-equivalent scaling bases. Under these assumptions, the continuous-monitoring component is NZ$4.082 million per season and the adaptation component is approximately NZ$0.16–0.48 million per season. The combined scenario is approximately NZ$4.24–4.57 million per season, expressed at proposal level as an illustrative addressable recurring cost range of approximately NZ$4.2–4.6 million per season. An illustrative 50% reduction yields approximately NZ$2.1–2.3 million per season arithmetically.

Objectives 1 and 3 provide the adaptation and continuous-monitoring pathways monetised in this scenario. Objective 2 may provide a separate benefit through reduced robot-specific demonstration collection, but that component is not monetised. The figures are neither observed sector expenditure nor predicted RDF savings. Realised benefit would require downstream technical validation, systems integration, operational and cost validation, suitable deployment configurations, and industry adoption. The purpose of the analysis is not to forecast project returns, but to establish a transparent, auditable line-of-sight from the deployment problems addressed by the RDF project to a plausible recurring cost base in a representative New Zealand primary-industry context.

## 1. Purpose and Scope

This technical report supports the University of Auckland 2026 RDF proposal by documenting an economic scenario associated with recurring supervision and adaptation burdens in robotic deployment. New Zealand kiwifruit packing is used as the primary-industry context because the repository contains audited evidence for sector throughput, packing facilities and a reported automated packing rate. The analysis connects those inputs to an explicit calculation chain; it does not present a sector census or an economic forecast.

Workstation-equivalents are throughput-normalisation constructs, not a census of installed robots. The reported 22 trays/minute rate is used to normalise seasonal throughput and is not an industry-wide average. The analysis does not claim that all New Zealand kiwifruit is processed by the cited equipment or in the cited format, or that the resulting workstation-equivalents correspond to installed robotic systems.

The resulting cost range is a modelled scenario under stated assumptions. It is not observed national robotics expenditure, observed sector expenditure, or a forecast of RDF returns. Its role is to make the evidence, assumptions, calculations and limitations inspectable while preserving the distinction between research outputs, downstream translation and any economic benefit that might later be realised.

## 2. Scenario Definition

**Table 1. Scenario parameters and classifications**

| Category | Parameter | Value | Classification |
| --- | --- | --- | --- |
| Sector context | 2026 New Zealand kiwifruit harvest | approximately 225 million trays | externally sourced fact |
| Sector context | Packing facilities | approximately 39 | externally sourced fact |
| Throughput | Automated tray-packing benchmark | 22 trays/minute | externally sourced fact |
| Labour cost | Adult minimum wage | NZ$23.95/hour | externally sourced fact |
| Engineering cost | Automation Engineer salary | NZ$102,115/year | externally sourced fact / central calculation input |
| Operations | Operating season | 90 days | explicit modelling assumption |
| Operations | Operating time | 16 hours/day | explicit modelling assumption |
| Monitoring | Continuous monitoring | one paid worker per operating workstation-equivalent | explicit modelling assumption |
| Engineering cost | Salary-equivalent workdays | 250/year | explicit modelling assumption |
| Adaptation | Adaptation frequency | 2 events/season/scaling unit | illustrative modelling assumption |
| Adaptation | Engineering effort | 5 engineer-days/event | illustrative modelling assumption |
| Adaptation | Adaptation scaling | facility-equivalent and workstation-equivalent | structural sensitivity |
| Reduction | Reduction case | 50% | illustrative scenario |

The first five parameters are externally sourced facts, with the salary also serving as the central adaptation calculation input. Operating conditions and monitoring are explicit modelling assumptions, while adaptation frequency and engineering effort are illustrative modelling assumptions rather than observed industry averages. The alternative adaptation scaling bases represent structural sensitivity, and the 50% case is an illustrative reduction scenario rather than a predicted outcome.

## 3. Evidence Base

### 3.1 Sector throughput

New Zealand Kiwifruit Growers Incorporated reported that approximately 225 million trays of kiwifruit were harvested in New Zealand in 2026, with only small volumes remaining on orchards at publication [1]. This value is the sector-throughput input and supplies the numerator for the sector-wide workstation-equivalent calculation. It remains an approximate published total rather than a count produced by this analysis.

### 3.2 Packing facilities

New Zealand Kiwifruit Growers Incorporated lists approximately 39 packing facilities used in the New Zealand kiwifruit industry [2]. The analysis uses this approximate count for facility normalisation, deriving workstation-equivalents per facility-equivalent, and as the scaling basis for the facility-scaled adaptation scenario. It is not used to infer that facilities have uniform equipment, throughput or operating arrangements.

### 3.3 Automated packing throughput benchmark

Farmers Weekly, published by AgriHQ Ltd, reported a robotic packer in a New Zealand kiwifruit packhouse operating at 22 trays/minute [3]. The rate is used only as the throughput-normalisation benchmark for calculating seasonal output per workstation-equivalent. It is a reported example, not an industry-wide average, and the analysis does not claim that all New Zealand kiwifruit is handled by the cited system or format.

The benchmark is used only to normalise throughput; it is not used as evidence about the configuration or capabilities of the proposed bimanual system.

### 3.4 Monitoring wage floor

Employment New Zealand records an adult minimum wage of NZ$23.95/hour from 1 April 2026 [4]. This figure provides a transparent wage-floor input for the continuous-monitoring cost calculation. It is not presented as a typical packhouse wage and therefore should be interpreted as a clearly specified cost basis within the scenario rather than evidence of actual monitoring pay.

### 3.5 Automation-engineering salary anchor

SEEK New Zealand reports an average advertised Automation Engineer salary of NZ$102,115/year in the Engineering category [5]. SEEK states that its salary insights use full-time salary ranges disclosed by employers in SEEK job advertisements. The NZ$102,115 value is the central adaptation calculation input and is converted to an engineer-day cost using the explicit 250-workday assumption.

### 3.6 Engineering-salary contextual cross-check

Tahatū Career Navigator lists a most-common annual pay range of NZ$68,000–109,000 and an upper pay figure of NZ$135,000 for mechatronics engineer, with related titles including robotics engineer and automation engineer [6]. This source provides contextual corroboration for the salary anchor. It is not a second calculation input, and no value from its pay range enters the calculation chain.

## 4. Calculation Method

### 4.1 Seasonal throughput per workstation-equivalent

The reported 22 trays/minute benchmark is applied across the assumed 16-hour operating day and 90-day season. This produces a throughput-normalisation capacity rather than an installed-machine count:

`22 × 60 × 16 × 90 = 1,900,800 trays/workstation-equivalent/season`

### 4.2 Sector-wide workstation-equivalents

Dividing the approximate sector harvest by the normalised seasonal throughput gives the sector-wide throughput requirement expressed as workstation-equivalents:

`225,000,000 ÷ 1,900,800 = 118.37 workstation-equivalents`

### 4.3 Workstation-equivalents per facility-equivalent

The sector-wide throughput requirement is then divided by the approximate facility count to provide a facility-normalised value:

`118.37 ÷ 39 = 3.04`

The resulting 3.04 value is workstation-equivalents per facility-equivalent. It is not an assertion about the equipment installed at any particular facility.

### 4.4 Continuous-monitoring component

The monitoring component applies the wage-floor input to one paid worker for every operating workstation-equivalent across the assumed operating period:

`118.37 × 16 × 90 × NZ$23.95 = NZ$4.082m/season`

The monitoring calculation represents an explicit one-to-one continuous-monitoring scenario; it does not assert that this staffing configuration is current industry practice.

### 4.5 Engineer-day cost

The central advertised salary input is converted to an engineer-day rate using the 250 salary-equivalent workday assumption:

`NZ$102,115 ÷ 250 = NZ$408.46/engineer-day`

### 4.6 Adaptation component

The adaptation calculation uses the illustrative assumptions of two events per season per scaling unit and five engineer-days per event. The first scenario treats each facility-equivalent as an adaptation scaling unit.

Facility scaling:

`39 × 2 × 5 × NZ$408.46 = NZ$159,299 ≈ NZ$0.16m/season`

The alternative scenario treats each workstation-equivalent as the scaling unit.

Workstation scaling:

`118.37 × 2 × 5 × NZ$408.46 = NZ$483,494 ≈ NZ$0.48m/season`

These are alternative scaling scenarios, not a confidence interval.

Neither basis is presented as an observed industry-wide adaptation practice. Showing both keeps the effect of the scaling choice visible without adding a further sensitivity case.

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

Within this scenario, continuous monitoring is the dominant calculated component at NZ$4.082 million per season. This is a consequence of the explicit one-to-one monitoring configuration, operating assumptions and wage-floor input, not an observed industry fact. The adaptation component is approximately NZ$0.16–0.48 million per season depending on whether it is scaled by facility-equivalents or workstation-equivalents. Combining the monitoring and alternative adaptation results gives approximately NZ$4.24–4.57 million per season, which is reported at proposal level as approximately NZ$4.2–4.6 million per season.

### 5.1 Structural sensitivity

The range represents structural sensitivity to the adaptation scaling unit. Its lower end uses facility-equivalent scaling, while its upper end uses workstation-equivalent scaling. The difference is therefore a transparent consequence of alternative model structures, not statistical uncertainty and not a confidence interval. Neither scaling rule is claimed to be observed industry-wide practice.

Two recorded reconfiguration examples—from a reconfigurable-workstation study [7] and a vendor case study [8]—are retained only as contextual evidence of variation across settings; neither is used to calibrate the illustrative five-engineer-day assumption.

## 6. Interpretation of the Economic Scenario

The proposal-level range of approximately NZ$4.2–4.6 million per season describes an illustrative addressable recurring supervision-and-adaptation cost base under the stated assumptions. It combines a one-to-one continuous-monitoring scenario with the two alternative adaptation scaling bases. It is not observed sector expenditure and does not establish that organisations currently incur these costs in the modelled configuration. In this report, **addressable cost base ≠ realised economic benefit**.

Applying an illustrative 50% reduction to the combined range produces approximately NZ$2.1–2.3 million per season arithmetically. That result is not predicted RDF savings and does not attribute a realised financial outcome to a research milestone. Actual labour or engineering capacity released, and any realised operating-cost reduction, would depend on subsequent validation, integration, deployment configuration, actual staffing and adaptation requirements, and adoption.

The monetised pathways correspond to Objectives 1 and 3. Objective 1 maps to engineering effort associated with policy updating or adaptation as deployment conditions change, while Objective 3 maps to the burden of continuous human monitoring. Objective 2 may provide a separate pathway through reduced robot-specific demonstration collection, but that component is not monetised in the present scenario. Keeping it outside the calculation avoids assigning a monetary value without an audited evidence and assumption chain.

## 7. Commercial and Translation Context in New Zealand Agricultural Automation

### 7.1 LeaderBrand LaserTech Project

The Ministry for Primary Industries lists NZ$489,375 of public funding and NZ$734,064 of co-investment for the two-year LeaderBrand LaserTech Project, giving total project investment of NZ$1,223,439 [9]. The project trials AI-enabled laser-weeding technology in Gisborne and collects performance, cost and return-on-investment information to inform future adoption decisions. It is relevant here only as contextual evidence of deployment-oriented co-investment and adoption-oriented field evaluation in New Zealand agricultural automation; it is not evidence for bimanual manipulation specifically.

### 7.2 Yamaha Motor and Robotics Plus

Yamaha Motor completed its acquisition of Tauranga-based agricultural-automation company Robotics Plus in April 2025 and obtained 100% of voting rights [10]. Yamaha's FY2025 report records an acquisition cost of ¥9.052 billion, comprising ¥4.152 billion in cash consideration, stated as NZ$47.6 million, and ¥4.900 billion representing the fair value of Yamaha's pre-existing equity interest. The acquisition cost should therefore not be interpreted as ¥9.052 billion paid entirely in cash.

### 7.3 Interpretation

Together, these cases provide contextual evidence of deployment-oriented co-investment, field evaluation and strategic corporate investment within New Zealand agricultural automation. They occupy different points in a broader translation context and are not calculation inputs for the kiwifruit scenario. Neither case establishes project-specific market demand, adoption, or commercial returns for the proposed bimanual robotics research.

## 8. Pathway from RDF Research Outputs to Economic Benefit

```text
RDF research outputs
↓
Continual-learning and human-video-transfer methods; a formal definition and labelled dataset for bimanual failure; runtime failure-detection methods; hardware evidence; publications; and benchmark assets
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

The direct RDF outputs sit within the project team's responsibility. They comprise the research methods, failure definition and labelled dataset, runtime failure-detection methods, hardware evidence, publications and benchmark assets shown at the start of the pathway. Delivering those outputs does not itself establish operating-cost reduction. Subsequent field validation, systems integration with production hardware and workflows, and operational and cost validation would be needed before adoption could support the potential operating outcomes shown.

Later translation may require external funding, industry collaboration and suitable research-translation or commercialisation mechanisms. Field validation, integration and industry adoption are downstream outcomes influenced by organisations and users beyond the research team and are not guaranteed RDF deliverables. Control and attribution diminish along the pathway. Any realised benefit would depend on technical validation, systems integration, deployment configuration, actual staffing and adaptation requirements, and adoption; accordingly, the pathway does not map an RDF milestone directly to savings.

## 9. Translation, Knowledge Mobilisation and Commercialisation

Publications can support dissemination, while selected research assets may support reproducibility and knowledge mobilisation. Where outputs may have translational or commercial potential, release decisions should be made with appropriate University advice so that knowledge mobilisation can proceed while preserving suitable options for research translation, commercialisation and future industry collaboration. This position neither commits all methods, data, code or benchmark assets to open release nor states that outputs will be kept closed, and it does not assume patentability or guarantee that commercialisation will occur.

## 10. Limitations

- Workstation-equivalents are throughput-normalisation constructs, not a census of installed robots.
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

This report establishes an auditable recurring supervision-and-adaptation cost base for a representative New Zealand primary-industry context under explicit assumptions. Its calculation chain separates externally sourced facts, modelling assumptions, derived results and contextual evidence. The proposal-level range of approximately NZ$4.2–4.6 million per season is therefore an illustrative addressable scenario rather than observed sector expenditure, and the approximately NZ$2.1–2.3 million 50% case is an arithmetic illustration rather than predicted RDF savings.

The economic interpretation remains conditional on translation beyond the RDF research outputs. Realised benefit would require technical and field validation, integration with production systems and workflows, operational and cost validation, suitable deployment configurations, actual staffing and adaptation requirements, and industry adoption. These downstream stages are not guaranteed RDF deliverables, and the research team's control and attribution diminish as the pathway progresses.

Within those boundaries, the scenario links the adaptation and monitoring burdens associated with Objectives 1 and 3 to a transparent recurring cost base. Objective 2 retains a separate potential pathway through reduced robot-specific demonstration collection but is not monetised. The value of the scenario is therefore not as a forecast, but as an auditable line-of-sight between the deployment problems targeted by the research and the scale of recurring operating burdens that successful later translation could potentially address.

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
