# Installation (PowerShell, Windows)

## 1. Requirements 

- Windows 10 / 11 / Windows Server 2012 R2 or newer.   
- PowerShell 7.5+ (PowerShell Core, `#requires -PSEdition Core`).   
- Access to the Cameyo RDPMon database file (`RdpMon.db`).   
- Internet connectivity to automatically download LiteDB (can be disabled via script parameter).   

***

## 2. Secure project download 

Open **PowerShell 7+ as Administrator**, change to your working directory, and run: 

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

This block validates the PowerShell major version, removes any previous `1st-RDPMon` folder, downloads the latest ZIP from the `main` branch, extracts it, renames the directory to `1st-RDPMon`, runs the analyzer help, and prints the total number of initialized files. 

***

## 3. Execution policy configuration 

For the current user (recommended): 

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser -Force
```

For a one‑time run, you can temporarily bypass policy: 

```powershell
powershell -ExecutionPolicy Bypass -Command ".\1st-RdpMonSecurityAnalyzer.ps1 -DbPath 'C:\RdpMon\RdpMon.db'"
```

***

## 4. First analyzer run 

Minimal example to validate the database: 

```powershell
.\1st-RdpMonSecurityAnalyzer.ps1 -DbPath "C:\RdpMon\RdpMon.db" -AutoInstallLiteDb
```

Generate an HTML report: 

```powershell
.\1st-RdpMonSecurityAnalyzer.ps1 -DbPath "C:\RdpMon\RdpMon.db" -OutputFormat Html -ExportPath ".\rdp-report.html"
```

***

## 5. Notes on LiteDB 

- The script is designed for LiteDB 4.1.4 and can automatically download and unpack the required version from GitHub/NuGet (`-AutoInstallLiteDb`, `-LiteDbVersion 4.1.4`).   
- LiteDB 5.x is **not** compatible with the Cameyo RDPMon schema and must not be used in production.   
