# Project 01: Home SOC Lab (Windows + Splunk Enterprise)

## Objective
Build a functional, resource-efficient Security Operations Center (SOC) lab on an 8 GB RAM Windows host to ingest live Windows Event Logs, run SPL queries, and detect failed logon attempts (**Event ID 4625**).

## Lab Architecture
* **Host OS:** Windows (8 GB RAM, 1 TB Storage)
* **SIEM:** Splunk Enterprise (Local Instance — `http://localhost:8000`)
* **Attacker VM:** Kali Linux (2 GB RAM allocated)
* **Log Sources:** Windows Local Event Logs (`Application`, `Security`, `System`)

## Setup & Configuration
1. Installed **Splunk Enterprise** locally on Windows.
2. Configured local log ingestion via **Settings → Add Data → Monitor → Local Event Logs**.
3. Selected `Application`, `Security`, and `System` logs and indexed them into `index=main`.

## Detection & Verification: Failed Logon (Event ID 4625)
Queried `index=main` to count Windows Security Event IDs and isolate failed logon attempts (**Event ID 4625**), mapped to **MITRE ATT&CK T1110 (Brute Force)**.

### SPL Query 1: Count Security Event IDs
```spl
index=main source="WinEventLog:Security" | stats count by EventCode
```
![Event Log Security Count](./event%20log%20security%20count.PNG)

### SPL Query 2: Investigating Event 4625
```spl
index=main source="WinEventLog:Security" EventCode=4625
| table _time, Account_Name, Logon_Type, Failure_Reason, Source_Network_Address
```
![Event Code 4625 Examined](../EVENTCODE%204625%20EXAMINED.PNG)

### Key takeaway
*Successfully stood up an end-to-end local SIEM pipeline without overloading an 8 GB RAM system.

*Verified live ingestion of Windows Security telemetry (EventCode=4625).

*Learned to parse Logon_Type, Account_Name, and Failure_Reason fields to triage authentication failures.

### Status
Completed
