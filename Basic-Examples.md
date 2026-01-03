# Basic Examples

Practical examples for common RDP monitoring scenarios.

## Example 1: Daily Security Report

```powershell
# Analyze RDP events from the last 24 hours
$result = & .\\1st-RDPMon.ps1 -Days 1

# Display in table format
$result | Format-Table -AutoSize

# Save to file
$result | ConvertTo-Html | Out-File './daily-report.html'
Start-Process './daily-report.html'
```

## Example 2: Find Attack Attempts

```powershell
# Get all attacks from the last week
$attacks = & .\\1st-RDPMon.ps1 -Days 7 -Type Attack

# Show top attacking IPs
$attacks | Group-Object -Property IPAddress | `
  Sort-Object -Property Count -Descending | `
  Select-Object -First 10
```

## Example 3: Analyze Specific User

```powershell
# Check admin account activity
$adminActivity = & .\\1st-RDPMon.ps1 -Days 7 -Username 'administrator'

# Show when admin logged in
$adminActivity | Select-Object IPAddress, Timestamp, Type | Format-Table

# Count successful vs failed attempts
$adminActivity | Group-Object -Property Type | Select-Object Name, Count
```

## Example 4: Monitor Specific Subnet

```powershell
# Check internal network activity
$internalActivity = & .\\1st-RDPMon.ps1 -Days 1 -IPAddress '192.168.1.0/24'

# Show all activity
$internalActivity | Format-Table -AutoSize
```

## Example 5: Export to CSV for Analysis

```powershell
# Get 7 days of data
$data = & .\\1st-RDPMon.ps1 -Days 7

# Save to CSV
$data | Export-Csv -Path './rdp-analysis.csv' -NoTypeInformation

# Open in Excel
Start-Process './rdp-analysis.csv'
```

## Example 6: Generate Blocklist

```powershell
# Find attacking IPs
$attacks = & .\\1st-RDPMon.ps1 -Days 7 -Type Attack

# Get unique IPs
$blockIPs = $attacks | Select-Object -ExpandProperty IPAddress -Unique

# Save blocklist
$blockIPs | Out-File './firewall-blocklist.txt'

Write-Host "Blocklist saved. Use these IPs in your firewall rules."
```

## Example 7: Scheduled Weekly Report

```powershell
# Save as 'weekly-report.ps1'
$result = & .\\1st-RDPMon.ps1 -Days 7

# Create HTML report
$html = $result | ConvertTo-Html -Title 'Weekly RDP Security Report' | Out-String

# Save with timestamp
$timestamp = (Get-Date).ToString('yyyy-MM-dd')
$result | ConvertTo-Html | Out-File "./reports/rdp-report-$timestamp.html"

Write-Host "Report saved: rdp-report-$timestamp.html"
```

Create scheduled task:
```powershell
$action = New-ScheduledTaskAction -Execute 'powershell.exe' `
  -Argument '-NoProfile -File C:\\RDPMon\\weekly-report.ps1'
$trigger = New-ScheduledTaskTrigger -Weekly -DaysOfWeek Monday -At 8:00AM
Register-ScheduledTask -TaskName 'RDPMon Weekly' `
  -Action $action -Trigger $trigger -RunLevel Highest
```

## Example 8: Compare Two Time Periods

```powershell
# This week's data
$thisWeek = & .\\1st-RDPMon.ps1 -Days 7

# Last week's data (would need separate database or archival)
# For comparison, show trends
$thisWeek | Group-Object -Property Type | Select-Object Name, Count

Write-Host "Total events this week: $(($thisWeek | Measure-Object).Count)"
```

## Example 9: JSON Export for Automation

```powershell
# Get data
$result = & .\\1st-RDPMon.ps1 -Days 1 -Type Attack

# Convert to JSON
$json = $result | ConvertTo-Json

# Save to file
$json | Out-File './attacks.json'

# Process with jq or other tools
Get-Content './attacks.json' | jq '.[] | select(.FailedAttempts > 50)'
```

## Example 10: Real-Time Monitoring Script

```powershell
# Run analysis every hour
$running = $true

while ($running) {
    Write-Host "Analyzing RDP events at $(Get-Date)..."
    
    $result = & .\\1st-RDPMon.ps1 -Days 1 -Type Attack
    
    if ($result.Count -gt 0) {
        Write-Host "ALERT: Found $($result.Count) attack attempts!"
        $result | Format-Table
    }
    
    # Wait 1 hour
    Start-Sleep -Seconds 3600
}
```

---

For more examples, see [Command Reference](Command-Reference) and [Advanced Topics](Advanced-Topics)

**Last Updated**: January 2026