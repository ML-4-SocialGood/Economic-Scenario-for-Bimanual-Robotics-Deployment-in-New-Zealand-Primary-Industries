# Evidence Repository Restructure Design

> **Historical implementation record — completed 17 August 2026.**
>
> This document describes the repository restructuring state before substantive seafood and elderly-care evidence development. It is retained for provenance only and is not current project guidance. For current repository status and operating rules, see [`PROJECT_CONTEXT.md`](../../../PROJECT_CONTEXT.md) and [`AGENTS.md`](../../../AGENTS.md).

## Purpose

This repository is a reusable, auditable evidence base for bimanual robotics application contexts, economic scenarios, research translation, and pathways to impact in Aotearoa New Zealand. It was initially developed alongside the University of Auckland 2026 Research Development Fund proposal, but its reports are maintained as standalone resources for future research, translation, and funding applications.

The repository is documentation-first. It must preserve source provenance, distinguish evidence from assumptions and interpretation, and avoid strengthening claims to fit a proposal narrative.

## Standalone report architecture

Each application track is self-contained so that readers can inspect its evidence boundaries without relying on another report. Every report maintains its own source register. A report that includes modelling or calculations also maintains its own calculations file. This design avoids a global source register and keeps domain-specific evidence, assumptions, limitations, and translation pathways together.

The three approved report tracks are:

1. **Kiwifruit economic scenario** — the existing audited quantitative scenario for supervision and adaptation burdens in a representative New Zealand primary-industry setting.
2. **Seafood and aquaculture** — a planned standalone evidence report; substantive evidence development has not started.
3. **Elderly care** — a planned standalone evidence report; substantive evidence development has not started.

Education and learning-by-teaching are explicitly excluded from scope. No fourth report track or related application narrative will be introduced unless the user later gives explicit instructions to change scope.

## Target directory structure

```text
Evidence-Base-for-Bimanual-Robotics-in-New-Zealand/
├── README.md
├── AGENTS.md
├── PROJECT_CONTEXT.md
├── docs/
│   └── superpowers/
│       ├── specs/
│       │   └── 2026-08-17-evidence-repository-restructure-design.md
│       └── plans/
│           └── 2026-08-17-evidence-repository-restructure.md
└── reports/
    ├── 01-kiwifruit-economic-scenario/
    │   ├── report.md
    │   ├── sources.md
    │   └── calculations.md
    ├── 02-seafood-aquaculture/
    │   ├── report.md
    │   └── sources.md
    └── 03-elderly-care/
        ├── report.md
        └── sources.md
```

## Preservation of audited kiwifruit evidence

The existing kiwifruit report, source register, and calculations will move together into `reports/01-kiwifruit-economic-scenario/` using Git-aware renames. The audited quantitative and economic substance is locked. Source facts, assumptions, calculations, numeric results, evidence classifications, interpretations, provenance, limitations, sensitivity treatment, commercial context, and the output-to-impact pathway will remain unchanged.

Permitted housekeeping changes are limited to relative links and path references required by the move, plus the approved report status change from `Draft technical report — Phase 2 prose draft` to `Audited technical report — Version 1`.

## Evidence-boundary principles

All report work must distinguish five categories:

1. externally sourced evidence;
2. explicit modelling assumptions;
3. derived calculations;
4. interpretation or inference;
5. downstream translation pathways.

No category may be silently converted into another. Contextual evidence is not a calculation input unless explicitly justified. A plausible pathway to impact does not establish field validation, deployment readiness, adoption, safety, clinical effectiveness, productivity improvement, realised savings, commercial return, or guaranteed social or economic impact.

New substantive external claims must be traceable to a source recording its title, organisation or publisher, date, URL, exact supported claim, and evidentiary role. Primary or authoritative sources are preferred where available.

## Repository guidance and project context

`AGENTS.md` is the durable instruction layer for agents and contributors. It defines evidence discipline, claim discipline, the kiwifruit content lock, source requirements, report architecture, scope boundaries, and the relationship between evidence and proposal writing.

`PROJECT_CONTEXT.md` is the human-readable orientation layer. It explains the long-term purpose, the high-level research programme, the repository's relationship to the 2026 RDF proposal, the state of each evidence track, and the intended workflow. It does not replace the operational rules in `AGENTS.md`.

## Future-report boundaries

The seafood/aquaculture and elderly-care tracks will initially contain minimal parallel skeletons only. They will state that substantive evidence collection has not begun. They will not include general-knowledge factual claims, invented citations, web research, or quantitative scenarios during this restructure.

Planned reports do not constitute claims of field validation, adoption, clinical benefit, economic benefit, or guaranteed impact.

## Intended workflow

```text
repository restructure
→ revise Research Excellence, including removal of education framing
→ develop seafood and elderly-care reports
→ write Strategic Alignment
→ later revise Figure 1 and other proposal components
```

This restructure stops after the evidence repository is stabilised. It does not begin domain research or revise the RDF proposal.

## Verification and commit boundaries

The restructure will use small documentation commits: design, implementation plan, kiwifruit reorganisation, repository context and guidance, and future-report scaffolding. Verification will use Git status and diff inspection, final-tree inspection, relative Markdown-link checks, a content-lock comparison against the pre-restructure kiwifruit files, rename detection, and a scope search confirming that education-related material appears only where its exclusion must be recorded.
