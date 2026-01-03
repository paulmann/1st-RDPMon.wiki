# Troubleshooting Guide

This guide covers common issues and their solutions.

## Execution Policy Errors

**Error:** Cannot be loaded because running scripts is disabled

**Solution:**
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser -Force
```

## LiteDB Assembly Not Found

**Error:** Unable to load DLL 'LiteDB.dll'

**Solution:**
1. Download LiteDB.dll from https://www.nuget.org/packages/LiteDB
2. Extract the DLL file
3. Place it in the same directory as 1st-RDPMon.ps1

## Access Denied to Event Logs

**Error:** Access to the Security log denied

**Solution:**
Run PowerShell as Administrator:
```powershell
Start-Process powershell -Verb RunAs
```

## Database is Locked

**Error:** Database is locked or File already in use

**Solution:**
```powershell
# Close all PowerShell windows
Get-Process powershell | Stop-Process -Force

# Wait and retry
Start-Sleep -Seconds 3
.\\1st-RDPMon.ps1 -Days 1
```

## No RDP Events Found

**Problem:** Script returns no results

**Solutions:**
1. Check if RDP events exist:
```powershell
Get-WinEvent -LogName Security -MaxEvents 100 | Where-Object { $_.ID -in (4624, 4625) }
```

2. Try a longer time period:
```powershell
.\\1st-RDPMon.ps1 -Days 7
```

3. Verify RDP service is running:
```powershell
Get-Service TermService | Select-Object Name, Status
Start-Service TermService
```

## Slow Performance

**Problem:** Script takes several minutes

**Solutions:**
1. Reduce analysis period: `.\\1st-RDPMon.ps1 -Days 1`
2. Filter by type: `.\\1st-RDPMon.ps1 -Days 7 -Type Attack`
3. Use local database instead of network share

## Memory Issues

**Error:** Out of memory exception

**Solutions:**
```powershell
# Free memory
[System.GC]::Collect()

# Limit scope
.\\1st-RDPMon.ps1 -Days 1 -Type Attack
```

## More Help

See the [FAQ](FAQ) or open an issue at https://github.com/paulmann/1st-RDPMon/issues

Email: mid1977@gmail.com

---

**Last Updated**: January 2026