---

description: "Task list for Add Module Changelog"
---

# Tasks: Add Module Changelog

**Input**: Design documents from `/specs/002-add-module-changelog/`
**Prerequisites**: plan.md, spec.md, research.md, data-model.md, quickstart.md

**Tests**: This feature adds documentation only and no code, so no new test tasks are included (Principle IV exempts documentation). Validation is the structural check in quickstart.md plus the existing gates.

## Format: `[ID] [P?] [Story] Description`

## Phase 1: Setup

- [X] T001 Confirm seed facts: `ModuleVersion` in UVModule.psd1, tag `v0.1.0` commit/date via `git`, and that scripts/Build-ModulePackage.ps1 bundles only the manifest, module file and `Functions/` (recorded in specs/002-add-module-changelog/research.md)

## Phase 2: Foundational

No blocking prerequisites beyond T001.

## Phase 3: User Story 1 - See what changed in each version (P1)

**Goal**: A root changelog with Unreleased and `0.1.0` sections, each containing Added, Removed and Modified.

**Independent Test**: Run the structural check in specs/002-add-module-changelog/quickstart.md; every section lists exactly Added, Removed, Modified.

- [X] T002 [US1] Create CHANGELOG.md at the repository root with `[Unreleased]` and `[0.1.0] - 2026-11-12` sections, each with `### Added`, `### Removed`, `### Modified`, seeded per specs/002-add-module-changelog/data-model.md
- [X] T003 [US1] Run the quickstart structural check against CHANGELOG.md and confirm the output

## Phase 4: User Story 2 - Contributors keep the changelog current (P2)

**Goal**: CONTRIBUTING.md tells contributors where and how to record changes and what happens at release.

**Independent Test**: Read CONTRIBUTING.md; the rule, release step and checklist item are present.

- [X] T004 [US2] In CONTRIBUTING.md add a `CHANGELOG.md` row to the Repository Layout table, a "Making Changes" step to record each change under Unreleased, a Versioning note on moving Unreleased entries into a new version section, and a "Before You Submit" checklist item

## Phase 5: User Story 3 - Discover the changelog from the docs and package (P3)

**Goal**: README links to the changelog; packaging unchanged because it bundles no documentation (research.md Decision 3).

**Independent Test**: README contains a link to CHANGELOG.md.

- [X] T005 [P] [US3] In README.md add a link to CHANGELOG.md in the Development section and mention updating it in the Build and release steps

## Phase 6: Polish & Cross-Cutting Concerns

- [X] T006 Run `Test-ModuleManifest ./UVModule.psd1`, the Pester tests in Tests/Worktree-Functions.Tests.ps1 where runnable, and confirm `git status` shows no change to scripts/ or UVModule.psd1

## Dependencies & Execution Order

- T001 -> T002 -> T003; T004 and T005 are independent of each other and may run after T002; T006 last.
- Folder READMEs need no change (research.md Decision 4); packaging is intentionally unchanged.

## Implementation Strategy

MVP is User Story 1 (T001-T003); then add US2 and US3 and validate.
