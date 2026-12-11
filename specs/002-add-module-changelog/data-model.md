# Data Model: Add Module Changelog

## Changelog (`CHANGELOG.md`)

- Title heading, short intro naming the format.
- Sections, newest first: `## [Unreleased]`, then `## [<ModuleVersion>] - <YYYY-MM-DD>`.
- Every section contains exactly, in order: `### Added`, `### Removed`, `### Modified`.
- A subsection with nothing to report contains the single line `- No changes.`
- A change entry is one bullet in exactly one subsection.

## Seed traceability

| Statement | Source |
|---|---|
| Version `0.1.0` | `ModuleVersion` in `UVModule.psd1` |
| Date 2026-11-12 | Commit `7e54230` that tag `v0.1.0` points to |
| Six worktree commands | `FunctionsToExport` in `UVModule.psd1`, `Functions/Worktree-Functions.ps1` |
| Package build and GitHub Packages release workflow | `scripts/Build-ModulePackage.ps1`, `.github/workflows/module.yml`, commit `7e54230` |
