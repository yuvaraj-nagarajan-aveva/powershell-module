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
| Build, run, or test the project | [`README.md`](../README.md), [`scripts/README.md`](../scripts/README.md) | `UVModule.psd1`, `scripts/Build-ModulePackage.ps1`, `.github/workflows/module.yml` | `Test-ModuleManifest ./UVModule.psd1`; `Invoke-Pester ./Tests`; `./scripts/Build-ModulePackage.ps1 -DestinationPath ./package` |
| Module feature, bug fix, or refactoring (worktree and pull request functions) | [`README.md`](../README.md), [`Functions/README.md`](../Functions/README.md) | `Functions`, `UVModule.psm1`, `UVModule.psd1` | `Invoke-Pester ./Tests`; `Test-ModuleManifest ./UVModule.psd1` |
| Test change or new test coverage | [`Tests/README.md`](../Tests/README.md), [`README.md`](../README.md) | `Tests` | `Invoke-Pester ./Tests` |
| Documentation change | [`README.md`](../README.md), [`CONTRIBUTING.md`](../CONTRIBUTING.md), [`docs/README.md`](../docs/README.md) | `README.md`, `docs` | Review Markdown rendering and PowerShell code examples |
| CI/CD or release workflow change | [`README.md`](../README.md), [`scripts/README.md`](../scripts/README.md), [`docs/BuildRelease.md`](../docs/BuildRelease.md) | `.github/workflows/module.yml`, `scripts/Build-ModulePackage.ps1`, `Tests/Package.Integration.ps1` | `Invoke-Pester ./Tests`; `Test-ModuleManifest ./UVModule.psd1` |
| Version, manifest, or dependency change | [`README.md`](../README.md), [`CHANGELOG.md`](../CHANGELOG.md) | `UVModule.psd1`, `.github/workflows/module.yml` | `Test-ModuleManifest ./UVModule.psd1`; `Invoke-Pester ./Tests` |
| Feature specification change (documentation only) | [`specs/README.md`](../specs/README.md), [`CONTRIBUTING.md`](../CONTRIBUTING.md) | `specs` | Review Markdown rendering and confirm relative links resolve; no code or tests are affected |

## Repository Map

| Area | Purpose | Guidance |
|---|---|---|
| `.` (repository root) | **Main source tree (user-confirmed):** PowerShell module root with the `UVModule.psd1` manifest and the `UVModule.psm1` entry point exporting the Git worktree and GitHub pull request attention functions | [`README.md`](../README.md) |
| `Functions/` | Supporting function files (`Worktree-Functions.ps1`, `GitHub-Functions.ps1`, `PullRequestAttention-Functions.ps1`) dot-sourced by `UVModule.psm1`; part of the main source tree | [`Functions/README.md`](../Functions/README.md) |
| `Tests/` | Pester tests and package install/update integration test | [`Tests/README.md`](../Tests/README.md) |
| `scripts/` | Build tooling that stages the module and creates the package | [`scripts/README.md`](../scripts/README.md) |
| `docs/` | User and maintainer guides: installation, worktree, pull request attention, build/release | [`docs/README.md`](../docs/README.md) |
| `specs/` | Feature specification artifacts (spec, plan, tasks, research) for `001-pr-attention-functions` and `002-add-module-changelog`; documentation only, not source code | [`specs/README.md`](../specs/README.md) |

## Global Constraints

- Follow the contribution process in [`CONTRIBUTING.md`](../CONTRIBUTING.md).
- Target PowerShell 7.0 or later (Core edition only), as declared in `UVModule.psd1`.
- Tests use Pester 3.4.0; `Tests/Package.Integration.ps1` is run directly by CI and is not a Pester file. Do not change the Pester version without updating CI.
- Keep the `UVModule` and `UVGitHub` names exactly as written; do not rename or reinterpret them. Do not expand or guess the meaning of "UV" in `UVModule`; the repository does not define it.
- Do not commit secrets or tokens; the publish workflow uses `GITHUB_TOKEN` only.
- Run validation before submitting changes.
- Keep documentation in sync with code changes.
- Do not duplicate content already in another README or guide — cross-reference instead.

## Documentation Update Rules

- Update a folder README when adding a major new component to that folder.
- Regenerate this file with the AI Ready workflow when the repository structure changes significantly.
- Preserve all content outside the `<!-- AI-READY:START/END progressive-disclosure -->` markers.
<!-- AI-READY:END progressive-disclosure -->
