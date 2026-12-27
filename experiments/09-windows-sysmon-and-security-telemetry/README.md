# Experiment 09 — Windows Sysmon and Security Telemetry

## Objective

Collect Windows process-creation telemetry and selected Windows Security events from the domain-joined Windows 10 endpoint and inspect them centrally in Wazuh.

## Sysmon deployment

Sysmon 15.31 was installed on Windows 10. The `Sysmon64` service was verified running and the `Microsoft-Windows-Sysmon/Operational` channel contained process events, including Event ID `1` (Process Create) and Event ID `5` (Process Terminated).

The Wazuh agent configuration at `C:\Program Files (x86)\ossec-agent\ossec.conf` was extended with:

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

The Wazuh agent service was restarted after the configuration change. A controlled `whoami.exe` execution and a command prompt invocation were used to generate process telemetry. Wazuh Discover searches used the observed field names, including:

```text
wazuh.agent.name:"WIN10-CLIENT" AND event.code:"1"
```

The indexed Sysmon records exposed process name, command line, executable, parent process, process identifiers, user and SHA-256 fields where present.

## Windows Security telemetry

Selected Windows Security events were inspected locally and centrally, including `4624` (successful logon), `4672` (special privileges assigned to a new logon), `4720` (user account created) and `4625` (failed logon). A temporary local telemetry account was created to validate Event ID `4720`; a controlled failed authentication generated Event ID `4625`. Wazuh searches confirmed ingestion of the endpoint events.

The inspected `4672` record related to the SYSTEM account and is not evidence of attacker privilege escalation. A failed authentication event is not, by itself, evidence of password spraying or compromise.

## Results and limitations

The experiment demonstrates Sysmon process telemetry and selected Windows Security event collection on the Windows 10 endpoint, including central search in Wazuh. It does not establish malicious activity merely from the presence of these events, and it does not claim comprehensive Windows audit coverage.

## Evidence

| ID | File | What it supports |
|---|---|---|
| E09-01 | `screenshots/E09-01_Win10-Wazuh-agent-service-status.webp` | Wazuh agent service status |
| E09-02 | `screenshots/E09-02_Win10-Sysmon-installation-command.webp` | Sysmon installation activity |
| E09-03 | `screenshots/E09-03_Win10-Sysmon-service-and-event-verification.webp` | Sysmon service and local event verification |
| E09-04 | `screenshots/E09-04_Win10-Wazuh-agent-config-inspection.webp` | Agent configuration inspection |
| E09-05 | `screenshots/E09-05_Win10-Wazuh-agent-restart-after-config.webp` | Agent restart after configuration |
| E09-06–09-09 | `screenshots/E09-06_...` through `E09-09_...` | Wazuh process telemetry searches and event inspection |
| E09-10 | `screenshots/E09-10_Win10-token-privilege-inspection.webp` | Token privilege inspection (`whoami /all`); contextual evidence only |
| E09-11–09-12 | `screenshots/E09-11_...` and `E09-12_...` | Additional Wazuh Sysmon search/result views |

## Conclusion

Windows 10 Sysmon and Security telemetry was collected by the Wazuh agent and made searchable in the central Wazuh platform.
