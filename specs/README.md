# specs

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
- [Feature Folder Layout](#feature-folder-layout)
- [Boundaries](#boundaries)
- [Conventions](#conventions)
- [Validation](#validation)
- [Related Documentation](#related-documentation)

## Purpose

`specs/` is a documentation-only area. It holds spec-kit style feature folders: Markdown artifacts that describe, plan and track work on the UVModule PowerShell module. Nothing here is loaded by `UVModule.psm1`, listed in `UVModule.psd1`, or staged by `scripts/Build-ModulePackage.ps1`.

## Contents

| Feature folder | Summary |
|----------------|---------|
| [`001-pr-attention-functions`](001-pr-attention-functions/spec.md) | Adds the read-only `Get-PullRequestWithUnresolvedThread`, `Get-ApprovedPullRequestNotMerged` and `Get-PullRequestNeedingAttention` commands for your GitHub pull requests |
| [`002-add-module-changelog`](002-add-module-changelog/spec.md) | Adds a root `CHANGELOG.md` with Unreleased and per-version sections, each containing Added, Removed and Modified subsections |

## Feature Folder Layout

Each feature folder is named `NNN-short-feature-name` and contains the artifacts below. Files present in `002-add-module-changelog/` (`001-pr-attention-functions/` also has `contracts/commands.md`, the command parameter and error contracts):

| File | Role |
|------|------|
| `spec.md` | Feature specification: user stories, acceptance scenarios, requirements |
| `plan.md` | Implementation plan: summary, technical context, constraints |
| `research.md` | Research findings and decisions behind the plan |
| `data-model.md` | Structure of the documentation or data the feature introduces |
| `quickstart.md` | Steps for validating the feature |
| `tasks.md` | Ordered task list for implementation |
| `checklists/requirements.md` | Specification quality checklist |

## Boundaries

- Keep this folder to Markdown specification artifacts. Do not place PowerShell source, Pester tests or build scripts here; those belong in `Functions/`, `Tests/` and `scripts/`.
- Do not edit a feature's artifacts to describe behaviour the repository does not implement. Update the spec, plan and tasks together when scope changes.
- Do not renumber or rename existing feature folders. Other documents link to them by path.
- Preserve project terms such as UVModule exactly as written. Do not expand acronyms or abbreviations unless the repository defines them.

## Conventions

- Name new feature folders `NNN-short-feature-name`, using the next unused three-digit number and lowercase hyphenated words.
- Use relative Markdown links between artifacts, for example `[research.md](research.md)` in `plan.md`.
- Give each artifact a top-level heading with the feature name, for example `# Feature Specification: Add Module Changelog`.
- Tag every fenced code block with a language such as `powershell` or `markdown`.
- Record the feature branch name and creation date in `spec.md`, matching the existing feature folder.

## Validation

This area has no code or tests. Validate documentation changes with:

```powershell
# Confirm relative links in a feature folder resolve to existing files
Get-ChildItem ./specs -Recurse -Filter *.md |
    Select-String -Pattern '\]\((?!http|#)([^)#]+)' |
    ForEach-Object {
        $target = Join-Path $_.Path.Substring(0, $_.Path.LastIndexOf([IO.Path]::DirectorySeparatorChar)) $_.Matches[0].Groups[1].Value
        if (-not (Test-Path $target)) { "Broken link: $($_.Path) -> $target" }
    }
```

Also review Markdown rendering. If a spec changes behaviour that touches the module, run the module gates from the repository root:

```powershell
Test-ModuleManifest ./UVModule.psd1
Invoke-Pester ./Tests/Worktree-Functions.Tests.ps1
```

## Related Documentation

- [Repository README](../README.md)
- [CONTRIBUTING.md](../CONTRIBUTING.md)
- [CHANGELOG.md](../CHANGELOG.md)
- [Agent instructions](../.github/AGENTS.md)
