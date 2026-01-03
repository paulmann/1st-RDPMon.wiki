# Quick Start Tutorial

## 5-Minute RDP Analysis

Learn how to run your first RDP security analysis in just five minutes!

### Prerequisites

- 1st-RDPMon installed (see [Installation Guide](Installation-Guide))
- PowerShell 7.5+ running as Administrator
- LiteDB.dll in the working directory

### Step 1: Open PowerShell (1 minute)

```powershell
# Open PowerShell as Administrator
Start-Process powershell -Verb RunAs

# Navigate to RDPMon directory
cd C:\RDPMon

# Verify files are present
Get-ChildItem | Select-Object Name, Length
```

**Expected Output:**
```
Mode                 LastWriteTime         Length Name
----                 -------                ------ ----
-a---          1/15/2026  2:30 PM        5432100 LiteDB.dll
-a---          1/15/2026  2:31 PM         234567 1st-RDPMon.ps1
-a---          1/15/2026  2:32 PM         123456 RDPMon.db
```

### Step 2: Run Your First Analysis (1 minute)

```powershell
# Analyze RDP events from the last 24 hours
$result = & .\1st-RDPMon.ps1 -Days 1

# Display the results
$result | Format-Table -AutoSize
```

**What This Does:**
- Reads Windows RDP security event logs (events 4624 and 4625)
- Analyzes login attempts from the past 24 hours
- Stores results in the local LiteDB database
- Returns results as PowerShell objects for further processing

### Step 3: View Results in Table Format (1 minute)

```powershell
# Display all columns
$result | Format-Table -Property * -AutoSize

# Display specific columns
$result | Format-Table -Property IPAddress, Username, Type, Timestamp -AutoSize

# Count attacks vs legitimate logins
$result | Group-Object -Property Type | Select-Object Name, Count
```

**Expected Output Sample:**
```
IPAddress        Username        Type    Timestamp           Failed Attempts
---------        --------        ----    ---------           ---------------
192.168.1.100    domain\\admin    Legit   1/15/2026 2:30 PM   0
203.0.113.45     root           Attack  1/15/2026 1:15 PM   47
192.168.1.101    domain\\user    Legit   1/15/2026 12:00 PM 0
198.51.100.200   admin          Attack  1/15/2026 11:30 AM  156
```

### Step 4: Export to Different Formats (1 minute)

#### JSON Export
```powershell
# Export results as JSON
$result | ConvertTo-Json | Out-File -Path './rdp-report.json' -Encoding UTF8

# View the JSON file
Get-Content './rdp-report.json' | ConvertFrom-Json | Format-Table
```

#### CSV Export
```powershell
# Export results as CSV
$result | Export-Csv -Path './rdp-report.csv' -NoTypeInformation

# Open in Excel or text editor
Start-Process './rdp-report.csv'
```

#### HTML Report
```powershell
# Generate an interactive HTML report
$result | ConvertTo-Html -Title 'RDP Security Report' | Out-File './report.html'

# Open in web browser
Start-Process './report.html'
```

### Step 5: Filter Results (Advanced) (1 minute)

#### Find Attack Attempts
```powershell
# Show only attack attempts
$result | Where-Object { $_.Type -eq 'Attack' } | Format-Table

# Show attacks with more than 10 failed attempts
$result | Where-Object { $_.FailedAttempts -gt 10 } | Format-Table

# Show attacks from specific IP range
$result | Where-Object { $_.IPAddress -like '203.0.*' } | Format-Table
```

#### Find Legitimate Logins
```powershell
# Show only legitimate login activity
$result | Where-Object { $_.Type -eq 'Legit' } | Format-Table

# Show successful logins in the last hour
$result | Where-Object { $_.Timestamp -gt (Get-Date).AddHours(-1) } | Format-Table

# Show logins by specific user
$result | Where-Object { $_.Username -like '*admin*' } | Format-Table
```

## Common First-Run Scenarios

### Scenario 1: High Volume of Attack Attempts

If your report shows many attacks:

```powershell
# Identify the top attacking IPs
$result | Where-Object { $_.Type -eq 'Attack' } | `
  Group-Object -Property IPAddress | `
  Sort-Object -Property Count -Descending | `
  Select-Object -First 10 Name, Count

# Export for firewall blocking
$attackIPs = $result | Where-Object { $_.Type -eq 'Attack' } | `
  Select-Object -ExpandProperty IPAddress -Unique
$attackIPs | Out-File './blocklist.txt'

Write-Host "Top attacking IPs exported to blocklist.txt"
Write-Host "Use these IPs to create firewall rules"
```

### Scenario 2: No Results Found

If you get no results:

```powershell
# Verify event logs exist
Get-WinEvent -LogName Security -MaxEvents 1 | Select-Object TimeCreated, Message

# Check if RDP events are being logged
Get-WinEvent -LogName Security -FilterXPath "*[System[(EventID=4624 or EventID=4625)]]" -MaxEvents 5

# Try analyzing a longer time period
$result = & .\1st-RDPMon.ps1 -Days 7
Write-Host "Found $(($result | Measure-Object).Count) events in past 7 days"
```

### Scenario 3: Failed Attempts with Missing Data

If you encounter errors:

```powershell
# Run with verbose output
$result = & .\1st-RDPMon.ps1 -Days 1 -Verbose

# Check database integrity
Test-Path '.\RDPMon.db'
(Get-Item '.\RDPMon.db').Length / 1MB  # Show size in MB

# View detailed error information
$Error | Select-Object -First 5
```

## Next Steps

Now that you've completed your first analysis:

1. **Learn More About Filtering** → [Filtering Guide](Filtering-Guide)
2. **Explore Advanced Features** → [Command Reference](Command-Reference)
3. **Set Up Automated Analysis** → [Enterprise Deployment](Enterprise-Deployment)
4. **Understand the Database** → [Database Structure](Database-Structure)
5. **Generate Professional Reports** → [Output Formats](Output-Formats)

## Troubleshooting Quick Start Issues

### "Script execution policy disabled"
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### "LiteDB.dll not found"
```powershell
# Verify the DLL exists in current directory
Test-Path '.\LiteDB.dll'

# Download from NuGet if missing
# https://www.nuget.org/packages/LiteDB
```

### "Access denied" to event logs
```powershell
# Ensure PowerShell is running as Administrator
# Right-click PowerShell and select "Run as administrator"
```

### "RDPMon.db locked" error
```powershell
# Close all PowerShell windows using the database
# Try again after closing the application
Start-Sleep -Seconds 2
$result = & .\1st-RDPMon.ps1 -Days 1
```

## Video Tutorial (Optional)

For a visual walkthrough, check out the GitHub repository for video demonstrations.

---

**Completed?** You're ready for [Basic Examples](Basic-Examples) and [Advanced Topics](Advanced-Topics)!

**Having Issues?** Check the [FAQ](FAQ) or [Troubleshooting](Troubleshooting) guide.

**Last Updated**: January 2026

**Related Pages**: [Installation Guide](Installation-Guide) | [Basic Examples](Basic-Examples) | [Command Reference](Command-Reference)