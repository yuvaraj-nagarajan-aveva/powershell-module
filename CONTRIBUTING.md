# Contributing to UVModule

Thank you for your interest in contributing! This document describes how to set up, change, test, and submit work for the `UVModule` PowerShell module.

> For task routing, begin with `.github/AGENTS.md`. For local subsystem rules,
> follow the README in the affected directory. This document governs contribution
> process, review expectations, and repository-wide development practices.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Workflow](#development-workflow)
- [Coding Standards](#coding-standards)
- [Testing Requirements](#testing-requirements)
- [Submitting Changes](#submitting-changes)
- [Reporting Issues](#reporting-issues)
- [Community](#community)

## Code of Conduct

This repository does not currently define a code of conduct. Be respectful and constructive in issues, pull requests, and reviews.

## Getting Started

### Prerequisites

- PowerShell 7.0 or later (the manifest sets `PowerShellVersion = '7.0'` and `CompatiblePSEditions = @('Core')`; Windows PowerShell 5.1 is not supported)
- Git
- `Microsoft.PowerShell.PSResourceGet` 1.1.0 or later (included with PowerShell 7.4+; needed for `Compress-PSResource` in the build script)
- Pester 3.4.0 exactly (the version CI installs and the existing tests are written for)
- A GitHub account with access to this repository

### Clone

```bash
git clone https://github.com/yuvaraj-nagarajan-aveva/powershell-module.git
cd powershell-module
```

Create a branch for your work (see [Branch Naming](#branch-naming)):

```bash
git checkout -b your-branch-name
```

### Set Up Development Environment

The root [README.md](README.md) covers installing the published package and importing from a checkout. For development, install the test dependencies (the same commands CI runs):

```powershell
Install-Module Pester -RequiredVersion 3.4.0 -Scope CurrentUser -Force -SkipPublisherCheck
if (-not (Get-Module Microsoft.PowerShell.PSResourceGet -ListAvailable | Where-Object Version -ge '1.1.0')) {
    Install-Module Microsoft.PowerShell.PSResourceGet -Scope CurrentUser -Force
}
```

Import the module from your checkout:

```powershell
Import-Module ./UVModule.psd1 -Force
Get-Command *-Worktree, *-BugWorktree, *-ReviewWorktree
```

Verify the manifest and build:

```powershell
Test-ModuleManifest ./UVModule.psd1
New-Item -ItemType Directory -Path ./package -Force | Out-Null
./scripts/Build-ModulePackage.ps1 -DestinationPath ./package
```

> **Note**: `Test-ModuleManifest` and `Build-ModulePackage.ps1` were verified on Linux with PowerShell 7.7. The Pester commands in this document were not run in the authoring environment (Pester 3.4.0 was not installed). CI runs on `windows-latest`, and some scripts and tests use backslash paths, so Windows is the reference platform.

The `package/` output is a build artifact; do not commit it.

### Repository Layout

| Path | Purpose |
|---|---|
| `UVModule.psd1` | Module manifest: version, PowerShell requirements, exported functions |
| `CHANGELOG.md` | Change history: Unreleased and per-version Added, Removed and Modified entries |
| `UVModule.psm1` | Entry point; dot-sources every `*.ps1` under `Functions/` |
| `Functions/` | Function implementations (`Worktree-Functions.ps1`) |
| `Tests/` | `Worktree-Functions.Tests.ps1` (Pester) and `Package.Integration.ps1` (install/update test) |
| `scripts/` | `Build-ModulePackage.ps1`, which stages the module and creates the `.nupkg` |
| `.github/workflows/module.yml` | CI: validate, then publish on version tags |

## Development Workflow

### Branch Naming

The repository history does not enforce a branch pattern. Use short, descriptive names, for example:

- `feat-12345-add-search` for work tied to a task or user story
- `bug-54321-fix-login` for bug fixes

These match the `feat-<id>[-suffix]` and `bug-<id>[-suffix]` convention the module's own `New-Worktree` and `New-BugWorktree` commands create, so you can use them to create your working branch and worktree.

### Making Changes

1. Work on a branch, not directly on `main`.
2. Keep each commit to one logical change.
3. When you add or rename a public function, update `FunctionsToExport` in `UVModule.psd1`. Functions not listed there are not exported.
4. Update [README.md](README.md) when user-visible behavior changes.
5. Record the change in [CHANGELOG.md](CHANGELOG.md) under `Unreleased`, as a bullet in `Added` (new behavior), `Removed` (deleted behavior) or `Modified` (behavior changed in place). A replaced function is `Removed` for the old and `Added` for the new.
6. Run the [validation commands](#running-tests) before pushing.

### Commit Messages

Existing commits use short, imperative, capitalized subject lines without a type prefix, for example:

```text
Add GitHub Packages module release workflow
Removed remote branch prefix
Added feature worktree and bug worktree support
```

Follow that style: a concise subject describing the change, with detail in the body when needed. Reference the related issue or work item when there is one.

### Versioning

Each release needs a new `ModuleVersion` in `UVModule.psd1`, and published versions are immutable. Do not change the version in an unrelated change. When you bump the version, move the entries under `Unreleased` in [CHANGELOG.md](CHANGELOG.md) into a new `## [<version>] - <YYYY-MM-DD>` section above the previous release and leave an empty `Unreleased` section with `- No changes.` under each of Added, Removed and Modified. See the "Build and release" section of [README.md](README.md) for the tag-and-publish process; the publish job fails if the tag (`v<version>`) does not match the manifest version.

## Coding Standards

These conventions are inferred from the existing code in `Functions/`, `scripts/`, and `Tests/`. Match the surrounding code when in doubt.

### Style Guide

**General:**

- Indent with 4 spaces; opening braces stay on the same line (`function Name {`, `if (...) {`, `}` then `else {` on the next line).
- Use `$ErrorActionPreference = 'Stop'` in scripts and `-ErrorAction Stop` for commands whose failure must stop execution.
- Use single-quoted strings unless interpolation is needed.
- Align hashtable and `[PSCustomObject]` property values on `=`.
- Use `-LiteralPath` for file system paths and `Join-Path` rather than string concatenation.
- Use `[Parameter(Mandatory)]` and validation attributes (`ValidatePattern`, `ValidateNotNullOrEmpty`) for parameters.

**Naming:**

- Public functions use approved `Verb-Noun` names with PascalCase nouns (`New-ReviewWorktree`, `Remove-BugWorktree`).
- Parameters use PascalCase (`WorkItemId`, `RepositoryPath`); variables use camelCase (`$worktreeParent`, `$checkedOutBranch`).
- Internal helpers are script-scoped scriptblocks named in PascalCase (`$script:InvokeReviewGit`, `$script:GetWorktreeTarget`), invoked with `& $script:Name`.
- Source files are PascalCase with hyphens (`Worktree-Functions.ps1`, `Build-ModulePackage.ps1`).

**Public function conventions** (see `New-Worktree` in `Functions/Worktree-Functions.ps1`):

- Start with comment-based help (`.SYNOPSIS`, `.PARAMETER`, `.EXAMPLE`) inside the function body.
- Use `[CmdletBinding(SupportsShouldProcess)]`; destructive removal commands also use `ConfirmImpact = 'High'`. Support `-WhatIf` for anything that changes state.
- Never overwrite existing branches or folders, and never delete anything without the safety checks described in the Readme.
- Wrap external `git` calls with the existing `$script:InvokeReviewGit` helper so failures surface as errors.

**Comments:** Add comments only to explain non-obvious reasons (for example, why Pester 3 needs a workaround), not to restate code.

### Linting and Formatting

The repository has no configured linter, formatter, `.editorconfig`, or pre-commit hook. Before committing:

```powershell
Test-ModuleManifest ./UVModule.psd1
Invoke-Pester ./Tests/Worktree-Functions.Tests.ps1
```

## Testing Requirements

### Running Tests

CI (`.github/workflows/module.yml`, job `validate`) runs the manifest check, the Pester tests, and the package integration test. Reproduce the first two locally from the repository root:

```powershell
Import-Module Pester -RequiredVersion 3.4.0 -Force
Test-ModuleManifest ./UVModule.psd1
Invoke-Pester ./Tests/Worktree-Functions.Tests.ps1
```

CI also sets `safe.bareRepository=all` through `GIT_CONFIG_*` environment variables so tests can use bare repositories. If Git refuses to operate on the temporary bare repositories locally, set the same variables:

```powershell
$env:GIT_CONFIG_COUNT = '1'
$env:GIT_CONFIG_KEY_0 = 'safe.bareRepository'
$env:GIT_CONFIG_VALUE_0 = 'all'
```

The package integration test builds packages, registers a temporary local feed, and installs and uninstalls `UVModule` for the current user:

```powershell
./Tests/Package.Integration.ps1
```

> **Warning**: Run the integration test only in a disposable environment. It throws if `UVModule` is already installed, and it modifies the current-user module directory.

### Writing Tests

- Worktree tests use Pester 3.4.0 syntax: `Describe`, `It`, `BeforeEach`/`AfterEach`, and `Should Be` (no dash). Do not use Pester 4/5 syntax such as `Should -Be`.
- Name tests `Command_Condition_ExpectedResult` (for example, `NewBugWorktree_WhatIf_ReturnsPlanWithoutRemoteAccess`).
- Tests dot-source `Functions/Worktree-Functions.ps1` and create temporary local Git repositories under the system temp directory, including a bare repository standing in for `origin`. They must not contact a real remote.
- Clean up in `AfterEach`, removing only the uniquely named temporary directory the test created.
- Pester 3's `Should Throw` does not recognize exceptions under PowerShell 7; use the `Assert-ReviewFailure` helper defined in `Tests/Worktree-Functions.Tests.ps1`.
- Add or update tests for every behavior change to the functions, including the `-WhatIf` and refusal/safety paths where relevant.

All tests must pass before a pull request is merged; CI fails the job if `FailedCount` is non-zero. No coverage threshold is configured.

## Submitting Changes

### Before You Submit

- [ ] `Test-ModuleManifest ./UVModule.psd1` succeeds
- [ ] `Invoke-Pester ./Tests/Worktree-Functions.Tests.ps1` passes
- [ ] `./scripts/Build-ModulePackage.ps1` builds if you changed packaging, the manifest, or file layout
- [ ] New or changed exports are listed in `FunctionsToExport`
- [ ] [README.md](README.md) is updated for user-visible changes
- [ ] [CHANGELOG.md](CHANGELOG.md) has an entry under `Unreleased` in Added, Removed or Modified
- [ ] No secrets, tokens, or machine-specific paths are committed

### Pull Request Process

1. Push your branch to `origin` and open a pull request targeting `main`.
2. Describe what changed and why, and link the related issue or work item.
3. Wait for the `Validate and release module` workflow to pass; it runs on pull requests.
4. Address review feedback with additional commits, then request re-review.

### Review Expectations

- Reviewers check correctness, safety of any destructive Git operation, test coverage, and consistency with the conventions above.
- Changes to `.github/workflows/module.yml` or `scripts/Build-ModulePackage.ps1` affect releases; call this out in the pull request description.
- Release publishing is triggered only by pushing a `v*` tag, which requires the tag to match `ModuleVersion`. Contributors should not push release tags unless they are the maintainer performing a release.

## Reporting Issues

Open an issue in the [GitHub repository](https://github.com/yuvaraj-nagarajan-aveva/powershell-module/issues). Include:

- The command you ran, including parameters (use `-WhatIf` output where it helps)
- Expected and actual behavior, with the full error message
- `$PSVersionTable.PSVersion` and `git --version`
- Operating system, and whether the repository is bare or a normal checkout

Do not include tokens or credentials in issues.

## Community

Questions and proposals can be raised in GitHub issues or in a pull request discussion. The repository owner is the maintainer listed in `UVModule.psd1`.
# Contributing

Thanks for contributing to this PowerShell module (`UVModule`). This guide covers setup, conventions, testing, and the pull request process.

## Table of contents

- [Prerequisites](#prerequisites)
- [Repository layout](#repository-layout)
- [Getting started](#getting-started)
- [Coding style](#coding-style)
- [Testing](#testing)
- [Building](#building)
- [Submitting changes](#submitting-changes)
- [Releases](#releases)

## Prerequisites

- PowerShell 7.0 or later (PowerShell Core only)
- `git`
- Pester 3.4.0
- PSResourceGet 1.1.0 or later (only for building the package locally)

## Repository layout

| Path | Purpose |
|---|---|
| `Functions/` | Module source (`*.ps1`): `Worktree-Functions.ps1`, `GitHub-Functions.ps1`, `PullRequestAttention-Functions.ps1` |
| `Tests/` | Pester tests and the package integration test |
| `docs/` | Installation, worktree, and build/release documentation |
| `scripts/` | Build script (`Build-ModulePackage.ps1`) |
| `UVModule.psd1` | Module manifest (holds `ModuleVersion`) |
| `UVModule.psm1` | Entry point; dot-sources every `*.ps1` under `Functions/` |
| `.github/workflows/module.yml` | CI: test, build, publish |

## Getting started

1. Fork and clone the repository.
2. Create a branch from the default branch.
3. Add or change code under `Functions/`. New `.ps1` files there are loaded automatically by `UVModule.psm1`.

## Coding style

Follow the conventions in existing code:

- 4-space indentation; opening braces on the same line; `else`/`catch` on a new line after the closing brace.
- Typed `param ([string] $Name)` blocks with a space after `param`.
- Internal helpers are script-scoped script blocks (`$script:Name = { ... }`) invoked with `& $script:Name`.
- PascalCase for function, variable, and property names.
- Align `=` in multi-property `[PSCustomObject]@{ ... }` literals.
- Call `git` through the existing wrapper (`$script:InvokeReviewGit`), which throws on a non-zero exit code.
- Use brief comments only to explain non-obvious reasons.

## Testing

Tests use Pester 3.4.0 syntax (for example `Should Not BeNullOrEmpty`, `Should Match`), not Pester 5 syntax.

```powershell
Invoke-Pester .\Tests
```

- Add or update tests in `Tests/` for every behavior change.
- Never call GitHub from tests; replace `$script:InvokeGitHubGraphQL` or `$script:GitHubCliCommand` with a test double.
- Tests create temporary repositories under the system temp folder; do not depend on your own repositories.
- Pester 3 `Should Throw` does not work with PowerShell 7 exceptions; use the `Assert-ReviewFailure` helper in the test file.
- `Tests/Package.Integration.ps1` installs and removes test versions of `UVModule` for the current user. Run it only in a disposable environment with no existing installation.

## Building

```powershell
New-Item -ItemType Directory -Path .\package -Force | Out-Null
.\scripts\Build-ModulePackage.ps1 -DestinationPath .\package
```

## Submitting changes

1. Make sure the tests pass locally.
2. Update `Readme.md` or `docs/` if behavior or usage changes.
3. Open a pull request with a clear description of what changed and why.
4. Address review feedback; CI must pass before merge.

## Releases

Releases are tag-driven. See [docs/BuildRelease.md](docs/BuildRelease.md). Published package versions are immutable, so each release needs a new `ModuleVersion` in `UVModule.psd1`.
