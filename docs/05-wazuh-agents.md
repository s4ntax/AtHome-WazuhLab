# 05. Wazuh agents and endpoint telemetry

**Goal:** Get real endpoint data into the SIEM.

## Enrollment

1. In the dashboard: Server management > Endpoints Summary > Deploy new agent.
2. Selected Windows, entered the manager address `10.0.50.43`, and named the agent clearly.
3. Ran the generated command in an elevated PowerShell on the endpoint, then started the service.
4. Confirmed the agent shows **Active** in Endpoints Summary.

Using the dashboard-generated command keeps the agent version in step with the server.

## Endpoint security software

Consumer antivirus can flag security tooling. If the installer or service is blocked, add an exclusion for the agent's install directory rather than disabling the product.

## Sysmon (lab and analyst endpoints)

Sysmon adds detailed process, network, and file telemetry that the default Windows logs lack.

1. Download Sysmon from Microsoft Sysinternals.
2. Install with a community baseline config (SwiftOnSecurity's `sysmonconfig-export.xml`):

```
.\Sysmon64.exe -accepteula -i sysmonconfig-export.xml
```

3. Add a `localfile` block to the agent's `ossec.conf` so it reads the Sysmon channel:

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

4. Restart the agent service.
5. Search the dashboard for `data.win.system.providerName: "Microsoft-Windows-Sysmon"`.

> **Confirm and update:** record here which endpoints have Sysmon installed and verify events arrive.

## Scope decision

Sysmon is limited to my own workstation and lab VMs. It records every process launch and network connection, which is more detail than is appropriate for a family member's device. Other household endpoints run the agent without Sysmon, and nothing from them appears in this repository. See [ADR 0004](decisions/0004-monitoring-scope.md).

## First things to look at

- Authentication failures (lock the screen and enter a wrong password twice as an easy test)
- Configuration Assessment (CIS-style checks) for each agent
- Vulnerability Detection results
- The most frequent alerts, as the starting list for tuning

## Tuning log (start one now)

| Date | Alert / rule | Why it fired | Decision | Result |
|---|---|---|---|---|
| | | | | |
