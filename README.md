# IEC850Lens

**Explore IEC 61850 data models and live values on Windows**

A free, read-only MMS client by [DIGITAL IGNITE](https://www.di-morocco.com).

[![Download the Windows MSI from the latest release](https://img.shields.io/badge/Download-Windows%20MSI-56248C?style=for-the-badge)](../../releases/latest)

**Windows 10 or 11** · 64-bit · Java runtime included

[Installation](#installation) · [Quick start](#quick-start) · [Exports](#exports) · [All releases](../../releases)

IEC850Lens lets substation engineers inspect the data model an intelligent electronic device (IED) exposes over MMS. During commissioning or factory and site acceptance tests (FAT/SAT), you can check signal names, read values with their quality and timestamps, and export the results for your test records.

## Installation

1. Open the [latest GitHub release](../../releases/latest).
2. Under **Assets**, download the file ending in `.msi`, such as `IEC850Lens-x.y.z.msi`.
3. Run the installer and follow the prompts. Installing in `Program Files` requires administrator rights.
4. Open **IEC850Lens** from the **DIGITAL IGNITE** folder in the Windows Start menu or use the desktop shortcut.

The installer includes the Java runtime. You can skip the **Source code** archives.

## Quick start

1. Click **+ Add IEDs**. Enter one IED address per line. You can include a port and a label. The default MMS port is TCP `102`.
2. Select an IED and click **Discover**. Use **Discover all** to read all listed devices in parallel.
3. Open **Data model** and search for a logical node, such as `XCBR`. Press **Enter** to jump to the next match.
4. Select **Read values** for a single update or **Live refresh** for periodic updates.
5. Choose **Export** to save your results. When finished, click **Disconnect** to release the IED connection.

> [!NOTE]
> IEC850Lens opens an active MMS connection to each selected IED. Use it only with devices you are authorized to access. The client reads directories, definitions and values. It does not write values, operate controls, enable reports or transfer files to or from the IED.

## What you can inspect

| Tab | Information available |
| --- | --- |
| **Overview** | Vendor, model, serial number, hardware and software revisions, and counts of model elements and control blocks. |
| **Data model** | Logical devices (LD), logical nodes (LN), data objects (DO) and data attributes (DA). Inspect types, functional constraints, values, quality and timestamps. |
| **Data sets** | Members of each data set and their current values. |
| **Reports** | Buffered and unbuffered report control blocks (BRCBs and URCBs), including report IDs, data set references, trigger options and timing. |
| **GOOSE** | GOOSE control block settings, including destination MAC address, APPID, VLAN, priority and transmission intervals. |

### Connection settings and IEC 61850 field reference

- **Connections** — Set a custom port for each IED and configure the response timeout. Each device shows its own status, such as discovered, offline, connection refused or timeout. You can also read all values during discovery.
- **Identification** — Device information comes from `LPHD.PhyNam` and `LLN0.NamPlt`.
- **Logical nodes** — The browser includes IEC 61850-7-4 class descriptions for nodes such as `XCBR`, `PTOC` and `MMXU`. Functional constraints include `ST`, `MX`, `CF`, `DC`, `SP` and `CO`.
- **Report control blocks** — Inspect `RptID`, `DatSet`, enabled status, `ConfRev`, `BufTm`, `IntgPd`, `TrgOps` and `OptFlds`.
- **GOOSE control blocks** — Inspect `GoID`, `DatSet`, enabled status, `ConfRev`, destination MAC address, APPID, VLAN, priority, `MinTime` and `MaxTime`.
- **Read-only services** — `GetServerDirectory`, `GetLogicalDeviceDirectory`, `GetLogicalNodeDirectory`, `GetDataDefinition`, `GetDataValues`, `GetDataSetDirectory` and `GetRCBValues`.

## Exports

| Format | Contents |
| --- | --- |
| **PDF** | A discovery report with device identification, logical nodes, data sets, report and GOOSE control blocks, and data object mappings. |
| **ICD** | An IED Capability Description file reconstructed from the model available over MMS. |
| **CID** | A Configured IED Description file with a communication section for the IP address and GSE addresses. |

> [!IMPORTANT]
> **Validate ICD and CID exports before engineering use.** MMS exposes only part of the original engineering configuration. IEC850Lens infers common data classes, exports enumerations as `INT8` and suggests an IED name from the logical device names.

## About DIGITAL IGNITE

[DIGITAL IGNITE](https://www.di-morocco.com) develops software for substation automation, energy management and OT/ICS cybersecurity. Its free industrial protocol tools also include **ModbusLens** for Modbus TCP and **IEC104Lens** for IEC 60870-5-104.

[Email DIGITAL IGNITE](mailto:contact@di-morocco.com) · [LinkedIn](https://www.linkedin.com/company/digitignite/) · [YouTube](https://www.youtube.com/@DIGITALIGNITE-MA)

---

© 2026 DIGITAL IGNITE. All rights reserved.
