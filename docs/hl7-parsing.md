# HL7 Message Parsing Rules (Best Practice)

## Overview

Log HL7 dari LabTrack masuk sebagai **satu log entry** yang berisi **multiple segments**:

```
1/27/2026 18:15:47	OUT: 	MSH|...|ORU^R01|...PID|1||260270299-2||...PV1|1||LAB Central...ORC|NW|...OBR|1|...OBX|1|NM|Na^Na^|...OBX|2|NM|K^K^|...
```

Karena New Relic hanya apply **SATU parsing rule** per log entry, kita menggunakan pendekatan:

- **Single Parsing Rule** untuk extract header info dari MSH (message terpenting)
- **Query Time Parsing** dengan `capture()` untuk extract data lainnya saat query

---

## Parsing Rule: HL7 MSH Parser

### Configuration

| Setting            | Value                                        |
| ------------------ | -------------------------------------------- | --- |
| **Name**           | `HL7_MSH_Parser`                             |
| **Field to parse** | `message`                                    |
| **Filter (NRQL)**  | `logtype = 'labtrack' AND message LIKE '%MSH | %'` |

### Grok Pattern

```grok
%{DATA:log_datetime}\s+%{DATA:direction}:\s+\t%{DATA}MSH\|%{DATA:field_sep}\|%{DATA:sending_app}\^%{DATA:sending_device}\^%{DATA:sending_location}\|%{DATA}\|%{DATA:receiving_app}\|%{DATA}\|%{DATA:msg_datetime}\|\|%{DATA:msg_type}\^%{DATA:trigger_event}\|%{DATA:msg_control_id}\|%{DATA:processing_id}\|%{DATA:version_id}
```

### Extracted Fields

| Field              | Type   | Description           | Example              |
| ------------------ | ------ | --------------------- | -------------------- |
| `log_datetime`     | string | Log timestamp         | 1/27/2026 18:15:47   |
| `direction`        | string | IN or OUT             | OUT                  |
| `field_sep`        | string | Field separator       | ^~\&                 |
| `sending_app`      | string | Sending application   | BIO-CONNECT          |
| `sending_device`   | string | Device ID             | 128-31-18-101-61-210 |
| `sending_location` | string | Location/model        | PRIME ES COMP        |
| `receiving_app`    | string | Receiving application | LabTrack             |
| `msg_datetime`     | string | Message datetime      | 20260127181547       |
| `msg_type`         | string | Message type          | ORU                  |
| `trigger_event`    | string | Trigger event         | R01                  |
| `msg_control_id`   | string | Message control ID    | BC662400             |
| `processing_id`    | string | Processing ID         | P                    |
| `version_id`       | string | HL7 version           | 2.3                  |

### Sample Logs

**ORU Message (OUT):**

```
1/27/2026 18:15:47	OUT: 	MSH|^~\&|BIO-CONNECT^128-31-18-101-61-210^PRIME ES COMP||LabTrack||20260127181547||ORU^R01|BC662400|P|2.3PID|1||260270299-2||...
```

**ACK Message (IN):**

```
1/27/2026 18:15:47	IN: 	MSH|^~\&|EnsembleHL7|ISC|BIO-CONNECT^128-31-18-101-61-210^PRIME ES COMP||202601271809||ACK^R01|BC662400|P|2.3MSA|CA|BC662400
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

---

## Extract Patient Data (PID Segment)

```sql
FROM Log
SELECT
  capture(message, r'.*PID\|\d+\|\|(?P<patient_id>[^\|]+)\|.*') as patient_id,
  capture(message, r'.*PID\|[^\|]*\|[^\|]*\|[^\|]*\|[^\|]*\|(?P<patient_name>[^,]*),.*') as patient_name
WHERE logtype = 'labtrack'
  AND message LIKE '%PID|%'
SINCE 1 hour ago
WITH TIMEZONE 'Asia/Jakarta'
```

**Fields:**
| Field | Description | Example |
|-------|-------------|---------|
| `patient_id` | Patient ID | 260270299-2 |
| `patient_name` | Patient name | (from name field) |

---

## Extract Visit/Location Data (PV1 Segment)

```sql
FROM Log
SELECT
  capture(message, r'.*PV1\|\d+\|\|(?P<location>[^\^]+)\^.*') as location,
  capture(message, r'.*PV1\|[^\^]*\^[^\^]*\^[^\^]*\^(?P<facility>[^\^]+)\^.*') as facility
WHERE logtype = 'labtrack'
  AND message LIKE '%PV1|%'
SINCE 1 hour ago
WITH TIMEZONE 'Asia/Jakarta'
```

**Fields:**
| Field | Description | Example |
|-------|-------------|---------|
| `location` | Assigned location | LAB Central |
| `facility` | Facility name | Hospital Name |

---

## Extract Order Data (ORC Segment)

```sql
FROM Log
SELECT
  capture(message, r'.*ORC\|(?P<order_control>\w+)\|.*') as order_control,
  capture(message, r'.*ORC\|[^\|]*\|(?P<placer_order>[^\|]*)\|.*') as placer_order,
  capture(message, r'.*ORC\|[^\|]*\|[^\|]*\|(?P<filler_order>[^\|]*)\|.*') as filler_order,
  capture(message, r'.*ORC\|[^\|]*\|[^\|]*\|[^\|]*\|[^\|]*\|(?P<order_status>\w+)\|.*') as order_status
WHERE logtype = 'labtrack'
  AND message LIKE '%ORC|%'
SINCE 1 hour ago
WITH TIMEZONE 'Asia/Jakarta'
```

**Fields:**
| Field | Description | Example |
|-------|-------------|---------|
| `order_control` | Order control code | NW (New), CA (Cancel) |
| `placer_order` | Placer order number | ^HIS |
| `filler_order` | Filler order number | 16191000000000 |
| `order_status` | Order status | CM (Complete) |

---

## Extract Lab Results (OBX Segments)

### Sodium (Na)

```sql
FROM Log
SELECT
  capture(message, r'.*OBX\|\d+\|NM\|Na\^Na\^[^\|]*\|\d+\|(?P<na_value>[\d.]+)\|.*') as na_value,
  capture(message, r'.*OBX\|\d+\|NM\|Na\^Na\^[^\|]*\|\d+\|[^\|]+\|(?P<na_unit>[^\|]+)\|.*') as na_unit,
  capture(message, r'.*OBX\|\d+\|NM\|Na\^Na\^[^\|]*\|\d+\|[^\|]+\|[^\|]+\|(?P<na_range>[^\|]*)\|(?P<na_flag>[^\|]*)\|.*') as na_flag
WHERE logtype = 'labtrack'
  AND message LIKE '%|Na^Na^|%'
SINCE 1 hour ago
WITH TIMEZONE 'Asia/Jakarta'
```

### Potassium (K)

```sql
FROM Log
SELECT
  capture(message, r'.*OBX\|\d+\|NM\|K\^K\^[^\|]*\|\d+\|(?P<k_value>[\d.]+)\|.*') as k_value,
  capture(message, r'.*OBX\|\d+\|NM\|K\^K\^[^\|]*\|\d+\|[^\|]+\|[^\|]+\|[^\|]*\|(?P<k_flag>[^\|]*)\|.*') as k_flag
WHERE logtype = 'labtrack'
  AND message LIKE '%|K^K^|%'
SINCE 1 hour ago
WITH TIMEZONE 'Asia/Jakarta'
```

### Chloride (Cl-)

```sql
FROM Log
SELECT
  capture(message, r'.*OBX\|\d+\|NM\|Cl-\^Cl-\^[^\|]*\|\d+\|(?P<cl_value>[\d.]+)\|.*') as cl_value,
  capture(message, r'.*OBX\|\d+\|NM\|Cl-\^Cl-\^[^\|]*\|\d+\|[^\|]+\|[^\|]+\|[^\|]*\|(?P<cl_flag>[^\|]*)\|.*') as cl_flag
WHERE logtype = 'labtrack'
  AND message LIKE '%|Cl-^Cl-^|%'
SINCE 1 hour ago
WITH TIMEZONE 'Asia/Jakarta'
```

### Calcium (Ca++)

```sql
FROM Log
SELECT
  capture(message, r'.*OBX\|\d+\|NM\|Ca\+\+\^Ca\+\+\^[^\|]*\|\d+\|(?P<ca_value>[\d.]+)\|.*') as ca_value,
  capture(message, r'.*OBX\|\d+\|NM\|Ca\+\+\^Ca\+\+\^[^\|]*\|\d+\|[^\|]+\|[^\|]+\|[^\|]*\|(?P<ca_flag>[^\|]*)\|.*') as ca_flag
WHERE logtype = 'labtrack'
  AND message LIKE '%|Ca++^Ca++^|%'
SINCE 1 hour ago
WITH TIMEZONE 'Asia/Jakarta'
```

### Magnesium (Mg++)

```sql
FROM Log
SELECT
  capture(message, r'.*OBX\|\d+\|NM\|Mg\+\+\^Mg\+\+\^[^\|]*\|\d+\|(?P<mg_value>[\d.]+)\|.*') as mg_value,
  capture(message, r'.*OBX\|\d+\|NM\|Mg\+\+\^Mg\+\+\^[^\|]*\|\d+\|[^\|]+\|[^\|]+\|[^\|]*\|(?P<mg_flag>[^\|]*)\|.*') as mg_flag
WHERE logtype = 'labtrack'
  AND message LIKE '%|Mg++^Mg++^|%'
SINCE 1 hour ago
WITH TIMEZONE 'Asia/Jakarta'
```

**Note:** `Ca++` dan `Mg++` perlu escape: `Ca\+\+` dan `Mg\+\+`

---

## Extract ACK Data (MSA Segment)

```sql
FROM Log
SELECT
  capture(message, r'.*MSA\|(?P<ack_code>\w+)\|(?P<ack_control_id>[^\r\n]+).*') as ack_code,
  capture(message, r'.*MSA\|(?P<ack_code>\w+)\|.*') as ack_code
WHERE logtype = 'labtrack'
  AND message LIKE '%ACK^%'
  AND message LIKE '%MSA|%'
SINCE 1 hour ago
WITH TIMEZONE 'Asia/Jakarta'
```

**Fields:**
| Field | Description | Example |
|-------|-------------|---------|
| `ack_code` | CA=Accept, CE=Error, CR=Reject | CA |
| `ack_control_id` | Control ID being acknowledged | BC662400 |

---

## Dashboard Queries

### Total Messages Today (IN vs OUT)

```sql
FROM Log
SELECT
  filter(count(*), WHERE message LIKE '%	IN:%') as 'Incoming',
  filter(count(*), WHERE message LIKE '%	OUT:%') as 'Outgoing'
WHERE logtype = 'labtrack'
  AND message LIKE '%MSH|%'
SINCE today
WITH TIMEZONE 'Asia/Jakarta'
```

### Message Types Distribution

```sql
FROM Log
SELECT count(*)
WHERE logtype = 'labtrack'
  AND message LIKE '%MSH|%'
FACET CASES(
  WHERE message LIKE '%|ORU^R01|%' AS 'ORU (Results)',
  WHERE message LIKE '%|ACK^R01|%' AS 'ACK (Acknowledgment)',
  WHERE message LIKE '%|ORM^O01|%' AS 'ORM (Order)'
)
SINCE 24 hours ago
WITH TIMEZONE 'Asia/Jakarta'
```

### ACK Success Rate

```sql
FROM Log
SELECT
  percentage(count(*), WHERE message LIKE '%MSA|CA|%') as 'Success Rate (%)'
WHERE logtype = 'labtrack'
  AND message LIKE '%ACK^%'
SINCE 1 hour ago
WITH TIMEZONE 'Asia/Jakarta'
```

### Active Devices (Last Hour)

```sql
FROM Log
SELECT
  uniqueCount(capture(message, r'.*\|(?P<device>[0-9]+-[0-9]+-[0-9]+-[0-9]+-[0-9]+-[0-9]+)\^.*')) as 'Active Devices'
WHERE logtype = 'labtrack'
  AND message LIKE '%MSH|%'
  AND message LIKE '%	OUT:%'
SINCE 1 hour ago
WITH TIMEZONE 'Asia/Jakarta'
```

### Electrolyte Values Table

```sql
FROM Log
SELECT
  capture(message, r'.*PID\|\d+\|\|(?P<pid>[^\|]+)\|.*') as 'Patient ID',
  capture(message, r'.*OBX\|\d+\|NM\|Na\^Na\^[^\|]*\|\d+\|(?P<na>[\d.]+)\|.*') as 'Na',
  capture(message, r'.*OBX\|\d+\|NM\|K\^K\^[^\|]*\|\d+\|(?P<k>[\d.]+)\|.*') as 'K',
  capture(message, r'.*OBX\|\d+\|NM\|Cl-\^Cl-\^[^\|]*\|\d+\|(?P<cl>[\d.]+)\|.*') as 'Cl-'
WHERE logtype = 'labtrack'
  AND message LIKE '%ORU^R01%'
  AND message LIKE '%|Na^Na^|%'
SINCE 6 hours ago
LIMIT 50
WITH TIMEZONE 'Asia/Jakarta'
```

### Abnormal Results Count

```sql
FROM Log
SELECT count(*)
WHERE logtype = 'labtrack'
  AND message LIKE '%ORU^R01%'
  AND (message LIKE '%|H|||F|%' OR message LIKE '%|L|||F|%')
FACET CASES(
  WHERE message LIKE '%|Na^Na^|%' AS 'Sodium',
  WHERE message LIKE '%|K^K^|%' AS 'Potassium',
  WHERE message LIKE '%|Cl-^Cl-^|%' AS 'Chloride',
  WHERE message LIKE '%|Ca++^Ca++^|%' AS 'Calcium',
  WHERE message LIKE '%|Mg++^Mg++^|%' AS 'Magnesium'
)
SINCE 24 hours ago
WITH TIMEZONE 'Asia/Jakarta'
```

### Tests by Location

```sql
FROM Log
SELECT count(*) as 'Tests'
WHERE logtype = 'labtrack'
  AND message LIKE '%ORU^R01%'
FACET capture(message, r'.*PV1\|\d+\|\|(?P<loc>[^\^]+)\^.*')
SINCE 24 hours ago
WITH TIMEZONE 'Asia/Jakarta'
```

---

## Validation Queries

### Check if Parsing Rule Works

```sql
FROM Log
SELECT msg_type, trigger_event, msg_control_id, direction
WHERE logtype = 'labtrack'
  AND msg_type IS NOT NULL
SINCE 1 hour ago
LIMIT 10
```

### Check logtype Attribute

```sql
FROM Log
SELECT logtype, count(*)
WHERE message LIKE '%MSH|%'
FACET logtype
SINCE 1 hour ago
```

---

## Troubleshooting

### capture() Returns NULL

1. **Regex harus match SELURUH input!** Tambahkan `.*` di awal dan akhir pattern
2. Test regex di [regex101.com](https://regex101.com/) (flavor: **Golang** untuk RE2)
3. Escape special characters: `+` â†’ `\+`, `|` â†’ `\|`, `^` â†’ `\^`
4. Named group syntax: `(?P<field_name>pattern)`

### Contoh Debugging capture()

```sql
-- Cek apakah capture match
FROM Log
SELECT
  message,
  capture(message, r'.*PID\|\d+\|\|(?P<pid>[^\|]+)\|.*') as captured_pid
WHERE logtype = 'labtrack'
  AND message LIKE '%PID|%'
SINCE 30 minutes ago
LIMIT 5
```

### Parsing Rule Tidak Match

1. Verify `logtype = 'labtrack'` exists di logs
2. Check pattern match di New Relic Parsing UI dengan sample log
3. Pastikan tidak ada whitespace/special characters yang tidak ter-escape

### Performance Issues

1. Tambahkan filter spesifik: `AND message LIKE '%specific_pattern%'`
2. Batasi time range
3. Hindari regex terlalu complex di capture()

---

## Quick Reference

| Field ingin di-extract | Regex Pattern                                                   |
| ---------------------- | --------------------------------------------------------------- |
| Patient ID             | `r'.*PID\|\d+\|\|(?P<pid>[^\|]+)\|.*'`                          |
| Location               | `r'.*PV1\|\d+\|\|(?P<loc>[^\^]+)\^.*'`                          |
| Order Status           | `r'.*ORC\|[^\|]*\|[^\|]*\|[^\|]*\|[^\|]*\|(?P<status>\w+)\|.*'` |
| Na Value               | `r'.*OBX\|\d+\|NM\|Na\^Na\^[^\|]*\|\d+\|(?P<na>[\d.]+)\|.*'`    |
| K Value                | `r'.*OBX\|\d+\|NM\|K\^K\^[^\|]*\|\d+\|(?P<k>[\d.]+)\|.*'`       |
| ACK Code               | `r'.*MSA\|(?P<code>\w+)\|.*'`                                   |
| Device ID              | `r'.*\|(?P<dev>[0-9]+-[0-9]+-[0-9]+-[0-9]+-[0-9]+-[0-9]+)\^.*'` |

---

## Summary

Dengan pendekatan **Single Rule + Query Time Parsing**, kamu bisa:

âœ… Parse header info dengan satu rule (HL7_MSH_Parser)
âœ… Extract patient data dengan capture() (PID segment)
âœ… Extract lab results dengan capture() (OBX segments)
âœ… Monitor ACK success rate (MSA segment)
âœ… Track device activity

**Rule yang perlu di-set di New Relic:**

1. **HL7_MSH_Parser** - Extract MSH header fields

**Sisanya pakai capture() di query time!**

