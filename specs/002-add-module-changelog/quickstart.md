# Quickstart: Verify the Changelog

From the repository root, in PowerShell 7:

```powershell
$text = Get-Content -LiteralPath ./CHANGELOG.md -Raw
$sections = [regex]::Split($text, '(?m)^## ') | Select-Object -Skip 1
$sections.Count
foreach ($section in $sections) {
    $names = [regex]::Matches($section, '(?m)^### (.+)$') | ForEach-Object { $_.Groups[1].Value }
    '{0}: {1}' -f ($section -split "`n")[0], ($names -join ', ')
}
```

Expected: every section lists exactly `Added, Removed, Modified`, the first is `[Unreleased]`, the second is `[0.1.0] - 2026-11-12`.

Then run the existing gates:

```powershell
Test-ModuleManifest ./UVModule.psd1
Invoke-Pester ./Tests/Worktree-Functions.Tests.ps1
```

Confirm `README.md` and `CONTRIBUTING.md` link to `CHANGELOG.md`, and `git status` shows no change to `scripts/` or `UVModule.psd1`.
