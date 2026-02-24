# PHOX (Nova pHOx) Log Parsing Rules

## Overview

Log PHOX dari Nova pHOx Blood Gas Analyzer menggunakan format **ASTM E1381 / POCT1-A Protocol** dengan encoding awal **UTF-16LE** yang sudah dikonversi ke **UTF-8**.

**Format log setelah konversi:**

```
1/28/2026 09:42:33	IN: 	<STX>4R|1|^^^pH^M|7.478|||H||F|||20260128092600||8<CR><ETX>24<CR><LF>
1/28/2026 09:42:33	OUT: 	<ACK>
```

---

## Message Types

### Control Characters

| Control Char | Meaning                     |
| ------------ | --------------------------- |
| `<STX>`      | Start of Text (0x02)        |
| `<ETX>`      | End of Text (0x03)          |
| `<CR>`       | Carriage Return (0x0D)      |
| `<LF>`       | Line Feed (0x0A)            |
| `<ACK>`      | Acknowledge (0x06)          |
| `<NAK>`      | Negative Acknowledge (0x15) |
| `<ENQ>`      | Enquiry (0x05)              |
| `<EOT>`      | End of Transmission (0x04)  |

### Record Types (ASTM)

| Code | Record Type       | Description                   |
| ---- | ----------------- | ----------------------------- |
| H    | Header Record     | Device info, protocol version |
| P    | Patient Record    | Patient ID                    |
| O    | Order Record      | Sample type (Arterial/Cal)    |
| R    | Result Record     | Test results                  |
| L    | Terminator Record | End of transmission           |

---

## Result Record (R) Format

```
<STX>[Frame#]R|[Seq]|^^^[TestCode]^[Type]|[Value]|[Unit]|[RefRange]||[Flag]||[Status]|||[DateTime]||[Instrument]<CR><ETX>[Checksum]<CR><LF>
```

### Blood Gas Test Codes

| Test Code | Description             | Unit   | Normal Range  |
| --------- | ----------------------- | ------ | ------------- |
| pH        | Blood pH                | -      | 7.35 - 7.45   |
| PCO2      | Partial Pressure CO2    | mmHg   | 35 - 45       |
| PO2       | Partial Pressure O2     | mmHg   | 80 - 100      |
| Hb        | Hemoglobin              | g/dL   | 12 - 16       |
| Hct       | Hematocrit              | %      | 36 - 46       |
| SO2%      | Oxygen Saturation       | %      | 95 - 100      |
| HCO3-     | Bicarbonate             | mmol/L | 22 - 26       |
| TCO2      | Total CO2               | mmol/L | 23 - 27       |
| BE-ecf    | Base Excess (ECF)       | mmol/L | -2 to +2      |
| BE-b      | Base Excess (Blood)     | mmol/L | -2 to +2      |
| SBC       | Standard Bicarbonate    | mmol/L | 22 - 26       |
| FIO2      | Fraction of Inspired O2 | %      | 21 (room air) |
| TempP     | Patient Temperature     | deg C  | 36.5 - 37.5   |
| BP        | Barometric Pressure     | mmHg   | ~760          |

### Flag Values

| Flag    | Meaning            |
| ------- | ------------------ |
| H       | High (above range) |
| L       | Low (below range)  |
| (empty) | Normal             |

---

## Parsing Rule: PHOX Message Parser

### Configuration

| Setting            | Value                                  |
| ------------------ | -------------------------------------- | --- |
| **Name**           | `PHOX_ASTM_Parser`                     |
| **Field to parse** | `message`                              |
| **Filter (NRQL)**  | `logtype = 'phox' AND message LIKE '%R | %'` |

### Grok Pattern

```grok
%{DATA:log_timestamp}\t%{WORD:direction}:\s*\t%{GREEDYDATA:astm_message}
```

### Extracted Fields

| Field           | Type   | Description      | Example            |
| --------------- | ------ | ---------------- | ------------------ | --- | ------- | ----- | --- |
| `log_timestamp` | string | Log timestamp    | 1/28/2026 09:42:33 |
| `direction`     | string | IN or OUT        | IN                 |
| `astm_message`  | string | Raw ASTM message | <STX>4R            | 1   | ^^^pH^M | 7.478 | ... |

---

## Query Time Parsing dengan capture()

### Syntax

```sql
capture(attribute, r'.*pattern_dengan_named_group.*') as field_name
```

> **PENTING:** Regular expression harus match **SELURUH** input string!  
> Selalu tambahkan `.*` di awal dan akhir pattern.

---

## Extract Basic Direction & Message Type

```sql
FROM Log
SELECT
  capture(message, r'(?P<ts>[0-9/]+ [0-9:]+)\t(?P<dir>IN|OUT):\s*\t.*') as direction,
  message
WHERE logtype = 'phox'
SINCE 1 hour ago
```

---

## Extract Header Record (H) - Device Info

```sql
FROM Log
SELECT
  capture(message, r'.*H\|\\\\^\&\|\|\|NOVA\^(?P<device>[^\^]+)\^(?P<version>[^\^]+)\^(?P<device_id>\d+).*') as device_info,
  capture(message, r'.*NOVA\^(?P<device>[^\^]+)\^.*') as device_name,
  capture(message, r'.*\^V(?P<version>[0-9.]+)\^.*') as firmware_version,
  capture(message, r'.*\|(\d{14})\<CR\>.*') as device_datetime
WHERE logtype = 'phox'
  AND message LIKE '%H|%'
  AND message LIKE '%NOVA^pHOx%'
SINCE 24 hours ago
```

---

## Extract Patient Record (P) - Patient ID

```sql
FROM Log
SELECT
  capture(message, r'.*P\|\d+\|\|(?P<patient_id>[^\|]+)\|.*') as patient_id
WHERE logtype = 'phox'
  AND message LIKE '%P|%'
  AND message NOT LIKE '%P|1||||%'  -- Exclude empty patient records
SINCE 24 hours ago
```

---

## Extract Order Record (O) - Sample Type

```sql
FROM Log
SELECT
  capture(message, r'.*O\|\d+\|\|(?P<sample_id>[^\|]*)\|.*\|\|\|\|\|\|\|\|\|\|\|(?P<sample_type>[^\|]+)\|.*') as sample_info,
  capture(message, r'.*\|\|\|\|\|\|\|\|\|\|\|(?P<sample_type>Arterial|Venous|Cal)\|.*') as sample_type
WHERE logtype = 'phox'
  AND message LIKE '%O|%'
SINCE 24 hours ago
```

---

## Extract Result Records (R) - Test Values

### Extract pH Value

```sql
FROM Log
SELECT
  average(numeric(capture(message, r'.*R\|\d+\|\^\^\^pH\^M\|(?P<value>[0-9.]+)\|.*'))) as avg_pH
WHERE logtype = 'phox'
  AND message LIKE '%^^^pH^M|%'
SINCE 24 hours ago
TIMESERIES 1 hour
WITH TIMEZONE 'Asia/Jakarta'
```

### Extract PCO2 (mmHg)

```sql
FROM Log
SELECT
  average(numeric(capture(message, r'.*R\|\d+\|\^\^\^PCO2\^M\|(?P<value>[0-9.]+)\|.*'))) as avg_PCO2
WHERE logtype = 'phox'
  AND message LIKE '%^^^PCO2^M|%'
SINCE 24 hours ago
TIMESERIES 1 hour
WITH TIMEZONE 'Asia/Jakarta'
```

### Extract PO2 (mmHg)

```sql
FROM Log
SELECT
  average(numeric(capture(message, r'.*R\|\d+\|\^\^\^PO2\^M\|(?P<value>[0-9.]+)\|.*'))) as avg_PO2
WHERE logtype = 'phox'
  AND message LIKE '%^^^PO2^M|%'
SINCE 24 hours ago
TIMESERIES 1 hour
WITH TIMEZONE 'Asia/Jakarta'
```

### Extract Hemoglobin (Hb) g/dL

```sql
FROM Log
SELECT
  average(numeric(capture(message, r'.*R\|\d+\|\^\^\^Hb\^M\|(?P<value>[0-9.]+)\|.*'))) as avg_Hb
WHERE logtype = 'phox'
  AND message LIKE '%^^^Hb^M|%'
SINCE 24 hours ago
TIMESERIES 1 hour
WITH TIMEZONE 'Asia/Jakarta'
```

### Extract Hematocrit (Hct) %

```sql
FROM Log
SELECT
  average(numeric(capture(message, r'.*R\|\d+\|\^\^\^Hct\^M\|(?P<value>[0-9.]+)\|.*'))) as avg_Hct
WHERE logtype = 'phox'
  AND message LIKE '%^^^Hct^M|%'
SINCE 24 hours ago
TIMESERIES 1 hour
WITH TIMEZONE 'Asia/Jakarta'
```

### Extract Oxygen Saturation (SO2) %

```sql
FROM Log
SELECT
  average(numeric(capture(message, r'.*R\|\d+\|\^\^\^SO2%\^M\|(?P<value>[0-9.]+)\|.*'))) as avg_SO2
WHERE logtype = 'phox'
  AND message LIKE '%^^^SO2%^M|%'
SINCE 24 hours ago
TIMESERIES 1 hour
WITH TIMEZONE 'Asia/Jakarta'
```

### Extract Bicarbonate (HCO3-) mmol/L

```sql
FROM Log
SELECT
  average(numeric(capture(message, r'.*R\|\d+\|\^\^\^HCO3-\^C\|(?P<value>[0-9.]+)\|.*'))) as avg_HCO3
WHERE logtype = 'phox'
  AND message LIKE '%^^^HCO3-^C|%'
SINCE 24 hours ago
TIMESERIES 1 hour
WITH TIMEZONE 'Asia/Jakarta'
```

---

## Dashboard Queries

### Total Messages Today

```sql
FROM Log
SELECT count(*) as 'Total Messages'
WHERE logtype = 'phox'
SINCE today
WITH TIMEZONE 'Asia/Jakarta'
```

### Messages by Direction

```sql
FROM Log
SELECT
  filter(count(*), WHERE message LIKE '%IN:%') as 'Incoming',
  filter(count(*), WHERE message LIKE '%OUT:%') as 'Outgoing'
WHERE logtype = 'phox'
SINCE today
WITH TIMEZONE 'Asia/Jakarta'
```

### Patient Tests Today (exclude Cal/QC)

```sql
FROM Log
SELECT count(*) as 'Patient Tests'
WHERE logtype = 'phox'
  AND message LIKE '%O|%'
  AND message LIKE '%Arterial%'
SINCE today
WITH TIMEZONE 'Asia/Jakarta'
```

### QC/Calibration Tests Today

```sql
FROM Log
SELECT count(*) as 'QC/Cal Tests'
WHERE logtype = 'phox'
  AND message LIKE '%O|%'
  AND message LIKE '%Cal%'
SINCE today
WITH TIMEZONE 'Asia/Jakarta'
```

### ACK Success Rate

```sql
FROM Log
SELECT
  percentage(count(*), WHERE message LIKE '%<ACK>%') as 'ACK Rate'
WHERE logtype = 'phox'
  AND message LIKE '%OUT:%'
SINCE 1 hour ago
WITH TIMEZONE 'Asia/Jakarta'
```

### Abnormal Results (High/Low Flags)

```sql
FROM Log
SELECT count(*) as 'Abnormal Results'
WHERE logtype = 'phox'
  AND message LIKE '%R|%'
  AND (message LIKE '%|H||F|%' OR message LIKE '%|L||F|%')
SINCE today
FACET CASES(
  WHERE message LIKE '%|H||F|%' as 'High',
  WHERE message LIKE '%|L||F|%' as 'Low'
)
WITH TIMEZONE 'Asia/Jakarta'
```

### Messages Over Time

```sql
FROM Log
SELECT count(*) as 'Messages'
WHERE logtype = 'phox'
SINCE 24 hours ago
TIMESERIES 1 hour
WITH TIMEZONE 'Asia/Jakarta'
```

### Blood Gas Trends (Combined Chart)

```sql
FROM Log
SELECT
  filter(average(numeric(capture(message, r'.*R\|\d+\|\^\^\^pH\^M\|(?P<v>[0-9.]+)\|.*'))), WHERE message LIKE '%^^^pH^M|%') as 'pH'
WHERE logtype = 'phox'
  AND message LIKE '%R|%'
SINCE 24 hours ago
TIMESERIES 1 hour
WITH TIMEZONE 'Asia/Jakarta'
```

### Active Sessions (by session separator)

```sql
FROM Log
SELECT count(*) as 'Sessions'
WHERE logtype = 'phox'
  AND message LIKE '%*****%'
SINCE today
WITH TIMEZONE 'Asia/Jakarta'
```

---

## Quick Reference - Regex Patterns

| Field       | Regex Pattern                                     |
| ----------- | ------------------------------------------------- |
| Direction   | `r'.*\t(?P<dir>IN\|OUT):\s*\t.*'`                 |
| pH Value    | `r'.*R\|\d+\|\^\^\^pH\^M\|(?P<v>[0-9.]+)\|.*'`    |
| PCO2 Value  | `r'.*R\|\d+\|\^\^\^PCO2\^M\|(?P<v>[0-9.]+)\|.*'`  |
| PO2 Value   | `r'.*R\|\d+\|\^\^\^PO2\^M\|(?P<v>[0-9.]+)\|.*'`   |
| Hb Value    | `r'.*R\|\d+\|\^\^\^Hb\^M\|(?P<v>[0-9.]+)\|.*'`    |
| Hct Value   | `r'.*R\|\d+\|\^\^\^Hct\^M\|(?P<v>[0-9.]+)\|.*'`   |
| SO2% Value  | `r'.*R\|\d+\|\^\^\^SO2%\^M\|(?P<v>[0-9.]+)\|.*'`  |
| HCO3- Value | `r'.*R\|\d+\|\^\^\^HCO3-\^C\|(?P<v>[0-9.]+)\|.*'` |
| Patient ID  | `r'.*P\|\d+\|\|(?P<pid>[^\|]+)\|.*'`              |
| Sample Type | `r'.*O\|.*\|(?P<type>Arterial\|Venous\|Cal)\|.*'` |
| Flag (H/L)  | `r'.*R\|.*\|(?P<flag>H\|L)\|\|F\|.*'`             |

---

## Log Conversion Setup (UTF-16LE to UTF-8)

### Solusi: Scheduled Task dengan Incremental Conversion (RECOMMENDED âœ…)

**Konteks:**

- File log: `Phox-5151YYYYMMDD.txt` (per tanggal)
- File di-append terus menerus sepanjang hari
- Perlu convert tanpa re-process baris yang sudah diproses

**Script: `PhoxLogConverter.ps1`**

```powershell
# PhoxLogConverter.ps1
# Incremental UTF-16 to UTF-8 converter for daily rotating logs
# Jalankan via Scheduled Task setiap 1-5 menit

param(
    [string]$SourceFolder = "C:\LOGS\Bio-Connect\",
    [string]$OutputFolder = "C:\LOGS\Bio-Connect\Converted",
    [string]$StateFile = "C:\LOGS\Bio-Connect\converter-state.json",
    [int]$RetentionDays = 3  # Hapus converted logs yang lebih dari 3 hari
)

# Buat folder output jika belum ada
if (!(Test-Path $OutputFolder)) {
    New-Item -ItemType Directory -Path $OutputFolder -Force | Out-Null
}

# Load state (posisi terakhir per file)
$state = @{}
if (Test-Path $StateFile) {
    $state = Get-Content $StateFile -Raw | ConvertFrom-Json -AsHashtable
}
if ($null -eq $state) { $state = @{} }

# Get file hari ini (dan kemarin untuk safety)
$today = Get-Date -Format "yyyyMMdd"
$yesterday = (Get-Date).AddDays(-1).ToString("yyyyMMdd")
$patterns = @("Phox-5151$today.txt", "Phox-5151$yesterday.txt")

# ============================================
# TRACK apakah ada data baru yang diproses
# ============================================
$hasNewData = $false

foreach ($pattern in $patterns) {
    $sourceFile = Join-Path $SourceFolder $pattern

    if (!(Test-Path $sourceFile)) { continue }

    $fileName = Split-Path $sourceFile -Leaf
    $outputFile = Join-Path $OutputFolder $fileName

    # Get file size dan last position
    $fileInfo = Get-Item $sourceFile
    $currentSize = $fileInfo.Length
    $lastPosition = 0

    if ($state.ContainsKey($fileName)) {
        $lastPosition = [long]$state[$fileName]
    }

    # Skip jika tidak ada data baru
    if ($currentSize -le $lastPosition) {
        Write-Host "No new data in $fileName (size: $currentSize, last: $lastPosition)"
        continue
    }

    Write-Host "Processing $fileName from position $lastPosition to $currentSize"

    # Baca hanya bagian baru (incremental)
    $stream = [System.IO.File]::Open($sourceFile, 'Open', 'Read', 'ReadWrite')
    $stream.Seek($lastPosition, 'Begin') | Out-Null

    $bytesToRead = $currentSize - $lastPosition
    $buffer = New-Object byte[] $bytesToRead
    $stream.Read($buffer, 0, $bytesToRead) | Out-Null
    $stream.Close()

    # Decode UTF-16LE ke string
    $newContent = [System.Text.Encoding]::Unicode.GetString($buffer)

    # HANYA tulis ke file jika ada content baru yang valid
    if ($newContent.Length -gt 0) {
        # Append ke file output (UTF-8)
        [System.IO.File]::AppendAllText($outputFile, $newContent, [System.Text.Encoding]::UTF8)

        # Update state
        $state[$fileName] = $currentSize
        $hasNewData = $true

        Write-Host "Converted $bytesToRead bytes from $fileName"
    }
}

# ============================================
# LOG ROTATION - Hapus converted logs > 3 hari
# ============================================
$cutoffDate = (Get-Date).AddDays(-$RetentionDays)
$deletedCount = 0

Get-ChildItem "$OutputFolder\Phox-5151*.txt" -ErrorAction SilentlyContinue | ForEach-Object {
    if ($_.LastWriteTime -lt $cutoffDate) {
        $fileName = $_.Name
        Remove-Item $_.FullName -Force
        Write-Host "Deleted old log: $fileName (older than $RetentionDays days)"
        $deletedCount++

        # Hapus juga dari state file
        if ($state.ContainsKey($fileName)) {
            $state.Remove($fileName)
        }
        $hasNewData = $true  # State berubah karena delete
    }
}

if ($deletedCount -gt 0) {
    Write-Host "Cleaned up $deletedCount old converted log(s)"
}

# ============================================
# HANYA save state jika ada perubahan
# ============================================
if ($hasNewData) {
    $state | ConvertTo-Json | Set-Content $StateFile -Encoding UTF8
    Write-Host "State saved. Conversion complete at $(Get-Date)"
} else {
    Write-Host "No new data to process at $(Get-Date)"
}
```

---

**Setup Scheduled Task (1x run di PowerShell Admin):**

```powershell
# Setup-PhoxConverter.ps1
# Jalankan sekali untuk register scheduled task

$scriptPath = "C:\Scripts\PhoxLogConverter.ps1"
$taskName = "PhoxLogConverter"

# Buat folder scripts jika belum ada
New-Item -ItemType Directory -Path "C:\NEWRELIC" -Force | Out-Null

# Register scheduled task - jalan setiap 1 menit
$action = New-ScheduledTaskAction `
    -Execute "PowerShell.exe" `
    -Argument "-NoProfile -ExecutionPolicy Bypass -File `"$scriptPath`""

$trigger = New-ScheduledTaskTrigger `
    -Once `
    -At (Get-Date) `
    -RepetitionInterval (New-TimeSpan -Minutes 1) `
    -RepetitionDuration (New-TimeSpan -Days 365)

$settings = New-ScheduledTaskSettingsSet `
    -MultipleInstances IgnoreNew `
    -StartWhenAvailable

$principal = New-ScheduledTaskPrincipal `
    -UserId "SYSTEM" `
    -LogonType ServiceAccount `
    -RunLevel Highest

Register-ScheduledTask `
    -TaskName $taskName `
    -Action $action `
    -Trigger $trigger `
    -Settings $settings `
    -Principal $principal `
    -Description "Converts PHOX UTF-16 logs to UTF-8 for New Relic"

Write-Host "Scheduled task '$taskName' created successfully!"
```

---

**Config New Relic Infra Agent:**

```yaml
# File: C:\Program Files\New Relic\newrelic-infra\logging.d\phox-logs.yml

logs:
  - name: phox-logs
    file: 'C:\LOGS\Bio-Connect\Converted\Phox-5151*.txt'
    attributes:
      logtype: phox
      service: bio-connect
      source: phox-device
```

---

## Troubleshooting

### capture() Returns NULL

1. **Regex harus match SELURUH input!** Tambahkan `.*` di awal dan akhir pattern
2. Test regex di [regex101.com](https://regex101.com/) (flavor: **Golang** untuk RE2)
3. Escape special characters: `^` â†’ `\^`, `|` â†’ `\|`, `+` â†’ `\+`
4. Named group syntax: `(?P<field_name>pattern)`

### Check if Logs are Coming In

```sql
FROM Log
SELECT count(*)
WHERE logtype = 'phox'
SINCE 30 minutes ago
```

### View Raw Messages

```sql
FROM Log
SELECT message
WHERE logtype = 'phox'
SINCE 30 minutes ago
LIMIT 20
```

