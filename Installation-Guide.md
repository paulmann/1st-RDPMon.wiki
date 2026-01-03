# Installation Guide

## Prerequisites

### System Requirements
- **Operating System**: Windows 7 SP1 or later (Windows 10/11 recommended for optimal performance)
- **PowerShell**: Version 7.5 or higher ([Download PowerShell](https://github.com/PowerShell/PowerShell/releases))
- **RAM**: Minimum 2GB (4GB+ recommended for large-scale monitoring)
- **Storage**: 500MB free disk space for application and database
- **Administrator Privileges**: Required to read RDP security event logs
- **Network Access**: Optional - for remote deployment scenarios

### Required Components

| Component | Version | Purpose | Download |
|-----------|---------|---------|----------|
| PowerShell | 7.5+ | Execution runtime | [PowerShell Releases](https://github.com/PowerShell/PowerShell) |
| LiteDB | 5.0+ | Data persistence | [LiteDB NuGet](https://www.nuget.org/packages/LiteDB) |
| Windows RDP Service | Any | Event source | Built-in Windows component |

## Installation Methods

### Method 1: Direct Installation (Recommended)

#### Step 1: Download LiteDB
```powershell
# Create a working directory
mkdir C:\RDPMon -Force
cd C:\RDPMon

# Download LiteDB.dll from NuGet
# Download from: https://www.nuget.org/packages/LiteDB
# Extract the DLL to your working directory
```

#### Step 2: Download 1st-RDPMon Script
```powershell
# Clone the repository or download the script
git clone https://github.com/paulmann/1st-RDPMon.git
# OR download the 1st-RDPMon.ps1 file directly from GitHub
```

#### Step 3: Configure PowerShell Execution Policy
```powershell
# Check current execution policy
Get-ExecutionPolicy

# Set to RemoteSigned (allows local scripts, requires signed remote scripts)
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser -Force

# Verify the change
Get-ExecutionPolicy
```

#### Step 4: Verify Installation
```powershell
# Navigate to the RDPMon directory
cd C:\RDPMon

# Test the script with help
.\1st-RDPMon.ps1 -Help

# Verify LiteDB is accessible
[Reflection.Assembly]::LoadFrom('C:\RDPMon\LiteDB.dll')
Write-Host "LiteDB loaded successfully"
```

### Method 2: Enterprise Deployment

#### Using Group Policy (Optional)
```powershell
# For organizations managing multiple servers
# Copy to shared network location
$networkPath = '\\\\FileServer\\RDPMon\\'
Copy-Item -Path 'C:\RDPMon\\*' -Destination $networkPath -Recurse

# Create scheduled task for each server via GPO
$action = New-ScheduledTaskAction -Execute 'PowerShell.exe' `
  -Argument '-NoProfile -ExecutionPolicy Bypass -File C:\RDPMon\\1st-RDPMon.ps1 -Days 1'
$trigger = New-ScheduledTaskTrigger -Daily -At 2:00AM
Register-ScheduledTask -TaskName 'RDPMon Daily Analysis' `
  -Action $action -Trigger $trigger -RunLevel Highest
```

#### Using Configuration Management
```powershell
# Deployment via DSC (Desired State Configuration)
# Example configuration
Configuration RDPMonSetup {
    Node 'localhost' {
        File RDPMonDirectory {
            DestinationPath = 'C:\\RDPMon'
            SourcePath = 'C:\\Source\\RDPMon'
            Recurse = $true
            Type = 'Directory'
        }
    }
}
```

### Method 3: Docker Deployment (Advanced)

```dockerfile
FROM mcr.microsoft.com/powershell:latest

RUN mkdir -p /rdpmon
WORKDIR /rdpmon

COPY 1st-RDPMon.ps1 .
COPY LiteDB.dll .

RUN Set-PSRepository -Name PSGallery -InstallationPolicy Trusted

ENTRYPOINT ["pwsh", "-Command", "./1st-RDPMon.ps1"]
```

## Post-Installation Verification

### Test 1: Script Execution
```powershell
# Run basic analysis
.\1st-RDPMon.ps1 -Days 1 -Format Table

# Expected output: Table of RDP events from the last 24 hours
```

### Test 2: Database Initialization
```powershell
# Verify database creation
Test-Path '.\RDPMon.db'
# Should return: True

# Check database size
(Get-Item '.\RDPMon.db').Length / 1MB
# Should return: Database size in MB
```

### Test 3: Event Log Access
```powershell
# Verify RDP event log availability
Get-WinEvent -LogName 'Security' -MaxEvents 1 -ErrorAction SilentlyContinue | `
  Where-Object { $_.ID -in (4625, 4624) }

# Should return RDP-related events or empty if no recent events
```

### Test 4: Generate Test Report
```powershell
# Create a test HTML report
.\1st-RDPMon.ps1 -Days 7 -Format Html -OutputPath './test-report.html'

# Open in browser
Start-Process './test-report.html'
```

## Troubleshooting Installation Issues

### Issue 1: "ExecutionPolicy" Error
**Symptom**: "cannot be loaded because running scripts is disabled"

**Solution**:
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### Issue 2: "LiteDB.dll not found" Error
**Symptom**: "Unable to load LiteDB assembly"

**Solution**:
1. Verify LiteDB.dll exists in the script directory
2. Check file permissions (should be readable)
3. Verify LiteDB version matches (5.0+)

### Issue 3: "Access Denied" on Event Logs
**Symptom**: "Access to event log denied"

**Solution**:
```powershell
# Run PowerShell as Administrator
Start-Process powershell -Verb RunAs

# Or use -RunAs parameter with scheduled task
```

### Issue 4: Database Lock Issues
**Symptom**: "Database is locked" or "File already in use"

**Solution**:
```powershell
# Close all PowerShell instances accessing the database
Stop-Process -Name powershell -Force

# Check for file locks
Handle.exe -a RDPMon.db

# Restart and retry
.\1st-RDPMon.ps1 -Days 1
```

## Uninstallation

### Complete Removal
```powershell
# Remove scheduled tasks
Unregister-ScheduledTask -TaskName 'RDPMon Daily Analysis' -Confirm:$false

# Remove directory
Remove-Item -Path 'C:\RDPMon' -Recurse -Force

# Verify removal
Test-Path 'C:\RDPMon'
# Should return: False
```

## Next Steps

After successful installation:
1. Read the [Quick Start Tutorial](Quick-Start-Tutorial)
2. Review [Basic Examples](Basic-Examples)
3. Configure according to your needs using [Environment Setup](Environment-Setup)
4. Set up scheduled analysis with [Enterprise Deployment](Enterprise-Deployment)

## Getting Help

If you encounter issues:
- Check the [Troubleshooting](Troubleshooting) guide
- Review [FAQ](FAQ) for common questions
- Open an [issue on GitHub](https://github.com/paulmann/1st-RDPMon/issues)
- Contact: mid1977@gmail.com

---

**Last Updated**: January 2026

**Related Pages**: [Quick Start Tutorial](Quick-Start-Tutorial) | [Environment Setup](Environment-Setup) | [Troubleshooting](Troubleshooting)