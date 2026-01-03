# Frequently Asked Questions (FAQ)

## Installation & Setup

### Q: What's the minimum PowerShell version required?
**A:** PowerShell 7.5 or higher. You can check your version with:
```powershell
$PSVersionTable.PSVersion
```
Download the latest version from [PowerShell Releases](https://github.com/PowerShell/PowerShell/releases).

### Q: Does 1st-RDPMon work on Windows 10/11?
**A:** Yes! Windows 10/11 are fully supported. The tool requires administrator privileges to read RDP event logs.

### Q: Where do I get LiteDB.dll?
**A:** Download LiteDB from [NuGet.org](https://www.nuget.org/packages/LiteDB) version 5.0 or later. Extract the DLL file and place it in your RDPMon working directory.

### Q: Can I install 1st-RDPMon to a network share?
**A:** Yes, but performance may be affected. For best results, use a local drive. Network installation is suitable for read-only scenarios.

### Q: Do I need domain admin rights?
**A:** No. Local administrator privileges on the target machine are sufficient to read RDP event logs.

## Usage & Analysis

### Q: Why am I getting no results?
**A:** Check these things:
1. Are RDP events being logged? Run: `Get-WinEvent -LogName Security -MaxEvents 1`
2. Have there been any RDP connections recently? Check your server's RDP activity.
3. Try analyzing a longer time period: `.\1st-RDPMon.ps1 -Days 7`
4. Ensure you're running PowerShell as Administrator

### Q: How accurate is the Attack/Legit classification?
**A:** The classification uses threat intelligence patterns and heuristics. It's designed to catch obvious attacks (brute-force attempts, suspicious usernames) but may have false positives/negatives. Always review results manually for critical decisions.

### Q: Can I analyze remote servers?
**A:** Not directly through 1st-RDPMon, but you can:
1. Copy the script to the remote server and run it remotely via PowerShell remoting
2. Set up scheduled tasks on remote servers to generate reports
3. Use SIEM integration for centralized monitoring

### Q: What do the exit codes mean?
**A:** See the [Error Codes](Error-Codes) page for complete documentation.

### Q: Can I filter by date range?
**A:** Yes, use the `-Days` parameter:
```powershell
.\1st-RDPMon.ps1 -Days 7    # Last 7 days
.\1st-RDPMon.ps1 -Days 30   # Last 30 days
```

## Database & Data

### Q: Where is the RDPMon.db file stored?
**A:** By default, in the same directory where you run the script. You can specify a different location with the `-Database` parameter:
```powershell
.\1st-RDPMon.ps1 -Database 'C:\\Data\\RDPMon.db'
```

### Q: How large does the database grow?
**A:** Depends on RDP activity. Typically 10-50MB for a busy server over a month. You can check:
```powershell
(Get-Item '.\\RDPMon.db').Length / 1MB
```

### Q: Can I have multiple databases?
**A:** Yes! Create separate directories with different database files:
```powershell
# Server 1 analysis
.\1st-RDPMon.ps1 -Database 'C:\\Databases\\Server1.db'

# Server 2 analysis  
.\1st-RDPMon.ps1 -Database 'C:\\Databases\\Server2.db'
```

### Q: How do I backup the database?
**A:** Simple file copy:
```powershell
Copy-Item '.\\RDPMon.db' '.\\RDPMon.db.backup'
```

### Q: Can I delete old data to reduce database size?
**A:** Yes. See [Backup & Recovery](Backup-Recovery) for archiving and pruning strategies.

## Reporting & Export

### Q: What export formats are available?
**A:** Table, List, JSON, CSV, XML, HTML, YAML, Markdown. See [Output Formats](Output-Formats) for details.

### Q: Can I create custom reports?
**A:** Yes! Export as JSON or CSV and process with other tools:
```powershell
$data = .\1st-RDPMon.ps1 -Days 1 -Format Json | ConvertFrom-Json
# Process $data with PowerShell, Excel, etc.
```

### Q: How do I generate HTML reports?
**A:** 
```powershell
.\1st-RDPMon.ps1 -Days 1 -Format Html -OutputPath './report.html'
Start-Process './report.html'
```

### Q: Can I schedule daily reports?
**A:** Yes, see [Enterprise Deployment](Enterprise-Deployment) for scheduled task setup.

## Performance & Optimization

### Q: The script is running slowly. How do I speed it up?
**A:** Try these optimizations:
1. Reduce the `-Days` parameter
2. Filter by `-Type` to get only what you need
3. Use filters for IP or username to narrow results
4. Use local (not network) database

See [Performance Tuning](Performance-Tuning) for more details.

### Q: How many events can RDPMon handle?
**A:** Typically 100,000+ events comfortably. Performance depends on your system specs. Larger datasets benefit from filtering.

### Q: Can I run multiple instances simultaneously?
**A:** Not recommended for the same database. If you need parallel processing, use separate database files.

## Security & Compliance

### Q: Is the data encrypted in the database?
**A:** No. If you need encryption, apply OS-level encryption (BitLocker) to the drive containing the database.

### Q: Can I restrict access to reports?
**A:** Yes, through NTFS permissions:
```powershell
# Set read-only for reports
icacls 'C:\\Reports' /grant 'Users:R' /inheritance:r
```

### Q: Is 1st-RDPMon compliant with [GDPR/HIPAA/SOC2]?
**A:** RDPMon itself stores raw event data. Compliance depends on your environment and how you handle the data. Consult your compliance officer.

### Q: Can I audit who runs the analysis?
**A:** Yes, Windows event logs track PowerShell script execution. Enable PowerShell logging in Group Policy.

## Troubleshooting

### Q: I get "ExecutionPolicy" errors
**A:** Run this once:
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### Q: "LiteDB.dll not found" error
**A:** Download LiteDB.dll and place it in the same directory as 1st-RDPMon.ps1:
1. Go to https://www.nuget.org/packages/LiteDB
2. Download the package
3. Extract LiteDB.dll
4. Copy to your RDPMon directory

### Q: "Access denied" to event logs
**A:** PowerShell must run as Administrator:
```powershell
Start-Process powershell -Verb RunAs
```

### Q: "Database is locked" error
**A:** The database is being used by another process:
```powershell
# Close all PowerShell windows accessing the database
# Wait a few seconds
# Try again
.\1st-RDPMon.ps1 -Days 1
```

### Q: The script crashed. How do I recover?
**A:** Check the database:
```powershell
# Test database integrity
Test-Path '.\\RDPMon.db'

# If corrupted, rename and start fresh
Rename-Item '.\\RDPMon.db' '.\\RDPMon.db.old'
.\1st-RDPMon.ps1 -Days 1
```

## Getting Help

### Q: Where can I report bugs?
**A:** [GitHub Issues](https://github.com/paulmann/1st-RDPMon/issues) - Please include:
- PowerShell version
- Windows version
- Error message
- Steps to reproduce

### Q: Can I request new features?
**A:** Yes! Open a [GitHub Issue](https://github.com/paulmann/1st-RDPMon/issues) or [Discussion](https://github.com/paulmann/1st-RDPMon/discussions).

### Q: Is there professional support available?
**A:** For commercial support and consulting, contact: mid1977@gmail.com

### Q: Where can I discuss with other users?
**A:** [GitHub Discussions](https://github.com/paulmann/1st-RDPMon/discussions) - Share experiences and best practices!

## Advanced Questions

### Q: Can I integrate with SIEM systems (Splunk, Azure Sentinel, etc.)?
**A:** Yes, through:
1. CSV/JSON export
2. Log forwarding tools (Fluentd, Logstash)
3. REST API integrations

See [Enterprise Deployment](Enterprise-Deployment).

### Q: How do I create custom threat intelligence rules?
**A:** Export to JSON, process with PowerShell, and create firewall rules. See examples in [IP Banning Mechanisms](IP-Banning).

### Q: Can I contribute to 1st-RDPMon?
**A:** Yes! See the [Contributing Guide](Contributing) on GitHub.

---

**Can't find your answer?** 
- Check the [Troubleshooting](Troubleshooting) guide
- Read [Command Reference](Command-Reference) for parameter details
- Open a [GitHub Discussion](https://github.com/paulmann/1st-RDPMon/discussions)
- Email: mid1977@gmail.com

**Last Updated**: January 2026