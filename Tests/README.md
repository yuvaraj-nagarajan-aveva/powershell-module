# Tests

Automated tests for the `UVModule` PowerShell module (PowerShell 7.0+, Pester 3.4.0, `git`).

## Agent Navigation

For repository-wide rules and task routing, start with
[`.github/AGENTS.md`](../.github/AGENTS.md).

For changes in this area:

- Read this README before modifying files here.
- Follow the local boundaries and conventions below.
- Run the validation commands in [Running the Tests](#running-the-tests).

## Table of Contents

- [Purpose](#purpose)
- [Contents](#contents)
- [Prerequisites](#prerequisites)
- [Running the Tests](#running-the-tests)
- [Continuous Integration](#continuous-integration)
- [Conventions](#conventions)
- [Adding tests](#adding-tests)
- [Boundaries](#boundaries)
- [Related](#related)

## Purpose

This folder holds the automated checks for the `UVModule` PowerShell module:

- Pester tests for the Git worktree functions and the GitHub pull request attention functions in `../Functions/`.
- A package install/update integration script that exercises the build output
  of `../scripts/Build-ModulePackage.ps1`.

## Contents

| File | Kind | What it covers |
|------|------|----------------|
| `Worktree-Functions.Tests.ps1` | Pester 3.4.0 tests | `New-Worktree`, `Remove-Worktree`, `New-BugWorktree`, `Remove-BugWorktree`, `New-ReviewWorktree`, `Remove-ReviewWorktree`: branch naming, `-WhatIf`, refusal paths (existing folder/branch, uncommitted or unpushed work, wrong branch, different repository, locked worktree), `-Force` behavior, bare and non-bare repositories. |
| `GitHub-Functions.Tests.ps1` | Pester unit tests | GitHub remote parsing, repository inference, `gh api graphql` argument building and error handling, PR search paging and review-thread paging. `gh` is replaced by a fake command. |
| `PullRequestAttention-Functions.Tests.ps1` | Pester unit tests | The unresolved-thread, approval and combined attention rules against fake GraphQL pull requests and review threads. |
| `Package.Integration.ps1` | Standalone script (not Pester) | Builds the package into a temporary local feed, registers it as a PSResource repository, installs and imports it, verifies the nine exported commands, then builds a patch-incremented version and verifies `Update-PSResource`. |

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
  `Invoke-Pester`. CI also runs it directly.
- It refuses to run (throws) if `UVModule` is already installed or available
  on the machine, including under the user module folder
  (`Documents\PowerShell\Modules\UVModule`). Run it only in a disposable
  environment with no existing `UVModule` installation.
- It registers a temporary PSResource repository (and modifies `PSModulePath`
  for its session), installs into the `CurrentUser` scope, and in its `finally`
  block removes the installed versions, unregisters the repository, and deletes
  its temporary folder.
- It uses backslash paths (for example `scripts\Build-ModulePackage.ps1`) and
  the `Documents\PowerShell\Modules` location, matching the Windows CI runner.

## Prerequisites

The common prerequisites (PowerShell 7.0 or later, Git, PSResourceGet 1.1.0 or later) are in the root [README](../README.md#prerequisites). For the tests you also need:

- Git (the worktree tests create real repositories).
- Pester 3.4.0, installed side by side or explicitly imported:
  `Import-Module Pester -RequiredVersion 3.4.0 -Force`.
- `Microsoft.PowerShell.PSResourceGet` 1.1.0 or later (needed by
  `Package.Integration.ps1` and the build script).

## Running the Tests

From the repository root:

```powershell
# Pester tests (Pester 3.4.0): all test files, or a single file
Import-Module Pester -RequiredVersion 3.4.0 -Force
Invoke-Pester ./Tests
Invoke-Pester ./Tests/Worktree-Functions.Tests.ps1 -PassThru

# Manifest check
Test-ModuleManifest ./UVModule.psd1

# Package install/update integration test (no existing module installed)
./Tests/Package.Integration.ps1
```

Run `./Tests/Package.Integration.ps1` when changing the manifest,
`UVModule.psm1`, `Functions/`, or `scripts/Build-ModulePackage.ps1`, and only
in a disposable environment without an existing `UVModule` installation.

CI also sets these Git environment variables before the Pester run so that
bare repositories created by the tests are accepted. If Git refuses to operate
on the temporary bare repositories locally, set the same variables:

```powershell
$env:GIT_CONFIG_COUNT = '1'
$env:GIT_CONFIG_KEY_0 = 'safe.bareRepository'
$env:GIT_CONFIG_VALUE_0 = 'all'
```

See [CONTRIBUTING.md](../CONTRIBUTING.md#testing-requirements) for the testing requirements and the verification status of these commands.

## Continuous Integration

The `validate` job in `.github/workflows/module.yml` runs on `windows-latest`
and executes, in order:

1. `Test-ModuleManifest .\UVModule.psd1`
2. `Invoke-Pester .\Tests -PassThru` (fails the job if `FailedCount` is not zero)
3. `.\Tests\Package.Integration.ps1`

The `publish` job depends on `validate`, so failures here block releases.

## Conventions

- Test files use the `*.ps1` extension; Pester files are named `<Area>.Tests.ps1` and the integration script `<Area>.Integration.ps1`.
- Pester test names follow `Subject_Condition_ExpectedBehavior`
  (for example `RemoveWorktree_UnpushedCommit_RefusesUntilPushed` or
  `NewBugWorktree_WhatIf_ReturnsPlanWithoutRemoteAccess`).
- Use Pester 3.4.0 syntax: `Describe`, `It`, `BeforeEach`/`AfterEach`, and
  `Should Be` / `Should Not BeNullOrEmpty` / `Should Match` (no dash). Do not
  use Pester 4/5 constructs (`Should -Be`, `BeforeAll`, and so on).
- `Should Throw` is unreliable under PowerShell 7, so tests use helpers such as
  `Assert-ReviewFailure` that capture the exception message.
- Isolate every test in a uniquely named temporary directory
  (`[IO.Path]::GetTempPath()` plus a GUID) created in `BeforeEach`, and clean it
  up in `AfterEach`, removing only the directory the test created. Include a
  bare repository standing in for `origin`. Never operate on the repository
  that contains the tests, and never contact a real remote.
- Never call GitHub from tests; replace `$script:InvokeGitHubGraphQL` or
  `$script:GitHubCliCommand` with a test double.
- Configure test Git repositories with local `user.name`, `user.email`, and
  `commit.gpgsign=false` so tests do not depend on global config.
- Use `$PSScriptRoot` for paths relative to the test files.
- Set `$ErrorActionPreference = 'Stop'` in standalone scripts and clean up in
  `finally`.
- Keep the name `UVModule` as written; do not expand `UV`.

## Adding tests

1. Add a `*.Tests.ps1` file here and dot-source the function file under test from `..\Functions`.
2. Use temp directories and clean up afterward; never touch real repositories.
3. Keep Pester 3.4.0 assertion syntax.
4. Add or update tests for every behavior change, including the `-WhatIf` and refusal/safety paths.

## Boundaries

- Do not add production code here; module code lives in `../Functions/`.
- Do not change the build behavior in `Package.Integration.ps1` without
  checking `../scripts/Build-ModulePackage.ps1` and the workflow.
- When adding or renaming an exported function, update the `$expected` list in
  `Package.Integration.ps1` and add Pester coverage.
- No sub-areas exist under this folder.

## Related

- [`../Functions/`](../Functions/README.md) - module source under test
- [`../scripts/Build-ModulePackage.ps1`](../scripts/Build-ModulePackage.ps1) - package build used by the integration test
- [`../CONTRIBUTING.md`](../CONTRIBUTING.md) - contribution guidelines
