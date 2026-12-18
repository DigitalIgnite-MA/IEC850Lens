# IEC850Lens

**IEC 61850 for Windows** · Free tool by [DIGITAL IGNITE](https://www.di-morocco.com)

IEC850Lens reads the IEC 61850 data model published by an intelligent electronic device (IED) over MMS. Follow a signal from its logical device to its individual attributes, check live values and document the configuration for acceptance testing.

[Download the latest Windows installer](../../releases/latest) · [All releases](../../releases) · [Quick start](#quick-start) · [Features](#features)

## Installation

**System requirements** — Windows 10 or 11 (64-bit).

1. Open the [latest release](../../releases/latest) and download the **IEC850Lens** file ending in `.msi` under **Assets**.
2. Run the installer and follow the prompts.
3. Open **IEC850Lens** from the Windows Start menu.

## Quick start

1. Click **+ Add IEDs**. Enter one device address per line, with an optional port and label. The default MMS port is TCP `102`.
2. Select your test IED and click **Discover**.
3. Open **Data model** and search for a logical node such as `XCBR`. Press **Enter** to move to the next match.
4. Choose **Read values** for a single update or **Live refresh** for periodic readings. Check the value, quality and timestamp together.
5. Select **Export** to save the results. Click **Disconnect** when finished to release the connection.

**Read-only operation** — IEC850Lens opens an active MMS connection. It reads directories, definitions and values without writing values, operating controls, enabling reports or transferring files to or from the IED.

## Features

| Tab | What you can inspect |
| --- | --- |
| **Overview** | Vendor, model, serial number, hardware and software revisions, and counts of model elements and control blocks. |
| **Data model** | Logical devices, logical nodes, data objects and data attributes. Inspect types, functional constraints and descriptions of logical node classes. |
| **Data sets** | Each data set, its members and their current values. |
| **Reports** | Buffered and unbuffered report control blocks, their data sets, trigger options and timing. |
| **GOOSE** | Control block settings, destination MAC address, APPID, VLAN, priority and transmission intervals. |

### Comparing IEDs

Use **Discover all** to read the configured IEDs in parallel. Each device has its own connection status. You can set a custom port per IED, adjust the response timeout and choose whether to read values during discovery.

### Engineering details

- **Identification** — Device information comes from `LPHD.PhyNam` and `LLN0.NamPlt`.
- **Logical nodes** — Browse IEC 61850-7-4 class descriptions for nodes such as `XCBR`, `PTOC` and `MMXU`.
- **Reports** — Review `RptID`, `DatSet`, enabled status, `ConfRev`, `BufTm`, `IntgPd`, `TrgOps` and `OptFlds`.
- **GOOSE** — Check `GoID`, `DatSet`, enabled status, `ConfRev`, `MinTime` and `MaxTime` alongside the addressing information.

### Exports

| Format | Contents |
| --- | --- |
| **PDF** | Device identification, logical nodes, data sets, report and GOOSE control blocks, and data object mappings. |
| **ICD** | An IED Capability Description reconstructed from the model available over MMS. |
| **CID** | A Configured IED Description with a communication section for the IP address and GSE addresses. |

**Validate reconstructed files before engineering use.** MMS exposes only part of the engineering configuration. IEC850Lens infers common data classes, represents enumerations as `INT8` and suggests an IED name based on logical device names.

## About DIGITAL IGNITE

DIGITAL IGNITE develops software for substation automation, energy management and industrial cybersecurity.

Other free protocol tools from DIGITAL IGNITE include **ModbusLens** (Modbus TCP), **IEC104Lens** (IEC 60870-5-104), and **DNP3Lens** (DNP3).

[Website](https://www.di-morocco.com) · [contact@di-morocco.com](mailto:contact@di-morocco.com) · [LinkedIn](https://www.linkedin.com/company/digitignite/) · [YouTube](https://www.youtube.com/@DIGITALIGNITE-MA)

---

© 2026 DIGITAL IGNITE. All rights reserved.
