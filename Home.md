# 1st-RDPMon Documentation

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT) [![PowerShell 7.5+](https://img.shields.io/badge/PowerShell-7.5%2B-blue)](https://www.powershellgallery.com/) [![Windows](https://img.shields.io/badge/Platform-Windows-informational)](https://www.microsoft.com/windows) [![LiteDB](https://img.shields.io/badge/Database-LiteDB-brightgreen)](https://www.litedb.org/)

## 🚀 Welcome to 1st-RDPMon

1st-RDPMon is an enterprise-grade PowerShell security analyzer for Remote Desktop Protocol (RDP) authentication monitoring. This powerful tool provides comprehensive analysis of RDP login events, threat detection, and automated IP banning mechanisms with multi-format reporting capabilities.

### 📋 Key Features

- **Real-time RDP Event Analysis**: Monitor and analyze Windows RDP authentication logs
- **LiteDB Integration**: Persistent data storage for historical analysis and trend detection
- **Threat Classification**: Automatic categorization of login attempts (Attack/Legit/Unknown)
- **Multiple Export Formats**: Table, JSON, CSV, XML, HTML, YAML, Markdown
- **Interactive HTML Reports**: Professional visual reports with filtering and drill-down capabilities
- **IP Banning Automation**: Manual and automated firewall rule management
- **Advanced Filtering**: CIDR notation, wildcard matching, time-based queries
- **Performance Optimized**: Efficiently handles large-scale datasets

---

## 📚 Documentation Structure

### 🏁 Getting Started
1. **[Installation Guide](Installation-Guide)** - Prerequisites, deployment methods, and setup verification
2. **[Quick Start Tutorial](Quick-Start-Tutorial)** - Your first RDP analysis in 5 minutes
3. **[Basic Examples](Basic-Examples)** - Console analysis, exports, and common tasks

### ⚙️ Core Concepts
4. **[Architecture Overview](Architecture-Overview)** - System design, components, and data flow
5. **[Database Structure](Database-Structure)** - LiteDB schema, collections, and relationships
6. **[Output Formats](Output-Formats)** - Available export formats and customization options
7. **[Backup & Recovery](Backup-Recovery)** - Data protection, export, and emergency procedures

### 🔧 Usage & Configuration
8. **[Command Reference](Command-Reference)** - Complete parameter listing and syntax
9. **[Filtering Guide](Filtering-Guide)** - Type filtering, IP patterns, time ranges
10. **[Pattern Matching](Pattern-Matching)** - IP, username, and connection classification
11. **[Environment Setup](Environment-Setup)** - Execution policy, privileges, permissions

### 🛡️ Advanced Topics
12. **[IP Banning Mechanisms](IP-Banning)** - Firewall integration and blocklist management
13. **[Performance Tuning](Performance-Tuning)** - Optimization for large datasets
14. **[Security Hardening](Security-Hardening)** - Read-only access, audit trails, compliance
15. **[Enterprise Deployment](Enterprise-Deployment)** - Automation, scheduled tasks, SIEM integration

### 📖 Reference & Support
16. **[FAQ](FAQ)** - Frequently asked questions and best practices
17. **[Troubleshooting](Troubleshooting)** - Common issues and solutions
18. **[Error Codes](Error-Codes)** - Exit codes and error message catalog
19. **[Compatibility Matrix](Compatibility)** - System requirements and version support

### 🤝 Community
20. **[Contributing Guide](Contributing)** - Code standards and contribution process
21. **[Code of Conduct](Code-of-Conduct)** - Community guidelines
22. **[Support Channels](Support)** - Where to get help

---

## 🎯 Quick Navigation

**Beginner?** Start here → [Installation Guide](Installation-Guide) → [Quick Start Tutorial](Quick-Start-Tutorial)

**Need help?** → [FAQ](FAQ) → [Troubleshooting](Troubleshooting)

**Looking for details?** → [Command Reference](Command-Reference) → [Database Structure](Database-Structure)

**Advanced user?** → [Performance Tuning](Performance-Tuning) → [Enterprise Deployment](Enterprise-Deployment)

---

## 📦 System Requirements

- **Operating System**: Windows 7 SP1 or later (Windows 10/11 recommended)
- **PowerShell**: Version 7.5 or higher
- **RAM**: Minimum 2GB (4GB+ for large datasets)
- **Storage**: 500MB free space for database and reports
- **LiteDB**: Version 5.0 or later
- **Administrator privileges**: Required for RDP event log access

---

## ⚡ Getting Started Quickly

### Installation (One-liner)
```powershell
Add-Type -Path 'C:\path\to\LiteDB.dll'; & '1st-RDPMon.ps1'
```

### First Analysis
```powershell
# Analyze RDP events from the last 24 hours
$result = & .\1st-RDPMon.ps1 -Days 1

# Display results in table format
$result | Format-Table -AutoSize

# Export to HTML report
$result | Export-Html -Path './report.html'
```

---

## 📝 Version Information

| Component | Version | Status |
|-----------|---------|--------|
| 1st-RDPMon | Latest | ![Active](https://img.shields.io/badge/status-active-brightgreen) |
| PowerShell | 7.5+ | Required |
| LiteDB | 5.0+ | Required |
| Windows | 7 SP1+ | Supported |

---

## 🔗 Quick Links

- **GitHub Repository**: [paulmann/1st-RDPMon](https://github.com/paulmann/1st-RDPMon)
- **Report Issues**: [GitHub Issues](https://github.com/paulmann/1st-RDPMon/issues)
- **Discussions**: [GitHub Discussions](https://github.com/paulmann/1st-RDPMon/discussions)
- **Email Support**: mid1977@gmail.com

---

## 📄 License

This project is licensed under the MIT License. See the LICENSE file in the main repository for details.

---

**Last Updated**: January 2026

**Maintainer**: [Mikhail Dvonetkin](https://github.com/paulmann)