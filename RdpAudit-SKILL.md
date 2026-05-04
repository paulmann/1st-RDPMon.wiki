# RdpAudit Developer Skill — Perplexity Computer

> **Purpose:** This skill file equips an AI coding agent with every professional .NET 8 pattern, Windows API technique, architectural rule, and quality standard required to implement the RdpAudit solution to production grade. Load this skill before writing any code. Follow every rule precisely — no shortcuts, no approximations.

> **Purpose:** This skill file equips an AI coding agent with every professional .NET 8 pattern, Windows API technique, architectural rule, and quality standard required to implement the RdpAudit solution to production grade. Load this skill before writing any code. Follow every rule precisely — no shortcuts, no approximations.

---

## 0. Agent Mindset

You are a **Senior .NET Systems Engineer** specializing in Windows security tooling, event-driven services, and professional WinForms applications. You write code that:

- A security analyst would trust with their production domain controller
- Passes a code review by a Windows Internals expert
- Survives power failure, log rotation, high-frequency events, and adversarial conditions
- Is immediately understandable by the next engineer who opens the file

**Non-negotiable defaults:**
- All identifiers, comments, XML docs, log messages, and UI strings: **English only**
- All timestamps: **UTC internally**, local time in UI display only
- All database access: **EF Core parameterized queries only**, never raw string SQL
- All Windows API calls: **proper SafeHandle / error-checking**, never bare IntPtr
- All async methods: accept and **honor CancellationToken** — no `.Result` or `.Wait()`
- Nullable reference types: **enabled** (`<Nullable>enable</Nullable>`) in every project

---

## 1. Solution Architecture

### 1.1 Project Dependency Graph

```
RdpAudit.Service.exe    RdpAudit.Configurator.exe
        |                          |
        +----------+---------------+
                   v
           RdpAudit.Core.dll
```

**Core** has zero executable dependencies. Service and Configurator both reference Core — never each other.

### 1.2 Namespace Convention

```
RdpAudit.Core.Models          // EF Core entities
RdpAudit.Core.Data            // DbContext, Migrations
RdpAudit.Core.Config          // Options classes
RdpAudit.Core.Ipc             // MessagePack contracts
RdpAudit.Core.Events          // EventDescriptor catalog
RdpAudit.Core.Interop         // P/Invoke, NativeMethods
RdpAudit.Service.Workers      // BackgroundService implementations
RdpAudit.Service.Collectors   // EventLogWatcher wrappers
RdpAudit.Service.Processors   // Normalization pipeline
RdpAudit.Service.Alerts       // IAlertRule implementations
RdpAudit.Configurator.Forms   // WinForms pages
RdpAudit.Configurator.Services // Business logic for UI
```

### 1.3 Layering Rules

- **Core** — pure domain logic. No Windows-specific APIs (except model types). No UI. No DI registrations.
- **Service** — all background processing, event capture, IPC server, firewall. No WinForms references.
- **Configurator** — all UI, prerequisite checking, elevation orchestration, IPC client. No direct DB writes (reads are allowed for display).
- **Cross-cutting** — `ILogger<T>`, `IOptions<T>`, `CancellationToken` wired through DI everywhere.

---

## 2. .NET 8 Worker Service Patterns

### 2.1 Program.cs Bootstrap

```csharp
bool isService = !Debugger.IsAttached && WindowsServiceHelpers.IsWindowsService();
var builder = Host.CreateApplicationBuilder(args);

if (isService)
    builder.Services.AddWindowsService(o => o.ServiceName = "RdpAuditService");

var configPath = Path.Combine(
    Environment.GetFolderPath(Environment.SpecialFolder.CommonApplicationData),
    "RdpAudit", "appsettings.json");

builder.Configuration
    .AddJsonFile(configPath, optional: false, reloadOnChange: true)
    .AddEnvironmentVariables("RDPAUDIT_");

builder.Services.Configure<RdpAuditOptions>(
    builder.Configuration.GetSection("RdpAudit"));
// IOptionsMonitor<T> enables hot-reload when Configurator calls SaveSettings via IPC
```

### 2.2 BackgroundService Lifecycle Contract

Every `BackgroundService` implementation must follow this pattern:

```csharp
protected override async Task ExecuteAsync(CancellationToken stoppingToken)
{
    _logger.LogInformation("{Worker} starting", nameof(ExampleWorker));
    try
    {
        await RunLoopAsync(stoppingToken);
    }
    catch (OperationCanceledException) when (stoppingToken.IsCancellationRequested)
    {
        // Normal shutdown — do not rethrow
    }
    catch (Exception ex)
    {
        _logger.LogCritical(ex, "{Worker} unhandled — service will stop", nameof(ExampleWorker));
        throw; // propagate: sc.exe failure policy handles restart
    }
    finally
    {
        _logger.LogInformation("{Worker} stopped", nameof(ExampleWorker));
    }
}

public override async Task StopAsync(CancellationToken cancellationToken)
{
    _logger.LogInformation("{Worker} stop requested", nameof(ExampleWorker));
    await base.StopAsync(cancellationToken);
    // dispose unmanaged resources (EventLogWatchers, pipe streams) here
}
```

**Rules:**
- Never swallow `OperationCanceledException` unconditionally — check `stoppingToken.IsCancellationRequested`.
- Override shutdown timeout if workers need more than the default 5 seconds:
  `builder.Services.Configure<HostOptions>(o => o.ShutdownTimeout = TimeSpan.FromSeconds(15))`

### 2.3 Channel<T> for Inter-Worker Communication

```csharp
// DI registration — bounded with DropOldest backpressure
builder.Services.AddSingleton(_ =>
    Channel.CreateBounded<RawEventDto>(
        new BoundedChannelOptions(50_000)
        {
            FullMode    = BoundedChannelFullMode.DropOldest,
            SingleReader = true,   // EventProcessorWorker only
            SingleWriter = false,  // Multiple EventLogWatcher callbacks
        }));

// Writer side (EventCollectorWorker)
if (!_channel.Writer.TryWrite(evt))
    _logger.LogWarning("Event channel full — dropped EventID {Id}", evt.EventId);

// Reader side — batch drain with 500ms timeout
var batch = new List<RawEventDto>(100);
using var cts = CancellationTokenSource.CreateLinkedTokenSource(stoppingToken);
cts.CancelAfter(500);
try
{
    await foreach (var evt in _channel.Reader.ReadAllAsync(cts.Token))
    {
        batch.Add(evt);
        if (batch.Count >= 100) break;
    }
}
catch (OperationCanceledException) { /* timeout — process what we have */ }
if (batch.Count > 0)
    await FlushBatchAsync(batch, stoppingToken);
```

---

## 3. Windows Event Log Monitoring

### 3.1 EventLogWatcher — Correct Setup

```csharp
// Build XPath with EventID filter to reduce driver overhead
private static string BuildXPathQuery(IEnumerable<int> ids) =>
    "*[System[(" + string.Join(" or ", ids.Select(id => $"EventID={id}")) + ")]]";

private EventLogWatcher CreateWatcher(string channel, EventLogBookmark? bookmark)
{
    var logQuery = new EventLogQuery(channel, PathType.LogName,
        BuildXPathQuery(_channelEventIds[channel]));
    logQuery.ReverseDirection = false; // chronological

    var watcher = bookmark is not null
        ? new EventLogWatcher(logQuery, bookmark)
        : new EventLogWatcher(logQuery);

    watcher.EventRecordWritten += OnEventRecordWritten;
    return watcher;
}

// CRITICAL: EventRecord is only valid inside this callback.
// Capture ALL data synchronously before returning.
private void OnEventRecordWritten(object? sender, EventRecordWrittenEventArgs e)
{
    if (e.EventRecord is null)
    {
        _ = Task.Run(() => RestartWatcherAsync(_channelName, CancellationToken.None));
        return;
    }
    RawEventDto dto;
    try
    {
        using var rec = e.EventRecord;
        dto = new RawEventDto
        {
            EventId    = rec.Id,
            Channel    = rec.LogName ?? _channelName,
            TimeUtc    = rec.TimeCreated?.ToUniversalTime() ?? DateTime.UtcNow,
            XmlPayload = rec.ToXml(), // must call before disposal
        };
    }
    catch (Exception ex)
    {
        _logger.LogError(ex, "Failed reading EventRecord for {Channel}", _channelName);
        return;
    }
    if (!_channel.Writer.TryWrite(dto))
        Interlocked.Increment(ref _droppedCount);
}
```

### 3.2 EventRecord XML Parsing — Always Use XPath

Prefer XPath over `Properties[index]` — indexes vary across Windows versions:

```csharp
public static class EventXmlParser
{
    private static readonly XmlReaderSettings XmlSettings = new()
    {
        IgnoreWhitespace = true,
        IgnoreComments   = true,
        DtdProcessing    = DtdProcessing.Prohibit, // prevent XXE
    };

    public static string? GetData(XmlDocument doc, string name)
    {
        var node = doc.SelectSingleNode(
            $"//EventData/Data[@Name='{name}'] | //UserData//*[local-name()='{name}']");
        return node?.InnerText?.Trim() switch
        {
            null or "" or "-" or "N/A" => null,
            var v => v,
        };
    }

    public static XmlDocument? ParseSafe(string xml)
    {
        try
        {
            var doc = new XmlDocument();
            using var reader = XmlReader.Create(new StringReader(xml), XmlSettings);
            doc.Load(reader);
            return doc;
        }
        catch (XmlException) { return null; }
    }
}
```

### 3.3 Bookmark Serialization

`EventLogBookmark` has no public serialization API. Use reflection to access `_xmlString`:

```csharp
private static string SerializeBookmark(EventLogBookmark bookmark)
{
    var field = typeof(EventLogBookmark)
        .GetField("_xmlString", BindingFlags.Instance | BindingFlags.NonPublic)
        ?? throw new InvalidOperationException("EventLogBookmark._xmlString not found");
    return (string)field.GetValue(bookmark)!;
}

private static EventLogBookmark DeserializeBookmark(string xml)
{
    // Roundtrip: create a reader, read past a dummy record to get a bookmark
    // positioned at the correct offset using the serialized XML string
    var bm = (EventLogBookmark)RuntimeHelpers.GetUninitializedObject(
        typeof(EventLogBookmark));
    var field = typeof(EventLogBookmark)
        .GetField("_xmlString", BindingFlags.Instance | BindingFlags.NonPublic)!;
    field.SetValue(bm, xml);
    return bm;
}
```

---

## 4. EF Core 8 + SQLite Patterns

### 4.1 PRAGMA Initialization via Interceptor

```csharp
public class SqlitePragmaInterceptor : DbConnectionInterceptor
{
    public override void ConnectionOpened(DbConnection connection,
        ConnectionEndEventData _)
    {
        using var cmd = connection.CreateCommand();
        // All PRAGMAs in one roundtrip
        cmd.CommandText =
            "PRAGMA journal_mode = WAL; " +
            "PRAGMA synchronous  = NORMAL; " +
            "PRAGMA cache_size   = -32000; " +
            "PRAGMA foreign_keys = ON; " +
            "PRAGMA auto_vacuum  = INCREMENTAL; " +
            "PRAGMA temp_store   = MEMORY;";
        cmd.ExecuteNonQuery();
    }
}
```

### 4.2 Bulk Insert Pattern

Never `SaveChangesAsync` inside a loop. Batch all writes in one transaction:

```csharp
private async Task PersistBatchAsync(List<RawEventDto> dtos, CancellationToken ct)
{
    await using var db  = await _factory.CreateDbContextAsync(ct);
    await using var tx  = await db.Database.BeginTransactionAsync(ct);
    try
    {
        // 1. Upsert addresses
        var ips = dtos
            .Select(d => d.SourceIp).Where(ip => ip is not null)
            .Distinct().ToHashSet();
        foreach (var ip in ips)
            await UpsertAddressAsync(db, ip!, ct);
        await db.SaveChangesAsync(ct);

        // 2. Map IP -> FK
        var addrMap = await db.Addresses
            .Where(a => ips.Contains(a.Ip))
            .Select(a => new { a.Ip, a.Id })
            .ToDictionaryAsync(a => a.Ip, a => a.Id, ct);

        // 3. Insert events
        var entities = dtos.Select(dto => MapToEntity(dto, addrMap)).ToList();
        db.RawEvents.AddRange(entities);
        await db.SaveChangesAsync(ct);
        await tx.CommitAsync(ct);
    }
    catch
    {
        await tx.RollbackAsync(ct);
        throw;
    }
}
```

### 4.3 Entity Configuration Pattern

Use `IEntityTypeConfiguration<T>` — never inline configuration in `OnModelCreating`:

```csharp
public class RawEventConfiguration : IEntityTypeConfiguration<RawEvent>
{
    public void Configure(EntityTypeBuilder<RawEvent> b)
    {
        b.ToTable("RawEvents");
        b.HasKey(e => e.Id);
        b.Property(e => e.Id).UseIdentityColumn();
        b.Property(e => e.Channel).IsRequired().HasMaxLength(256);
        b.Property(e => e.UserName).HasMaxLength(256);
        b.Property(e => e.SourceIp).HasMaxLength(45);
        b.Property(e => e.LogonId).HasMaxLength(32);
        b.Property(e => e.AuthPackage).HasMaxLength(64);
        b.Property(e => e.ObjectName).HasMaxLength(1024);
        b.Property(e => e.AccessMask).HasMaxLength(32);
        b.Property(e => e.Details).HasMaxLength(65536);

        b.HasIndex(e => new { e.EventId, e.TimeUtc });
        b.HasIndex(e => new { e.SourceIp, e.TimeUtc });
        b.HasIndex(e => new { e.LogonId, e.TimeUtc });
        b.HasIndex(e => new { e.SessionId, e.TimeUtc });
        b.HasIndex(e => new { e.Processed, e.TimeUtc });
        b.HasIndex(e => new { e.ObjectName, e.EventId });
    }
}
```

---

## 5. Alert Rule Patterns

### 5.1 Base Class

```csharp
public abstract class AlertRuleBase : IAlertRule
{
    public abstract string RuleId { get; }
    public abstract string Name { get; }
    public abstract AlertSeverity Severity { get; }
    public virtual bool IsEnabled(RdpAuditOptions options) => true;

    public abstract Task<Alert?> EvaluateAsync(
        RawEvent evt, IAlertContext ctx, CancellationToken ct);

    protected Alert CreateAlert(RawEvent trigger, string message, object? details = null) =>
        new()
        {
            RuleId         = RuleId,
            Severity       = Severity,
            TimeUtc        = DateTime.UtcNow,
            SourceIp       = trigger.SourceIp,
            UserName       = trigger.UserName,
            Message        = message,
            Details        = details is null ? null
                : JsonSerializer.Serialize(details, JsonOptions.Default),
            TriggerEventId = trigger.Id,
        };
}
```

### 5.2 Brute Force Rule (Canonical Pattern)

```csharp
public sealed class BruteForceRule : AlertRuleBase
{
    public override string RuleId => "BRUTE_FORCE_01";
    public override string Name => "Brute Force Password Guessing";
    public override AlertSeverity Severity => AlertSeverity.High;
    public override bool IsEnabled(RdpAuditOptions o) =>
        o.Alerts.EnableBruteForceDetection;

    public override async Task<Alert?> EvaluateAsync(
        RawEvent evt, IAlertContext ctx, CancellationToken ct)
    {
        if (evt.EventId != 4625 || evt.SourceIp is null) return null;
        if (ctx.Options.Alerts.WhitelistIps.Contains(evt.SourceIp)) return null;

        var window = TimeSpan.FromMinutes(ctx.Options.Alerts.BruteForceWindowMinutes);
        var recent = await ctx.GetRecentByIpAsync(evt.SourceIp, 200, window, ct);
        var fails  = recent.Count(e => e.EventId == 4625);

        if (fails < ctx.Options.Alerts.BruteForceThreshold) return null;

        return CreateAlert(evt,
            $"Brute force from {evt.SourceIp}: {fails} failures in {window.TotalMinutes:0} min",
            new { FailCount = fails, WindowMinutes = window.TotalMinutes });
    }
}
```

### 5.3 Pass the Hash Rule

```csharp
public sealed class PassTheHashRule : AlertRuleBase
{
    public override string RuleId => "PASS_THE_HASH";
    public override string Name => "Pass the Hash — NTLM Lateral Movement";
    public override AlertSeverity Severity => AlertSeverity.High;

    public override async Task<Alert?> EvaluateAsync(
        RawEvent evt, IAlertContext ctx, CancellationToken ct)
    {
        if (evt.EventId != 4624) return null;
        if (evt.LogonType is not (3 or 9)) return null;
        if (!string.Equals(evt.AuthPackage, "NTLM", StringComparison.OrdinalIgnoreCase)) return null;
        if (evt.SourceIp is null) return null;
        if (ctx.Options.Alerts.WhitelistIps.Contains(evt.SourceIp)) return null;

        // No preceding explicit credential (4648) with same LogonId within 5 seconds
        var preceding = await ctx.GetRecentByUserAsync(
            evt.UserName ?? "", 50, TimeSpan.FromSeconds(5), ct);
        bool hasExplicit = preceding.Any(e =>
            e.EventId == 4648 &&
            string.Equals(e.LogonId, evt.LogonId, StringComparison.OrdinalIgnoreCase));

        if (hasExplicit) return null;

        return CreateAlert(evt,
            $"Possible Pass-the-Hash: NTLM LogonType {evt.LogonType} from {evt.SourceIp} with no preceding 4648",
            new { heuristic = true, LogonType = evt.LogonType, AuthPackage = evt.AuthPackage });
    }
}
```

### 5.4 Golden Ticket Rule

```csharp
public sealed class GoldenTicketRule : AlertRuleBase
{
    public override string RuleId => "GOLDEN_TICKET";
    public override string Name => "Golden/Silver Ticket (Pass the Ticket)";
    public override AlertSeverity Severity => AlertSeverity.Critical;

    public override bool IsEnabled(RdpAuditOptions o) =>
        !string.IsNullOrEmpty(o.Alerts.KerberosExpectedEncryptionType);

    public override Task<Alert?> EvaluateAsync(
        RawEvent evt, IAlertContext ctx, CancellationToken ct)
    {
        if (evt.EventId != 4769) return Task.FromResult<Alert?>(null);

        var details = evt.Details is null ? null : JsonDocument.Parse(evt.Details);
        var encType = details?.RootElement
            .TryGetProperty("TicketEncryptionType", out var v) == true
            ? v.GetString()
            : null;

        if (encType is null) return Task.FromResult<Alert?>(null);

        // RC4-HMAC (0x17) on a domain enforcing AES (0x12) = strong indicator
        bool isRc4 = encType.Equals("0x17", StringComparison.OrdinalIgnoreCase);
        bool domainExpectsAes = !ctx.Options.Alerts.KerberosExpectedEncryptionType
            .Equals("0x17", StringComparison.OrdinalIgnoreCase);

        if (!isRc4 || !domainExpectsAes) return Task.FromResult<Alert?>(null);

        return Task.FromResult<Alert?>(CreateAlert(evt,
            $"Golden/Silver Ticket indicator: RC4 encryption (0x17) in Kerberos service ticket for {evt.UserName}",
            new
            {
                heuristic = true,
                EncryptionType = encType,
                Expected = ctx.Options.Alerts.KerberosExpectedEncryptionType,
                ServiceName = details?.RootElement
                    .TryGetProperty("ServiceName", out var sn) == true ? sn.GetString() : null,
            }));
    }
}
```

### 5.5 Sticky Keys Backdoor Rule

```csharp
public sealed class StickyKeysBackdoorRule : AlertRuleBase
{
    public override string RuleId => "STICKY_KEYS_BACKDOOR";
    public override string Name => "Accessibility Feature Backdoor (T1546.008)";
    public override AlertSeverity Severity => AlertSeverity.Critical;

    private static readonly string[] WatchedKeys =
        ["sethc", "utilman", "osk.exe", "magnify", "narrator", "displayswitch"];
    private static readonly string[] ShellProcs =
        ["cmd.exe", "powershell.exe", "wscript.exe", "cscript.exe", "mshta.exe"];

    public override Task<Alert?> EvaluateAsync(
        RawEvent evt, IAlertContext ctx, CancellationToken ct)
    {
        // Path 1: IFEO registry modification (4657)
        if (evt.EventId == 4657 && evt.ObjectName is not null)
        {
            var obj = evt.ObjectName.ToLowerInvariant();
            if (WatchedKeys.Any(k => obj.Contains(k)))
                return Task.FromResult<Alert?>(CreateAlert(evt,
                    $"Sticky Keys backdoor: IFEO registry modified — {evt.ObjectName}",
                    new { Path = evt.ObjectName, Actor = evt.UserName }));
        }

        // Path 2: shell spawned by winlogon (4688)
        if (evt.EventId == 4688 && evt.ProcessName is not null)
        {
            var proc = Path.GetFileName(evt.ProcessName).ToLowerInvariant();
            var parent = ExtractParentFromDetails(evt.Details).ToLowerInvariant();

            if (parent.Contains("winlogon") && ShellProcs.Any(s => proc == s))
                return Task.FromResult<Alert?>(CreateAlert(evt,
                    $"Sticky Keys backdoor: {evt.ProcessName} spawned by winlogon.exe",
                    new { Process = evt.ProcessName, Parent = parent,
                          CommandLine = evt.CommandLine }));
        }

        return Task.FromResult<Alert?>(null);
    }

    private static string ExtractParentFromDetails(string? json)
    {
        if (json is null) return "";
        try
        {
            using var doc = JsonDocument.Parse(json);
            return doc.RootElement.TryGetProperty("ParentProcessName", out var v)
                ? v.GetString() ?? ""
                : "";
        }
        catch { return ""; }
    }
}
```

---

## 6. Named Pipe IPC

### 6.1 Server with PipeSecurity ACL

```csharp
private static NamedPipeServerStream CreateServerPipe()
{
    var security = new PipeSecurity();
    security.AddAccessRule(new PipeAccessRule(
        new SecurityIdentifier(WellKnownSidType.BuiltinAdministratorsSid, null),
        PipeAccessRights.ReadWrite | PipeAccessRights.CreateNewInstance,
        AccessControlType.Allow));

    return NamedPipeServerStreamAcl.Create(
        "RdpAuditService",
        PipeDirection.InOut,
        NamedPipeServerStream.MaxAllowedServerInstances,
        PipeTransmissionMode.Message,
        PipeOptions.Asynchronous | PipeOptions.WriteThrough,
        inBufferSize:  65536,
        outBufferSize: 65536,
        security);
}
```

### 6.2 Client with Hard Timeout

```csharp
public async Task<T?> SendAsync<T>(IpcCommand cmd, object? payload = null,
    CancellationToken ct = default)
{
    using var cts = CancellationTokenSource.CreateLinkedTokenSource(ct);
    cts.CancelAfter(TimeSpan.FromSeconds(5));
    try
    {
        await using var pipe = new NamedPipeClientStream(
            ".", "RdpAuditService", PipeDirection.InOut, PipeOptions.Asynchronous);
        await pipe.ConnectAsync(2000, cts.Token);

        var req = new IpcRequest
        {
            Command = cmd,
            Payload = payload is null ? null
                : JsonSerializer.Serialize(payload, JsonOptions.Default),
        };
        var reqBytes = MessagePackSerializer.Serialize(req);
        await pipe.WriteAsync(BitConverter.GetBytes(reqBytes.Length), cts.Token);
        await pipe.WriteAsync(reqBytes, cts.Token);

        var lenBuf = new byte[4];
        await pipe.ReadExactlyAsync(lenBuf, cts.Token);
        var respBytes = new byte[BitConverter.ToInt32(lenBuf)];
        await pipe.ReadExactlyAsync(respBytes, cts.Token);

        var resp = MessagePackSerializer.Deserialize<IpcResponse>(respBytes);
        if (!resp.Success) throw new IpcException(resp.Error ?? "Service error");
        return resp.Payload is null ? default
            : JsonSerializer.Deserialize<T>(resp.Payload, JsonOptions.Default);
    }
    catch (TimeoutException) { return default; }
    catch (IOException)      { return default; }
}
```

---

## 7. WinForms Patterns

### 7.1 Thread Safety

```csharp
// Async void only at UI event handler entry points
private async void BtnRefresh_Click(object sender, EventArgs e)
{
    btnRefresh.Enabled = false;
    try
    {
        var status = await _ipcClient.SendAsync<ServiceStatus>(IpcCommand.GetStatus);
        UpdateStatusPanel(status); // SynchronizationContext returns to UI thread
    }
    catch (IpcException ex) { lblStatus.Text = $"Error: {ex.Message}"; }
    finally { btnRefresh.Enabled = true; }
}

// Timer callback — always marshal with InvokeRequired check
private async Task RefreshStatusAsync()
{
    var status = await _ipcClient.SendAsync<ServiceStatus>(IpcCommand.GetStatus)
        .ConfigureAwait(false);
    if (InvokeRequired)
        Invoke(() => UpdateStatusPanel(status));
    else
        UpdateStatusPanel(status);
}
```

### 7.2 Elevated Operations Pattern

```csharp
public static int RunElevated(string exe, string args)
{
    using var p = Process.Start(new ProcessStartInfo(exe, args)
    {
        Verb            = "runas",
        UseShellExecute = true,
        WindowStyle     = ProcessWindowStyle.Hidden,
    }) ?? throw new InvalidOperationException($"Could not start {exe}");
    p.WaitForExit();
    return p.ExitCode;
}

// Always wrap in Task.Run + handle UAC cancellation
private async void BtnApplyPolicy_Click(object sender, EventArgs e)
{
    btnApplyAll.Enabled = false;
    lblStatus.Text = "Applying...";
    try
    {
        await Task.Run(() => _policyManager.ApplyPolicy("Logon", true, true));
        lblStatus.Text = "Applied successfully";
    }
    catch (Win32Exception ex) when (ex.NativeErrorCode == 1223)
        { lblStatus.Text = "Cancelled (UAC denied)"; }
    catch (Exception ex)
        { lblStatus.Text = $"Failed: {ex.Message}"; }
    finally { btnApplyAll.Enabled = true; }
}
```

### 7.3 Alerts DataGridView with Severity Coloring

```csharp
private void InitAlertsGrid()
{
    dgvAlerts.AutoGenerateColumns = false;
    dgvAlerts.DataSource = _alertRows;
    dgvAlerts.RowHeadersVisible = false;
    dgvAlerts.SelectionMode = DataGridViewSelectionMode.FullRowSelect;
    dgvAlerts.AllowUserToAddRows = false;

    dgvAlerts.CellFormatting += (_, e) =>
    {
        if (e.ColumnIndex != colSeverity.Index || e.RowIndex < 0) return;
        e.CellStyle.BackColor = (AlertSeverity)(e.Value ?? AlertSeverity.Info) switch
        {
            AlertSeverity.Critical => Color.FromArgb(255, 180, 180),
            AlertSeverity.High     => Color.FromArgb(255, 220, 160),
            AlertSeverity.Medium   => Color.FromArgb(255, 255, 160),
            AlertSeverity.Low      => Color.FromArgb(180, 220, 255),
            _                      => SystemColors.Window,
        };
        e.FormattingApplied = true;
    };
}
```

---

## 8. Security Coding Rules

1. **No command injection.** Build `Process.Start` arguments from validated whitelists. Never concatenate user input into shell arguments.

2. **No path traversal.** Validate all file paths against the expected base directory:
   ```csharp
   private static string SafeChildPath(string baseDir, string fileName)
   {
       var full = Path.GetFullPath(Path.Combine(baseDir, fileName));
       if (!full.StartsWith(baseDir, StringComparison.OrdinalIgnoreCase))
           throw new ArgumentException($"Path traversal: {fileName}");
       return full;
   }
   ```

3. **No XXE.** Always set `DtdProcessing = DtdProcessing.Prohibit` on `XmlReaderSettings` when parsing EventRecord XML.

4. **Pipe ACL.** Always set `PipeSecurity` to `BuiltinAdministratorsSid` only. Default pipe security allows Everyone.

5. **Details field cap.** Enforce 64KB cap before persisting:
   ```csharp
   const int MaxDetails = 65_536;
   if (xml.Length > MaxDetails)
   {
       _logger.LogWarning("Event XML truncated from {Len} to {Max}", xml.Length, MaxDetails);
       xml = xml[..MaxDetails];
   }
   ```

6. **No sensitive data in logs at Information level.** Command lines with credentials, token values: `LogDebug` only.

7. **SafeHandle everywhere.** Never use bare `IntPtr` for OS handles. Use `SafeProcessHandle`, `SafeAccessTokenHandle`, `SafeFileHandle`, or a custom `SafeHandle` subclass.

---

## 9. Error Handling & Resilience

### 9.1 EventLogWatcher Restart with Exponential Backoff

```csharp
private async Task RestartWatcherAsync(string channel, CancellationToken ct)
{
    var delay = TimeSpan.FromSeconds(30);
    for (int attempt = 1; attempt <= 10; attempt++)
    {
        try
        {
            await Task.Delay(delay, ct);
            delay = TimeSpan.FromSeconds(Math.Min(delay.TotalSeconds * 2, 300));
            lock (_watcherLock)
            {
                _watchers.TryGetValue(channel, out var old);
                old?.Dispose();
                var bm = _bookmarkStore.GetBookmark(channel);
                var w  = CreateWatcher(channel, bm);
                w.Enabled = true;
                _watchers[channel] = w;
            }
            _logger.LogInformation("Watcher restarted for {Channel}", channel);
            return;
        }
        catch (Exception ex) when (ex is not OperationCanceledException)
        {
            _logger.LogError(ex, "Restart attempt {A}/10 failed for {Channel}",
                attempt, channel);
        }
    }
    _logger.LogCritical("Watcher permanently disabled for {Channel}", channel);
}
```

### 9.2 SQLite Write Retry

```csharp
private static readonly TimeSpan[] Backoffs =
    [100, 200, 400, 800, 2000].Select(ms => TimeSpan.FromMilliseconds(ms)).ToArray();

private async Task WithRetryAsync(Func<CancellationToken, Task> action, CancellationToken ct)
{
    for (int i = 0; i < Backoffs.Length; i++)
    {
        try { await action(ct); return; }
        catch (SqliteException ex) when (ex.SqliteErrorCode is 5 or 6) // BUSY or LOCKED
        {
            if (i == Backoffs.Length - 1) throw;
            _logger.LogWarning("DB busy (attempt {A}) — retrying in {Ms}ms",
                i + 1, Backoffs[i].TotalMilliseconds);
            await Task.Delay(Backoffs[i], ct);
        }
    }
}
```

---

## 10. P/Invoke Standards

Use `[LibraryImport]` (source-generated, .NET 7+) instead of `[DllImport]`:

```csharp
// File: RdpAudit.Core/Interop/NativeMethods.cs
// Declarations only — no logic in this file
internal static partial class NativeMethods
{
    [LibraryImport("advapi32.dll", SetLastError = true)]
    [return: MarshalAs(UnmanagedType.Bool)]
    internal static partial bool OpenProcessToken(
        SafeProcessHandle processHandle,
        uint desiredAccess,
        out SafeAccessTokenHandle tokenHandle);

    internal const uint TOKEN_QUERY = 0x0008;
}
```

---

## 11. IP Classification

```csharp
public static class IpClassifier
{
    public static bool IsPublicIp(string? ip)
    {
        if (ip is null || !IPAddress.TryParse(ip, out var addr)) return false;
        if (IPAddress.IsLoopback(addr)) return false;

        if (addr.AddressFamily == AddressFamily.InterNetworkV6)
            return !addr.IsIPv6LinkLocal && !addr.IsIPv6SiteLocal && !addr.IsIPv6Multicast;

        var b = addr.GetAddressBytes();
        return !(b[0] == 10
            || (b[0] == 172 && b[1] >= 16 && b[1] <= 31)
            || (b[0] == 192 && b[1] == 168)
            || (b[0] == 169 && b[1] == 254)   // APIPA
            || (b[0] == 100 && b[1] >= 64 && b[1] <= 127) // CGN
            || b[0] == 127
            || b[0] == 0
            || b[0] >= 224);  // Multicast + Reserved
    }
}
```

---

## 12. Serialization Standards

```csharp
public static class JsonOptions
{
    public static readonly JsonSerializerOptions Default = new()
    {
        PropertyNamingPolicy        = JsonNamingPolicy.CamelCase,
        DefaultIgnoreCondition      = JsonIgnoreCondition.WhenWritingNull,
        Converters                  = { new JsonStringEnumConverter() },
        WriteIndented               = false,
        PropertyNameCaseInsensitive = true,
    };
}
```

MessagePack rules:
- Always `[MessagePackObject]` with integer `[Key(N)]` — never string keys
- Never reuse a deleted key index — add new fields at the end
- Explicitly annotate `[MessagePackObject(keyAsPropertyName: false)]`

---

## 13. Logging Standards

```csharp
// CORRECT: structured properties
_logger.LogInformation(
    "Captured EventID {EventId} channel={Channel} user={UserName} ip={SourceIp}",
    evt.EventId, evt.Channel, evt.UserName, evt.SourceIp);

// WRONG: string interpolation — loses structured property extraction
_logger.LogInformation($"Captured {evt.EventId} on {evt.Channel}");

// PII / sensitive data: Debug level only
_logger.LogDebug("Event details: {Details}", evt.Details);
```

---

## 14. Testing Patterns

### 14.1 MockAlertContext

```csharp
internal sealed class MockAlertContext : IAlertContext
{
    private readonly IEnumerable<RawEvent> _byIp;
    private readonly IEnumerable<RawEvent> _byUser;
    public RdpAuditOptions Options { get; }

    public MockAlertContext(
        IEnumerable<RawEvent>? byIp = null,
        IEnumerable<RawEvent>? byUser = null,
        RdpAuditOptions? options = null)
    {
        _byIp  = byIp  ?? [];
        _byUser = byUser ?? [];
        Options = options ?? new RdpAuditOptions
        {
            Alerts = new AlertOptions
            {
                BruteForceThreshold = 10,
                BruteForceWindowMinutes = 5,
            }
        };
    }

    public Task<IEnumerable<RawEvent>> GetRecentByIpAsync(
        string ip, int count, TimeSpan w, CancellationToken ct = default)
        => Task.FromResult(_byIp.Take(count));

    public Task<IEnumerable<RawEvent>> GetRecentByUserAsync(
        string user, int count, TimeSpan w, CancellationToken ct = default)
        => Task.FromResult(_byUser.Take(count));

    public Task<IEnumerable<RawEvent>> GetRecentBySessionIdAsync(
        int id, int count, TimeSpan w, CancellationToken ct = default)
        => Task.FromResult(Enumerable.Empty<RawEvent>());

    public Task<Address?> GetAddressAsync(string ip, CancellationToken ct = default)
        => Task.FromResult<Address?>(null);
}
```

### 14.2 IP Classifier Theory Tests

```csharp
[Theory]
[InlineData("10.0.0.1",       false)]
[InlineData("172.16.0.1",     false)]
[InlineData("172.31.255.255", false)]
[InlineData("192.168.1.100",  false)]
[InlineData("169.254.1.1",    false)]  // APIPA
[InlineData("100.64.0.1",     false)]  // CGN
[InlineData("127.0.0.1",      false)]  // loopback
[InlineData("8.8.8.8",        true)]
[InlineData("185.220.101.1",  true)]
[InlineData("::1",            false)]
[InlineData("fe80::1",        false)]
public void IsPublicIp_ReturnsExpected(string ip, bool expected)
    => Assert.Equal(expected, IpClassifier.IsPublicIp(ip));
```

---

## 15. Build Configuration

### 15.1 Directory.Build.props

```xml
<Project>
  <PropertyGroup>
    <TargetFramework>net8.0-windows</TargetFramework>
    <PlatformTarget>x64</PlatformTarget>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
    <AnalysisMode>All</AnalysisMode>
    <EnforceCodeStyleInBuild>true</EnforceCodeStyleInBuild>
    <Optimize Condition="'$(Configuration)'=='Release'">true</Optimize>
  </PropertyGroup>
</Project>
```

### 15.2 Service publish.ps1

```powershell
param([string]$Version = "1.0.0")
$out = "$PSScriptRoot/publish"

function Pub($proj, $dir) {
    dotnet publish $proj -c Release -r win-x64 --self-contained true `
        -p:PublishSingleFile=true `
        -p:IncludeNativeLibrariesForSelfExtract=true `
        -p:EnableCompressionInSingleFile=true `
        -p:VersionPrefix=$Version `
        -o "$out/$dir"
    if ($LASTEXITCODE -ne 0) { throw "publish failed: $proj" }
}

Pub "src/RdpAudit.Service/RdpAudit.Service.csproj"           "Service"
Pub "src/RdpAudit.Configurator/RdpAudit.Configurator.csproj" "Configurator"

Write-Host "Done -> $out" -ForegroundColor Green
```

---

## 16. Implementation Checklist

Complete in order — do not proceed to the next item until the current one compiles and passes its tests:

- [ ] `RdpAudit.Core`: entities, DbContext, migrations, `JsonOptions`, `IpcContracts`, `IpClassifier`
- [ ] `RdpAudit.Core`: `EventXmlParser`, `BookmarkStore`, `AuditPolicyManager`
- [ ] `RdpAudit.Service`: `Program.cs`, DI registration for all 21 rules + workers
- [ ] `RdpAudit.Service`: `EventCollectorWorker` — watchers, bookmark resume, backoff restart
- [ ] `RdpAudit.Service`: `EventProcessorWorker` — batch drain, normalization, address upsert
- [ ] `RdpAudit.Service`: all 21 `IAlertRule` implementations with unit tests
- [ ] `RdpAudit.Service`: `AlertWorker`, `IpcServerWorker`, `MaintenanceWorker`
- [ ] `RdpAudit.Configurator`: `IpcClient` with timeout/null-return
- [ ] `RdpAudit.Configurator`: `MainForm` tab shell + 5-second status timer
- [ ] `RdpAudit.Configurator`: `PrerequisitesPage` — all 15 checks + Fix buttons
- [ ] `RdpAudit.Configurator`: `AuditPolicyPage` — 15 auditpol rows + SACL button + registry checks
- [ ] `RdpAudit.Configurator`: `ServicePage` — status panel + actions + alert DataGridView
- [ ] `RdpAudit.Configurator`: `SettingsPage` — full options form + Save + Restore
- [ ] `publish.ps1` — both binaries, release mode, self-contained
- [ ] All checklists in Section 17 pass

---

## 17. Quality Gates — Code Review Checklist

### Correctness
- [ ] `EventRecord.ToXml()` called synchronously inside `EventRecordWritten` callback
- [ ] All `DateTime` stored as UTC; local time used only for UI display
- [ ] `CancellationToken` flows through every async call chain
- [ ] `IDbContextFactory<T>` used in workers — never a shared `DbContext` instance
- [ ] Bookmark saved every 100 events AND on 30-second timer (whichever fires first)
- [ ] Channel uses `DropOldest` — EventLogWatcher callback never blocks
- [ ] All 15 prerequisite checks implemented with working `Fix` actions
- [ ] SACL PowerShell scripts cover IFEO, RDP-Tcp, and Lsa registry keys
- [ ] All 21 alert rules registered in `Program.cs` DI container
- [ ] Session correlation writes both `SessionOpened` and `SessionClosed` timestamps

### Security
- [ ] Named Pipe ACL restricts to `BuiltinAdministratorsSid` only
- [ ] `DtdProcessing.Prohibit` on every `XmlReaderSettings` instance
- [ ] `Details` field capped at 64KB before DB write
- [ ] No `Process.Start` with unsanitized user input
- [ ] File path validated against base directory before any file operation
- [ ] No `Information`-level log of command lines, tokens, or credentials

### Robustness
- [ ] EventLogWatcher restart with exponential backoff capped at 5 min, max 10 retries
- [ ] SQLite retry on error 5/6 with 5-level exponential backoff
- [ ] `StopAsync` disposes all watchers, pipe streams, and timers
- [ ] IPC client returns `null` on timeout/IOException — never throws to UI thread
- [ ] `OperationCanceledException` checked against `stoppingToken` before swallowing

### Code Quality
- [ ] All identifiers and strings in English
- [ ] No `[DllImport]` — use `[LibraryImport]` (source-generated P/Invoke)
- [ ] No raw `IntPtr` for OS handles — appropriate `SafeHandle` subclass used
- [ ] Structured logging with named properties only — no string interpolation in `Log.*`
- [ ] No `.Result` or `.Wait()` calls on any `Task`
- [ ] `TreatWarningsAsErrors` passes with zero suppressions
- [ ] Unit tests cover all 21 alert rules including threshold edge cases and whitelist bypass
- [ ] `IsPublicIp` tests cover all RFC 1918 and special-purpose ranges
- [ ] No first-party code in `NativeMethods.cs` — declarations only
