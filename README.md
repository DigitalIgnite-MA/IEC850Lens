<p align="center">
  <img src="resources/com/digitalignite/iec850lens/res/logo_720.png" alt="DIGITAL IGNITE" width="320">
</p>
<h1 align="center">IEC850Lens</h1>
<p align="center">
  <b>IEC 61850 IED discovery and data model mapping for Windows</b><br>
  A free tool by <a href="https://www.di-morocco.com">DIGITAL IGNITE</a>
</p>
---
About
IEC850Lens is a free tool developed by DIGITAL IGNITE to help engineers test industrial protocols, in
this case IEC 61850 (MMS).
Type in the IP addresses of your IEDs. IEC850Lens connects to each one, reads the data model the IED publishes
about itself and lays it out clearly: logical devices, logical nodes, data objects and attributes, data sets,
report control blocks and GOOSE control blocks, with live values.
It is meant for substation automation engineers, commissioning and FAT/SAT teams, system integrators and OT
security assessors who need to see quickly what an IED really exposes on the network.

Features
Discovery
Add one or many IEDs at once: IP address, optional port and label (one per line)
Custom MMS port per IED (TCP 102 by default)
Discover a single IED, or all of them in parallel
Configurable response timeout
Clear status for each IED: discovered, offline, connection refused, timeout…
Data model mapping
Full LD / LN / DO / DA tree with functional constraints (ST, MX, CF, DC, SP, CO, …)
Description of each logical node class from IEC 61850-7-4 (XCBR, PTOC, MMXU, …)
Search the whole model (Enter jumps to the next match)
Attribute table showing the type and current value of every attribute

Live values
Values with quality and timestamp
Read values on demand, or Live refresh on a timer
Optionally read every value during discovery
Device identification
Vendor, model, serial number, hardware and software revision (LPHD.PhyNam / LLN0.NamPlt)
Model statistics: LD, LN, DO, DA, data sets, RCBs, GoCBs
Data sets, reports and GOOSE
Data sets with every member and its current value
Report control blocks (URCB / BRCB): RptID, DatSet, enabled, ConfRev, BufTm, IntgPd, TrgOps, OptFlds
GOOSE control blocks: GoID, DatSet, enabled, ConfRev, destination MAC, APPID, VLAN, priority, MinTime / MaxTime

Export
ICD file rebuilt from the discovered model
CID file with a communication section (IP address and GSE addresses)
Branded PDF discovery report (device identification, LN table, data sets, RCBs, GoCBs, data object mapping)

Installation
Download the latest `IEC850Lens-x.y.z.msi` from the Releases page.
Run the installer (Next → Next → Install). Administrator rights are needed to install into Program Files.
Start IEC850Lens from the Start menu (group DIGITAL IGNITE) or the desktop shortcut.
Requirements: Windows 10 or 11, 64-bit. The Java runtime is included in the installer, so nothing else is
needed.
Quick start
Click + Add IEDs and enter one IP address per line, e.g. `192.168.10.21` or `192.168.10.22:102 Bay 1 protection`.
Select an IED and click Discover, or click Discover all.
Browse the Overview, Data model, Data sets, Reports and GOOSE tabs.
Use Export to save an ICD, a CID or a PDF report.
Click Disconnect when you are done, so the IED frees the client connection.

About DIGITAL IGNITE
DIGITAL IGNITE builds software for industrial and power-utility environments: OT/ICS cybersecurity, substation
automation and energy tools. IEC850Lens is part of a family of free tools for testing industrial protocols,
alongside ModbusLens (Modbus TCP) and IEC104Lens (IEC 60870-5-104).
	
🌐 Website	www.di-morocco.com
✉️ Email	contact@di-morocco.com
💼 LinkedIn	linkedin.com/company/digitignite
▶️ YouTube	@DIGITALIGNITE-MA
---
<p align="center">© 2026 DIGITAL IGNITE. All rights reserved.</p>
