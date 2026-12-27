# Experiment 10 — Domain Controller Security Telemetry

## Objective

Verify that the Windows Server 2019 domain controller (DC1) is actively connected to Wazuh and that selected Windows Security account-management and authentication events are collected and indexed.

## Environment

| Component | Value |
|---|---|
| Host | `DC1` |
| OS | Windows Server 2019 Datacenter Evaluation |
| Domain | `vatsaul.com` / `VATSAUL` |
| DC1 internal IP | `192.168.10.10` |
| Wazuh agent | Active; agent name `DC1` |

## Event validation

The local Security log contained successful logon events (`4624`) and historical failed-logon and account-management events. A historical `4720` was not visible in Wazuh's selected time window, so a controlled test was performed instead.

A disabled test account was created on DC1:

```powershell
New-ADUser -Name "WazuhTelemetryTest" -SamAccountName "WazuhTelemetryTest" -Description "Temporary account for Wazuh telemetry validation" -Enabled $false
```

The local Security log recorded Event ID `4720`. Wazuh Discover returned one matching event for `DC1`, with `event.action` `user-created`, `event.category` `iam`, `event.outcome` `success`, and the created account `WazuhTelemetryTest`.

A `runas` attempt against the disabled identity generated a failed-logon event. Wazuh indexed Event ID `4625` with target account `WazuhTelemetryTest`, domain `VATSAUL`, and error code `0xc0000072` (disabled account). Inspection of the original XML showed `IpAddress ::1`, `WorkstationName DC1`, and logon type `2`; this specific event was local to DC1.

The temporary account was subsequently removed using `Remove-ADUser`.

## Results

- DC1 agent status was Active in Wazuh.
- Successful logon telemetry (`4624`) was indexed.
- Controlled account creation (`4720`) was indexed.
- Failed authentication (`4625`) was indexed.
- The temporary test identity was removed after validation.

## Limitations

The experiment validates the listed event types only. It does not claim comprehensive Active Directory audit coverage, nor does the local DC1 `4625` event establish a remote authentication attempt from Windows 10.

## Evidence index

| ID | Screenshot |
|---|---|
| E10-01 | `screenshots/E10-01_DC1-Wazuh-successful-logon-telemetry.webp` |
| E10-02 | `screenshots/E10-02_DC1-controlled-AD-account-creation-4720.webp` |
| E10-03 | `screenshots/E10-03_DC1-Wazuh-AD-account-creation-detection.webp` |
| E10-04 | `screenshots/E10-04_DC1-disabled-domain-account-authentication-test.webp` |
| E10-05 | `screenshots/E10-05_DC1-failed-authentication-event-4625.webp` |
| E10-06 | `screenshots/E10-06_DC1-Wazuh-failed-domain-authentication-4625.webp` |
