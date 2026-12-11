<!-- AI-READY:START progressive-disclosure -->
# Agent Guide

## Start Here

1. Read this file first — it is the entry point for all agent navigation.
2. Match your task to a route in the Task Router below.
3. Read only the referenced guidance for that route — do not browse the entire repository.
4. Inspect the relevant code and adjacent tests before creating new patterns.
5. Run the narrowest applicable validation before broader checks.

**Main source tree:** the repository root (`.`) is the user-confirmed main source tree. It holds the `UVModule.psd1` manifest and the `UVModule.psm1` entry point. `Functions/` holds supporting function files that `UVModule.psm1` dot-sources.

## Task Router

| Task | Read first | Inspect | Validate |
|---|---|---|---|
| Build, run, or test the project | [`README.md`](../README.md) | `UVModule.psd1`, `scripts/Build-ModulePackage.ps1`, `.github/workflows/module.yml` | `Test-ModuleManifest ./UVModule.psd1`; `Invoke-Pester ./Tests/Worktree-Functions.Tests.ps1`; `./scripts/Build-ModulePackage.ps1 -DestinationPath ./package` |
| Module feature, bug fix, or refactoring (worktree functions) | [`README.md`](../README.md), [`Functions/README.md`](../Functions/README.md) | `Functions`, `UVModule.psm1`, `UVModule.psd1` | `Invoke-Pester ./Tests/Worktree-Functions.Tests.ps1`; `Test-ModuleManifest ./UVModule.psd1` |
| Test change or new test coverage | [`Tests/README.md`](../Tests/README.md), [`README.md`](../README.md) | `Tests` | `Invoke-Pester ./Tests/Worktree-Functions.Tests.ps1` |
| Documentation change | [`README.md`](../README.md), [`CONTRIBUTING.md`](../CONTRIBUTING.md) | `README.md` | Review Markdown rendering and PowerShell code examples |
| CI/CD or release workflow change | [`README.md`](../README.md), [`scripts/README.md`](../scripts/README.md) | `.github/workflows/module.yml`, `scripts/Build-ModulePackage.ps1`, `Tests/Package.Integration.ps1` | `Invoke-Pester ./Tests/Worktree-Functions.Tests.ps1`; `Test-ModuleManifest ./UVModule.psd1` |
| Version, manifest, or dependency change | [`README.md`](../README.md) | `UVModule.psd1`, `.github/workflows/module.yml` | `Test-ModuleManifest ./UVModule.psd1`; `Invoke-Pester ./Tests/Worktree-Functions.Tests.ps1` |
| Feature specification change (documentation only) | [`specs/README.md`](../specs/README.md), [`CONTRIBUTING.md`](../CONTRIBUTING.md) | `specs` | Review Markdown rendering and confirm relative links resolve; no code or tests are affected |

## Repository Map

| Area | Purpose | Guidance |
|---|---|---|
| `.` (repository root) | **Main source tree (user-confirmed):** PowerShell module root with the `UVModule.psd1` manifest and the `UVModule.psm1` entry point exporting the Git worktree functions | [`README.md`](../README.md) |
| `Functions/` | Supporting function files (`Worktree-Functions.ps1`) dot-sourced by `UVModule.psm1`; part of the main source tree | [`Functions/README.md`](../Functions/README.md) |
| `Tests/` | Pester worktree tests and package install/update integration test | [`Tests/README.md`](../Tests/README.md) |
| `scripts/` | Build tooling that stages the module and creates the package | [`scripts/README.md`](../scripts/README.md) |
| `specs/` | Feature specification artifacts (spec, plan, tasks, research) for `002-add-module-changelog`; documentation only, not source code | [`specs/README.md`](../specs/README.md) |

## Global Constraints

- Follow the contribution process in [`CONTRIBUTING.md`](../CONTRIBUTING.md).
- Target PowerShell 7.0 or later (Core edition only), as declared in `UVModule.psd1`.
- Tests use Pester 3.4.0; `Tests/Package.Integration.ps1` is run directly by CI and is not a Pester file.
- Keep the `UVModule` and `UVGitHub` names exactly as written; do not rename or reinterpret them.
- Run validation before submitting changes.
- Keep documentation in sync with code changes.
- Do not duplicate content already in a folder README — cross-reference instead.

## Documentation Update Rules

- Update a folder README when adding a major new component to that folder.
- Regenerate this file with the AI Ready workflow when the repository structure changes significantly.
- Preserve all content outside the `<!-- AI-READY:START/END progressive-disclosure -->` markers.
<!-- AI-READY:END progressive-disclosure -->
# AGENTS.md

Guidance for AI coding agents working in this repository.

## Project Overview

`UVModule` is a PowerShell module that provides git worktree helper functions and read-only GitHub pull request attention commands. The module is loaded through `UVModule.psm1`, which dot-sources every `*.ps1` file under `Functions/`. The module is packaged and published to GitHub Packages.

## Tech Stack

| Item | Value |
|---|---|
| Primary language | PowerShell |
| Language version | 7.0 (PowerShell Core only) |
| Build system | `scripts/Build-ModulePackage.ps1` |
| Package manager | PowerShell module / GitHub Packages |
| Test framework | Pester 3.4.0 |
| Key dependencies | `git`, Pester 3.4.0; GitHub CLI (`gh api graphql`) for the pull request commands |
| Manifest / entry points | `UVModule.psd1`, `UVModule.psm1` |

## Project Structure

```text
UVModule.psd1        Module manifest (version, exports)
UVModule.psm1        Entry point; dot-sources Functions/**/*.ps1
Functions/           Module source (Worktree, GitHub, PullRequestAttention)
Tests/               Pester tests and package integration test
scripts/             Build-ModulePackage.ps1
docs/                BuildRelease.md, Installation.md, Worktree.md, PullRequestAttention.md
.github/workflows/   module.yml (validate and release CI)
```

## Build, Test, and Validate

```powershell
# Validate manifest
Test-ModuleManifest .\UVModule.psd1

# Unit tests (Pester 3.4.0 required)
Import-Module Pester -RequiredVersion 3.4.0 -Force
Invoke-Pester .\Tests

# Package installation/update integration test
.\Tests\Package.Integration.ps1

# Build package
.\scripts\Build-ModulePackage.ps1 -DestinationPath .\package
```

CI (`.github/workflows/module.yml`) sets `safe.bareRepository=all` via `GIT_CONFIG_*` environment variables when running the Pester tests, and releases on `v*` tags. The tag must equal `v` plus the `ModuleVersion` in `UVModule.psd1`.

## Coding Conventions

- Source files are `*.ps1` placed in `Functions/`; they are loaded automatically, so no manifest edit is needed to load them (update the manifest if exports change).
- Internal helpers are script-scoped scriptblocks (e.g. `$script:InvokeReviewGit`) invoked with `&`.
- Use `param ( ... )` with typed parameters, PascalCase parameter names, and 4-space indentation.
- Call `git` through the existing wrapper helper so non-zero exit codes throw with a clear message.
- Call GitHub only through `$script:InvokeGitHubGraphQL` (read-only queries); tests replace it with a test double.
- Throw on errors rather than silently continuing.
- Test files are named `<Source>.Tests.ps1` in `Tests/`.

## Boundaries

- Do not commit secrets or tokens; the publish workflow uses `GITHUB_TOKEN` only.
- Do not change the Pester version (3.4.0) without updating CI.
- Keep the module compatible with PowerShell 7.0+.
- Do not expand or guess the meaning of "UV" in `UVModule`; the repository does not define it.

## Documentation

- `Readme.md`: overview
- `docs/Installation.md`, `docs/Worktree.md`, `docs/PullRequestAttention.md`, `docs/BuildRelease.md`: detailed guides
