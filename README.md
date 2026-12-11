# UVModule

## Overview

> UVModule is a PowerShell module that adds Git worktree commands for task, user story, bug, and pull request review branches, and read-only commands that list your GitHub pull requests that need attention.

The module (`Author` in `UVModule.psd1`: Yuvaraj Nagarajan) is described in its manifest as
"Personal PowerShell utilities, including Git worktree commands and GitHub pull request attention commands."
It is for developers who keep each piece of work in its own sibling worktree folder instead of
switching branches in one checkout. The six worktree commands create and remove worktrees with
consistent branch and folder names, publish feature and bug branches to `origin`, and support
`-WhatIf` previews. The three pull request attention commands only read data from GitHub.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Quick Start](#quick-start)
- [Usage](#usage)
  - [Task and user story worktrees](#task-and-user-story-worktrees)
  - [Bug worktrees](#bug-worktrees)
  - [Preview changes](#preview-changes)
  - [Review worktrees](#review-worktrees)
  - [Pull request attention](#pull-request-attention)
- [Architecture](#architecture)
  - [High-Level Overview](#high-level-overview)
  - [Components](#components)
  - [Technology Stack](#technology-stack)
- [Development](#development)
  - [Running Tests](#running-tests)
  - [Building](#building)
  - [Build and release](#build-and-release)
  - [Documentation](#documentation)
- [Troubleshooting](#troubleshooting)

## Features

- **Task and user story worktrees** - `New-Worktree` / `Remove-Worktree` use `feat-<id>[-<suffix>]` branches and folders.
- **Bug worktrees** - `New-BugWorktree` / `Remove-BugWorktree` use `bug-<id>[-<suffix>]` branches and folders.
- **Review worktrees** - `New-ReviewWorktree` / `Remove-ReviewWorktree` check out a PR source branch as `review/<branch>`.
- **Pull request attention** - `Get-PullRequestWithUnresolvedThread`, `Get-ApprovedPullRequestNotMerged` and `Get-PullRequestNeedingAttention` list your open GitHub PRs with unresolved review threads, approvals awaiting merge, or both.
- **Safe removal** - removal refuses uncommitted changes and unpushed commits unless `-Force` is supplied.
- **Previews** - all six worktree commands support `-WhatIf` and return a plan without changing anything.
- **Packaged release** - published to a GitHub Packages NuGet feed and installed with PSResourceGet.

## Getting Started

### Prerequisites

**Required:**
- [PowerShell](https://learn.microsoft.com/powershell/scripting/install/installing-powershell) 7.0 or later (minimum `PowerShellVersion` in `UVModule.psd1`; Core edition only)
- [Git](https://git-scm.com/downloads)
- `Microsoft.PowerShell.PSResourceGet` 1.1.0 or later for installing from the feed and building the package. PowerShell 7.4 and later include PSResourceGet; see [PSResourceGet installation](https://learn.microsoft.com/powershell/gallery/powershellget/install-powershellget).

**Optional:**
- [GitHub CLI](https://cli.github.com) on `PATH`, signed in with `gh auth login` - for the pull request attention commands
- Pester 3.4.0 - to run the tests (the version used by CI)
- A GitHub personal access token (classic) with `read:packages` - to install from GitHub Packages

### Installation

#### Option 1: Install from GitHub Packages

The module is published to the GitHub Packages NuGet feed. It requires
PowerShell 7 and Git. PowerShell 7.4 and later include PSResourceGet; earlier
PowerShell 7 versions need `Microsoft.PowerShell.PSResourceGet` installed.

Even for public NuGet packages, GitHub requires authentication. Create a GitHub
personal access token (classic) with `read:packages`. Register the account-scoped
feed once per user:

```powershell
Register-PSResourceRepository -Name UVGitHub `
    -Uri 'https://nuget.pkg.github.com/yuvaraj-nagarajan-aveva/index.json'
```

After the first package version has been published, enter your GitHub username
and token when prompted and install the module:

```powershell
$credential = Get-Credential
Install-PSResource -Name UVModule -Repository UVGitHub -Scope CurrentUser -Credential $credential
Import-Module UVModule
```

If `Import-Module` cannot find the installed module, check that the current-user
module directory is in `$env:PSModulePath`. On Windows, the following adds it to
the current session; add the same lines to your PowerShell profile if needed:

```powershell
$userModules = Join-Path ([Environment]::GetFolderPath('MyDocuments')) 'PowerShell\Modules'
if ($env:PSModulePath -split [IO.Path]::PathSeparator -notcontains $userModules) {
    $env:PSModulePath = $userModules + [IO.Path]::PathSeparator + $env:PSModulePath
}
```

Remove any old profile import that points directly to this checkout if you
want sessions to load the installed version instead.

Update it using the same credentials, then start a new PowerShell session to
load the new version:

```powershell
Update-PSResource -Name UVModule -Repository UVGitHub -Scope CurrentUser -Credential $credential
```

The repository registration does not save credentials. For repeated use, use a
secure credential vault or run `Get-Credential` again. The package must be
visible to your GitHub account. If the repository is untrusted, PowerShell
prompts for confirmation. `Register-PSRepository` and `Install-Module` are
PowerShellGet v2 commands; use the PSResourceGet commands above for this
GitHub Packages feed.

For publishing instructions, see [Build and release](./docs/BuildRelease.md).

#### Option 2: Import from a checkout

Import the module in the current PowerShell session with the path to `UVModule.psm1`:

```powershell
Import-Module 'C:\path\to\powershell-module\UVModule.psm1'
```

To load the module automatically whenever PowerShell starts, add the import to
your current-user, all-hosts profile. This profile is used by PowerShell
terminals across hosts, including the VS Code integrated terminal.

Create the profile file if it does not exist, then open it for editing:

```powershell
$profilePath = $PROFILE.CurrentUserAllHosts
New-Item -ItemType Directory -Path (Split-Path -Parent $profilePath) -Force | Out-Null
if (-not (Test-Path -LiteralPath $profilePath)) {
	New-Item -ItemType File -Path $profilePath | Out-Null
}
notepad $profilePath
```

Add this line to the profile, replacing the path with the location of this
repository:

```powershell
Import-Module 'C:\path\to\powershell-module\UVModule.psm1'
```

Save the profile and open a new PowerShell terminal. Verify that the module
functions are available with `Get-Command *-ReviewWorktree`. The profile
only runs in PowerShell terminals, not in Command Prompt or other shells.

### Quick Start

From a clone of this repository, import the module and preview a worktree without changing anything:

```powershell
git clone https://github.com/yuvaraj-nagarajan-aveva/powershell-module.git
Import-Module ./powershell-module/UVModule.psd1
Get-Command -Module UVModule
New-Worktree -TaskId 12345 -WhatIf | Format-List
```

**Expected Result:** `Get-Command` lists the nine exported commands: the six worktree commands
(`New-Worktree`, `Remove-Worktree`, `New-BugWorktree`, `Remove-BugWorktree`, `New-ReviewWorktree`,
`Remove-ReviewWorktree`) and the three pull request attention commands
(`Get-PullRequestWithUnresolvedThread`, `Get-ApprovedPullRequestNotMerged`,
`Get-PullRequestNeedingAttention`). Run the `New-Worktree` preview from inside a Git repository
with an `origin` remote.

## Usage

The worktree functions in `Functions\Worktree-Functions.ps1` and the pull request attention
functions in `Functions\PullRequestAttention-Functions.ps1` are loaded by the module. The examples
below are short; see [Worktree functions](./docs/Worktree.md) and
[Pull request attention](./docs/PullRequestAttention.md) for all options and rules.

### Task and user story worktrees

Supply a positive numeric task or user story ID. `-BranchName` adds an optional suffix to the local
and remote branch names and the worktree folder:

```powershell
New-Worktree -TaskId 12345
New-Worktree -UserStoryId 67890 -BaseBranch develop
New-Worktree -TaskId 12345 -BranchName add-search
Remove-Worktree -TaskId 12345 -BranchName add-search
```

See [Task and user story worktrees](./docs/Worktree.md#task-and-user-story-worktrees).

### Bug worktrees

```powershell
New-BugWorktree -BugId 54321 -BranchName fix-login
Remove-BugWorktree -BugId 54321 -BranchName fix-login
```

See [Bug worktrees](./docs/Worktree.md#bug-worktrees).

### Preview changes

```powershell
New-Worktree -TaskId 12345 -WhatIf | Format-List
```

See [Preview changes](./docs/Worktree.md#preview-changes).

### Review worktrees

Supply the PR source branch name without `origin/` or `refs/heads/` prefixes:

```powershell
New-ReviewWorktree -BranchName '12345-feature'
Remove-ReviewWorktree -BranchName '12345-feature'
```

See [Review worktrees](./docs/Worktree.md#review-worktrees) for removal safety checks and `-Force`.

### Pull request attention

```powershell
Get-PullRequestNeedingAttention | Format-Table Number, Title, Reasons, Url
```

See [Pull request attention](./docs/PullRequestAttention.md) for options and rules.

## Architecture

### High-Level Overview

`UVModule.psd1` is the manifest and lists the exported commands. Its root module, `UVModule.psm1`,
dot-sources every `*.ps1` file under `Functions/`. The worktree functions call `git` and act on
the repository and its `origin` remote. The pull request attention functions call the GitHub
GraphQL API through `gh api graphql`.

```mermaid
graph TD
    classDef default fill:#f8f8f8,stroke:#999999,color:#000000
    classDef storage fill:#fff8e8,stroke:#b8a050,color:#000000

    A["UVModule.psd1<br>manifest"] -->|RootModule| B["UVModule.psm1<br>loader"]
    B -->|dot-sources *.ps1| C["Functions/Worktree-Functions.ps1<br>six worktree commands"]
    B -->|dot-sources *.ps1| G["Functions/PullRequestAttention-Functions.ps1<br>three pull request commands"]
    G --> H["Functions/GitHub-Functions.ps1<br>GitHub helpers"]
    A -->|FunctionsToExport| D["PowerShell session"]
    C -->|git -C| E[("Local repository<br>and worktrees")]
    C -->|fetch and publish| F[("origin remote")]
    H -->|gh api graphql| I[("GitHub")]

    class E,F,I storage
```

The module is packaged and released separately from loading:

```mermaid
graph LR
    classDef default fill:#f8f8f8,stroke:#999999,color:#000000
    classDef storage fill:#fff8e8,stroke:#b8a050,color:#000000

    A["Tag v*"] --> B["Validate job<br>manifest, Pester, package test"]
    B --> C["Build-ModulePackage.ps1<br>Compress-PSResource"]
    C --> D[("GitHub Packages<br>NuGet feed")]
    D -->|Install-PSResource| E["User session"]

    class D storage
```

For task-specific repository navigation, see [`.github/AGENTS.md`](.github/AGENTS.md).

### Components

| Component | Location | Purpose |
|-----------|----------|---------|
| Manifest | `UVModule.psd1` | Module version (`ModuleVersion`), PowerShell 7.0 / Core requirement, exported function list |
| Loader | `UVModule.psm1` | Entry point; dot-sources `Functions/**/*.ps1` |
| Worktree functions | `Functions/Worktree-Functions.ps1` | `New-`/`Remove-` `Worktree`, `BugWorktree`, `ReviewWorktree` |
| GitHub helpers | `Functions/GitHub-Functions.ps1` | Private helpers: remote parsing, `gh api graphql` calls, listing your open PRs and paging review threads |
| Pull request attention functions | `Functions/PullRequestAttention-Functions.ps1` | Attention rules and the three `Get-*PullRequest*` commands |
| Build script | `scripts/Build-ModulePackage.ps1` | Stages the manifest, loader, and `Functions/`, validates the manifest, and creates the `.nupkg` |
| Tests | `Tests/` | Pester tests (`Worktree-Functions.Tests.ps1`, `GitHub-Functions.Tests.ps1`, `PullRequestAttention-Functions.Tests.ps1`) and `Package.Integration.ps1` (package install/update) |
| Documentation | `docs/` | Installation, worktree, pull request attention, and build/release guides |
| Change history | `CHANGELOG.md` | Unreleased and per-version Added, Removed and Modified entries |
| CI/release | `.github/workflows/module.yml` | Validates on push and pull request; publishes on `v*` tags |

### Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Language | PowerShell 7.0+ (Core) | Module implementation |
| Source control | Git | Worktree, branch, fetch, and push operations |
| GitHub access | GitHub CLI (`gh api graphql`) | Read-only pull request queries |
| Packaging | PSResourceGet (`Compress-PSResource`) 1.1.0+ | Builds the `.nupkg` |
| Distribution | GitHub Packages NuGet feed | Hosts published versions |
| Testing | Pester 3.4.0 | Worktree and pull request attention tests |
| CI | GitHub Actions (`windows-latest`) | Validate and publish |

## Development

For task-specific repository navigation, see [`.github/AGENTS.md`](.github/AGENTS.md).
For contribution process and expectations, see [CONTRIBUTING.md](CONTRIBUTING.md).
For the change history of each version, see [CHANGELOG.md](CHANGELOG.md).

### Running Tests

How to run the tests, the Git settings CI uses, and the package integration test caveats are in
[Tests/README.md](Tests/README.md#running-the-tests). The commands to run before submitting a change
are in [CONTRIBUTING.md](CONTRIBUTING.md#running-tests).

### Building

To build the package without publishing, see [scripts/README.md](scripts/README.md#examples).

### Build and release

Releases are tag-driven: update `ModuleVersion` in `UVModule.psd1`, then push a matching `v<version>`
tag, and the GitHub Actions workflow tests, builds, and publishes the package. See
[Build and release](./docs/BuildRelease.md) for the full process, package visibility, and rollback.

### Documentation

- [Installation](./docs/Installation.md) (pointer to [Installation](#installation) above)
- [Worktree functions](./docs/Worktree.md)
- [Pull request attention](./docs/PullRequestAttention.md)
- [Build and release](./docs/BuildRelease.md)
- [docs/README.md](./docs/README.md) - index of the guides

## Troubleshooting

- **`Import-Module` cannot find the installed module** - check that the current-user module
  directory is in `$env:PSModulePath` (see [Installation](#installation)).
- **Package install is rejected** - GitHub Packages requires authentication even for public
  packages; use a token with `read:packages`.
- **`Register-PSRepository` / `Install-Module` fail against the feed** - these are PowerShellGet v2
  commands; use the PSResourceGet commands shown above.
- **Worktree removal refuses to continue** - commit and push or fetch the branch, or use `-Force`
  to discard uncommitted files and unpushed commits.
- **Pull request commands stop with a message** - a missing `gh`, failed sign-in, unknown repository
  or GraphQL error stops the command; see [Pull request attention](./docs/PullRequestAttention.md).
