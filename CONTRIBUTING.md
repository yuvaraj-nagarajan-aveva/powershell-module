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

The runtime prerequisites (PowerShell 7.0 or later, Core edition only; Git; `Microsoft.PowerShell.PSResourceGet` 1.1.0 or later) are listed in the root [README](README.md#prerequisites). The manifest sets `PowerShellVersion = '7.0'` and `CompatiblePSEditions = @('Core')`; Windows PowerShell 5.1 is not supported. PSResourceGet is included with PowerShell 7.4+ and is needed for `Compress-PSResource` in the build script. For development you also need:

- Pester 3.4.0 exactly (the version CI installs and the existing tests are written for)
- A GitHub account with access to this repository

### Clone

Fork and clone the repository:

```bash
git clone https://github.com/yuvaraj-nagarajan-aveva/powershell-module.git
cd powershell-module
```

Create a branch from the default branch for your work (see [Branch Naming](#branch-naming)):

```bash
git checkout -b your-branch-name
```

New `.ps1` files added under `Functions/` are loaded automatically by `UVModule.psm1`.

### Set Up Development Environment

The root [README](README.md#installation) covers installing the published package and importing from a checkout. For development, install the test dependencies (the same commands CI runs):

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

Then run the [validation commands](#running-tests). To build the package locally, see [scripts/README.md](scripts/README.md#examples). The `package/` output is a build artifact; do not commit it.

> **Note**: `Test-ModuleManifest` and `Build-ModulePackage.ps1` were verified on Linux with PowerShell 7.7. The Pester commands in this document were not run in the authoring environment (Pester 3.4.0 was not installed). CI runs on `windows-latest`, and some scripts and tests use backslash paths, so Windows is the reference platform.

### Repository Layout

The layout of the repository, including each folder and file, is described in the root README [Components](README.md#components) table. Each folder has its own README with folder-specific rules: [Functions](Functions/README.md), [Tests](Tests/README.md), [scripts](scripts/README.md), [docs](docs/README.md), and [specs](specs/README.md).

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
4. Update [README.md](README.md) or the matching file in [docs/](docs/README.md) when user-visible behavior or usage changes.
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

Each release needs a new `ModuleVersion` in `UVModule.psd1`, and published versions are immutable. Do not change the version in an unrelated change. When you bump the version, move the entries under `Unreleased` in [CHANGELOG.md](CHANGELOG.md) into a new `## [<version>] - <YYYY-MM-DD>` section above the previous release and leave an empty `Unreleased` section with `- No changes.` under each of Added, Removed and Modified. Releases are tag-driven; see [docs/BuildRelease.md](docs/BuildRelease.md) for the tag-and-publish process. The publish job fails if the tag (`v<version>`) does not match the manifest version.

## Coding Standards

These conventions are inferred from the existing code in `Functions/`, `scripts/`, and `Tests/`. Match the surrounding code when in doubt. Conventions that apply only to one folder are in that folder's README ([Functions](Functions/README.md#development-guidelines), [scripts](scripts/README.md#conventions), [Tests](Tests/README.md#conventions)).

### Style Guide

**General:**

- Indent with 4 spaces; opening braces stay on the same line (`function Name {`, `if (...) {`, `}` then `else {` or `catch {` on the next line).
- Use typed `param ([string] $Name)` blocks with a space after `param`.
- Use `$ErrorActionPreference = 'Stop'` in scripts and `-ErrorAction Stop` for commands whose failure must stop execution. Throw on errors rather than silently continuing.
- Use single-quoted strings unless interpolation is needed.
- Align hashtable and `[PSCustomObject]` property values on `=`.
- Use `-LiteralPath` for file system paths and `Join-Path` rather than string concatenation.
- Use `[Parameter(Mandatory)]` and validation attributes (`ValidatePattern`, `ValidateNotNullOrEmpty`) for parameters.

**Naming:**

- Public functions use approved `Verb-Noun` names with PascalCase nouns (`New-ReviewWorktree`, `Remove-BugWorktree`).
- Parameters use PascalCase (`WorkItemId`, `RepositoryPath`); variables use camelCase (`$worktreeParent`, `$checkedOutBranch`).
- Internal helpers are script-scoped scriptblocks named in PascalCase (`$script:InvokeReviewGit`, `$script:GetWorktreeTarget`), invoked with `& $script:Name`.
- Source files are PascalCase with hyphens (`Worktree-Functions.ps1`, `Build-ModulePackage.ps1`).
- Test files are named `<Source>.Tests.ps1` (the integration script is `<Area>.Integration.ps1`).

**External calls:**

- Call `git` through the existing wrapper (`$script:InvokeReviewGit`), which throws on a non-zero exit code.
- Call GitHub only through `$script:InvokeGitHubGraphQL` (read-only queries).

**Comments:** Add comments only to explain non-obvious reasons (for example, why Pester 3 needs a workaround), not to restate code.

The conventions for public functions (comment-based help, `SupportsShouldProcess`, safety rules) are in [Functions/README.md](Functions/README.md#development-guidelines).

### Linting and Formatting

The repository has no configured linter, formatter, `.editorconfig`, or pre-commit hook. Before committing, run the [validation commands](#running-tests).

## Testing Requirements

### Running Tests

CI (`.github/workflows/module.yml`, job `validate`) runs the manifest check, the Pester tests, and the package integration test. Reproduce the first two locally from the repository root:

```powershell
Import-Module Pester -RequiredVersion 3.4.0 -Force
Test-ModuleManifest ./UVModule.psd1
Invoke-Pester ./Tests
```

CI sets Git environment variables so the tests can use bare repositories, and the package integration test must only be run in a disposable environment; both are explained in [Tests/README.md](Tests/README.md#running-the-tests).

### Writing Tests

- Add or update tests for every behavior change to the functions, including the `-WhatIf` and refusal/safety paths where relevant.
- Use Pester 3.4.0 syntax, never call a real remote or GitHub from tests, and clean up temporary resources. The full test conventions (naming, helpers, temporary repositories, test doubles) are in [Tests/README.md](Tests/README.md#conventions).

All tests must pass before a pull request is merged; CI fails the job if `FailedCount` is non-zero. No coverage threshold is configured.

## Submitting Changes

### Before You Submit

- [ ] `Test-ModuleManifest ./UVModule.psd1` succeeds
- [ ] `Invoke-Pester ./Tests` passes
- [ ] `./scripts/Build-ModulePackage.ps1` builds if you changed packaging, the manifest, or file layout
- [ ] New or changed exports are listed in `FunctionsToExport`
- [ ] [README.md](README.md) or [docs/](docs/README.md) is updated for user-visible changes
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
