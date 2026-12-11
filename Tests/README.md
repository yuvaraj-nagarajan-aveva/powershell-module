# Tests

## Agent Navigation

For repository-wide rules and task routing, start with
[`.github/AGENTS.md`](../.github/AGENTS.md).

For changes in this area:

- Read this README before modifying files here.
- Follow the local boundaries and conventions below.
- Run the validation commands listed in this document.

## Table of Contents

- [Purpose](#purpose)
- [Contents](#contents)
- [Prerequisites](#prerequisites)
- [Running the Tests](#running-the-tests)
- [Continuous Integration](#continuous-integration)
- [Conventions](#conventions)
- [Boundaries](#boundaries)
- [Validation](#validation)

## Purpose

This folder holds the automated checks for the `UVModule` PowerShell module:

- Pester tests for the Git worktree functions in `../Functions/`.
- A package install/update integration script that exercises the build output
  of `../scripts/Build-ModulePackage.ps1`.

## Contents

| File | Kind | What it covers |
|------|------|----------------|
| `Worktree-Functions.Tests.ps1` | Pester 3.4.0 tests | `New-Worktree`, `Remove-Worktree`, `New-BugWorktree`, `Remove-BugWorktree`, `New-ReviewWorktree`, `Remove-ReviewWorktree`: branch naming, `-WhatIf`, refusal paths (existing folder/branch, uncommitted or unpushed work, wrong branch, different repository, locked worktree), `-Force` behavior, bare and non-bare repositories. |
| `Package.Integration.ps1` | Standalone script (not Pester) | Builds the package into a temporary local feed, installs it with PSResourceGet, verifies the six exported commands, then builds a patch-incremented version and verifies `Update-PSResource`. |

### `Worktree-Functions.Tests.ps1`

- Dot-sources `..\Functions\Worktree-Functions.ps1` directly (it does not
  import the module manifest).
- Each test creates a unique temporary directory containing a bare `origin.git`
  remote and a `checkout` repository, then removes it in `AfterEach`. Tests do
  not touch the real repository or any real remote.
- Uses Pester 3 syntax (`Should Be`, `Should Not BeNullOrEmpty`, `Should Match`).
  The `Assert-ReviewFailure` helper is used instead of `Should Throw`, because
  Pester 3's `Should Throw` does not recognize exceptions under PowerShell 7.

### `Package.Integration.ps1`

- Run it directly (`./Tests/Package.Integration.ps1`); do not pass it to
  `Invoke-Pester`.
- It refuses to run (throws) if `UVModule` is already installed or available
  on the machine, including under the user module folder
  (`Documents\PowerShell\Modules\UVModule`). Run it only on a machine with no
  existing `UVModule` installation.
- It registers a temporary PSResource repository, installs into the
  `CurrentUser` scope, and in its `finally` block removes the installed
  versions, unregisters the repository, and deletes its temporary folder.
- It uses backslash paths (for example `scripts\Build-ModulePackage.ps1`) and
  the `Documents\PowerShell\Modules` location, matching the Windows CI runner.

## Prerequisites

- PowerShell 7.0 or later (the module manifest requires the Core edition).
- Git (the worktree tests create real repositories).
- Pester 3.4.0, installed side by side or explicitly imported:
  `Import-Module Pester -RequiredVersion 3.4.0 -Force`.
- `Microsoft.PowerShell.PSResourceGet` 1.1.0 or later (needed by
  `Package.Integration.ps1` and the build script).

## Running the Tests

From the repository root:

```powershell
# Worktree tests (Pester 3.4.0)
Import-Module Pester -RequiredVersion 3.4.0 -Force
Invoke-Pester ./Tests/Worktree-Functions.Tests.ps1

# Package install/update integration test (no existing module installed)
./Tests/Package.Integration.ps1
```

CI also sets these Git environment variables before the Pester run so that
bare repositories created by the tests are accepted:

```powershell
$env:GIT_CONFIG_COUNT = '1'
$env:GIT_CONFIG_KEY_0 = 'safe.bareRepository'
$env:GIT_CONFIG_VALUE_0 = 'all'
```

## Continuous Integration

The `validate` job in `.github/workflows/module.yml` runs on `windows-latest`
and executes, in order:

1. `Test-ModuleManifest .\UVModule.psd1`
2. `Invoke-Pester .\Tests\Worktree-Functions.Tests.ps1 -PassThru` (fails the job
   if `FailedCount` is not zero)
3. `.\Tests\Package.Integration.ps1`

The `publish` job depends on `validate`, so failures here block releases.

## Conventions

- Test files use the `*.ps1` extension; Pester files end in `.Tests.ps1`.
- Pester test names follow `Subject_Condition_ExpectedBehavior`
  (for example `RemoveWorktree_UnpushedCommit_RefusesUntilPushed`).
- Keep tests on Pester 3.4.0 syntax; do not use Pester 4/5 constructs
  (`Should -Be`, `BeforeAll`, and so on).
- Isolate every test in a uniquely named temporary directory and clean it up.
  Never operate on the repository that contains the tests.
- Set `$ErrorActionPreference = 'Stop'` in standalone scripts and clean up in
  `finally`.
- Keep the name `UVModule` as written; do not expand `UV`.

## Boundaries

- Do not add production code here; module code lives in `../Functions/`.
- Do not change the build behavior in `Package.Integration.ps1` without
  checking `../scripts/Build-ModulePackage.ps1` and the workflow.
- When adding or renaming an exported function, update the `$expected` list in
  `Package.Integration.ps1` and add Pester coverage.
- No sub-areas exist under this folder.

## Validation

```powershell
Import-Module Pester -RequiredVersion 3.4.0 -Force
Invoke-Pester ./Tests/Worktree-Functions.Tests.ps1 -PassThru
Test-ModuleManifest ./UVModule.psd1
```

Run `./Tests/Package.Integration.ps1` as well when changing the manifest,
`UVModule.psm1`, `Functions/`, or `scripts/Build-ModulePackage.ps1`, and only
on a machine without an existing `UVModule` installation.
# Tests

Automated tests for the UVModule PowerShell module (PowerShell 7.0+, Pester 3.4.0, `git`).

## Contents

| File | Type | Purpose |
|---|---|---|
| `Worktree-Functions.Tests.ps1` | Pester unit/behavior tests | Dot-sources `..\Functions\Worktree-Functions.ps1` and tests the worktree functions (e.g. review worktrees) against temporary git repositories with a local bare remote. |
| `GitHub-Functions.Tests.ps1` | Pester unit tests | Tests GitHub remote parsing, repository inference, `gh api graphql` argument building and error handling, PR search paging and review-thread paging. `gh` is replaced by a fake command. |
| `PullRequestAttention-Functions.Tests.ps1` | Pester unit tests | Tests the unresolved-thread, approval and combined attention rules against fake GraphQL pull requests and review threads. |
| `Package.Integration.ps1` | Standalone integration script (not Pester) | Builds the module package with `scripts\Build-ModulePackage.ps1` into a temporary feed, registers it as a PSResource repository, installs and imports it, verifies the exported worktree commands, then builds a bumped version and verifies `Update-PSResource`. |

## Running

```powershell
# Pester tests (Pester 3.4.0)
Invoke-Pester .\Tests

# Package integration test
pwsh -File .\Tests\Package.Integration.ps1
```

The integration script throws if UVModule is already installed (or present in the user module folder), so run it in a clean environment. It modifies `PSModulePath` for its session and registers a temporary repository, which it uses for the run.

## Conventions

- Pester 3 syntax: `Should Not BeNullOrEmpty`, `Should Match` (no dashes). `Should Throw` is unreliable under PowerShell 7, so tests use helpers such as `Assert-ReviewFailure` that capture the exception message.
- Each test creates uniquely named temp directories (`[IO.Path]::GetTempPath()` plus a GUID) in `BeforeEach` and cleans them in `AfterEach`.
- Git repos are configured with local `user.name`, `user.email`, and `commit.gpgsign=false` so tests do not depend on global config.
- Test files are named `<Area>.Tests.ps1`; the integration script is `<Area>.Integration.ps1`.
- Use `$PSScriptRoot` for paths relative to the test files.

## Adding tests

1. Add a `*.Tests.ps1` file here and dot-source the function file under test from `..\Functions`.
2. Use temp directories and clean up afterward; never touch real repositories.
3. Keep Pester 3.4.0 assertion syntax.

## Related

- `..\Functions\` – module source under test
- `..\scripts\Build-ModulePackage.ps1` – package build used by the integration test
- `..\CONTRIBUTING.md` – contribution guidelines
