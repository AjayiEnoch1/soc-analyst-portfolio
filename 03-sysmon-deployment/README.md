# Project 03: Sysmon Deployment & Tuning

## Objective
Deploy **Microsoft Sysinternals Sysmon** with a tuned community XML configuration (`SwiftOnSecurity/sysmon-config`) on a Windows endpoint and ingest its operational telemetry into **Splunk Enterprise** for deep endpoint visibility.

## Tools & Architecture
* **Endpoint OS:** Windows
* **Telemetry Agent:** Sysmon64 (`v13+`)
* **Configuration:** `SwiftOnSecurity/sysmon-config` (`sysmonconfig-export.xml`)
* **SIEM:** Splunk Enterprise (Local Instance — `http://localhost:8000`)

## Deployment & Configuration Steps
1. Downloaded **Sysmon** from Microsoft Sysinternals and `sysmonconfig-export.xml` from the SwiftOnSecurity repository.
2. Installed and started the Sysmon service via Administrator PowerShell:
   ```powershell
   .\Sysmon64.exe -accepteula -i sysmonconfig-export.xml
   ```
3. Verified the `Sysmon64` service status and confirmed events in Event Viewer under Applications and Services Logs → Microsoft → Windows → Sysmon → Operational.

4. Configured Splunk ingestion by creating ``C:\Program Files\Splunk\etc\system\local\inputs.conf``
with:
   ```ini
   [WinEventLog://Microsoft-Windows-Sysmon/Operational]
   disabled = 0
   renderXml = 0
   index = main
   ``` 
5. Restarted the `Splunkd` service and verified live log ingestion in Splunk Search & Reporting.

### Verification Query
```spl 
index=main source="WinEventLog:Microsoft-Windows-Sysmon/Operational" | stats count by EventCode
```

### Evidence
![Sysmon Event Code Count in Splunk](./sysmon_deployment.PNG)
### Key Takeaways
* Expanded endpoint visibility beyond standard Windows Security Event Logs using Sysmon telemetry.

* Learned to deploy, verify, and troubleshoot local Splunk inputs.conf log forwarding on Windows.

* Filtered high-volume noise at the endpoint using the SwiftOnSecurity XML baseline.

**Status:**
Completed
