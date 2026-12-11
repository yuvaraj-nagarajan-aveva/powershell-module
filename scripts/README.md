# scripts

> Build tooling for the module. Currently contains `Build-ModulePackage.ps1`, which stages the module and creates the `UVModule.<version>.nupkg` package.

## Agent Navigation

For repository-wide rules and task routing, start with
[`.github/AGENTS.md`](../.github/AGENTS.md).

For changes in this area:

- Read this README before modifying files here.
- Follow the local boundaries and conventions below.
- Run the validation commands listed in [Quick Reference](#quick-reference).

## Table of Contents

- [Purpose](#purpose)
- [Contents](#contents)
- [Overview](#overview)
- [Usage](#usage)
- [Examples](#examples)
- [Dependencies](#dependencies)
- [Architecture](#architecture)
- [Conventions](#conventions)
- [Troubleshooting](#troubleshooting)
- [Related Documentation](#related-documentation)
- [Quick Reference](#quick-reference)

## Purpose

This folder holds scripts that build and package the module for distribution.

- Stores PowerShell build tooling, not module runtime code (that lives in [`../Functions`](../Functions) and the root `UVModule.psm1`).
- Produces the `.nupkg` consumed by the release workflow and by the package integration test.

## Contents

### File Structure

```mermaid
flowchart LR
    root["📁 scripts/"]:::root
    root --> build["⚙️ Build-ModulePackage.ps1<br>Stages module, creates .nupkg"]:::core
    root --> readme["📘 README.md<br>This file"]:::doc

    classDef root fill:#e8f4f8,stroke:#5a9ab0,color:#000000
    classDef core fill:#e8f8e8,stroke:#5a9a5a,color:#000000
    classDef doc  fill:#f8e8f8,stroke:#a060a0,color:#000000
```

### Key Files

| File | Purpose | Notes |
|------|---------|-------|
| `Build-ModulePackage.ps1` | Builds the module package | Uses `Compress-PSResource`; output is `UVModule.<version>.nupkg` |

## Overview

### What's Inside

**`Build-ModulePackage.ps1`** packages the module for distribution. It:

1. Resolves the source and destination paths.
2. Creates a temporary staging folder containing a `UVModule` directory.
3. Copies `UVModule.psd1`, `UVModule.psm1` and the `Functions` folder into it.
4. Validates the manifest with `Test-ModuleManifest`.
5. Runs `Compress-PSResource` to create the package in `DestinationPath`.
6. Removes the staging folder, including when an error occurs.

### Organization Pattern

- One script per build task, flat layout (no subfolders).
- Scripts are advanced scripts (`[CmdletBinding()]`) with a typed `param` block and `$ErrorActionPreference = 'Stop'`.
- Dependencies flow one way: scripts read the module root; nothing in the module depends on `scripts/`.

## Usage

### When to Add Files Here

- Build, packaging, or release helper scripts for the module.

### When NOT to Add Files Here

- Module function implementations: use [`../Functions`](../Functions).
- Tests: use [`../Tests`](../Tests).
- CI definitions: use `.github/workflows/`.

### Naming Conventions

- **Scripts**: `Verb-Noun.ps1` in PascalCase with hyphens (e.g., `Build-ModulePackage.ps1`).

### Script Parameters

| Parameter | Required | Default | Description |
|-----------|----------|---------|-------------|
| `-DestinationPath` | Yes | None | Existing folder where the `.nupkg` is written (resolved with `Resolve-Path`, so it must exist) |
| `-SourcePath` | No | Parent of `scripts/` (the module root) | Folder containing `UVModule.psd1`, `UVModule.psm1`, and `Functions/` |

## Examples

```powershell
New-Item -ItemType Directory -Path ./package -Force | Out-Null
./scripts/Build-ModulePackage.ps1 -DestinationPath ./package
```

The output file name is `UVModule.<version>.nupkg`, where `<version>` is `ModuleVersion` from `UVModule.psd1` (for example, `UVModule.0.1.0.nupkg`). The destination folder must already exist, which is why the example creates it first. The `package/` output is a build artifact; do not commit it.

Build from another source folder (as `Tests/Package.Integration.ps1` does to simulate an update):

```powershell
./scripts/Build-ModulePackage.ps1 -SourcePath $nextSource -DestinationPath $feed
```

## Dependencies

- PowerShell 7.0 or later (module manifest requires `PowerShellVersion = '7.0'`).
- `Microsoft.PowerShell.PSResourceGet` **1.1.0 or later**, which provides `Compress-PSResource`.

## Architecture

```mermaid
flowchart LR
    A["Source root<br>UVModule.psd1, UVModule.psm1, Functions/"] --> B["Copy to temp stage<br>uvmodule-build-&lt;guid&gt;/UVModule"]
    B --> C["Test-ModuleManifest"]
    C --> D["Compress-PSResource"]
    D --> E["DestinationPath<br>UVModule.&lt;version&gt;.nupkg"]
```

The staging folder is always removed in a `finally` block, including on failure.

## Conventions

Repository-wide style rules are in [CONTRIBUTING.md](../CONTRIBUTING.md#coding-standards). Rules specific to this folder:

- Keep `[CmdletBinding()]` with a typed `param` block, and `$ErrorActionPreference = 'Stop'` so failures stop the build.
- Use `-LiteralPath` for paths.
- If you add a new top-level file or folder that must ship in the package, update the copy step in `Build-ModulePackage.ps1`; only the manifest, loader, and `Functions/` are staged today.
- Do not leave staging output behind; keep temporary resource cleanup in `finally`.
- Changes here affect releases and the package integration test; call this out in the pull request description.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `Compress-PSResource` is not recognized | `Microsoft.PowerShell.PSResourceGet` is missing or older than 1.1.0 | `Install-Module Microsoft.PowerShell.PSResourceGet -Scope CurrentUser -Force` |
| Cannot find path for `-DestinationPath` | Destination folder does not exist | Create it first (see [Examples](#examples)) |
| Manifest validation error | Invalid `UVModule.psd1` | Run `Test-ModuleManifest ./UVModule.psd1` and fix reported errors |

## Related Documentation

- [Root README](../README.md) - module overview and install instructions
- [CONTRIBUTING.md](../CONTRIBUTING.md) - contribution workflow
- [Build and release](../docs/BuildRelease.md) - versioning, tagging, and the publish workflow
- [`.github/workflows/module.yml`](../.github/workflows/module.yml) - release workflow that calls this script
- [`Tests/Package.Integration.ps1`](../Tests/Package.Integration.ps1) - integration test that builds with this script
- [`../UVModule.psd1`](../UVModule.psd1), [`../UVModule.psm1`](../UVModule.psm1) - module manifest and entry point
- [`../Functions/`](../Functions/README.md) - module functions that get packaged

## Quick Reference

Validate the manifest, then build the package as shown in [Examples](#examples):

```powershell
Test-ModuleManifest ./UVModule.psd1
```

> **Note**: The build command was verified on Linux with PowerShell 7.7.0 and PSResourceGet 1.3.1 (produced `UVModule.0.1.0.nupkg`). CI runs on `windows-latest`, where `Tests/Package.Integration.ps1` is also run; that test was not run here.
