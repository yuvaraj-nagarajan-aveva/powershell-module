# Functions

> Module function implementations. `Worktree-Functions.ps1` defines the six Git worktree functions and `PullRequestAttention-Functions.ps1` the three pull request attention functions exported by `UVModule`; `GitHub-Functions.ps1` holds their private GitHub helpers.

## Agent Navigation

For repository-wide rules and task routing, start with
[`.github/AGENTS.md`](../.github/AGENTS.md).

For changes in this area:

- Read this README before modifying files here.
- Follow the local boundaries and conventions below.
- Run the validation commands listed in [CONTRIBUTING.md](../CONTRIBUTING.md#running-tests).

## Table of Contents

- [Purpose](#purpose)
- [Contents](#contents)
- [Overview](#overview)
- [Usage](#usage)
- [Examples](#examples)
- [Dependencies](#dependencies)
- [Architecture](#architecture)
- [Development Guidelines](#development-guidelines)
- [Common Patterns](#common-patterns)
- [Troubleshooting](#troubleshooting)
- [Related Documentation](#related-documentation)
- [Contributing](#contributing)
- [Changelog](#changelog)

## Purpose

This folder holds the PowerShell source that the module loads. [`UVModule.psm1`](../UVModule.psm1) dot-sources every `*.ps1` file found under `Functions/` (recursively), and [`UVModule.psd1`](../UVModule.psd1) controls which functions are exported through `FunctionsToExport`. There are no subdirectories.

## Contents

### File Structure

```mermaid
flowchart LR
    psm["⚙️ UVModule.psm1<br>Dot-sources Functions/**/*.ps1"]:::core
    root["📁 Functions/"]:::root
    ws["📄 Worktree-Functions.ps1<br>Six exported functions and script-scoped helpers"]:::file
    gh["📄 GitHub-Functions.ps1<br>Private GitHub helpers"]:::file
    pr["📄 PullRequestAttention-Functions.ps1<br>Attention rules and three exported functions"]:::file
    readme["📘 README.md<br>This file"]:::doc

    psm --> root
    root --> ws
    root --> gh
    root --> pr
    root --> readme

    classDef root fill:#e8f4f8,stroke:#5a9ab0,color:#000000
    classDef file fill:#fff8e8,stroke:#b8a050,color:#000000
    classDef core fill:#e8f8e8,stroke:#5a9a5a,color:#000000
    classDef doc  fill:#f8e8f8,stroke:#a060a0,color:#000000
```

### Key Files

| File | Purpose | Notes |
|------|---------|-------|
| `Worktree-Functions.ps1` | Git worktree management for feature, bug and review branches | About 425 lines |
| `GitHub-Functions.ps1` | Private GitHub helpers: remote parsing, `gh api graphql` calls, listing your open PRs and paging review threads | Not exported |
| `PullRequestAttention-Functions.ps1` | Pull request attention rules and the three `Get-*PullRequest*` commands | Uses the helpers in `GitHub-Functions.ps1` |

### Exported Functions

| Function | Purpose |
|---|---|
| `New-Worktree` | Creates a `feat-<id>[-<BranchName>]` worktree and publishes its branch to `origin` |
| `Remove-Worktree` | Removes the feature worktree and local branch; the remote branch is preserved |
| `New-BugWorktree` | Same as `New-Worktree`, using the `bug-<id>[-<BranchName>]` prefix |
| `Remove-BugWorktree` | Removes a bug worktree and local branch; the remote branch is preserved |
| `New-ReviewWorktree` | Creates a `review/<BranchName>` local branch and sibling worktree (folder `review-<BranchName>`) from an origin branch |
| `Remove-ReviewWorktree` | Removes a review worktree and local branch; never touches the remote |
| `Get-PullRequestWithUnresolvedThread` | Lists your open GitHub PRs with unresolved review threads |
| `Get-ApprovedPullRequestNotMerged` | Lists your open GitHub PRs that are approved but not merged |
| `Get-PullRequestNeedingAttention` | Combines both lists; each PR once with its reasons |

See [../docs/Worktree.md](../docs/Worktree.md) for worktree usage and [../docs/PullRequestAttention.md](../docs/PullRequestAttention.md) for the pull request rules and prerequisites.

## Overview

### What's Inside

- **Public functions** - Advanced functions with `[CmdletBinding(SupportsShouldProcess)]` (worktree functions), comment-based help, and `-WhatIf` support. Remove functions use `ConfirmImpact = 'High'` and a `-Force` switch. The `Get-*PullRequest*` commands only read data.
- **Helpers** - Script-block variables, private to the module and not listed in `FunctionsToExport`. Examples: `InvokeReviewGit` (wraps `git -C` and throws on non-zero exit), `GetWorktreeTarget`, `GetWorktreePlan`, `AssertWorktreeRemovalTarget`, `NewPublishedWorktree`, `RemoveLocalWorktree`, `InvokeGitHubGraphQL` (wraps `gh api graphql` and throws on CLI or GraphQL errors), `GetGitHubRepository`, `GetMyOpenPullRequests`, `GetPullRequestAttentionItems`.

### Organization Pattern

- One file per feature area, named `<Topic>-Functions.ps1`; the loader picks up any `*.ps1` added under this folder.
- Dependencies flow one way: public functions call the script-scoped helpers, and helpers call `git` through `$script:InvokeReviewGit` (or GitHub through `$script:InvokeGitHubGraphQL`), which throw on failure.

## Usage

### When to Add Files Here

- Adding a new public function or a group of related helpers.
- Splitting `Worktree-Functions.ps1` into focused files; the loader needs no change.

### When NOT to Add Files Here

- Tests belong in [`../Tests/`](../Tests/README.md).
- Build and packaging tooling belongs in [`../scripts/`](../scripts/README.md).
- Module manifest or loader changes belong in `UVModule.psd1` and `UVModule.psm1` at the repository root.

### Naming Conventions

- **Files**: PascalCase with hyphens, named `<Topic>-Functions.ps1` for the feature area (`Worktree-Functions.ps1`).
- **Public functions**: approved `Verb-Noun` form (`New`, `Remove`, `Get`), for example `New-Worktree`, `Remove-ReviewWorktree`.
- **Private helpers**: `$script:` script blocks with PascalCase names, invoked with `& $script:Name`.

## Examples

```powershell
New-BugWorktree -BugId 12345 -BranchName fix-login -WhatIf
Remove-Worktree -TaskId 12345
New-ReviewWorktree -BranchName '12345-feature'
```

These examples come from the comment-based help in `Worktree-Functions.ps1`. They run Git against the current repository and were not executed during documentation.

## Dependencies

- PowerShell 7.0 or later (Core edition only), per `UVModule.psd1`.
- Git on `PATH`, with an `origin` remote (worktree functions).
- GitHub CLI (`gh`) on `PATH`, signed in with `gh auth login` (pull request functions).
- No other module dependencies.

## Architecture

```mermaid
flowchart TD
    A["Public function<br>New-/Remove- Worktree, BugWorktree, ReviewWorktree"] --> B["Target helpers<br>GetWorkItemTarget / GetReviewTarget"]
    B --> C["GetWorktreeTarget<br>validates ref names, resolves paths"]
    A --> D["Assert helpers<br>creation, removal, pushed"]
    A --> E["Action helpers<br>NewPublishedWorktree, RemovePublishedWorktree, RemoveLocalWorktree"]
    C --> G["InvokeReviewGit"]
    D --> G
    E --> G
    G --> H[("git -C repository")]
    P["Get-*PullRequest* functions<br>PullRequestAttention-Functions.ps1"] --> Q["GitHub helpers<br>GitHub-Functions.ps1"]
    Q --> R["InvokeGitHubGraphQL"]
    R --> S[("gh api graphql")]
```

Worktrees are created as siblings of the repository folder (or inside a bare repository's root). Remove functions preserve the remote branch. `BaseBranch` defaults to `main`; `RepositoryPath` defaults to the current location.

## Development Guidelines

Repository-wide style, naming, and testing rules are in [CONTRIBUTING.md](../CONTRIBUTING.md#coding-standards). Rules specific to this folder:

1. Keep every public function that changes state `SupportsShouldProcess` (use `[CmdletBinding(SupportsShouldProcess)]` and call `$PSCmdlet.ShouldProcess`); destructive removal commands also use `ConfirmImpact = 'High'`. Support `-WhatIf` for anything that changes state.
2. Route Git calls through `$script:InvokeReviewGit` and GitHub calls through `$script:InvokeGitHubGraphQL` (read-only queries; tests replace it with a test double) so failures surface as errors.
3. Validate branch names with `git check-ref-format` before using them.
4. Never overwrite existing branches or folders, and never delete anything without the safety checks described in [Worktree functions](../docs/Worktree.md).
5. Start each public function with comment-based help (`.SYNOPSIS`, `.PARAMETER`, `.EXAMPLE`) inside the function body.
6. Use `[Validate*]` attributes on parameters.
7. Add each new public function to `FunctionsToExport` in `UVModule.psd1`; unlisted functions are not exported. A new `*.ps1` file here needs no loader change.
8. Add or update Pester tests under [`../Tests`](../Tests/README.md), for example `Tests/Worktree-Functions.Tests.ps1`.

## Common Patterns

- Safety checks run before any change; failures throw with "Nothing was changed" or "Nothing was removed".
- `-WhatIf` returns a plan object (`GetWorktreePlan`) instead of acting.
- Work item IDs (`WorkItemId`) are validated with `^[1-9][0-9]*$` and accept aliases such as `TaskId`, `UserStoryId` (feature), and `BugId` (bug).
- Removal refuses to proceed when there are uncommitted changes or unpushed commits unless `-Force` is given.

## Troubleshooting

| Symptom | Likely cause |
|---------|--------------|
| New function is not available after import | It is missing from `FunctionsToExport` in `UVModule.psd1` |
| "Local branch ... already exists" or "Path ... already exists" | Creation was refused to avoid overwriting; remove the old worktree first |
| "contains uncommitted changes" or "local-only commit(s)" | Commit and push, or use `-Force` to discard |

## Related Documentation

- [Repository README](../README.md)
- [CONTRIBUTING.md](../CONTRIBUTING.md)
- [Tests README](../Tests/README.md)
- [scripts README](../scripts/README.md) - build script that packages this folder
- [`../UVModule.psm1`](../UVModule.psm1) - module loader
- [`../UVModule.psd1`](../UVModule.psd1) - module manifest

## Contributing

Follow [CONTRIBUTING.md](../CONTRIBUTING.md). Match the surrounding code style and run the [validation commands](../CONTRIBUTING.md#running-tests) before pushing.

## Changelog

No changelog is maintained for this folder; module changes are recorded in the root [CHANGELOG.md](../CHANGELOG.md). Use `git log -- Functions/` for history.
