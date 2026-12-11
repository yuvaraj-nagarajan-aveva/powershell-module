# UVModule

## Overview

> UVModule is a PowerShell module that adds Git worktree commands for task, user story, bug, and pull request review branches.

The module (`Author` in `UVModule.psd1`: Yuvaraj Nagarajan) is described in its manifest as
"Personal PowerShell utilities, including Git worktree commands." It is for developers who
keep each piece of work in its own sibling worktree folder instead of switching branches in one
checkout. The six exported commands create and remove worktrees with consistent branch and
folder names, publish feature and bug branches to `origin`, and support `-WhatIf` previews.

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
- [Architecture](#architecture)
  - [High-Level Overview](#high-level-overview)
  - [Components](#components)
  - [Technology Stack](#technology-stack)
- [Development](#development)
  - [Running Tests](#running-tests)
  - [Building](#building)
  - [Build and release](#build-and-release)
- [Troubleshooting](#troubleshooting)

## Features

- **Task and user story worktrees** - `New-Worktree` / `Remove-Worktree` use `feat-<id>[-<suffix>]` branches and folders.
- **Bug worktrees** - `New-BugWorktree` / `Remove-BugWorktree` use `bug-<id>[-<suffix>]` branches and folders.
- **Review worktrees** - `New-ReviewWorktree` / `Remove-ReviewWorktree` check out a PR source branch as `review/<branch>`.
- **Safe removal** - removal refuses uncommitted changes and unpushed commits unless `-Force` is supplied.
- **Previews** - all six commands support `-WhatIf` and return a plan without changing anything.
- **Packaged release** - published to a GitHub Packages NuGet feed and installed with PSResourceGet.

## Getting Started

### Prerequisites

**Required:**
- [PowerShell](https://learn.microsoft.com/powershell/scripting/install/installing-powershell) 7.0 or later (minimum `PowerShellVersion` in `UVModule.psd1`; Core edition only)
- [Git](https://git-scm.com/downloads)
- `Microsoft.PowerShell.PSResourceGet` 1.1.0 or later for installing from the feed and building the package. PowerShell 7.4 and later include PSResourceGet; see [PSResourceGet installation](https://learn.microsoft.com/powershell/gallery/powershellget/install-powershellget).

**Optional:**
- Pester 3.4.0 - to run the worktree tests (the version used by CI)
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

**Expected Result:** `Get-Command` lists the six exported commands (`New-Worktree`, `Remove-Worktree`,
`New-BugWorktree`, `Remove-BugWorktree`, `New-ReviewWorktree`, `Remove-ReviewWorktree`). Run the
`New-Worktree` preview from inside a Git repository with an `origin` remote.

## Usage

The worktree functions in `Functions\Worktree-Functions.ps1` are loaded by the module.

### Task and user story worktrees

Supply a positive numeric task or user story ID:

```powershell
New-Worktree -TaskId 12345
New-Worktree -UserStoryId 67890 -BaseBranch develop
Remove-Worktree -TaskId 12345
Remove-Worktree -UserStoryId 67890
```

`-WorkItemId` (or the first positional argument) accepts either kind of ID.
Creation fetches `origin/main` by default. `-BranchName` adds an optional
suffix to the local and remote branch names and the worktree folder:

```powershell
New-Worktree -TaskId 12345 -BranchName add-search
Remove-Worktree -TaskId 12345 -BranchName add-search
```

This creates local branch and sibling folder `feat-12345-add-search`, publishes
`origin/feat-12345-add-search`, and sets it as the upstream. `-BranchName` is
optional; without it the local and remote branch names are `feat-12345`.
Branch suffixes must form valid Git branch names. Supply the same suffix when
removing the worktree.

Use `-BaseBranch` to start from another origin branch. Existing local branches,
remote branches, and folders are never overwritten. If publishing fails, the
new local branch and worktree are preserved and the error explains the partial
result.

Both functions default to the current repository. Use the same `-RepositoryPath`
for creation and removal. For bare repositories the worktree folder is created
inside the repository directory instead of beside it.

Removal prompts for confirmation and deletes only the worktree and local branch;
the remote branch is preserved. It refuses uncommitted changes and fetches the
remote feature branch to check for unpushed commits before deleting anything.
Push work you want to keep before removal. If the remote branch was deleted or
cannot be fetched, normal cleanup stops. `-Force` skips this check and explicitly
discards uncommitted files and unpushed commits, but does not bypass Git locks
or repository/branch identity checks. Both commands support `-WhatIf`.

### Bug worktrees

Bug worktrees use `bug-` instead of `feat-` and have the same suffix, base
branch, cleanup, and preview options:

```powershell
New-BugWorktree -BugId 54321 -BranchName fix-login
Remove-BugWorktree -BugId 54321 -BranchName fix-login
```

The local branch and sibling folder are `bug-54321-fix-login`; the remote
branch is `origin/bug-54321-fix-login`. `-BugId` is an alias for
`-WorkItemId`.

### Preview changes

All six worktree commands support `-WhatIf`. Creation and removal return a
plan containing the repository path, local branch, remote branch, source branch
when creating, worktree folder, and remote action:

```powershell
New-Worktree -TaskId 12345 -BranchName add-search -WhatIf | Format-List
Remove-Worktree -TaskId 12345 -BranchName add-search -WhatIf | Format-List
New-BugWorktree -BugId 54321 -BranchName fix-login -WhatIf | Format-List
New-ReviewWorktree -BranchName feature/test -WhatIf | Format-List
```

Previews do not contact the remote, fetch, publish, modify Git configuration,
or create or delete branches and folders. Removal previews do not require the
worktree to exist. Remote availability and removal safety checks still apply
when executing the command without `-WhatIf`.

### Review worktrees

Supply the PR source branch name without `origin/` or `refs/heads/` prefixes:

```powershell
New-ReviewWorktree -BranchName '12345-feature'
Remove-ReviewWorktree -BranchName '12345-feature'
```

Creation fetches the exact branch from `origin`, creates local branch
`review/12345-feature` tracking `origin/12345-feature`, and checks it out in
`review-12345-feature` beside the repository directory. Slashes and characters
invalid in Windows folder names are replaced with hyphens in the folder name.
Existing branches or folders are never overwritten. Creation returns the
repository path, local branch name, and worktree path.

Both functions default to the current repository. Use `-RepositoryPath` to
target another checkout; use the same checkout when creating and removing a
review worktree. Two branch names that map to the same folder cannot have
review worktrees at the same time.

Removal prompts for confirmation and deletes only the review worktree and its
local branch, not the PR branch on `origin`. It refuses uncommitted changes
(including untracked files) and commits not present in the locally fetched
`origin/<branch>` reference. A PR does not need to be merged into its target
branch for cleanup. Commit and push changes you want to keep, then fetch the
updated PR branch before retrying cleanup:

```powershell
git fetch origin
Remove-ReviewWorktree -BranchName '12345-feature'
```

To explicitly discard uncommitted files and local-only commits instead:

```powershell
Remove-ReviewWorktree -BranchName '12345-feature' -Force
```

Both functions support `-WhatIf`. Git errors are surfaced without continuing
to subsequent cleanup steps. Locked worktrees and worktrees containing
submodules remain subject to Git's removal safeguards.

## Architecture

### High-Level Overview

`UVModule.psd1` is the manifest and lists the exported commands. Its root module, `UVModule.psm1`,
dot-sources every `*.ps1` file under `Functions/`. The worktree functions call `git` and act on
the repository and its `origin` remote.

```mermaid
graph TD
    classDef default fill:#f8f8f8,stroke:#999999,color:#000000
    classDef storage fill:#fff8e8,stroke:#b8a050,color:#000000

    A["UVModule.psd1<br>manifest"] -->|RootModule| B["UVModule.psm1<br>loader"]
    B -->|dot-sources *.ps1| C["Functions/Worktree-Functions.ps1<br>six exported commands"]
    A -->|FunctionsToExport| D["PowerShell session"]
    C -->|git -C| E[("Local repository<br>and worktrees")]
    C -->|fetch and publish| F[("origin remote")]

    class E,F storage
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
| Build script | `scripts/Build-ModulePackage.ps1` | Stages the manifest, loader, and `Functions/`, validates the manifest, and creates the `.nupkg` |
| Tests | `Tests/` | `Worktree-Functions.Tests.ps1` (Pester) and `Package.Integration.ps1` (package install/update) |
| CI/release | `.github/workflows/module.yml` | Validates on push and pull request; publishes on `v*` tags |

### Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Language | PowerShell 7.0+ (Core) | Module implementation |
| Source control | Git | Worktree, branch, fetch, and push operations |
| Packaging | PSResourceGet (`Compress-PSResource`) 1.1.0+ | Builds the `.nupkg` |
| Distribution | GitHub Packages NuGet feed | Hosts published versions |
| Testing | Pester 3.4.0 | Worktree tests |
| CI | GitHub Actions (`windows-latest`) | Validate and publish |

## Development

For task-specific repository navigation, see [`.github/AGENTS.md`](.github/AGENTS.md).
For contribution process and expectations, see [CONTRIBUTING.md](CONTRIBUTING.md).
For the change history of each version, see [CHANGELOG.md](CHANGELOG.md).

### Running Tests

Run the worktree tests with Pester (they use temporary local Git repositories and do
not access the real remote). CI installs Pester 3.4.0 and runs them on `windows-latest`:

```powershell
Test-ModuleManifest .\UVModule.psd1
Invoke-Pester .\Tests\Worktree-Functions.Tests.ps1
```

> **Note**: `Test-ModuleManifest` was verified on Linux with PowerShell 7.7. The `Invoke-Pester`
> command has not been verified in the current environment because Pester 3.4.0 failed to
> load there; CI runs it on Windows.

`Tests\Package.Integration.ps1` is run directly by CI, not through Pester. It is intended for a
disposable environment with no existing `UVModule` installation, because it temporarily installs
and removes test versions for the current user.

### Building

To build without publishing, run the following from the repository root with
PSResourceGet 1.1.0 or later installed:

```powershell
New-Item -ItemType Directory -Path .\package -Force | Out-Null
.\scripts\Build-ModulePackage.ps1 -DestinationPath .\package
```

This produces `package\UVModule.<version>.nupkg`.

### Build and release

1. Update `ModuleVersion` in `UVModule.psd1`, commit the change, and push it.
   Each release needs a new version; published versions are immutable.
   In the same commit, move the `Unreleased` entries in [CHANGELOG.md](CHANGELOG.md) into a section for the new version.
2. Create and push a matching tag, for example:

   ```powershell
   git tag v0.1.0
   git push origin v0.1.0
   ```

3. The GitHub Actions workflow runs the tests, checks that the tag matches the
   manifest, builds the package, and publishes it using `GITHUB_TOKEN` with
   package write permission. Check the workflow result and package visibility
   before installing. Repository or organization policies may need to permit
   Actions to publish packages. For an existing package, grant the workflow
   repository package access if needed.

After the first release, check the package's visibility in GitHub Package
settings. If it is private, change it to public there. GitHub warns that once a
package is public, it cannot be made private again. Public GitHub Packages still
require authentication to install; this is not a PowerShell Gallery release.

If publication fails before the version exists, rerun the workflow after
correcting the cause. If the package version was already published, verify it
before deciding whether to publish a new version. To roll back, install a
known-good version explicitly with `Install-PSResource -Version <version>`.

## Troubleshooting

- **`Import-Module` cannot find the installed module** - check that the current-user module
  directory is in `$env:PSModulePath` (see [Installation](#installation)).
- **Package install is rejected** - GitHub Packages requires authentication even for public
  packages; use a token with `read:packages`.
- **`Register-PSRepository` / `Install-Module` fail against the feed** - these are PowerShellGet v2
  commands; use the PSResourceGet commands shown above.
- **Worktree removal refuses to continue** - commit and push or fetch the branch, or use `-Force`
  to discard uncommitted files and unpushed commits.