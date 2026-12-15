# PowerShell Complete Documentation

A comprehensive, zero-fluff reference manual and field guide for **PowerShell (5.1 & 7+)** — covering the .NET object pipeline, decoded cmdlets and flags, quoting rules, all 6 output streams, `PSReadLine` + Vi mode, permanent environment variables, pro-grade `[CmdletBinding()]` functions, parallelism, and `winget` machine migration.

> **Read the full guide:** Open [`powershell_documentation.pdf`](./powershell_documentation.pdf) directly here on GitHub or download it for offline reference.

## What's Inside (21 Chapters)

1. **Mental Model & Glossary** — The .NET object pipeline and 12 core PowerShell key words explained in plain English.
2. **Built-In Discovery** — `Get-Command`, `Get-Help`, `Get-Member`, and `Get-Alias`.
3. **Files & Folders** — Daily navigation and file management with `-WhatIf`, `-Force`, and `-Recurse` decoded.
4. **Reading, Writing & Searching** — `Get-Content` (`-Tail`, `-Wait`, `-Raw`), `Select-String`, and clipboard integration.
5. **The Object Pipeline** — `Where-Object`, `Select-Object`, `Sort-Object`, `ForEach-Object`, `Group-Object`, and `Measure-Object`.
6. **Variables, Collections & Splatting** — Arrays, ordered hash tables, automatic variables (`$_`, `$LASTEXITCODE`), and `@params` splatting.
7. **Operators & Redirection** — Comparison, regex, pipeline chains (`&&`, `||`, `??`), and stream redirection.
8. **Control Flow & Error Handling** — Loops, functions, and `try`/`catch` with `-ErrorAction Stop`.
9. **JSON, CSV & REST APIs** — `ConvertFrom-Json`, `ConvertTo-Json -Depth`, `Import-Csv`, and `Invoke-RestMethod`.
10. **System & Networking** — Processes, Windows services, `Test-NetConnection`, and `Get-NetTCPConnection`.
11. **`$PROFILE`, Shortcuts & `winget`** — Customizing your terminal startup and managing Windows packages.
12. **Modules & Execution Policy** — `RemoteSigned`, `Unblock-File`, and PowerShell Gallery modules.
13. **Developer Recipes & Troubleshooting** — Everyday one-liners and an emergency quick-fix table.
14. **PowerShell 5.1 vs. 7+ (`pwsh`)** — Side-by-side feature matrix and compatibility gotchas.
15. **Quoting, Escaping & Subexpressions** — `'...'` vs. `"..."`, `$()`, backticks, here-strings, and `--%`.
16. **The 6 Output Streams** — Streams 1–6, merging errors, and fast output silencing.
17. **PSReadLine, Vi Mode & Admin Elevation** — Predictive IntelliSense, Neovim-style editing, `RunAs`, and Windows 11 `sudo`.
18. **Permanent Env Vars, `PATH` & Registry** — `[Environment]::SetEnvironmentVariable`, `HKCU:\`/`HKLM:\`, and secure prompts.
19. **Pro-Grade Functions** — `[CmdletBinding(SupportsShouldProcess)]`, parameter validation, and comment-based help.
20. **Parallelism, Remoting & Machine Migration** — `ForEach-Object -Parallel`, `Start-ThreadJob`, SSH remoting, and `winget export`/`import`.

## Copy-Paste PowerShell Templates

### 1. Kill Whatever Process Is Blocking a Port (e.g., 3000)

```powershell
Get-NetTCPConnection -LocalPort 3000 | ForEach-Object { Stop-Process -Id $_.OwningProcess -Force }
```

### 2. Inspect Your `PATH` Cleanly (One Entry per Line)

```powershell
$env:PATH -split ';'
```

### 3. Find the 10 Largest Files in the Current Project

```powershell
Get-ChildItem -Recurse -File |
    Sort-Object Length -Descending |
    Select-Object -First 10 FullName, @{ N = 'MB'; E = { [math]::Round($_.Length / 1MB, 2) } }
```

### 4. Bulk Rename Files Safely (Preview with `-WhatIf` First)

```powershell
Get-ChildItem *.jpeg | Rename-Item -NewName { $_.Name -replace '\.jpeg$', '.jpg' } -WhatIf
```

### 5. Enable Predictive History & Vi Mode in Your `$PROFILE`

```powershell
Set-PSReadLineOption -PredictionSource HistoryAndPlugin
Set-PSReadLineOption -EditMode Vi
```

### 6. Clone Your Entire Windows Toolchain to a New Machine

```powershell
# Export on old PC:
winget export -o apps.json

# Import on new PC:
winget import -i apps.json --accept-package-agreements --accept-source-agreements
```

## License

Feel free to fork, star, or adapt this reference for your own workflow.