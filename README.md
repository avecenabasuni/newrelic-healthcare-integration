# 🏥 New Relic Healthcare Integration Monitoring

> End-to-end observability for medical device integration using **New Relic**, covering HL7 messaging, POCT1 protocols, and ASTM blood gas analyzers.

![New Relic](https://img.shields.io/badge/New_Relic-1CE783?style=for-the-badge&logo=newrelic&logoColor=white)
![NRQL](https://img.shields.io/badge/NRQL-008C99?style=for-the-badge&logo=newrelic&logoColor=white)
![HL7](https://img.shields.io/badge/HL7_v2.3-FF6B35?style=for-the-badge)
![POCT1](https://img.shields.io/badge/POCT1--A-6C5CE7?style=for-the-badge)
![ASTM](https://img.shields.io/badge/ASTM_E1381-00B894?style=for-the-badge)

---

## 📋 Overview

This repository contains **production-grade documentation and dashboard configurations** for monitoring healthcare device integration systems using New Relic. It demonstrates real-world implementation of log parsing, NRQL queries, and observability dashboards for medical laboratory devices.

### 🎯 What's Covered

| Protocol | Device Type | Use Case |
|----------|-------------|----------|
| **HL7 v2.3** | Electrolyte Analyzers (PRIME ES) | Parse ORU/ACK messages, track patient results, monitor device activity |
| **POCT1-A** | Point-of-Care Testing (StatStrip, Novanet) | Blood glucose monitoring, QC tracking, device registration |
| **ASTM E1381** | Blood Gas Analyzers (Nova pHOx) | Blood gas analysis (pH, PCO2, PO2, Hb, HCO3-), UTF-16 log conversion |

---

## 📁 Repository Structure

```
├── docs/
│   ├── hl7-parsing.md          # HL7 message parsing rules & NRQL queries
│   ├── poct1-parsing.md        # POCT1-A protocol parsing & device monitoring
│   └── phox-blood-gas.md       # ASTM/blood gas log parsing + UTF-16 converter
├── dashboards/
│   ├── dashboard.json          # Main LabTrack dashboard (New Relic export)
│   ├── labtrack.json           # LabTrack sample log data
│   └── phox.json               # pHOx blood gas sample log data
└── images/                     # Architecture diagrams (coming soon)
```

---

## 🔑 Key Skills Demonstrated

### Log Parsing & Data Engineering
- **Grok patterns** for complex multi-segment medical messages
- **Query-time parsing** with `capture()` for flexible data extraction
- Handling **UTF-16LE → UTF-8 conversion** for legacy medical devices
- **Incremental log processing** with state tracking (PowerShell)

### NRQL (New Relic Query Language)
- Advanced `capture()` regex for extracting nested HL7/POCT1/ASTM fields
- `FACET`, `TIMESERIES`, `CASES()` for multi-dimensional analysis
- `numeric()` conversion for aggregating extracted values
- `filter()` for conditional counting in single queries

### Healthcare IT Standards
- **HL7 v2.3** — Message structure (MSH, PID, PV1, ORC, OBR, OBX segments)
- **POCT1-A** — Point-of-Care Testing connectivity standard (XML-based)
- **ASTM E1381** — Laboratory instrument communication protocol

### Observability Best Practices
- Dashboard design following **SRE/Golden Signals** principles
- Alert condition design with appropriate thresholds
- Device health monitoring (ACK success rates, active devices)
- Abnormal result detection (High/Low flags)

---

## 📊 Dashboard Highlights

### HL7 / LabTrack Monitoring
- 📈 **Message Flow** — Incoming vs Outgoing message counts
- 📋 **Message Type Distribution** — ORU, ACK, ORM breakdown
- ✅ **ACK Success Rate** — Real-time acknowledgment monitoring
- 🔬 **Electrolyte Results** — Na, K, Cl-, Ca++, Mg++ values table
- ⚠️ **Abnormal Results** — Flagged High/Low results by analyte
- 🏥 **Tests by Location** — Geographic distribution of tests

### POCT1 / Novanet Monitoring
- 🩸 **Patient vs QC Tests** — Daily test volume split
- 📱 **Active Devices** — Real-time device registration tracking
- 📊 **Electrolyte Trends** — Hourly average Na/K trends
- 🔧 **QC Tracking** — Lot numbers, expiration dates, QC levels

### Blood Gas (pHOx) Monitoring
- 🫁 **Blood Gas Trends** — pH, PCO2, PO2 over time
- 🩺 **Patient vs Calibration** — Arterial tests vs Cal runs
- 📡 **ACK Rate** — Communication reliability
- 🚨 **Abnormal Flags** — High/Low result detection

---

## 🚀 How to Use

### Import Dashboard to New Relic
1. Go to **New Relic → Dashboards → Import dashboard**
2. Paste the contents of any `.json` file from `dashboards/`
3. Update `logtype` filters to match your log configuration

### Apply Parsing Rules
1. Go to **New Relic → Logs → Parsing**
2. Follow the configuration in each doc file under `docs/`
3. Test with sample logs provided in the documentation

---

## 🛠️ Tech Stack

- **Observability**: New Relic One, NRQL
- **Log Forwarding**: New Relic Infrastructure Agent (Fluent Bit)
- **Protocols**: HL7 v2.3, POCT1-A, ASTM E1381
- **Middleware**: Bio-Connect, Novanet, LabTrack
- **Scripting**: PowerShell (log conversion)

---

## 📄 License

This project is provided as a portfolio reference. All sensitive data (patient IDs, hostnames, facility names) has been redacted.

---

## 👤 Author

Healthcare IT & Observability Engineer with expertise in medical device integration, network monitoring, and SRE practices.
