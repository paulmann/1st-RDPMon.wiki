# Database Structure

## Overview

RDPMon uses LiteDB for persistent data storage. LiteDB is a lightweight, serverless document database that works well for local file storage.

## Collections

### Addr Collection
Stores IP address information and classification.

**Fields:**
- `_id`: Unique identifier
- `IPAddress`: IP address string
- `Type`: Classification (Attack, Legit, Unknown)
- `FirstSeen`: First occurrence timestamp
- `LastSeen`: Most recent occurrence
- `Count`: Total occurrences

### Session Collection
Stores individual login session information.

**Fields:**
- `_id`: Unique identifier
- `SessionID`: Windows session ID
- `Username`: Login username
- `IPAddress`: Source IP address
- `Timestamp`: Event time
- `Success`: Boolean success status
- `EventID`: Windows event code (4624/4625)

### Prop Collection
Stores property/metadata information.

**Fields:**
- `_id`: Unique identifier
- `Key`: Property name
- `Value`: Property value
- `LastUpdated`: Timestamp

## Database Files

**Location:** By default in the same directory as the script.

**Filename:** `RDPMon.db`

**Size:** Typically 10-50MB depending on volume

## Maintenance

### Backup
```powershell
Copy-Item '.\\RDPMon.db' '.\\RDPMon.db.backup'
```

### Restore
```powershell
Copy-Item '.\\RDPMon.db.backup' '.\\RDPMon.db'
```

### Repair Corrupted Database
```powershell
Rename-Item '.\\RDPMon.db' '.\\RDPMon.db.old'
.\\1st-RDPMon.ps1 -Days 1  # Creates new database
```

---

**Last Updated**: January 2026