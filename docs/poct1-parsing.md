# POCT1 Message Parsing Rules

## Overview

Log POCT1 dari Novanet masuk sebagai **satu log entry** yang berisi **multiple message types**:

```
<!--timestamp--><REQ.R01>...</REQ.R01><!--timestamp--><OBS.R02>...</OBS.R02><!--timestamp--><ACK.R01>...</ACK.R01>...
```

Karena New Relic hanya apply **SATU parsing rule** per log entry, kita menggunakan pendekatan:

- **Single Parsing Rule** untuk extract header info dari OBS (message terpenting)
- **Query Time Parsing** dengan `capture()` untuk extract data lainnya saat query

---

## Parsing Rule: POCT1 OBS Parser

### Configuration

| Setting            | Value                                             |
| ------------------ | ------------------------------------------------- |
| **Name**           | `POCT1_OBS_Parser`                                |
| **Field to parse** | `message`                                         |
| **Filter (NRQL)**  | `logtype = 'novanet' AND message LIKE '%<OBS.R%'` |

### Grok Pattern

```grok
%{DATA}<OBS\.R%{INT:record_number}><HDR><HDR\.control_id V="%{DATA:hdr_control_id}"/><HDR\.version_id V="%{DATA:hdr_version_id}"/><HDR\.creation_dttm V="%{DATA:hdr_creation_dttm}"/></HDR><SVC><SVC\.role_cd V="%{DATA:service_role}" /><SVC\.observation_dttm V="%{DATA:observation_datetime}" />
```

### Extracted Fields

| Field                  | Type   | Description             | Example                   |
| ---------------------- | ------ | ----------------------- | ------------------------- |
| `record_number`        | string | Record number           | 02                        |
| `hdr_control_id`       | string | Control ID              | 4000                      |
| `hdr_version_id`       | string | Protocol version        | POCT1                     |
| `hdr_creation_dttm`    | string | Creation datetime       | 2026-01-27T17:18:28+07:00 |
| `service_role`         | string | OBS=Patient, LQC=Lab QC | LQC                       |
| `observation_datetime` | string | Test datetime           | 2026-01-27T17:12:01+07:00 |

### Sample Log

```
<!--1/27/2026 17:18:28--><REQ.R01>...</REQ.R01><!--1/27/2026 17:18:28--><OBS.R02><HDR><HDR.control_id V="4000"/><HDR.version_id V="POCT1"/><HDR.creation_dttm V="2026-01-27T17:18:28+07:00"/></HDR><SVC><SVC.role_cd V="LQC" /><SVC.observation_dttm V="2026-01-27T17:12:01+07:00" /><CTC>...</CTC></SVC></OBS.R02>
```

---

## Query Time Parsing dengan capture()

Untuk extract data yang tidak ter-parse oleh rule di atas, gunakan function `capture()` di NRQL.

### Syntax

```sql
capture(attribute, r'.*pattern_dengan_named_group.*') as field_name
```

> **PENTING:** Regular expression harus match **SELURUH** input string!  
> Selalu tambahkan `.*` di awal dan akhir pattern.

**Contoh BENAR:**

```sql
capture(message, r'.*<DEV\.device_id V="(?P<id>[^"]+)".*')
```

**Contoh SALAH:**

```sql
capture(message, r'<DEV\.device_id V="(?P<id>[^"]+)"')  -- TIDAK MATCH!
```

---

## Extract ACK (Acknowledgment) Data

```sql
FROM Log
SELECT
  capture(message, r'.*<ACK\.type_cd V="(?P<ack_type>[^"]+)".*') as ack_type,
  capture(message, r'.*<ACK\.ack_control_id V="(?P<ack_control_id>[^"]+)".*') as ack_control_id
WHERE logtype = 'novanet'
  AND message LIKE '%<ACK.R%'
SINCE 1 hour ago
```

**Fields:**
| Field | Description | Example |
|-------|-------------|---------|
| `ack_type` | AA=Accept, AE=Error, AR=Reject | AA |
| `ack_control_id` | Control ID being acknowledged | 4000 |

---

## Extract HEL (Device Registration) Data

```sql
FROM Log
SELECT
  capture(message, r'.*<DEV\.device_id V="(?P<device_id>[^"]+)".*') as device_id,
  capture(message, r'.*>(?P<device_location>[^<]+)</DEV\.device_id>.*') as device_location,
  capture(message, r'.*<DEV\.device_name V="(?P<device_name>[^"]+)".*') as device_name,
  capture(message, r'.*<DEV\.model_id V="(?P<model_id>[^"]+)".*') as model_id,
  capture(message, r'.*<DEV\.serial_id V="(?P<serial_id>[^"]+)".*') as serial_id
WHERE logtype = 'novanet'
  AND message LIKE '%<HEL.R%'
SINCE 1 hour ago
```

**Fields:**
| Field | Description | Example |
|-------|-------------|---------|
| `device_id` | Device ID | 185035221029 |
| `device_location` | Location string | Hospital Name^BPJS WARD |
| `device_name` | Device name | BPJS WARD |
| `model_id` | Device model | StatStrip79 |
| `serial_id` | Serial number | 185035221029 |

---

## Extract Test Results (Na, K, Cl-, Ca++, Mg++)

```sql
FROM Log
SELECT
  capture(message, r'.*<OBS\.observation_id V="Na" /><OBS\.value V="(?P<na>[^"]+)".*') as sodium_mmol,
  capture(message, r'.*<OBS\.observation_id V="K" /><OBS\.value V="(?P<k>[^"]+)".*') as potassium_mmol,
  capture(message, r'.*<OBS\.observation_id V="Cl-" /><OBS\.value V="(?P<cl>[^"]+)".*') as chloride_mmol,
  capture(message, r'.*<OBS\.observation_id V="Ca\+\+" /><OBS\.value V="(?P<ca>[^"]+)".*') as calcium_mmol,
  capture(message, r'.*<OBS\.observation_id V="Mg\+\+" /><OBS\.value V="(?P<mg>[^"]+)".*') as magnesium_mmol
WHERE logtype = 'novanet'
  AND message LIKE '%<OBS.R%'
  AND message LIKE '%observation_id V="Na"%'
SINCE 1 hour ago
```

**Note:** `Ca++` dan `Mg++` perlu escape: `Ca\+\+` dan `Mg\+\+`

---

## Extract QC (Quality Control) Data

```sql
FROM Log
SELECT
  capture(message, r'.*<CTC\.name V="(?P<qc_name>[^"]+)".*') as qc_name,
  capture(message, r'.*<CTC\.lot_number V="(?P<lot_number>[^"]+)".*') as lot_number,
  capture(message, r'.*<CTC\.expiration_date V="(?P<expiration_date>[^"]+)".*') as expiration_date,
  capture(message, r'.*<CTC\.level_cd V="(?P<qc_level>[^"]+)".*') as qc_level
WHERE logtype = 'novanet'
  AND message LIKE '%<OBS.R%'
  AND message LIKE '%<SVC.role_cd V="LQC"%'
SINCE 1 hour ago
```

---

## Extract Patient Data (untuk OBS dengan role_cd = OBS)

```sql
FROM Log
SELECT
  capture(message, r'.*<PT\.patient_id V="(?P<patient_id>[^"]+)".*') as patient_id,
  capture(message, r'.*<PT\.name V="(?P<patient_name>[^"]+)".*') as patient_name,
  capture(message, r'.*<PT\.gender_cd V="(?P<gender>[^"]+)".*') as gender
WHERE logtype = 'novanet'
  AND message LIKE '%<OBS.R%'
  AND message LIKE '%<SVC.role_cd V="OBS"%'
SINCE 1 hour ago
```

---

## Dashboard Queries

### Total Tests Today (Patient vs QC)

```sql
FROM Log
SELECT
  filter(count(*), WHERE message LIKE '%<SVC.role_cd V="OBS"%') as 'Patient Tests',
  filter(count(*), WHERE message LIKE '%<SVC.role_cd V="LQC"%') as 'QC Tests'
WHERE logtype = 'novanet'
  AND message LIKE '%<OBS.R%'
SINCE today
WITH TIMEZONE 'Asia/Jakarta'
```

### ACK Success Rate

```sql
FROM Log
SELECT
  percentage(count(*), WHERE message LIKE '%<ACK.type_cd V="AA"%') as 'Success Rate (%)'
WHERE logtype = 'novanet'
  AND message LIKE '%<ACK.R%'
SINCE 1 hour ago
WITH TIMEZONE 'Asia/Jakarta'
```

### Active Devices (Last Hour)

```sql
FROM Log
SELECT
  uniqueCount(capture(message, r'.*<DEV\.device_id V="(?P<id>[^"]+)".*')) as 'Active Devices'
WHERE logtype = 'novanet'
  AND message LIKE '%<HEL.R%'
SINCE 1 hour ago
WITH TIMEZONE 'Asia/Jakarta'
```

### Devices List

```sql
FROM Log
SELECT
  latest(capture(message, r'.*<DEV\.device_name V="(?P<name>[^"]+)".*')) as 'Device Name',
  latest(capture(message, r'.*<DEV\.model_id V="(?P<model>[^"]+)".*')) as 'Model',
  count(*) as 'Message Count'
WHERE logtype = 'novanet'
  AND message LIKE '%<HEL.R%'
FACET capture(message, r'.*<DEV\.device_id V="(?P<id>[^"]+)".*')
SINCE 24 hours ago
WITH TIMEZONE 'Asia/Jakarta'
```

### Electrolyte Trends (Average per Hour)

```sql
FROM Log
SELECT
  average(numeric(capture(message, r'.*<OBS\.observation_id V="Na" /><OBS\.value V="(?P<v>[^"]+)".*'))) as 'Na (mmol/L)',
  average(numeric(capture(message, r'.*<OBS\.observation_id V="K" /><OBS\.value V="(?P<v>[^"]+)".*'))) as 'K (mmol/L)'
WHERE logtype = 'novanet'
  AND message LIKE '%<OBS.R%'
  AND message LIKE '%observation_id V="Na"%'
SINCE 24 hours ago
TIMESERIES 1 hour
WITH TIMEZONE 'Asia/Jakarta'
```

### Tests by Device

```sql
FROM Log
SELECT count(*) as 'Tests'
WHERE logtype = 'novanet'
  AND message LIKE '%<OBS.R%'
  AND message LIKE '%<SVC.role_cd V="OBS"%'
FACET capture(message, r'.*<DEV\.device_name V="(?P<name>[^"]+)".*')
SINCE 24 hours ago
WITH TIMEZONE 'Asia/Jakarta'
```

---

## Validation Queries

### Check if Parsing Rule Works

```sql
FROM Log
SELECT hdr_control_id, hdr_version_id, service_role, observation_datetime
WHERE logtype = 'novanet'
  AND hdr_version_id = 'POCT1'
SINCE 1 hour ago
LIMIT 10
```

### Check logtype Attribute

```sql
FROM Log
SELECT logtype, count(*)
WHERE message LIKE '%POCT1%'
FACET logtype
SINCE 1 hour ago
```

---

## Troubleshooting

### capture() Returns NULL

1. **Regex harus match SELURUH input!** Tambahkan `.*` di awal dan akhir pattern
2. Test regex di [regex101.com](https://regex101.com/) (flavor: **Golang** untuk RE2)
3. Escape special characters: `+` â†’ `\+`, `.` â†’ `\.`, `(` â†’ `\(`
4. Named group syntax: `(?P<field_name>pattern)`

### Contoh Debugging capture()

```sql
-- Cek apakah capture match
FROM Log
SELECT
  message,
  capture(message, r'.*<DEV\.device_id V="(?P<id>[^"]+)".*') as captured_id
WHERE logtype = 'novanet'
  AND message LIKE '%<HEL.R%'
SINCE 30 minutes ago
LIMIT 5
```

### Parsing Rule Tidak Match

1. Verify `logtype = 'novanet'` exists di logs
2. Check pattern match di New Relic Parsing UI dengan sample log
3. Hindari `\\\"` - gunakan `"` langsung

### Performance Issues

1. Tambahkan filter spesifik: `AND message LIKE '%specific_pattern%'`
2. Batasi time range
3. Hindari regex terlalu complex di capture()

---

## Quick Reference

| Field ingin di-extract | Regex Pattern                                                       |
| ---------------------- | ------------------------------------------------------------------- |
| Device ID              | `r'.*<DEV\.device_id V="(?P<id>[^"]+)".*'`                          |
| Device Name            | `r'.*<DEV\.device_name V="(?P<name>[^"]+)".*'`                      |
| ACK Type               | `r'.*<ACK\.type_cd V="(?P<type>[^"]+)".*'`                          |
| Patient ID             | `r'.*<PT\.patient_id V="(?P<pid>[^"]+)".*'`                         |
| Na Value               | `r'.*<OBS\.observation_id V="Na" /><OBS\.value V="(?P<v>[^"]+)".*'` |

