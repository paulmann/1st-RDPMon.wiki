# Command Reference

## Syntax

```powershell
.\1st-RDPMon.ps1 [[-Days] <Int32>] [-Type <String>] [-IPAddress <String>] [-Username <String>] 
  [-Format <String>] [-OutputPath <String>] [-Database <String>] [-Verbose] [-Help]
```

## Parameters

### -Days
**Type:** `Int32`
**Default:** `1`
**Required:** `false`

Number of days to analyze in the RDP event logs.

```powershell
# Analyze last 7 days
.\1st-RDPMon.ps1 -Days 7

# Analyze last 24 hours (default)
.\1st-RDPMon.ps1 -Days 1

# Analyze last 30 days
.\1st-RDPMon.ps1 -Days 30
```

### -Type
**Type:** `String`
**Default:** `All`
**Allowed Values:** `Attack`, `Legit`, `Unknown`, `All`
**Required:** `false`

Filter results by event type classification.

```powershell
# Show only attack attempts
.\1st-RDPMon.ps1 -Days 1 -Type Attack

# Show only legitimate logins
.\1st-RDPMon.ps1 -Days 1 -Type Legit

# Show unclassified events
.\1st-RDPMon.ps1 -Days 1 -Type Unknown
```

### -IPAddress
**Type:** `String`
**Default:** `*`
**Accepted Formats:** 
- Exact IP: `192.168.1.100`
- Wildcard: `192.168.*`
- CIDR: `192.168.1.0/24`
**Required:** `false`

Filter results by IP address using wildcards or CIDR notation.

```powershell
# Specific IP address
.\1st-RDPMon.ps1 -Days 1 -IPAddress '192.168.1.100'

# Wildcard pattern
.\1st-RDPMon.ps1 -Days 1 -IPAddress '203.0.*'

# CIDR notation
.\1st-RDPMon.ps1 -Days 1 -IPAddress '192.168.1.0/24'

# External IPs only
.\1st-RDPMon.ps1 -Days 1 -IPAddress '!192.168.*'
```

### -Username
**Type:** `String`
**Default:** `*`
**Accepted Formats:**
- Exact username: `administrator`
- Wildcard: `admin*`
- Domain format: `DOMAIN\\username`
**Required:** `false`

Filter results by username.

```powershell
# Specific user
.\1st-RDPMon.ps1 -Days 1 -Username 'administrator'

# Wildcard pattern
.\1st-RDPMon.ps1 -Days 1 -Username 'admin*'

# Domain user
.\1st-RDPMon.ps1 -Days 1 -Username 'DOMAIN\\user'

# Multiple users (use semicolon)
.\1st-RDPMon.ps1 -Days 1 -Username 'admin;guest;user'
```

### -Format
**Type:** `String`
**Default:** `Table`
**Allowed Values:** `Table`, `List`, `Json`, `Csv`, `Xml`, `Html`, `Yaml`, `Markdown`
**Required:** `false`

Output format for results.

```powershell
# Table format (default)
.\1st-RDPMon.ps1 -Days 1 -Format Table | Out-Host

# JSON export
.\1st-RDPMon.ps1 -Days 1 -Format Json | Out-File './report.json'

# CSV export
.\1st-RDPMon.ps1 -Days 1 -Format Csv | Out-File './report.csv'

# HTML report
.\1st-RDPMon.ps1 -Days 1 -Format Html | Out-File './report.html'
```

### -OutputPath
**Type:** `String`
**Default:** `Current directory`
**Required:** `false`

Target path for report files. Can specify filename or directory.

```powershell
# Save to specific directory
.\1st-RDPMon.ps1 -Days 1 -Format Html -OutputPath 'C:\\Reports\\'

# Save with specific filename
.\1st-RDPMon.ps1 -Days 1 -Format Html -OutputPath 'C:\\Reports\\rdp-report.html'

# Network path
.\1st-RDPMon.ps1 -Days 1 -Format Html -OutputPath '\\\\FileServer\\Reports\\'
```

### -Database
**Type:** `String`
**Default:** `.\\RDPMon.db`
**Required:** `false`

Path to LiteDB database file.

```powershell
# Default database
.\1st-RDPMon.ps1 -Days 1

# Alternate database location
.\1st-RDPMon.ps1 -Days 1 -Database 'C:\\Data\\RDPAnalysis.db'

# Network database
.\1st-RDPMon.ps1 -Days 1 -Database '\\\\FileServer\\Databases\\RDPMon.db'
```

### -Verbose
**Type:** `SwitchParameter`
**Default:** `false`
**Required:** `false`

Enable verbose output for debugging and detailed logging.

```powershell
# Run with verbose output
.\1st-RDPMon.ps1 -Days 1 -Verbose

# Capture verbose output
.\1st-RDPMon.ps1 -Days 1 -Verbose 4>&1 | Tee-Object './verbose.log'
```

### -Help
**Type:** `SwitchParameter`
**Default:** `false`
**Required:** `false`

Display complete help information.

```powershell
# Show help
.\1st-RDPMon.ps1 -Help

# Show detailed help
.\1st-RDPMon.ps1 -Help | More

# Show help with examples
Get-Help .\1st-RDPMon.ps1 -Detailed
```

## Common Command Examples

### Analyze Last 7 Days
```powershell
.\1st-RDPMon.ps1 -Days 7
```

### Find All Attacks
```powershell
.\1st-RDPMon.ps1 -Days 7 -Type Attack | Format-Table
```

### Block Attacking IPs
```powershell
$attacks = .\1st-RDPMon.ps1 -Days 1 -Type Attack
$attackIPs = $attacks | Select-Object -ExpandProperty IPAddress -Unique
$attackIPs | Out-File './blocklist.txt'
```

### Generate Daily Report
```powershell
.\1st-RDPMon.ps1 -Days 1 -Format Html -OutputPath './daily-report.html'
Start-Process './daily-report.html'
```

### Export to CSV for Analysis
```powershell
.\1st-RDPMon.ps1 -Days 30 -Format Csv -OutputPath './monthly-report.csv'
```

### Find Specific User Activity
```powershell
.\1st-RDPMon.ps1 -Days 7 -Username 'administrator'
```

### Monitor Specific Subnet
```powershell
.\1st-RDPMon.ps1 -Days 1 -IPAddress '192.168.1.0/24'
```

## Parameter Combinations

### Most Restrictive (Highest Priority)
```powershell
# Find attack attempts from specific IP targeting specific user
.\1st-RDPMon.ps1 -Days 7 -Type Attack -IPAddress '203.0.113.45' -Username 'admin*'
```

### Moderate Filtering
```powershell
# Find all attacks from external networks in the last week
.\1st-RDPMon.ps1 -Days 7 -Type Attack -IPAddress '!192.168.*'
```

### Least Restrictive (Broadest Scope)
```powershell
# Analyze everything from last 30 days
.\1st-RDPMon.ps1 -Days 30
```

## Output Formats Comparison

| Format | Best For | File Size | Readability | Automation |
|--------|----------|-----------|-------------|-----------|
| Table | Console review | N/A | High | Low |
| List | Detailed view | N/A | Medium | Low |
| Json | API/Automation | Medium | Low | High |
| Csv | Excel/Analysis | Small | Medium | High |
| Xml | Data interchange | Large | Low | High |
| Html | Web reports | Large | High | Low |
| Yaml | Configuration | Small | High | Medium |
| Markdown | Documentation | Small | High | Low |

## Piping and Advanced Usage

### Filter and Count
```powershell
$result = .\1st-RDPMon.ps1 -Days 7
$result | Where-Object { $_.Type -eq 'Attack' } | Measure-Object | Select-Object -ExpandProperty Count
```

### Group and Sort
```powershell
$result = .\1st-RDPMon.ps1 -Days 7 -Type Attack
$result | Group-Object -Property IPAddress | Sort-Object -Property Count -Descending
```

### Export Multiple Formats
```powershell
$result = .\1st-RDPMon.ps1 -Days 1
$result | Export-Csv './report.csv' -NoTypeInformation
$result | ConvertTo-Json | Out-File './report.json'
$result | ConvertTo-Html | Out-File './report.html'
```

---

**Related Pages**: [Filtering Guide](Filtering-Guide) | [Output Formats](Output-Formats) | [Quick Start Tutorial](Quick-Start-Tutorial)

**Last Updated**: January 2026