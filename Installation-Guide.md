# Installation (PowerShell, Windows)

## 1. Requirements

- Windows 10 / 11 / Windows Server 2012 R2 или новее.   
- PowerShell 7.5+ (PS Core, `#requires -PSEdition Core`).   
- Доступ к файлу базы Cameyo RDPMon (`RdpMon.db`).   
- Интернет для автоматической загрузки LiteDB (можно отключить через параметр).   

## 2. Безопасная загрузка проекта

Открой PowerShell 7.5+ **от имени администратора**, перейди в рабочую директорию и выполни:

```powershell
# Download 1st-RDPMon
$TargetPath = ".\1st-RDPMon"; $ZipUrl = "https://github.com/paulmann/1st-RDPMon/archive/refs/heads/main.zip"; $ZipPath = "$TargetPath-main.zip"

if(Test-Path $TargetPath){Remove-Item $TargetPath -Recurse -Force}
Invoke-WebRequest $ZipUrl -OutFile $ZipPath; Expand-Archive $ZipPath -DestinationPath . -Force; Remove-Item $ZipPath; Rename-Item (Get-ChildItem -Directory "*1st-RDPMon*"|Select -First 1).FullName $TargetPath

$Files = (Get-ChildItem $TargetPath -Recurse -File).Count; Write-Host "✅ Done: $TargetPath ($Files files)" -ForegroundColor Green

# Verify & Show Help
$Analyzer = Get-ChildItem $TargetPath -Recurse -Filter "1st-RdpMonSecurityAnalyzer.ps1" | Select -First 1
if($Analyzer){ Write-Host "`n📋 HELP:" -ForegroundColor Cyan; . $Analyzer.FullName -? }
else { Write-Host "`nℹ️  Analyzer script not found. Check: Get-ChildItem $TargetPath -Recurse *.ps1" -ForegroundColor Yellow }
cd .\1st-RDPMon\
```

Этот блок: создаёт чистую папку `.\1st-RDPMon`, скачивает ZIP с ветки `main`, распаковывает, удаляет временный архив, считает число файлов, запускает встроенную справку по `1st-RdpMonSecurityAnalyzer.ps1` и переходит в каталог проекта.

## 3. Настройка политики выполнения

Для пользователя (рекомендуется):

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser -Force
```

Для разового запуска можно использовать временный обход:

```powershell
powershell -ExecutionPolicy Bypass -Command ".\1st-RdpMonSecurityAnalyzer.ps1 -DbPath 'C:\RdpMon\RdpMon.db'"
```

## 4. Первый запуск анализатора

Минимальный пример проверки базы:

```powershell
.\1st-RdpMonSecurityAnalyzer.ps1 -DbPath "C:\RdpMon\RdpMon.db" -AutoInstallLiteDb
```

Создание HTML‑отчёта:

```powershell
.\1st-RdpMonSecurityAnalyzer.ps1 -DbPath "C:\RdpMon\RdpMon.db" -OutputFormat Html -ExportPath ".\rdp-report.html"
```

## 5. Замечания по LiteDB

- Скрипт рассчитан на LiteDB 4.1.4 и может сам скачать и развернуть нужную версию с GitHub/NuGet (`-AutoInstallLiteDb`, `-LiteDbVersion 4.1.4`).   
- LiteDB 5.x **не совместим** со схемой Cameyo RDPMon и в проде использоваться не должен.

---

**Last Updated**: January 2026  
**Related Pages**: [Quick Start Tutorial](Quick-Start-Tutorial) | [Troubleshooting](Troubleshooting)