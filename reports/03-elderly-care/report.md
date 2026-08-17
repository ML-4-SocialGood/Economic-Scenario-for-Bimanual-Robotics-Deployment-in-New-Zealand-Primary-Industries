# Elderly Care Evidence Report

**Technical Report supporting the University of Auckland 2026 Research Development Fund proposal**

**Status:** Audited technical report — Version 1
**Date:** August 2026
**Evidence reviewed through:** 18 August 2026

## Executive Summary

This report examines older-person assistance as a longer-term public-good translation context for research on reliable bimanual robot manipulation. Its primary setting is ageing in place: home and community living in which selected, low-risk physical assistance may help an older person complete everyday activities and remain active and connected. Residential aged care is included only as secondary evidence about care capacity and workforce pressure.

The representative task family is household and instrumental-activity-of-daily-living (IADL) manipulation: meal-preparation-related object handling, retrieving and placing objects, opening containers, stabilising an object while manipulating it from another side, cleaning-related handling, laundry and household organisation. Low-risk dressing-related object assistance is a bounded secondary context. Person lifting, transfers, bathing, toileting, high-risk autonomous feeding, and other intimate or high-consequence physical-care tasks are excluded.

New Zealand policy and service evidence establishes the public-good context. Current policy material refers to approximately 900,000 older people and prioritises living well longer, independence, connection, and care in the right place [1]. The Better Later Life strategy projected approximately 1.2 million people aged 65 or older—about 21% of the population—by 2034, including approximately 178,800 people aged 85 or older [2]. In 2022/23, around 80,000 people lived at home and received services including personal care, cooking, cleaning and respite care, while around 32,000 lived in aged residential care [3]. A December 2025 ministerial release separately reported about 115,000 annual aged-care service users, around two-thirds of whom used home and community support services [4]. These figures have different definitions and periods. They establish scale and policy relevance; they are not a robotics-addressable population and are not added together.

The external evidence supports three bounded technical connections. Runtime failure detection is the strongest: in a small older-adult human–robot-interaction pilot, faulty robot conduct reduced perceived trust, and warm social behaviour did not overcome the effect of erroneous performance [13]. Continual learning is the second: older adults differ in abilities, prior automation experience, multi-user and collaborative contexts, mental models, expectations and preferences, including ageing-related changes in ability [12]; variation in home layouts and object sets is a separate deployment consideration, and together these factors make older-person assistance a credible downstream context for methods designed to adapt after deployment. Human-video transfer is contextual: daily-living video can contain manipulation-relevant structure, but privacy, consent, governance, representation and human-to-robot transfer remain substantial boundaries [14]. None of these studies validates the proposed RDF methods in older-person assistance.

The report therefore identifies a conditional results chain, not a deployment claim. RDF outputs could support subsequent assistive-task research, end-user and stakeholder engagement, task-specific usability and safety work, culturally appropriate design, service integration, operational validation and, if justified, adoption. Only after those stages could selected assistance potentially support independence, participation or care capacity. The report contains no monetary model, healthcare-saving estimate, workforce-replacement estimate, or predicted RDF return.

## 1. Purpose and Scope

This technical report supports the University of Auckland 2026 RDF proposal by documenting an auditable evidence base for a longer-term pathway from reliable bimanual manipulation research to selected forms of older-person assistance in Aotearoa New Zealand.

The RDF project develops general methods for:

1. **continual learning** after deployment as tasks, environments and robot bodies change;
2. transfer from **human video** to executable bimanual control with minimal robot-specific data; and
3. **runtime failure detection** for coordinated bimanual manipulation.

The evidence in this report establishes a credible line of sight to “trustworthy human-facing assistance and future care capacity in elderly care.” It does not state that the RDF project will deploy a robot in a home or aged-care setting, recruit older people as participants, conduct a clinical or home-care trial, work with an aged-care provider, develop a commercial care robot, or directly improve health outcomes during the award.

The primary deployment context is ageing in place and home or community living. The primary potential impact is support for independence and participation through trustworthy, low-risk assistance with selected daily-living manipulation. A secondary, conditional pathway is that validated routine assistance may release some caregiver capacity for activities requiring human judgement, communication, relational care or higher-risk physical assistance. This is not a workforce-replacement claim.

Residential aged care is treated as corroborating care-capacity context, not as the report's primary robotics setting. The report provides quantified public-good context but deliberately does not monetise robotics impact or estimate cost savings, labour replacement, productivity, delayed residential-care entry, or return on research investment.

Detailed source-level claim auditing is provided in [sources.md](sources.md).

## 2. New Zealand Ageing and Care Context

### 2.1 Population ageing

The Office for Seniors' current Better Later Life Action Plan context refers to approximately 900,000 older people in New Zealand and focuses on enabling people to live well for longer, make choices about where and how they age, and obtain care and support in the right place and at the right time [1]. The approximately 900,000 figure is a rounded policy-context statement, not an exact census count produced for this report.

The Better Later Life strategy, developed with a 2018 baseline, projected that by 2034 approximately 1.2 million people would be aged 65 or older, representing about 21% of the population. It projected growth in the population aged 85 or older from 86,800 in 2018 to 178,800 in 2034 [2]. These are projections published in the strategy, not a new 2026 Stats NZ forecast.

Population ageing establishes the scale and persistence of the policy context. It does not establish demand for robots, the suitability of robot assistance, or the number of people who might use a robotic system.

### 2.2 Ageing in place and independence

New Zealand's Better Later Life policy frames later life around choice, independence, connection and participation [1, 2, 17]. Health New Zealand states that home support services can help people maintain independence and quality of life, remain in their own home for as long as possible, and participate in their community [5]. These policy objectives support ageing in place as the primary context for this report.

Ageing in place is not reducible to remaining physically inside a dwelling. In this report it denotes the ability, where appropriate and chosen, to live in one's home and community with suitable formal, informal and environmental supports. A possible assistive technology would be one component of that wider system and could not substitute for accessible housing, health and social services, human relationships, transport, income security or informed personal choice.

### 2.3 Home and community support and care capacity

Health New Zealand identifies household support such as cleaning and meal preparation, personal care such as dressing, and carer support among home-support services [5]. This supplies direct New Zealand evidence for the report's household-first task framing. The same service description includes higher-risk or intimate activities, but their presence in a human care service does not make them appropriate robotic research tasks.

The Ministry of Health's *Health and Independence Report 2024* states that in 2022/23 around 80,000 people lived at home and received services such as personal care, cooking, cleaning and respite care [3]. A separate December 2025 ministerial release reports that about 115,000 older New Zealanders use aged-care services annually and that about two-thirds use home and community support services [4]. The figures are retained with their source dates and wording. They are not added or reconciled because the sources do not establish identical definitions, time periods or counting methods.

Health New Zealand's aged-care funding and services review states that most older people live independently and are well supported, while longer lives and more complex needs require services to keep pace. Its stated future-service principles include independence, person- and whānau-centred care, equity, sustainability, and a competent, valued and supported workforce [6]. A commissioned Sapere strategic assessment provides system-level analysis of funding, service and workforce pressures, but its modelling and projections are consultancy analysis rather than observed future fact [7]. Together, these sources support a care-capacity context, not a claim that robotics can resolve it.

### 2.4 Residential aged care as corroborating care-capacity context

The *Health and Independence Report 2024* records around 32,000 people living in aged residential care in 2022/23 [3]. HealthCERT also maintains a specific notification process for aged-residential-care providers when Registered Nurse shortages create a health or safety risk or cause a breach of contractual RN oversight requirements [8]. This is narrow evidence of RN workforce pressure in residential care. It does not quantify a universal shortage across aged-care occupations or demonstrate that robots can replace registered or unregistered care work.

Residential evidence reinforces the importance of care-system capacity, safety and supported workforces. It does not reverse the report's primary emphasis on independence, home and community living, and low-risk household manipulation.

## 3. Representative Assistive-Manipulation Context

### 3.1 Household and IADL manipulation

The representative RDF-linked task family comprises selected low-risk household and IADL-type manipulation, including:

- handling objects during meal preparation, without taking over safety-critical cooking decisions;
- retrieving, placing and organising household objects;
- opening or manipulating containers;
- stabilising an object with one contact or arm while manipulating it with the other;
- handling cleaning implements and moving objects during surface cleaning;
- handling laundry and organising household items; and
- manipulating objects on shelves, tables and kitchen surfaces.

These examples are task structures for future research, not claims of present robot capability. The direct New Zealand service evidence identifies cleaning and meal preparation as household-support activities [5]. Peer-reviewed research with independently living older adults also found task-selective interest in robotic help, with chores and object-manipulation activities more acceptable than personal care in that small United States sample [10].

The task family is deliberately bounded by consequence as well as mechanics. “Household task” does not automatically mean “low risk”: hot surfaces, sharp tools, fragile objects, medicines, food contamination, trip hazards and unexpected human contact can create material risks. Any later task selection would require task-specific hazard analysis and user involvement.

### 3.2 Low-risk personal-ADL assistance

Health New Zealand lists dressing among personal-care activities supported at home [5]. This permits a cautious secondary context involving low-risk dressing-related **object** assistance—for example, retrieving or presenting a garment, holding an item in a useful orientation, or manipulating a fastener away from the body where hazards are controlled.

The boundary is intentional. Evidence that older adults may value help with self-care does not demonstrate acceptance of intimate robot assistance or safety for physical contact with a person [11]. Any future work near the body would require stronger human-factors, safety, consent and regulatory consideration than ordinary object handling.

### 3.3 Explicitly excluded high-risk physical-care tasks

The representative task family excludes:

- lifting a person;
- transfers between bed, chair or toilet;
- bathing;
- toileting;
- autonomous feeding where physical safety risk is high; and
- other intimate or high-consequence physical-care tasks.

These exclusions apply even where a cited user-preference study reported interest in such functions [11]. The report does not imply that the RDF system is intended, suitable or validated for them.

## 4. Evidence for Assistive Robotics Relevance

### 4.1 Everyday object manipulation and bimanual activity

Kilbreath and Heard observed 15 healthy older adults during normal daily routines using structured observations at five-minute intervals. Participants used their hands predominantly to hold and manipulate objects and significantly more often in bimanual than unimanual activity; the hands were predominantly used together for everyday tasks [9]. This supports the relevance of coordinated two-hand manipulation to daily living.

The study does not imply that every household task is bimanual, that all older people have a bimanual impairment, or that older people require robotic assistance because of age. It establishes only that coordinated two-hand activity is a genuine part of everyday object interaction.

### 4.2 Task-selective acceptance and user preferences

Smarr and colleagues studied 21 independently living older adults in the United States, aged 65–93. Participants were generally open to domestic robot assistance but discriminated among tasks: they preferred robot over human assistance for some chores, object manipulation and information-management activities, while preferring human assistance for personal-care and leisure activities [10]. This supports a household-first, task-selective research context rather than a general claim that older adults prefer robots.

In a New Zealand retirement-village study, Broadbent and colleagues collected questionnaires from 32 residents, 30 staff and 27 relatives. Functionality was more important than appearance; reported concerns included personal care and possible job loss, while perceived benefits included support for self-care and the possibility of staff spending more quality time with residents [11]. The study is useful local corroboration, but it is small, was published in 2012, and concerned attitudes toward a prospective health-care robot in one retirement-village context. It is not evidence of present national acceptance or adoption.

Together, the studies indicate that acceptance is conditional on task, setting, perceived value and stakeholder perspective. They support investigating selected household manipulation while preserving human roles in intimate, relational and judgement-intensive care.

### 4.3 Adaptation to heterogeneous users and homes

Ajaykumar, Pineda and Huang conducted field-study sessions in older adults' homes to examine expectations, experiences and preferences in programming physical robot assistance. The study directly supports heterogeneity in older adults' abilities, prior automation experience, multi-user and collaborative contexts, mental models, expectations and preferences, including ageing-related changes in ability [12].

These user-related findings support a bounded inference: **heterogeneous users, abilities and preferences make older-person assistance a credible downstream context for methods designed to adapt after deployment**. The study does not prove that continual learning is necessary, accepted or safe in care, and it does not demonstrate the RDF Objective 1 method.

Separately from the findings of [12], differences in home layout, clutter, lighting, surfaces, object sets and household arrangements—including the presence of whānau, visitors, pets and support workers—are deployment considerations for future home assistance. A method that changes after deployment would therefore need constraints, monitoring, reversibility and user control appropriate to a human-facing environment. These are deployment inferences and downstream design considerations, not findings of [12] or claims about the current RDF system.

### 4.4 Reliability, errors and trust in human-facing assistance

Giorgi and colleagues conducted a mixed-method pilot involving a final sample of 17 participants, predominantly older adults, in a relatively sensitive health-supplement interaction with a social robot. Perceived trust was higher when the robot behaved correctly than when it made an error; warm social behaviour did not overcome the trust effect of faulty performance. Trust and intention to use a robot at home were strongly associated in this small pilot sample [13].

The evidence-level interpretation is that human-facing assistive contexts make runtime reliability consequential and that robot errors can affect perceived trust. It provides a downstream motivation for runtime failure detection. The study did not evaluate bimanual manipulation, inter-arm failures or the proposed RDF detector, and it does not establish that runtime monitoring alone creates trust or guarantees safety.

### 4.5 Human-video evidence as a contextual transfer pathway

Petrich and colleagues used lifelogging video, Internet-of-Things sensor datasets and higher-frame-rate domestic-task video to quantify frequencies of daily-living activities and arm or hand movements [14]. This preprint shows that human daily-living video can contain manipulation-relevant task structure.

That finding supports only a contextual path for Objective 2. Daily-living video is not automatically consented robot-training data. Future research in homes or care settings would have to address informed consent, the privacy of residents and other household members, sensitive incidental content, data governance, representation, camera viewpoint, occlusion, labels and human-to-robot morphology transfer. The RDF project has no claimed access to older-person or home-care footage, and the preprint does not show that human video directly yields executable bimanual control.

## 5. Quantified Public-Good Context

The following indicators establish scale and policy relevance. They do not constitute an economic model or a robotics-addressable population.

| Indicator | Evidence | Interpretation boundary |
| --- | --- | --- |
| Approximately 900,000 older people | Current Better Later Life Action Plan policy context [1] | Rounded policy figure, not an exact census count and not an estimate of robot demand |
| Approximately 1.2 million people aged 65+ by 2034, about 21% of the population | Better Later Life strategy projection based on its historical baseline [2] | Strategy projection, not a new 2026 Stats NZ forecast |
| Approximately 178,800 people aged 85+ by 2034, compared with 86,800 in 2018 | Better Later Life strategy projection [2] | Demographic context only; age does not determine need or technology preference |
| About 115,000 annual aged-care service users, around two-thirds using home and community support | Ministerial context published 17 December 2025 [4] | Service use is not robot-addressable use; definitions differ from the 2022/23 figures |
| Around 80,000 home-supported and around 32,000 in residential care in 2022/23 | Ministry of Health dated service-setting cross-check [3] | The two settings are not converted into potential robot-user counts |

Rows are not summed or reconciled. Population ageing does not equal demand for robots; aged-care service use does not equal robot-addressable service use; and household support does not identify tasks that are safely automatable by the proposed system.

## 6. Relevance to the Three RDF Research Objectives

The evidence connections are intentionally ranked: **Objective 3 is strongest, Objective 1 is second, and Objective 2 is contextual**.

### 6.1 Objective 1 — continual learning

The RDF objective concerns continual learning after deployment across changes in task, environment and embodiment. Home-based field evidence shows heterogeneity in older adults' abilities, prior automation experience, multi-user and collaborative contexts, mental models, expectations and preferences, including ageing-related changes in ability [12]. Separately, variation in home layouts, object sets and household arrangements is a deployment consideration rather than a finding of [12]. Taken together, these user-related findings and deployment considerations make older-person assistance a credible downstream context for methods designed to adapt after deployment.

The inference is relevance, not performance: this evidence does not show that aged-care providers currently require the proposed method, that autonomous adaptation would be accepted, or that the RDF approach will adapt safely. Any deployment-oriented continual learning would require bounded updates, validation, monitoring, recovery and appropriate human authority.

### 6.2 Objective 2 — transfer from human video

The RDF objective concerns transfer from human video to executable bimanual control with minimal robot-specific data. Everyday activities contain manipulation-relevant arm and hand structure, and video or lifelogging datasets have been used to characterise that structure [14]. Coordinated two-hand use is also observed in everyday activity among healthy older adults [9].

This is the weakest and most contextual connection. The evidence does not establish the availability of suitable New Zealand care video, consent for research reuse, representative data, executable robot control, or access by the RDF project. Privacy, data governance, viewpoint, labels, domain generalisation and the morphology gap between human and robot remain material translation barriers.

### 6.3 Objective 3 — runtime failure detection

Runtime failure detection is the strongest connection because erroneous robot behaviour in a human-facing setting can affect perceived trust [13]. In future physical-assistance settings, failures may also have safety consequences, but those consequences would require separate task-specific hazard analysis and validation.

This supports the operational importance of detecting failure at runtime in a future assistive task family. It does not validate inter-arm failure detection with older adults, prove that the proposed detector improves trust, or turn monitoring into complete safety assurance. Broader hazard controls, hardware safety, fail-safe behaviour and human oversight would still be required.

## 7. Pathway from RDF Research Outputs to Public-Good Impact

MBIE defines research impact as a change to the economy, society or environment beyond contributions to knowledge and skills in research organisations. Its results-chain framework recognises that a particular research project may control only part of the pathway and that researcher control diminishes toward outcomes and impacts [15]. Applied here:

```text
RDF research outputs
  continual learning methods
  human-video transfer methods
  bimanual failure definition and labelled dataset
  runtime failure detection methods
  hardware evidence, publications and benchmark assets
↓
subsequent older-person assistive-task research
↓
end-user, whānau, caregiver, provider and other stakeholder engagement
↓
task-specific usability, safety and reliability validation
↓
human-centred and culturally appropriate system design
↓
home/community workflow and service integration
↓
operational validation
↓
adoption
↓
potential outcomes
  selected daily-living tasks become easier to complete
  greater ability to maintain independence where appropriate
  potential support for ageing in place and participation
  potential release of some caregiver capacity for relational,
  judgement-intensive and higher-risk human care
↓
potential public-good impacts
  wellbeing and participation
  personal safety
  health and social-system capacity
  living standards
```

The research methods, dataset, hardware evidence, publications and benchmark assets are plausible RDF outputs within the research team's area of control. Later task selection, engagement, validation, integration, adoption and public-good impacts depend on many actors and decisions beyond the project. The chain is not necessarily linear, and feedback, failure or a decision not to deploy may occur at any stage.

The *Science Investment Plan 2026–2036* identifies “Healthy People and a Thriving Society” as a national science-investment pillar. It highlights demographic change, persistent inequities, rising demand, constrained fiscal and workforce resources, and trust and human-centred-design barriers to technology adoption. The pillar seeks longer, healthier and more participatory lives, smarter and more sustainable health and social systems, and human-centred innovation that addresses trust and acceptance [16].

Elderly-care translation therefore supplies a plausible public-good line of sight consistent with those strategic concerns. The RDF proposal remains a robotics-methods project, not a health-research programme, and this alignment does not establish that it directly satisfies every pillar objective or will realise the stated public-good outcomes.

## 8. Equity and Culturally Appropriate Care Context

### 8.1 Māori

The Better Later Life strategy recognises diversity among older people, the importance of whānau-centred approaches, supported choice, dignity, safety, participation and culturally appropriate access to services [2, 17]. From the strategy's 2018 baseline, the older Māori population was projected to grow from approximately 48,500 in 2018 to 109,400 by 2034 [2]. These are historical strategy projections and do not establish technology need or preference.

Future translation involving older Māori would need to recognise whānau, hapū and iwi contexts and avoid assuming that a technology designed for a generic individual household is appropriate. If future research involves Māori people, organisations, data, practices or taonga, appropriate guidance and engagement would be required from the outset. This report does not claim Māori partnership, co-design, endorsement, Vision Mātauranga contribution, reduced inequity or guaranteed benefit.

### 8.2 Pacific peoples and wider diversity

The same strategy projected growth in the older Pacific population from approximately 21,300 in 2018 to 46,700 by 2034 and describes a diversifying older population with varied cultures, family structures and living arrangements [2]. Policy material also emphasises language, cultural context, choice and the participation of family, whānau and communities [17].

Future design would need to account for different household structures, languages, sensory and cognitive characteristics, disability, rurality, income, digital access and preferences about technology and care. No evidence reviewed here establishes that Pacific communities or other groups have requested robotic assistance, prefer it, or would benefit uniformly. The report claims no Pacific partnership, co-design, endorsement or reduction in inequity.

## 9. Adoption, Safety and Translation Requirements

Reliable bimanual manipulation research is necessary but not sufficient for care deployment. Any subsequent translation would need to consider and, where applicable, validate or address the following, in proportion to the selected task and setting:

- end-user, whānau and caregiver involvement, acceptability and informed choice;
- human factors, accessibility and usability;
- task-specific hazard analysis and clear exclusion of unsuitable tasks;
- safe force and contact limits, collision avoidance and physical hardware safety;
- uncertainty estimation, fail-safe behaviour, interruption and recovery after failure;
- human authority, escalation routes and appropriate supervision;
- privacy in the home, informed consent, data minimisation and data governance;
- cybersecurity for connected systems;
- cognitive, sensory, physical and linguistic diversity;
- variation in home layout, clutter, lighting, objects and multi-user households;
- culturally appropriate design and engagement;
- integration with home-support plans, caregiver practice and service workflows;
- maintenance, cleaning, technical support, availability and training;
- liability, insurance, procurement and applicable regulatory requirements; and
- clinical validation if any future use enters a clinical or high-risk personal-care domain.

The relevant requirements would depend on the eventual device, task, claims and deployment setting. This report does not assign a medical-device classification or provide regulatory analysis. Runtime failure detection would form only one part of a broader safety case and would not remove the need for inherently safe design, verification, operational controls and informed human oversight.

## 10. Limitations

1. The approximately 900,000 figure is rounded current policy context, not an exact census count.
2. The 2034 population figures are projections in a strategy built from a historical baseline, not a new 2026 forecast.
3. The 2022/23 service-setting figures and 2025 ministerial annual-user figure may use different definitions and periods and are not reconciled.
4. Population size and service use do not establish demand for, eligibility for, or acceptance of robot assistance.
5. Home-support activities performed by people are not automatically safe or technically addressable robotic tasks.
6. The report contains no monetary model, savings estimate, return-on-investment calculation or workforce-replacement estimate.
7. The residential RN notification process is narrow evidence of workforce pressure, not a quantified universal aged-care workforce shortage.
8. The Sapere assessment is commissioned consultancy analysis; projections and scenarios are not observed future facts.
9. The hand-use study observed 15 healthy older adults and does not establish impairment or need for assistance.
10. The Smarr study involved 21 independently living older adults in the United States; it does not estimate preferences among older New Zealanders.
11. The Broadbent study is a small, older retirement-village study and does not represent current national opinion or adoption.
12. The Ajaykumar study supports heterogeneity and tailoring, not continual-learning necessity, performance, acceptance or safety.
13. The Giorgi pilot concerned a social robot and a final sample of 17 participants; it does not evaluate bimanual manipulation or the RDF failure detector.
14. Trust effects observed in a small pilot do not prove that runtime failure detection will create trust, ensure acceptance or guarantee safety.
15. The Petrich source is a preprint and its lifelogging datasets do not establish suitable, consented or representative care-sector training data.
16. No older-person, home-care or aged-care video access is claimed.
17. No robotic productivity delta, clinical effectiveness, field validation, deployment readiness or adoption has been demonstrated.
18. The report excludes person lifting, transfers, bathing, toileting, high-risk autonomous feeding and other intimate or high-consequence care.
19. No aged-care provider, Māori or Pacific partnership, co-design, endorsement or guaranteed community benefit is claimed.
20. Public-good outcomes and impacts depend on downstream engagement, validation, integration and adoption and cannot be attributed directly to the RDF project.

## 11. Proposal-Safe Claims

### The evidence supports statements such as:

- Ageing in place, independence and participation are explicit New Zealand policy priorities for many older people.
- New Zealand home and community support includes household activities such as cleaning and meal preparation and personal activities such as dressing.
- Everyday activity among healthy older adults can frequently involve coordinated use of both hands.
- Small user studies suggest older adults are selective about robot assistance, with household and object-manipulation tasks offering a more defensible research context than intimate personal care.
- Older adults differ in abilities, prior automation experience, multi-user contexts, mental models, expectations and preferences; variation in home layouts and object sets is a separate deployment consideration. Together, these factors make older-person assistance a credible downstream context for adaptable systems.
- Reliability matters in human-facing settings, and a small older-adult HRI pilot found that faulty robot behaviour reduced perceived trust.
- Human daily-living video can contain manipulation-relevant structure, subject to substantial privacy, consent, governance and transfer constraints.
- A longer-term pathway exists from reliable bimanual-manipulation methods to selected low-risk older-person assistance.
- Such a pathway could potentially support independence, ageing in place, participation or care capacity if later user-centred validation, integration and adoption succeed.

### The evidence does not support claims of:

- robots allowing older people to remain at home longer as an established outcome;
- the RDF project reducing entry to residential care;
- robotics solving aged-care workforce pressures;
- a quantified number of carers or full-time equivalents being replaced or released;
- monetary savings, productivity improvement or return on the RDF project;
- all older adults wanting robotic assistance or preferring robots to people generally;
- clinical effectiveness, deployment readiness or safety certification;
- the RDF project conducting care deployment, clinical trials, home trials or older-person participant research;
- current aged-care-provider partnerships;
- access to home-care or older-person video;
- the proposed detector improving trust, assuring safety or having been validated with older adults;
- Māori or Pacific partnership, co-design, endorsement or guaranteed benefit;
- reduced health inequity; or
- guaranteed public-good impact.

## 12. Conclusion

New Zealand policy prioritises independence, connection, participation and support for people to live well in their homes and communities. Within that context, selected low-risk household manipulation—such as meal-preparation-related object handling, retrieving and placing items, opening containers, cleaning-related handling and household organisation—provides a defensible representative task family. It is distinct from the excluded high-risk and intimate activities of person lifting, transfers, bathing, toileting and high-risk autonomous feeding.

The technical line of sight is strongest for Objective 3: errors in human-facing robot interaction can affect perceived trust, making runtime reliability consequential while not equating failure detection with complete safety assurance. Objective 1 is the second connection because older adults differ in abilities, experience, multi-user contexts, mental models and preferences, while variation in homes and object sets represents a separate deployment consideration. Objective 2 remains contextual because daily-living video contains manipulation structure but raises major privacy, consent, representation and human-to-robot transfer boundaries.

Reliable bimanual research could therefore contribute to a longer-term public-good pathway in which selected assistance may support independence, participation and, secondarily, care capacity. Those outcomes remain conditional on subsequent end-user and stakeholder engagement, task-specific safety and reliability validation, culturally appropriate human-centred design, service and workflow integration, operational validation and adoption. RDF research outputs are not elderly-care deployment, and a plausible pathway is not realised impact.

## References

1. Office for Seniors, Te Tari Kaumātua. *Living well longer*. Better Later Life Action Plan 2025–2028. Undated; accessed 18 August 2026. https://www.officeforseniors.govt.nz/better-later-life-strategy/action-plan/living-well-longer
2. Office for Seniors, Te Tari Kaumātua. *Introduction*. Better Later Life — He Oranga Kaumātua 2019 to 2034. 2019; accessed 18 August 2026. https://www.officeforseniors.govt.nz/better-later-life-strategy/contents/introduction
3. Ministry of Health, Manatū Hauora. *Health and Independence Report 2024: Online version — Te Pūrongo mō te Hauora me te Tū Motuhake 2024*. 18 September 2025. https://www.health.govt.nz/publications/health-and-independence-report-2024-online-version
4. New Zealand Government, Beehive.govt.nz. *Aged Care Advisory Group appointed*. 17 December 2025. https://www.beehive.govt.nz/release/aged-care-advisory-group-appointed
5. Health New Zealand, Te Whatu Ora. *Home support services for older people and others — Ngā ratonga tautoko ā-kāinga*. Undated; accessed 18 August 2026. https://www.healthnz.govt.nz/hospitals-services/services-support/older-people/home-support-services
6. Health New Zealand, Te Whatu Ora. *Aged care funding and services model review*. Undated; accessed 18 August 2026. https://www.healthnz.govt.nz/about-us/what-we-do/programmes-and-initiatives/aged-care-funding-and-services-model-review
7. Sapere Research Group for Health New Zealand, Te Whatu Ora. *A review of aged care funding and service models: A strategic assessment of aged residential care and home and community support services*. 31 January 2024. https://www.healthnz.govt.nz/publications/a-review-of-aged-care-funding-and-service-models
8. Ministry of Health, Manatū Hauora. *Notifying an incident under section 31(5)*. Notification process introduced April 2022 and updated 1 April 2024; accessed 18 August 2026. https://www.health.govt.nz/regulation-legislation/certification-of-health-care-services/for-service-providers/notifying-an-incident-under-section-31
9. Kilbreath, S. L., and Heard, R. C. “Frequency of hand use in healthy older persons.” *Australian Journal of Physiotherapy* 51(2), 119–122, 2005. https://doi.org/10.1016/S0004-9514(05)70040-4
10. Smarr, C.-A., Mitzner, T. L., Beer, J. M., Prakash, A., Chen, T. L., Kemp, C. C., and Rogers, W. A. “Domestic Robots for Older Adults: Attitudes, Preferences, and Potential.” *International Journal of Social Robotics* 6(2), 229–247, 2014. https://doi.org/10.1007/s12369-013-0220-0
11. Broadbent, E., Tamagawa, R., Patience, A., Knock, B., Kerse, N., Day, K., and MacDonald, B. A. “Attitudes towards health-care robots in a retirement village.” *Australasian Journal on Ageing* 31(2), 115–120, 2012. https://doi.org/10.1111/j.1741-6612.2011.00551.x
12. Ajaykumar, G., Pineda, K. T., and Huang, C.-M. “Older adults’ expectations, experiences, and preferences in programming physical robot assistance.” *International Journal of Human-Computer Studies* 180, article 103127, 2023. https://doi.org/10.1016/j.ijhcs.2023.103127
13. Giorgi, I., Tirotto, F. A., Hagen, O., Aider, F., Gianni, M., Palomino, M., and Masala, G. L. “Friendly But Faulty: A Pilot Study on the Perceived Trust of Older Adults in a Social Robot.” *IEEE Access* 10, 92084–92096, 2022. https://doi.org/10.1109/ACCESS.2022.3202942
14. Petrich, L., Jin, J., Dehghan, M., and Jägersand, M. *Assistive arm and hand manipulation: How does current research intersect with actual healthcare needs?* arXiv:2101.02750, preprint, 2021. https://arxiv.org/abs/2101.02750
15. Ministry of Business, Innovation and Employment. *The Impact of Research: Position Paper*. October 2019. https://www.mbie.govt.nz/dmsdocument/6983-the-impact-of-research-position-paper-pdf
16. Ministry of Business, Innovation and Employment. *Science Investment Plan 2026–2036*. 10 June 2026. https://www.mbie.govt.nz/dmsdocument/32023-science-investment-plan-2026-2036
17. Office for Seniors, Te Tari Kaumātua. *Key areas for action*. Better Later Life — He Oranga Kaumātua 2019 to 2034. 2019; accessed 18 August 2026. https://www.officeforseniors.govt.nz/better-later-life-strategy/contents/key-areas-for-action

## Appendix A. Evidence Register

| Ref. | Evidence item | Exact role in analysis | Classification |
| ---: | --- | --- | --- |
| 1 | Current Better Later Life “living well longer” policy context and approximately 900,000 older people | Establishes current policy emphasis on choice, independence, connection and appropriate support; not a census count or robot-demand estimate | official policy context |
| 2 | Better Later Life demographic projections and population diversity | Supplies 2034 projection context and Māori/Pacific historical-baseline projections; not a 2026 forecast or technology-demand evidence | official strategy/projection |
| 3 | Around 80,000 home-supported and 32,000 residential-care residents in 2022/23 | Dated cross-check of service settings; not a potential robot-user population | official health-system reporting |
| 4 | About 115,000 annual aged-care users, around two-thirds home/community-supported | Current ministerial scale context; not combined with Reference 3 | official ministerial context |
| 5 | Home support can support independence, staying at home and community participation; includes cleaning, meal preparation and dressing | Direct New Zealand support for household-first task context and bounded dressing-related context | official service description |
| 6 | Independence, person/whānau-centred care, equity, sustainability and a supported workforce | Establishes system principles and care-capacity context, not robot suitability | official programme context |
| 7 | Strategic assessment of aged-care funding, services and workforce pressures | Contextual system analysis; consultancy modelling is not observed future fact | commissioned consultancy report |
| 8 | Residential providers notify HealthCERT when RN shortages create health/safety or oversight risk | Narrow corroboration of residential RN workforce pressure; not a sector-wide shortage estimate | official regulatory process |
| 9 | Everyday hand use among 15 healthy older adults was predominantly object-related and more often bimanual | Establishes relevance of coordinated two-hand activity; not impairment or robot need | peer-reviewed observational study |
| 10 | Twenty-one independently living US older adults were task-selective about domestic robot assistance | Supports household-first and task-selective framing; not New Zealand prevalence | peer-reviewed user study |
| 11 | Small New Zealand retirement-village stakeholder study of robot attitudes | Local corroboration of functionality, concern and conditional benefit themes; not current national acceptance | peer-reviewed user study |
| 12 | Home field study showing heterogeneous expectations and programming experiences | Supports inference that older-person assistance is a credible adaptation context; not continual-learning validation | peer-reviewed HRI study |
| 13 | Small pilot in which faulty robot conduct reduced perceived trust | Strongest human-facing motivation for runtime reliability; not evidence for the RDF detector or bimanual care validation | peer-reviewed HRI pilot |
| 14 | Video/lifelogging datasets contain daily-living manipulation structure | Contextual human-video pathway subject to privacy, consent and transfer constraints | preprint |
| 15 | MBIE impact definition and results-chain framework | Separates RDF outputs from downstream outcomes and impacts | official research-policy framework |
| 16 | “Healthy People and a Thriving Society” investment pillar | Strategic context for demographic change, system sustainability, trust and human-centred innovation | official science-investment plan |
| 17 | Participation, choice, dignity, safety, diversity and whānau/cultural context | Supports equity and culturally appropriate translation requirements; not partnership or demonstrated benefit | official policy context |

Detailed claim, provenance and limitation auditing is provided in [sources.md](sources.md).
