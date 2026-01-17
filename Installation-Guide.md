# Installation Guide (PowerShell, Windows)

This guide explains how to install and run **1st‑RDPMon Security Analyzer** on Windows using PowerShell 7.

***

## 1. Requirements

Before starting, make sure the following conditions are met:

- Windows 10 / 11 / Windows Server 2012 R2 or newer.  
- PowerShell 7 (Core, `pwsh`) — recommended 7.4+ for best compatibility and support.  
- Access to the Cameyo RDPMon database file (typically `C:\RdpMon\RdpMon.db`).  
- Internet connectivity if you want the analyzer to auto‑download LiteDB.  

> If PowerShell 7 is not installed yet, see **“Where to download PowerShell 7”** below.

***

## 2. Where to download PowerShell 7

PowerShell 7 is a separate, cross‑platform edition of PowerShell and does not replace Windows PowerShell 5.1. It is installed side by side and started using the `pwsh` command.

### Option 1 — WinGet (recommended)

On Windows 10/11 with the Windows Package Manager available:

```powershell
winget install --id Microsoft.PowerShell --source winget
```

This installs the latest stable PowerShell 7 and adds `pwsh` to your PATH.

### Option 2 — MSI installer from GitHub

1. Open the official PowerShell releases page:  
   `https://github.com/PowerShell/PowerShell/releases`  
2. In the latest **Release** (not Preview) section, download the MSI that matches your OS and architecture, for example:  
   `PowerShell-<version>-win-x64.msi`.  
3. Run the MSI, follow the wizard, and keep the options to add PowerShell to PATH and create a Start Menu shortcut.  

After installation, start PowerShell 7 from the Start Menu (“PowerShell 7”) using “Run as administrator”, or launch pwsh and re‑open it with elevated rights before running any installation or analyzer scripts.

***

## 3. Set Execution Policy

Run these commands in **PowerShell 7** (`pwsh`):

```powershell
# Set execution policy for current user (recommended)
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser -Force

# Alternative: Bypass for single session only
powershell -ExecutionPolicy Bypass
```

Use the first command for a persistent, user‑scoped configuration; the second option is suitable for temporary testing in a single session.

***

## 4. Secure project download (PowerShell)

Open **PowerShell 7 (pwsh) as Administrator**, change to the directory where you want to place the project, and run:

```powershell
# Validate PowerShell version compliance - ensures modern security features and performance
if ($PSVersionTable.PSVersion.Major -lt 7) {
    throw "PowerShell 7.0 or higher required for enhanced security modules and performance optimizations"
}

# Clean up previous installation artifacts to ensure fresh deployment
if (Test-Path "1st-RDPMon") {
    Remove-Item "1st-RDPMon" -Recurse -Force
}

# Fetch latest repository snapshot from GitHub main branch
# Using secure TLS 1.2+ protocol with automatic redirect handling
Invoke-WebRequest "https://github.com/paulmann/1st-RDPMon/archive/refs/heads/main.zip" -OutFile "tmp.zip"

# Extract archive contents while preserving directory structure and metadata
# Clean up temporary archive to maintain storage efficiency
Expand-Archive "tmp.zip" -DestinationPath .
Remove-Item "tmp.zip"

# Standardize directory naming convention for consistent tool access
Rename-Item "1st-RDPMon-main" "1st-RDPMon" -ErrorAction Stop

# Transition to tool directory for subsequent operations
Set-Location "1st-RDPMon"

# Execute primary analyzer with help parameter to verify functionality
# Using call operator (&) for secure script execution in isolated scope
& (Get-ChildItem -Recurse -Filter "1st-RdpMonSecurityAnalyzer.ps1" | Select-Object -First 1).FullName -?

# Provide deployment confirmation with comprehensive asset inventory
Write-Host "✅ Deployment completed: $((Get-ChildItem -Recurse -File | Measure-Object).Count) files initialized" -ForegroundColor Green
```

This script enforces PowerShell 7+, removes any previous `1st-RDPMon` folder, downloads the latest snapshot from the `main` branch, extracts it, renames the folder to `1st-RDPMon`, runs the analyzer help, and reports the number of initialized files.

***

## 5. First analyzer run

Basic check of the RDPMon database:

```powershell
.\1st-RdpMonSecurityAnalyzer.ps1 -DbPath "C:\RdpMon\RdpMon.db" -AutoInstallLiteDb
```

Generate an HTML report in the current directory:

```powershell
.\1st-RdpMonSecurityAnalyzer.ps1 -DbPath "C:\RdpMon\RdpMon.db" -OutputFormat Html -ExportPath ".\rdp-report.html"
```

Other useful options (examples):

- Filter by time range using `-From` and `-To` parameters.  
- Export to CSV/JSON using `-OutputFormat Csv` or `Json`.  
- Limit output size for quick triage using `-Top` or other filter parameters.  

Use `.\1st-RdpMonSecurityAnalyzer.ps1 -?` to see the full parameter list.

***

## 6. Notes on LiteDB

The analyzer uses **LiteDB** to read the Cameyo RDPMon database format.

- Designed and tested with LiteDB **4.1.4**; automatic download from NuGet/GitHub is supported via `-AutoInstallLiteDb -LiteDbVersion 4.1.4`.  
- LiteDB **5.x** is not compatible with the existing RDPMon schema and must not be used for this tool.  
- In restricted environments, you can pre‑deploy LiteDB assemblies and point the script to them using the corresponding parameters (see script help).  

***

**Last updated**: January 2026.