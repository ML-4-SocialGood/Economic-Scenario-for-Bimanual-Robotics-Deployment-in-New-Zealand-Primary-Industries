# Greenshell™ Mussel Processing Evidence Report

**Technical Report supporting the University of Auckland 2026 Research Development Fund proposal**

**Status:** Audited technical report — Version 1
**Date:** August 2026
**Evidence reviewed through:** 18 August 2026

## Executive Summary

This report examines post-harvest New Zealand Greenshell™ mussel processing as a representative context for research on reliable bimanual robot manipulation. The relevant task is coordinated handling, opening and shucking after harvest, not mussel farming. Existing purpose-built shell-opening machinery demonstrates that opposed contact, gaping, cutting and separation have production value. Current and recent recruitment evidence also shows that worker-performed opening remains present. The opportunity is therefore not automation from zero; it is research into manipulation capabilities that may become more adaptable and reliable as biological products, tasks and operating conditions change.

Mussel opening is a **mechanically relevant analogue and representative manipulation structure** for bimanual manipulation. Existing automatic mussel openers are specialised processing machines, not general-purpose bimanual robots, and this report does not claim otherwise.

The economic analysis is a transparent labour-equivalent scenario, not a forecast. It combines:

- a rounded production basis of 90,000 greenweight tonnes and approximately 1.78 billion market-ready adult mussels per year from peer-reviewed retrospective analysis;
- a 2023 Talley’s recruitment estimate of 11,000 mussels during an 8.5-hour opener day;
- the official 2026 adult minimum wage of NZ$23.95 per hour as a transparent lower direct-wage anchor;
- a conservative NZ$28.00-per-hour opener-specific comparison benchmark, where the 2023 Talley’s recruitment source reported estimated actual earnings of over NZ$28 per hour; and
- a 30% **historically anchored manual-addressable scenario**, based on Talley’s 2022 statement that it processed about 30% of the national harvest and that raw mussels in the described operation were hand-opened.

The 30% is not an estimate of the current national manual-processing share. Applying it as a scenario produces approximately 27,000 tonnes, 412,636 opener-equivalent hours and **NZ$9.9–11.6 million per year of modelled opener-equivalent labour activity**. This is not observed national expenditure. Structural sensitivities at 50% and 70% produce approximately NZ$16.5–19.3 million and NZ$23.1–27.0 million respectively; those shares are assumptions, not observed industry shares.

Applying an illustrative 50% reduction to the central 30% base gives **NZ$4.9–5.8 million per year arithmetically**. This is not predicted savings, an expected project return, a claimed effect size or an RDF deliverable. It shows only the scale of a possible downstream benefit if later research, field validation, food-safe integration, operational validation and adoption were to make half of the modelled burden addressable.

The evidence supports three research connections:

1. biological variation makes processing a credible context for investigating continual learning;
2. a New Zealand processor has analysed skilled opening practice using slow-motion worker video, establishing a human-video-to-manipulation knowledge pathway; and
3. the relational structure and documented fault states of automatic opening make runtime failure detection the strongest conceptual connection.

None of these connections establishes field validation, deployment readiness, a processor partnership, access to industry video, realised savings or guaranteed impact.

## 1. Purpose and Scope

This technical report supports the University of Auckland 2026 RDF proposal by documenting an auditable evidence base and economic scenario for reliable bimanual manipulation in New Zealand Greenshell™ mussel processing. It uses one representative primary-industry context to connect externally sourced evidence, explicit modelling assumptions, derived quantities, interpretation and downstream pathways without merging those categories.

The scope is:

- post-harvest Greenshell™ mussel processing;
- coordinated shell handling, opening, adductor cutting, shell separation and shucking;
- existing specialised automation and continuing worker-performed activity;
- biological variability relevant to adaptable manipulation;
- a transparent addressable labour-equivalent scenario; and
- the requirements between RDF research outputs and any eventual sector impact.

Farm-side aquaculture provides national and community context only. Farming is not presented as the representative bimanual manipulation task. The report does not estimate the current national split between manual and automated opening, predict robotic performance, or assess any particular commercial deployment.

The calculation audit is in [calculations.md](calculations.md), and the source-by-source evidence register is in [sources.md](sources.md).

## 2. New Zealand Sector and Processing Context

Peer-reviewed analysis published in 2022 described New Zealand Greenshell™ mussel production as having remained around 90,000 tonnes per year over the preceding decade, corresponding to approximately 1.78 billion market-ready adult mussels annually [1]. These rounded retrospective quantities are used together as the scenario denominator; they are not asserted as an exact 2025 or 2026 production total.

Post-harvest processing produces several product forms. Seafood New Zealand’s official calendar-year export statistics distinguish frozen half-shell, frozen meat and frozen whole mussels [2, 3]. Within those three frozen formats:

| Calendar year | Half-shell share of frozen weight | Half-shell plus meat share of frozen weight | Half-shell plus meat share of frozen value |
| --- | ---: | ---: | ---: |
| 2024 | 85.4% | 89.6% | 93.0% |
| 2025 | 82.4% | 87.3% | 91.8% |

The 2025 percentages are calculated from 22,527,262 kg of frozen half-shell product, 1,351,419 kg of frozen meat and 27,337,239 kg across the three frozen formats; the associated values were NZ$280,630,077, NZ$17,598,614 and NZ$324,980,897 [2]. These statistics independently show that opening-dependent product forms are industrially material within the frozen export mix.

They do **not** reveal how mussels were opened. Product weight is not greenweight harvest weight, and different product forms have different processing yields. Export product mix is therefore not used to infer either the current manual-opening share or the greenweight tonnes processed manually.

## 3. Evidence for the Representative Manipulation Context

### 3.1 Worker-performed opening remains present

Current and recent evidence establishes occupation and task existence without establishing national task share:

- Talley’s stable regional-roles page describes Blenheim half-shell processing as partially steaming mussels open and removing one shell, and lists mussel openers and packers among roles at both Blenheim and Motueka [6].
- A 2026 Sanford Havelock factory-processing advertisement included a mussel-opener role: opening mussels while minimising waste and maintaining product integrity [7].
- Open Ocean’s current description of the Whakatōhea Mussels processing facility in Ōpōtiki lists shucking among its functions and identifies frozen meat and half-shell products [8].

These sources show that worker-performed opening or shucking has not disappeared. They do not establish how much current national production is manual, how many openers are employed nationally, or the manual-versus-automated share at any processor.

NZIER’s 2023 interview-based workforce report for MPI separately described some half-shell operators using automatic openers while others retained frontline activity [22]. This corroborates a mixed processing context, but it is not a census and supplies no current national split.

Historical scale evidence is kept separate. In May 2022, Talley’s stated that it processed about 30% of New Zealand’s annual 90,000-tonne harvest and described raw mussels in the operation as lightly blanched and hand-opened [4]. That company statement supplies the empirical anchor for the central scenario. It is not a current, independently audited national share.

### 3.2 Existing specialised shell-opening automation

New Zealand mussel processing has an established history of purpose-built opening automation. Sanford’s 2010 annual report recorded the commissioning of North Island Mussel Processors’ automated factory with 28 dual-channel automatic mussel-opening machines for half-shell production [10]. Sanford’s current innovation page lists automatic mussel openers among processing innovations that the company says reduced processing costs, without publishing the underlying evaluation [11].

The Sanford patent family describes the task sequence in more detail [12]:

1. mussels are singulated, visually oriented and referenced;
2. opposing cups contact and grip the two shell valves;
3. the cups pull apart to create a gape;
4. a knife enters between the valves and cuts or scrapes the adductor from one shell half;
5. the shell halves move in coordinated opposing directions while a hinge breaker assists separation; and
6. product and waste are routed according to detected state.

The patent also documents exception and fault states, including uncertain orientation, incorrect singulation, failure to establish vacuum, loader blockage, incomplete hinge break, knife knock-out, actuator timeouts, jams and communication faults. These descriptions support the physical and runtime-reliability relevance of relational manipulation. A patent discloses an apparatus and control logic; it does not establish measured commercial reliability or a learned failure detector.

The automatic opener is a conveyor-based, task-specific electromechanical system. Its opposed shell contacts are mechanically analogous to coordinated contacts on two sides of one object, but they are not two general-purpose robot arms. Existing automation validates production relevance while leaving open the research question of more flexible and adaptable manipulation.

### 3.3 Biological variability

Peer-reviewed studies establish several forms of Greenshell™ mussel variability:

- image analysis of 474 whole mussels measured length, width, height, projected area, colour and shape, with material within-sample ranges; the sample came from one Marlborough farm and one harvest date [14];
- historical allometry work found shell proportions depended on growing environment, with raft- and shore-grown mussels differing morphologically at similar lengths [15];
- shell-strength instrumentation was applied to more than 3,300 shells to examine differences among growing locations [16]; and
- a commercial-farm study found stock origin, growing site and seasonal spawning affected shell-length and flesh-weight growth [17].

Together, these studies support the restrained inference that biological product characteristics vary and may present changing object distributions. They make mussel processing a credible deployment context for adaptable manipulation. They do not demonstrate that existing opening machines frequently fail because of shell variation, nor do they quantify a present reconfiguration cost.

### 3.4 Human manipulation knowledge in video

Talley’s first-party account of a 2018 operational project reports that hundreds of mussel openers were filmed, techniques were analysed at approximately one-tenth normal speed, a selected technique was broken into six steps, and worker footage was used to support productivity and safety improvement. A Marine Farming Association profile corroborates the account [13].

This establishes a credible **human-video-to-manipulation knowledge pathway**: task-relevant human opening practice has existed in visual form and has been analysed operationally in this sector. The source does not establish that the footage remains available, can be shared, has the necessary research consent or labels, or can directly train the proposed model. This project has no claimed access to the footage and no claimed partnership with Talley’s or another processor.

## 4. Economic Scenario Definition

The model estimates a wage-equivalent value for a selected volume of manual opening activity:

```text
modelled addressable greenweight tonnes
× average mussels per greenweight tonne
÷ mussels per worker-day
× paid hours per worker-day
× hourly wage anchor
= opener-equivalent labour activity
```

The result is an activity/cost-base scenario. It is not achievable robotic savings and it is not RDF project return:

```text
addressable activity/cost base
≠ achievable robotic savings
≠ RDF project return
```

### 4.1 Central case: historically anchored 30% scenario

The central scenario applies 30% to the 90,000-tonne denominator because Talley’s reported a historical operation of that approximate national scale in which the described raw mussels were hand-opened [4]. It asks what the opener-equivalent activity would be **if** a corresponding 27,000 tonnes were treated as manually addressable under the model inputs.

It must not be read as:

- 30% of current New Zealand production being manually opened;
- an observed 2026 industry share;
- a proven lower bound; or
- a current Talley’s market-share or processing-method statement.

The current manual-versus-automated national share is not publicly known from the evidence reviewed.

## 5. Calculation Method

The calculation is reproduced below; exact values and classifications are in [calculations.md](calculations.md).

### 5.1 Mussels per greenweight tonne

```text
1,780,000,000 mussels ÷ 90,000 greenweight tonnes
= 19,777.78 mussels per greenweight tonne
```

This is an average derived from two rounded source quantities.

### 5.2 Worker time per tonne

```text
19,777.78 mussels/tonne ÷ 11,000 mussels/worker-day
= 1.79798 opener-days/tonne

1.79798 opener-days/tonne × 8.5 hours/day
= 15.28283 opener-hours/tonne
```

The 11,000/8.5-hour input is a Talley’s recruitment estimate from a specific 2023 operating context [5], not an independently validated national productivity distribution. The model treats the full 8.5-hour day as wage-paid opener-equivalent time; the source does not separate breaks or non-opening activity.

### 5.3 Wage-equivalent activity per tonne

The lower input is the official 2026 New Zealand adult minimum wage of NZ$23.95 per hour, effective from 1 April 2026 [23]. Employment New Zealand states that employees paid by piece rate must still receive at least the relevant minimum wage for each hour worked [23]. The wage-floor input is a transparent statutory direct-wage floor, not a typical mussel-opener wage.

For the higher comparison, the 2023 Talley’s recruitment source reports contract piece rates and estimated actual earnings of **over NZ$28 per hour** for the paired 11,000-mussel, 8.5-hour day [5]. The model uses exactly NZ$28.00 per hour as a conservative opener-specific point benchmark. It is not an upper wage bound or a national average.

The 2026 Sanford recruitment range and the older MPI workforce inquiry are retained only as contextual order-of-magnitude cross-checks [7, 9]. Neither is a core calculation input.

```text
15.28283 hours/tonne × NZ$23.95/hour = NZ$366.02/tonne
15.28283 hours/tonne × NZ$28.00/hour = NZ$427.92/tonne
```

This is a direct wage-equivalent anchor. It excludes employer on-costs and all capital, integration and operating costs of automation.

### 5.4 Central 30% scenario

```text
90,000 tonnes × 30% = 27,000 tonnes

27,000 tonnes × NZ$366.023737–427.919192/tonne
= NZ$9,882,640.91–11,553,818.18/year
≈ NZ$9.9–11.6 million/year
```

## 6. Results and Structural Sensitivity

| Manual-addressable share | Classification | Tonnes | Opener-equivalent hours | Wage-equivalent activity |
| ---: | --- | ---: | ---: | ---: |
| 30% | Historically anchored scenario | 27,000 | 412,636 | NZ$9.9–11.6m/year |
| 50% | Structural sensitivity only | 45,000 | 687,727 | NZ$16.5–19.3m/year |
| 70% | Structural sensitivity only | 63,000 | 962,818 | NZ$23.1–27.0m/year |

The 50% and 70% addressable shares are not observed industry shares. A 100% manual-equivalent ceiling is shown only in the calculation audit and is not a headline result.

### 6.1 Illustrative 50% reduction

For comparison with the kiwifruit economic scenario, the report applies an illustrative 50% reduction to the central 30% activity base:

```text
50% × NZ$9.883–11.554 million/year
= NZ$4.941–5.777 million/year
≈ NZ$4.9–5.8 million/year
```

The 50% is an assumption, not a measured or expected robotic productivity improvement. The result is not predicted savings, expected project return, a claimed effect size, worker displacement or an RDF deliverable. It illustrates the scale of potential downstream benefit only if later validation and adoption make half of the modelled burden genuinely addressable.

## 7. Interpretation of the Economic Scenario

The central result can support the following bounded interpretation:

> A historically anchored 30% manual-addressable scenario corresponds to approximately NZ$9.9–11.6 million per year of modelled opener-equivalent labour activity under the stated count, worker-day and wage inputs. A purely illustrative 50% reduction would equal approximately NZ$4.9–5.8 million per year arithmetically.

It cannot support statements that New Zealand currently spends this amount on opening, that 30% of mussels are manually opened, that a robot can perform half the work, or that the RDF project will create the illustrative benefit.

The labour-equivalent base is useful because it places the scale of the manipulation activity in an inspectable economic frame. It is not a complete business case. It does not quantify yield changes, product damage, quality, throughput, supervision, worker redeployment, capital recovery or net benefit.

## 8. Relevance to the Three RDF Research Objectives

### 8.1 Objective 1 — continual learning after deployment

Peer-reviewed evidence shows variation in dimensions, shape, colour, growing environment, stock, site, season and biological condition [14–17]. This makes biological-product processing a credible context in which methods that adapt as deployment conditions change may be relevant.

The evidence does not quantify current reconfiguration or adaptation cost. It does not show that existing opening systems frequently fail because of shell variation, and it does not establish that continual learning is required by a particular processor.

### 8.2 Objective 2 — transfer from human video with minimal robot-specific data

The reported Talley’s video project establishes that skilled opening practice has been recorded, slowed, compared and decomposed for operational training [13]. This supports a credible human-video-to-manipulation knowledge pathway and motivates research questions about extracting task structure from human video.

It does not establish access, permission, suitable views, robot-action labels, direct model trainability, human-to-robot equivalence, or any processor partnership. The proposed research claim remains the proposal’s existing objective; the industry precedent is contextual evidence only.

### 8.3 Objective 3 — runtime failure detection for coordinated bimanual manipulation

This is the strongest conceptual seafood connection. Successful opening depends on relations among orientation, opposed shell contact, gap creation, knife insertion, cutting, hinge separation and routing. The automatic-opener patent documents concrete runtime exceptions such as orientation uncertainty, loss of vacuum, blockage, incomplete hinge breaking, knife knock-out, timeouts and jams [12].

These states illustrate the operational relevance of runtime failure detection in this task family. They are not evidence that the proposed detector works in seafood processing, that the patent’s rule-based logic is learned detection, or that the proposed detector can be retrofitted directly to a commercial opening line.

## 9. Translation and Pathway to Impact

The evidence supports a conditional results chain:

```text
RDF research outputs
  continual learning methods
  human-video transfer methods
  bimanual failure definition, dataset and runtime failure-detection methods
  hardware evidence, publications and benchmark assets
↓
subsequent seafood-task validation
↓
food-safe hardware and workflow integration
↓
throughput, yield and reliability validation
↓
operational and cost validation
↓
industry adoption
↓
potential outcomes
  more flexible automation across changing product and task conditions
  reduced robot-specific demonstration requirements
  lower adaptation or reprogramming burden where validated
  reduced supervision burden where runtime reliability is validated
  possible extension of automation to tasks not economically served by highly task-specific machinery
↓
potential impact
  productivity
  released workforce capacity
  advanced processing capability
  competitiveness and resilience
```

Only the first layer is within the stated RDF research programme. Every later arrow requires new evidence and decisions. The chain does not imply that outcomes or impacts will occur.

## 10. Māori Economic and Community Context

Māori economic interests in aquaculture are formally recognised through the Māori Commercial Aquaculture Claims Settlement Act 2004, which requires settlement assets representative of 20% of new aquaculture space [18]. The Government’s 2025–2030 Aquaculture Development Plan identifies Māori as leaders in aquaculture and realising the settlement as one pathway for sector growth [19]. The 20% is a statutory settlement basis for new space or equivalent assets; it is not evidence that Māori own 20% of the present aquaculture industry, output or employment.

Ōpōtiki provides a concrete community context. Open Ocean describes a processing facility commissioned in 2021 with shucking among its functions [8]. In June 2025, Ōpōtiki District Council reported that the facility employed more than 230 people [20]. Regulatory records show Whakatōhea-linked shareholding and a 2025 share issue involving Te Tāwharau o Te Whakatōhea [21]. These facts show that later sector-specific translation may intersect with Māori economic and community interests.

They do not establish that this RDF project benefits Whakatōhea, a partnership, Māori endorsement, co-design or an iwi-owned operation. Any later translation involving Māori people, organisations, data, practices or taonga would require appropriate engagement and guidance. This seafood case does not by itself establish a Vision Mātauranga contribution.

## 11. Adoption and Translation Requirements

Realised impact would require work beyond the RDF research outputs, including:

- task-specific field validation on representative biological variation;
- food-safe materials, cleanability, contamination control and workflow design;
- safe interaction among blades, gripping systems, conveyors and people;
- reliable perception, singulation, orientation, grasp/contact, cutting and separation;
- validation of throughput, yield, product integrity, reject rates and downtime;
- integration with existing specialised machinery and production controls;
- assessment of capital cost, maintenance, energy, sanitation, reconfiguration and supervision;
- operational and economic validation against site-specific alternatives;
- workforce design, training and change management;
- data access, consent, governance and intellectual-property arrangements; and
- appropriate engagement if later work involves Māori people, organisations, data, practices or taonga.

The relative value of flexible bimanual systems compared with purpose-built machinery would depend on task mix, variation, utilisation, integration cost and demonstrated reliability. This report does not resolve that comparison.

## 12. Limitations

1. The 30% scenario is historically anchored to a 2022 Talley’s company statement. It is not a current national manual-share estimate, an observed 2026 share or a proven lower bound.
2. The current national manual-versus-automated processing share is not publicly known from the reviewed evidence.
3. The 90,000-tonne and 1.78-billion-adult quantities are rounded retrospective estimates. The conversion to 19,777.78 mussels per tonne is therefore an average, not a constant biological conversion.
4. The 11,000-mussel productivity input comes from a 2023 Talley’s recruitment estimate for an 8.5-hour day. It is not a peer-reviewed time-and-motion study, a national mean or a distribution across workers, products and conditions. Treating all 8.5 hours as wage-paid opener-equivalent time is a modelling assumption.
5. The official 2026 adult minimum wage is a statutory floor, not a typical mussel-opener wage. The Talley’s source reports estimated actual earnings of over NZ$28 per hour; using exactly NZ$28 per hour is a conservative opener-specific modelling benchmark, not an upper bound or national average. Wage data are direct-wage anchors, not a complete employment-cost model. Sanford’s multi-role range is contextual only and is not used in the calculation.
6. Product-mix statistics report finished export product weight and value. They do not reveal processing method and cannot be converted directly into greenweight harvest share because yields differ among product forms.
7. Addressable labour-equivalent activity is a modelled activity base, not observed national expenditure, achievable robotic savings or project return.
8. No robotic productivity delta, opener-hour reduction, yield effect, quality effect or supervision effect has been established.
9. No capital cost, financing cost, maintenance, energy, downtime, reject/rework, hygiene integration, food-safety validation, workflow integration or deployment cost is included.
10. The 50% reduction is illustrative, not predicted, observed or claimed as an RDF deliverable.
11. Company throughput and cost statements for automatic opening are first-party claims and are not independent operational evaluations.
12. Patent disclosures show apparatus structure and possible fault states, not measured reliability, field performance or general-purpose bimanual capability.
13. Biological-variability studies differ in sample, date, site and measured property. They do not establish a causal failure mechanism for current processing machinery.
14. Video-analysis evidence is based primarily on a first-party company account, corroborated by an industry-association profile; it is not an independent evaluation. It does not establish access, consent for research reuse, suitable data quality or direct transfer to robot learning.
15. Field validation, food-safe systems integration, operational validation, cost validation and industry adoption would all be required before any realised impact.

## 13. Proposal-Safe Claims

The evidence supports selective statements such as:

- New Zealand Greenshell™ mussel processing combines specialised opening automation with continuing worker-performed opening and shucking.
- Mussel opening provides a mechanically relevant analogue for coordinated relational manipulation involving opposed contact, gaping, cutting and separation.
- Peer-reviewed evidence of biological variation makes the sector a credible context for research on adaptable manipulation, without proving a current failure mechanism.
- A New Zealand processor has reported using slow-motion video of skilled openers to analyse and teach a six-step technique, establishing a human-video-to-manipulation knowledge pathway.
- A historically anchored 30% scenario corresponds to approximately NZ$9.9–11.6 million per year of modelled opener-equivalent labour activity under explicit assumptions.
- An illustrative 50% reduction of that modelled base equals approximately NZ$4.9–5.8 million per year arithmetically, subject to subsequent validation, integration and adoption.
- Existing specialised automation validates the production relevance of the task while leaving open research questions about flexibility, adaptation and runtime reliability.
- Later seafood translation could contribute to productivity, workforce capacity, advanced processing capability and sector resilience if the required validation and adoption steps succeed.

The evidence does not support claims of:

- a current 30% national manual-opening share;
- observed national manual-opening expenditure of NZ$9.9–11.6 million;
- predicted savings or project return of NZ$4.9–5.8 million;
- field validation, deployment readiness or direct retrofit;
- current access to worker video or a processor partnership;
- worker replacement, guaranteed productivity or realised cost saving;
- Māori partnership, endorsement, co-design or guaranteed community benefit; or
- guaranteed social, economic or commercial impact.

## 14. Conclusion

New Zealand Greenshell™ mussel processing provides a representative post-harvest manipulation context in which specialised shell-opening automation already exists and worker-performed opening and shucking remain present. Opening involves coordinated opposed contact, gaping, cutting and separation, while documented biological variation makes the sector a credible context for research on adaptable manipulation. Existing automatic openers demonstrate the production relevance of this manipulation structure, but they are specialised processing machines rather than general-purpose bimanual robots.

Under the audited economic model, a historically anchored 30% manual-addressable scenario corresponds to approximately **NZ$9.9–11.6 million per year** of modelled opener-equivalent labour activity. A purely illustrative 50% reduction corresponds to approximately **NZ$4.9–5.8 million per year** arithmetically. The interpretation remains bounded by `addressable activity/cost base ≠ achievable robotic savings ≠ RDF project return`: the 30% case is not a current national manual share, and the 50% reduction is not a predicted technical effect.

Within those boundaries, the evidence provides a line-of-sight to the three RDF research objectives: continual learning, transfer from human video with minimal robot-specific data, and runtime failure detection for coordinated bimanual manipulation. Realised sector impact would require subsequent task-specific validation, food-safe systems integration, throughput, yield and reliability validation, operational and cost validation, and industry adoption. These downstream stages are not established RDF outcomes and are not guaranteed.

## References

1. B. M. Skelton, P. M. South and A. G. Jeffs. *Inefficiency of conversion of seed into market-ready mussels in New Zealand’s Greenshell™ mussel (Perna canaliculus) industry*. Aquaculture 560, article 738584. 15 November 2022. https://doi.org/10.1016/j.aquaculture.2022.738584
2. Seafood New Zealand. *Export Stats — December 2025: Seafood exports by product type*. 31 December 2025. https://www.seafood.co.nz/fileadmin/Export_Statistics/2025-12-Product-Final.pdf
3. Seafood New Zealand. *Export Stats — December 2024: Seafood exports by product type*. 31 December 2024. https://www.seafood.co.nz/fileadmin/Export_Statistics/2024-12-Product-Final.pdf
4. Talley’s Limited. *A new era of innovation for Talley’s aquaculture*. 20 May 2022. https://www.talleys.co.nz/news/blenheim-greenshell-mussel-factory
5. Talley’s Limited recruitment copy reproduced by Joblum. *Seafood Process Workers — Blenheim*. Posted 18 January 2023. https://nz.joblum.com/job/seafood-process-workers-blenheim/1015735
6. Talley’s Limited. *Careers Locations (Regional Roles)*. Undated current page; accessed 18 August 2026. https://www.talleys.co.nz/careers/locations
7. Sanford Limited recruitment copy hosted by Trade Me Jobs. *Factory Processing Worker*. 2026 listing; accessed 18 August 2026. https://www.trademe.co.nz/a/jobs/manufacturing-operations/process-assembly/marlborough/marlborough/full-time/listing/5922292336
8. Open Ocean — Whakatōhea Mussels (Ōpōtiki) Limited. *Our story*. Undated current page; accessed 18 August 2026. https://openocean.co.nz/pages/our-story
9. Ministerial Inquiry, published by the Ministry for Primary Industries. *Te whakatipu i ngā tāngata o Tangaroa — Growing ocean people: Report of the Ministerial Inquiry into the use and allocation of migrant labour in the seafood sector*. October 2021. https://www.mpi.govt.nz/dmsdocument/48583/direct
10. Sanford Limited. *Sanford Limited Annual Report 2010*. 15 December 2010, p. 9. https://www.sanford.co.nz/investors/reports/
11. Sanford Limited. *Innovation*. Undated current page; accessed 18 August 2026. https://www.sanford.co.nz/operations/innovation/
12. Keith Blenkinsopp, Niven Rhys Brown, Nicholas Leon Hildreth, Christopher Anaru Lennox, Andrew Charles Osborn and Winston Duang Wickham. *Shellfish Positioning and Opening Apparatus*. Sanford Limited, assignee. WO2008/088229 A1, published 24 July 2008; US8,109,810 B2, granted 7 February 2012. https://patents.google.com/patent/WO2008088229A1/en
13. Talley’s Limited. *Endless opportunities at Talley’s*. 19 August 2022. https://www.talleys.co.nz/news/endless-opportunities-at-talleys. Corroborating Marine Farming Association profile: https://www.marinefarming.co.nz/nl_armi-chia/
14. Murat O. Balaban, Graham C. Fletcher and Meng Zhou. *Visual Characterization of Male and Female Greenshell™ Mussels (Perna canaliculus) from New Zealand Using Image-Based Shape and Color Analysis*. Fishes 10(7), 325. 3 July 2025. https://doi.org/10.3390/fishes10070325
15. R. W. Hickman. *Allometry and Growth of the Green-Lipped Mussel Perna canaliculus in New Zealand*. Marine Biology 51, 311–327. 1979. https://doi.org/10.1007/BF00389210
16. Graham M. Garden. *Instrumentation for Mussel (Perna canaliculus) Shell Strength Measurements*. Computers and Electronics in Agriculture 19(3), 311–315. March 1998. https://doi.org/10.1016/S0168-1699%2898%2900003-9
17. J. S. Ren, S. P. Fox, C. Howard-Williams, J. Zhang and D. R. Schiel. *Effects of Stock Origin and Environment on Growth and Reproduction of the Green-Lipped Mussel Perna canaliculus*. Aquaculture 505, 502–509. 30 April 2019. https://doi.org/10.1016/j.aquaculture.2019.03.011
18. New Zealand Legislation / Parliamentary Counsel Office. *Māori Commercial Aquaculture Claims Settlement Act 2004*, section 9 and related provisions. Enacted 21 September 2004; current online reprint accessed 18 August 2026. https://www.legislation.govt.nz/act/public/2004/0107/latest/DLM324356.html
19. New Zealand Government / Ministry for Primary Industries. *New Zealand Aquaculture Development Plan 2025–2030*. December 2024; launched March 2025. https://www.mpi.govt.nz/dmsdocument/67776/direct
20. Ōpōtiki District Council. *Mussel boats at wharf — dream becomes a reality*. 26 June 2025. https://www.odc.govt.nz/our-council/news?item=id%3A2umkj56oh17q9savndl6
21. New Zealand Takeovers Panel. *Whakatōhea Mussels (Ōpōtiki) Limited — 2025*. 2025 transaction; shareholders’ meeting recorded for 11 October 2025. https://www.takeovers.govt.nz/transactions/transactions-register/whakatohea-mussels-opotiki-limited-2025
22. New Zealand Institute of Economic Research for the Ministry for Primary Industries. *Future aquaculture workforce: results from interviews and modelling*. 2023. https://www.mpi.govt.nz/dmsdocument/61066/direct
23. Employment New Zealand, Ministry of Business, Innovation and Employment. *Minimum wage rates and types*. Rate effective 1 April 2026. https://www.employment.govt.nz/pay-and-hours/pay-and-wages/minimum-wage/minimum-wage-rates-and-types. See also *Minimum wage is increasing on 1 April 2026*, 9 March 2026: https://www.employment.govt.nz/news-and-updates/minimum-wage-is-increasing-on-1-april-2026

## Appendix A. Evidence Register

| Ref. | Evidence item | Exact role in analysis | Classification |
| ---: | --- | --- | --- |
| 1 | Approximately 90,000 greenweight tonnes and 1.78 billion market-ready adult mussels | Supplies the paired retrospective production denominator and average mussel-count conversion; not an exact current-year output | calculation input — peer-reviewed evidence |
| 2 | Calendar 2025 frozen half-shell, meat and whole-mussel export statistics | Establishes that opening-dependent formats are industrially material; not evidence of processing method or manual share | official industry statistics — contextual corroboration |
| 3 | Calendar 2024 frozen export statistics | Corroborates the 2025 product-mix interpretation; not evidence of processing method or manual share | official industry statistics — contextual corroboration |
| 4 | Talley’s 2022 statement on approximately 30% of national harvest and hand-opening | Empirical historical anchor for the central 30% manual-addressable scenario; not a current national share or lower bound | historical company evidence — scenario anchor |
| 5 | 11,000 mussels in an 8.5-hour day and estimated earnings over NZ$28/hour | Supplies the productivity input and supports using exactly NZ$28/hour as a conservative opener-specific comparison benchmark; not a national mean or upper bound | employer recruitment estimate — calculation input and modelling benchmark |
| 6 | Talley’s regional processing and opener-role descriptions | Establishes that opener roles remain part of current processing operations; not evidence of national task share | current company evidence — occupation context |
| 7 | Sanford mussel-opener task and multi-role starting range | Establishes current task existence and contextual pay order of magnitude; the wage range is not a calculation input | recruitment evidence — contextual corroboration |
| 8 | Open Ocean Ōpōtiki facility and shucking description | Establishes shucking as a current facility function and supplies local context; not evidence of the manual-versus-automated split | current company evidence — processing context |
| 9 | 2021 factory-staff hourly pay and opener piece-rate evidence | Historical order-of-magnitude wage cross-check only; not a current or opener-specific calculation input | official inquiry — contextual corroboration |
| 10 | Commissioning of 28 dual-channel automatic opening machines | Establishes historical industrial deployment of specialised opening automation; not an independent reliability evaluation | historical company evidence — automation context |
| 11 | Sanford statement attributing processing-cost value to automation | Confirms company-attributed production value without quantifying or independently validating it | current company evidence — contextual interpretation |
| 12 | Automatic-opener apparatus, coordinated shell interaction and fault states | Establishes the relational manipulation structure and operational relevance of runtime faults; not general-purpose bimanual equivalence or learned detection | patent evidence — mechanical and runtime context |
| 13 | Talley’s video analysis of skilled mussel opening | Establishes a human-video-to-manipulation knowledge pathway; not footage access, research consent, direct trainability or partnership | first-party company account with industry corroboration |
| 14 | Image-based shell dimensions, shape and colour | Establishes within-sample biological variation; not a processing-line failure rate | peer-reviewed evidence — variability context |
| 15 | Environment-dependent shell allometry | Establishes that shell proportions vary with growing environment; not manipulation or failure evidence | peer-reviewed evidence — variability context |
| 16 | Shell dimensions, strength and growing-location study | Establishes location-linked dimensional and mechanical variation; not robot or opening-system failure | peer-reviewed evidence — variability context |
| 17 | Stock-, site- and seasonal effects on growth and condition | Establishes time- and origin-dependent biological variation; not processing failure evidence | peer-reviewed evidence — variability context |
| 18 | Māori aquaculture settlement obligation | Establishes formal Māori economic interests in new aquaculture space; not a current industry ownership share | legislation — Māori economic context |
| 19 | New Zealand Aquaculture Development Plan 2025–2030 | Provides official policy context for Māori leadership and settlement realisation; not evaluated project benefit | government strategy — policy context |
| 20 | Ōpōtiki facility employment reported in June 2025 | Provides local processing-employment context; not employee ethnicity, task share or causal robotics benefit | local-government evidence — community context |
| 21 | Whakatōhea-linked share transaction | Supports the bounded description of Whakatōhea-linked ownership; not partnership, endorsement, co-design or whole iwi ownership | regulatory record — ownership context |
| 22 | Mixed automatic and frontline half-shell processing | Corroborates coexistence of specialised automation and manipulation-intensive work; does not quantify a national split | official commissioned research — workforce context |
| 23 | NZ$23.95/hour adult minimum wage from 1 April 2026 | Supplies the statutory lower direct-wage anchor; not a typical opener wage or complete employment cost | official statutory wage floor — calculation input |

Detailed source-level claim auditing is provided in [sources.md](sources.md), and the full quantitative audit trail is provided in [calculations.md](calculations.md).
