# Experiment 11 — Multi-Source Endpoint Authentication Investigation

## Objective

Investigate a controlled disabled-account authentication attempt using Windows 10 Sysmon and Security telemetry, and inspect related DC1 events in Wazuh. The goal was to validate evidence from multiple sources while testing whether a defensible cross-host correlation could be established.

## Test identity

A disabled domain test account was created on DC1:

```powershell
New-ADUser -Name "E11_CorrelationTest" -SamAccountName "E11_CorrelationTest" -Description "Experiment 11 - Cross-host authentication correlation" -Enabled $false
Get-ADUser E11_CorrelationTest -Properties Enabled | Select-Object Name,SamAccountName,Enabled
```

The returned `Enabled` value was `False`.

## Windows 10 process telemetry

From Windows 10 (`Win10`), the following was executed:

```powershell
runas /user:VATSAUL\E11_CorrelationTest cmd
```

The command returned `RUNAS ERROR 1327`, consistent with the disabled-account restriction. Sysmon Event ID `1` captured `C:\Windows\System32\runas.exe` with command line `runas.exe /user:VATSAUL\E11_CorrelationTest cmd`, parent process `powershell.exe`, and executing user `VATSAUL\vatsauldesai`.

Wazuh Discover returned four matching Sysmon process events for the `runas.exe` query. The expanded event showed Event ID `1`, dataset `sysmon`, and the process command line.

## Windows 10 authentication telemetry

Windows 10's local Security log recorded Event ID `4625` at approximately 15:12:09, shortly after the second process execution. The event identified target account `E11_CorrelationTest`, domain `VATSAUL`, logon type `2`, failure reason `Account currently disabled`, status `0xC000006E`, and substatus `0xC0000072`.

Wazuh Discover returned two matching `WIN10-CLIENT` Event ID `4625` records in the selected 15-minute window. The newest event was timestamped approximately 15:12:12 and contained the same target account and disabled-account error code.

## DC1 inspection and correlation limitation

DC1 Wazuh searches returned an Event ID `4625` for `E11_CorrelationTest`. However, the inspected original Windows event XML showed:

- `IpAddress`: `::1`;
- `WorkstationName`: `DC1`;
- `LogonType`: `2`;
- `TargetUserName`: `E11_CorrelationTest`.

The event therefore represented a local authentication event on DC1, not evidence of a remote authentication from Windows 10. The DC1 event timestamp also did not line up with the Windows 10 process execution. A later Windows 10 attempt did not produce a new matching DC1 event in the selected Wazuh query window.

**Conclusion:** Windows 10 process creation and failed-authentication telemetry were independently verified and centrally indexed. DC1 Security telemetry was also visible, but a matching remote Windows 10-to-DC1 authentication event was not established. This experiment must not be described as a confirmed cross-host authentication correlation.

## Cleanup

The temporary `E11_CorrelationTest` account was removed from Active Directory after the test.

## Evidence index

| ID | Screenshot |
|---|---|
| E11-01 | `screenshots/E11-01_DC1-test-account-created-disabled.webp` |
| E11-02 | `screenshots/E11-02_Win10-disabled-domain-authentication-attempt.webp` |
| E11-03 | `screenshots/E11-03_Win10-Sysmon-runas-process-lineage.webp` |
| E11-04 | `screenshots/E11-04_Wazuh-Win10-runas-process-detection.webp` |
| E11-05 | `screenshots/E11-05_Win10-domain-authentication-attempt.webp` |
| E11-06 | `screenshots/E11-06_Wazuh-Win10-failed-authentication-4625.webp` |
| E11-07 | `screenshots/E11-07_DC1-authentication-event-source-inspection.webp` |
| E11-08 | `screenshots/E11-08_Wazuh-DC1-test-account-event-filter.webp` |

## Security interpretation

A failed logon for a disabled account is not evidence of password guessing or account compromise. The test validates telemetry collection and disciplined event interpretation, including the importance of inspecting source address and workstation fields before asserting cross-host correlation.
