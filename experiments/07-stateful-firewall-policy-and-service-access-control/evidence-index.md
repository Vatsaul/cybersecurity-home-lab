# Experiment 07 — Evidence Index

| # | File | Evidence | Priority | Recommended use |
|---|---|---|---|---|
| 01 | `screenshots/01-pfsense-wan-rules.webp` | WAN rules showing the explicit TCP/8080 pass rule, DC1 ICMP rule, and disabled broad Kali-to-Ubuntu allow rule | **Primary** | Establishes the configured policy and rule state |
| 02 | `screenshots/02-kali-allowed-and-blocked-tests.webp` | Kali terminal showing successful HTTP HEAD request to TCP/8080 and timed-out connection attempt to TCP/9443 | **Primary** | Establishes the two test outcomes |
| 03 | `screenshots/03-pfsense-firewall-logs.webp` | WAN pass log for TCP/8080 and default-deny block logs for TCP/9443 | **Primary** | Corroborates firewall enforcement independently of the client output |

## Evidence interpretation

- Screenshot 01 documents the rule configuration. The disabled broad allow rule is greyed out; the green checkmark is the rule action indicator, not proof that the rule is enabled.
- Screenshot 02 documents the commands and application/connection results.
- Screenshot 03 maps the successful TCP/8080 request to the named pass rule and the TCP/9443 SYN attempts to the WAN default-deny rule (`1000000103`).

The firewall log timestamps are displayed in the pfSense log's configured time basis. The captured pass entry is at `Dec 19 06:17:02`; the three blocked SYN entries are at `Dec 19 06:17:17`–`06:17:19`.
