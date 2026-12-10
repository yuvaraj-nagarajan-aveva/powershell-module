# Functions

> Module function implementations. `Worktree-Functions.ps1` defines the six Git worktree functions exported by `UVModule`.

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
- [Overview](#overview)
- [Usage](#usage)
- [Examples](#examples)
- [Dependencies](#dependencies)
- [Architecture](#architecture)
- [Development Guidelines](#development-guidelines)
- [Common Patterns](#common-patterns)
- [Troubleshooting](#troubleshooting)
- [Related Documentation](#related-documentation)
- [Quick Reference](#quick-reference)
- [Contributing](#contributing)
- [Changelog](#changelog)

## Purpose

This folder holds the PowerShell source that the module loads. [`UVModule.psm1`](../UVModule.psm1) dot-sources every `*.ps1` file found under `Functions/` (recursively), and [`UVModule.psd1`](../UVModule.psd1) controls which functions are exported through `FunctionsToExport`.

## Contents

### File Structure

```mermaid
flowchart LR
    psm["⚙️ UVModule.psm1<br>Dot-sources Functions/**/*.ps1"]:::core
    root["📁 Functions/"]:::root
    ws["📄 Worktree-Functions.ps1<br>Six exported functions and script-scoped helpers"]:::file
    readme["📘 README.md<br>This file"]:::doc

    psm --> root
    root --> ws
    root --> readme

    classDef root fill:#e8f4f8,stroke:#5a9ab0,color:#000000
    classDef file fill:#fff8e8,stroke:#b8a050,color:#000000
    classDef core fill:#e8f8e8,stroke:#5a9a5a,color:#000000
    classDef doc  fill:#f8e8f8,stroke:#a060a0,color:#000000
```

### Key Files

| File | Purpose | Notes |
|------|---------|-------|
| `Worktree-Functions.ps1` | Git worktree create/remove functions | About 425 lines; the only source file here |

Exported functions (all in `Worktree-Functions.ps1`):

| Function | Branch / folder created or removed |
|----------|------------------------------------|
| `New-Worktree`, `Remove-Worktree` | `feat-<id>[-<BranchName>]` |
| `New-BugWorktree`, `Remove-BugWorktree` | `bug-<id>[-<BranchName>]` |
| `New-ReviewWorktree`, `Remove-ReviewWorktree` | `review/<BranchName>` in folder `review-<BranchName>` |

## Overview

### What's Inside

- **Public functions** - Advanced functions with `[CmdletBinding(SupportsShouldProcess)]`, comment-based help, and `-WhatIf` support. Remove functions use `ConfirmImpact = 'High'` and a `-Force` switch.
- **Helpers** - Script-block variables such as `$script:InvokeReviewGit`, `$script:GetWorktreeTarget`, and `$script:RemoveLocalWorktree`. They are private to the module and are not listed in `FunctionsToExport`.

### Organization Pattern

- All current logic lives in one file; the loader picks up any `*.ps1` added under this folder.
- Dependencies flow one way: public functions call the script-scoped helpers, and helpers call `git` through `$script:InvokeReviewGit`, which throws on a non-zero exit code.

## Usage

### When to Add Files Here

- Adding a new public function or a group of related helpers.
- Splitting `Worktree-Functions.ps1` into focused files; the loader needs no change.

### When NOT to Add Files Here

- Tests belong in [`../Tests/`](../Tests/README.md).
- Build and packaging tooling belongs in [`../scripts/`](../scripts/README.md).
- Module manifest or loader changes belong in `UVModule.psd1` and `UVModule.psm1` at the repository root.

### Naming Conventions

- **Files**: PascalCase with hyphens, named for the feature area (`Worktree-Functions.ps1`).
- **Public functions**: approved `Verb-Noun` form (`New-Worktree`, `Remove-ReviewWorktree`).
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
- Git on `PATH`, with an `origin` remote.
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
```

Worktrees are created as siblings of the repository folder (or inside a bare repository's root). Remove functions preserve the remote branch.

## Development Guidelines

1. Keep every public function `SupportsShouldProcess` and route Git calls through `$script:InvokeReviewGit`.
2. Validate branch names with `git check-ref-format` before using them.
3. Add each new public function to `FunctionsToExport` in `UVModule.psd1`; unlisted functions are not exported.
4. Add or update Pester tests in `Tests/Worktree-Functions.Tests.ps1`.
5. Add comment-based help (`.SYNOPSIS`, `.PARAMETER`, `.EXAMPLE`) to every public function.

## Common Patterns

- Safety checks run before any change; failures throw with "Nothing was changed" or "Nothing was removed".
- `-WhatIf` returns a plan object (`GetWorktreePlan`) instead of acting.
- Work item IDs are validated with `^[1-9][0-9]*$` and accept aliases such as `TaskId`, `UserStoryId`, and `BugId`.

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

## Quick Reference

```powershell
Test-ModuleManifest ./UVModule.psd1
Invoke-Pester ./Tests/Worktree-Functions.Tests.ps1
```

`Test-ModuleManifest` was verified on Linux with PowerShell 7. `Invoke-Pester` requires Pester 3.4.0, which was not installed in the authoring environment.

> **Note**: The `Invoke-Pester` command has not been verified in the current environment.

## Contributing

Follow [CONTRIBUTING.md](../CONTRIBUTING.md). Match the surrounding code style and run the validation commands above before pushing.

## Changelog

No changelog is maintained for this folder. Use `git log -- Functions/` for history.
