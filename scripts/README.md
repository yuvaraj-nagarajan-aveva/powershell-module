# scripts

> Build tooling for the module. Currently contains `Build-ModulePackage.ps1`, which stages the module and creates the `UVModule.<version>.nupkg` package.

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

- **`Build-ModulePackage.ps1`** - Copies `UVModule.psd1`, `UVModule.psm1`, and `Functions/` into a temporary staging folder, validates the manifest, and packs it.

### Organization Pattern

- One script per build task, flat layout (no subfolders).
- Scripts are advanced scripts (`[CmdletBinding()]`) with a `param` block and `$ErrorActionPreference = 'Stop'`.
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

The output file name is `UVModule.<version>.nupkg`, where `<version>` is `ModuleVersion` from `UVModule.psd1` (for example, `UVModule.0.1.0.nupkg`).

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

## Development Guidelines

- Keep `$ErrorActionPreference = 'Stop'` so failures stop the build.
- If you add a new top-level file or folder that must ship in the package, update the copy step in `Build-ModulePackage.ps1`; only the manifest, loader, and `Functions/` are staged today.
- Do not leave staging output behind; keep cleanup in `finally`.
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
- [`.github/workflows/module.yml`](../.github/workflows/module.yml) - release workflow that calls this script
- [`Tests/Package.Integration.ps1`](../Tests/Package.Integration.ps1) - integration test that builds with this script

## Quick Reference

```powershell
# Validate the manifest
Test-ModuleManifest ./UVModule.psd1

# Build the package
./scripts/Build-ModulePackage.ps1 -DestinationPath ./package
```

> **Note**: The build command was verified on Linux with PowerShell 7.7.0 and PSResourceGet 1.3.1 (produced `UVModule.0.1.0.nupkg`). CI runs on `windows-latest`, where `Tests/Package.Integration.ps1` is also run; that test was not run here.
# scripts

Build and packaging scripts for the UVModule PowerShell module.

## Contents

| File | Purpose |
|---|---|
| `Build-ModulePackage.ps1` | Stages the module and packages it with `Compress-PSResource`. |

## Build-ModulePackage.ps1

Packages the module for distribution.

### Parameters

| Parameter | Required | Description |
|---|---|---|
| `DestinationPath` | Yes | Existing directory where the package is written. |
| `SourcePath` | No | Module root. Defaults to the parent of the `scripts` folder. |

### What it does

1. Resolves the source and destination paths.
2. Creates a temporary staging folder containing a `UVModule` directory.
3. Copies `UVModule.psd1`, `UVModule.psm1` and the `Functions` folder into it.
4. Validates the manifest with `Test-ModuleManifest`.
5. Runs `Compress-PSResource` to create the package in `DestinationPath`.
6. Removes the staging folder, including when an error occurs.

### Usage

```powershell
./scripts/Build-ModulePackage.ps1 -DestinationPath ./out
```

The destination directory must already exist, because the script resolves it with `Resolve-Path`.

## Conventions

- PowerShell 7.0 or later (PowerShell Core only).
- `[CmdletBinding()]` with a typed `param` block.
- `$ErrorActionPreference = 'Stop'`.
- Verb-Noun file names in PascalCase (`Build-ModulePackage.ps1`).
- Temporary resources are cleaned up in `finally`.
- Use `-LiteralPath` for paths.

## Related

- `../UVModule.psd1`, `../UVModule.psm1`: module manifest and entry point
- `../Functions/`: module functions that get packaged
- `../CONTRIBUTING.md`: contribution guidelines
