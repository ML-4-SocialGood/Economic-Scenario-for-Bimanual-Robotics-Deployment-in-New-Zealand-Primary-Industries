# Evidence Repository Restructure Implementation Plan

> **Historical implementation record — completed 17 August 2026.**
>
> This document describes the repository restructuring state before substantive seafood and elderly-care evidence development. It is retained for provenance only and is not current project guidance. For current repository status and operating rules, see [`PROJECT_CONTEXT.md`](../../../PROJECT_CONTEXT.md) and [`AGENTS.md`](../../../AGENTS.md).

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Reorganise the kiwifruit-only documentation repository into three standalone evidence-report tracks while preserving the audited kiwifruit content and its Git history.

**Architecture:** Keep each report self-contained with a local source register and, where modelling exists, a local calculations file. Use Git-aware renames for the audited kiwifruit files, place durable operating rules at the root, and add claim-free skeletons for the two planned evidence tracks.

**Tech Stack:** Markdown, Git, and read-only PowerShell/ripgrep verification commands.

## Global Constraints

- Treat this as an evidence/documentation repository; do not add software scaffolding or tests.
- Do not change the audited kiwifruit facts, assumptions, calculations, numeric outputs, evidence classifications, interpretations, provenance, limitations, sensitivity treatment, or impact pathway.
- The only permitted substantive kiwifruit-report edit is the approved status change to `Audited technical report — Version 1`; path and link housekeeping is also permitted.
- Do not perform external research, invent citations, or create quantitative scenarios for seafood/aquaculture or elderly care.
- Do not add an education or learning-by-teaching report or application track.
- Commit each logical stage separately and do not squash the commits.

---

### Task 1: Reorganise the audited kiwifruit report

**Files:**
- Rename: `report/technical-report.md` → `reports/01-kiwifruit-economic-scenario/report.md`
- Rename: `sources/source-list.md` → `reports/01-kiwifruit-economic-scenario/sources.md`
- Rename: `calculations/README.md` → `reports/01-kiwifruit-economic-scenario/calculations.md`
- Modify: `reports/01-kiwifruit-economic-scenario/report.md` status line and any relative paths required by the move

- [ ] **Step 1: Create the destination and move the three files with Git**

Run `git mv` for each source/destination pair so rename history remains traceable.

- [ ] **Step 2: Apply only approved housekeeping edits**

Change the report status from `Draft technical report — Phase 2 prose draft` to `Audited technical report — Version 1`. Update relative links only if a moved file contains one whose target changed.

- [ ] **Step 3: Verify the content lock and rename detection**

Compare `sources/source-list.md` and `calculations/README.md` from pre-restructure commit `e2dc914bccc9e1c3d262bfd84788683574e6a816` byte-for-content with their new paths. Compare the old and new report after normalising only the approved status line and any necessary relative-link path changes. Inspect `git diff --find-renames=80% --summary e2dc914bccc9e1c3d262bfd84788683574e6a816` and `git diff --check`.

- [ ] **Step 4: Commit the kiwifruit reorganisation**

Commit only these moves and permitted housekeeping edits with:

```text
docs: reorganise kiwifruit evidence report
```

### Task 2: Add repository-level orientation and operating rules

**Files:**
- Replace: `README.md`
- Create: `AGENTS.md`
- Create: `PROJECT_CONTEXT.md`

- [ ] **Step 1: Replace the root README**

Describe the repository-level purpose, its original RDF relationship, the three report tracks and their statuses, evidence boundaries, and relative links to all three report directories. Do not imply that every report supplies a quantitative economic estimate.

- [ ] **Step 2: Create durable agent guidance**

In `AGENTS.md`, record evidence categories, claim discipline, the kiwifruit content lock, source-record requirements, standalone report architecture, approved scope, and the rule that evidence constrains proposal claims.

- [ ] **Step 3: Create human-readable project context**

In `PROJECT_CONTEXT.md`, record the long-term purpose, the three high-level technical questions, the RDF relationship, current track states, approved workflow, exclusion of education/learning-by-teaching from the proposal direction, and the distinction between outputs, downstream outcomes, and impacts.

- [ ] **Step 4: Verify scope and links**

Inspect the three files, run `git diff --check`, and confirm that the README's three relative directory links resolve. Confirm that education-related text only records exclusion and does not introduce a report or application narrative.

- [ ] **Step 5: Commit repository context and guidance**

Commit only these three files with:

```text
docs: add repository context and agent guidance
```

### Task 3: Scaffold the two planned evidence tracks

**Files:**
- Create: `reports/02-seafood-aquaculture/report.md`
- Create: `reports/02-seafood-aquaculture/sources.md`
- Create: `reports/03-elderly-care/report.md`
- Create: `reports/03-elderly-care/sources.md`

- [ ] **Step 1: Create parallel report skeletons**

Each `report.md` must contain a title, `Status: Evidence development not yet started`, a purpose/scope statement, parallel future-development headings, and an explicit statement that substantive evidence research has not been completed. Include no external factual claims, citations, or numbers.

- [ ] **Step 2: Create empty source-register structures**

Each `sources.md` must state that evidence collection has not begun and define the future fields: source title, organisation/publisher, date, URL, exact claim supported, and evidentiary role. Add no source entries.

- [ ] **Step 3: Verify the placeholders**

Inspect all four files, run `git diff --check`, search them for URLs, citation-like entries, quantitative scenarios, and education-related material, and confirm that none is present.

- [ ] **Step 4: Commit the planned report scaffolds**

Commit only these four files with:

```text
docs: scaffold seafood and elderly-care reports
```

### Task 4: Verify the completed repository

**Files:**
- Verify all tracked Markdown files; do not modify content unless a check exposes a requirement violation.

- [ ] **Step 1: Inspect repository and history state**

Run `git status --short --branch`, `git log -5 --oneline`, and a recursive tree listing excluding `.git`.

- [ ] **Step 2: Inspect the cumulative diff and renames**

Run `git diff --check e2dc914bccc9e1c3d262bfd84788683574e6a816..HEAD`, `git diff --stat e2dc914bccc9e1c3d262bfd84788683574e6a816..HEAD`, and `git diff --find-renames=80% --summary e2dc914bccc9e1c3d262bfd84788683574e6a816..HEAD`.

- [ ] **Step 3: Re-run the kiwifruit content-lock comparison**

Compare the pre-restructure source and calculation blobs with their new paths. Compare the pre-restructure and current report after normalising the single approved status-line change and confirmed link/path housekeeping. Any other difference is a failure.

- [ ] **Step 4: Check internal Markdown links**

Enumerate relative Markdown links in every tracked `.md` file, resolve each against its containing directory, and fail the check if the target does not exist. Ignore `http://`, `https://`, `mailto:`, and same-document anchors.

- [ ] **Step 5: Check scope and future-report claim boundaries**

Search for `learning-by-teaching`, `learning by teaching`, and education-specific report material. Expected matches are limited to explicit out-of-scope statements in the design, plan, `AGENTS.md`, and `PROJECT_CONTEXT.md`; no report directory may contain that material. Confirm the two new report tracks contain no invented external claims, citations, or quantitative scenarios.

- [ ] **Step 6: Confirm final status**

Run a fresh `git status --short --branch`. The required result is a clean `main` ahead of `origin/main` by the five documented commits.
