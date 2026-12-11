# Research: Add Module Changelog

## Decision 1: Format

- **Decision**: `CHANGELOG.md` in the "Keep a Changelog" layout: `## [Unreleased]`, then `## [<version>] - <date>` newest first, each with `### Added`, `### Removed`, `### Modified`.
- **Rationale**: Widely recognised; spec assumption. Only the three requested subsection names are used.
- **Alternatives considered**: Default Keep a Changelog set (Changed, Deprecated, Fixed, Security) - rejected, the request names exactly Added, Removed and Modified.

## Decision 2: Seed content

- **Evidence**: `UVModule.psd1` has `ModuleVersion = '0.1.0'`; tag `v0.1.0` points to commit `7e54230` dated 2026-11-12 ("Add GitHub Packages module release workflow"); no other tags exist. The tag is a lightweight tag, so the commit date is the release date.
- **Decision**: One version section, `0.1.0` dated 2026-11-12, listing the six exported functions (`FunctionsToExport`) and the packaging/release build under Added. Removed and Modified state no changes. Unreleased gets the changelog itself under Added and states no changes elsewhere.
- **Rationale**: Earlier commits (2026-10-28 to 2026-11-12) precede the single release, so they are folded into the first version rather than inventing intermediate versions.
- **Alternatives considered**: One section per commit - rejected as invented history.

## Decision 3: Packaging

- **Evidence**: `scripts/Build-ModulePackage.ps1` copies only `UVModule.psd1`, `UVModule.psm1` and `Functions/`. `README.md` and `CONTRIBUTING.md` are not packaged. The manifest has no `PrivateData`/`ReleaseNotes`.
- **Decision**: Do not change packaging or the manifest.
- **Rationale**: Spec FR-007 and assumptions limit this to cases that fit existing conventions; adding a file would alter release behaviour and the package integration test surface.
- **Alternatives considered**: Copy `CHANGELOG.md` into the package; add `ReleaseNotes` to the manifest - both rejected as outside existing conventions.

## Decision 4: Folder READMEs

- **Evidence**: `Functions/README.md`, `scripts/README.md` and `Tests/README.md` describe only their own folder.
- **Decision**: No edits (FR-008 is conditional on a README listing root-level files; none does).
