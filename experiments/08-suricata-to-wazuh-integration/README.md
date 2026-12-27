# Experiment 08 — Suricata-to-Wazuh Event Integration

## Objective

Forward Suricata JSON events from the Ubuntu sensor to Wazuh and verify that a controlled HTTP alert can be searched and inspected centrally.

## Environment

| Component | Address / role |
|---|---|
| Kali | `192.168.1.14`, controlled traffic source |
| Ubuntu | `192.168.10.101`, Suricata sensor and DVWA host |
| Wazuh Server | `192.168.10.50` (internal NIC), central event platform |

The Ubuntu Wazuh agent was configured to collect `/var/log/suricata/eve.json` as JSON. File readability by the Wazuh log collector and active collection were verified.

## Controlled test

From Kali, an HTTP request was sent to the DVWA endpoint:

```bash
curl -I http://192.168.10.101:8080/DVWA/
```

The server returned `HTTP/1.1 302 Found` and redirected to `login.php`. Suricata matched the custom HTTP URI rule:

```text
alert http any any -> any any (msg:"LOCAL TEST - DVWA HTTP Detection"; http.uri; content:"/DVWA/"; sid:1000004; rev:1;)
```

The event was written to `eve.json`, collected by the Ubuntu Wazuh agent, indexed, and visible in Wazuh Discover. The expanded event identified source `192.168.1.14`, destination `192.168.10.101`, destination port `8080`, SID `1000004`, and signature `LOCAL TEST - DVWA HTTP Detection`.

## Validation and interpretation

- Suricata generated the custom URI alert.
- The Ubuntu agent collected the JSON event.
- Wazuh indexed the event for central search and inspection.
- The Suricata action was `allowed`; this is IDS detection evidence, not proof of IPS blocking.

The rule matched the `/DVWA/` URI. It did not demonstrate SQL-injection detection. The HTTP response was a redirect, not evidence of a successful application login.

## Evidence

| ID | File | What it supports |
|---|---|---|
| E08-01 | `screenshots/E08-01_Wazuh-Discover-Suricata-events.webp` | Wazuh Discover query for Suricata events |
| E08-02 | `screenshots/E08-02_Wazuh-Discover-Suricata-event-results.webp` | Central Suricata event results |
| E08-03 | `screenshots/E08-03_Ubuntu-Wazuh-agent-eve-json-collection-config.webp` | Ubuntu agent JSON localfile configuration for `eve.json` |

## Conclusion

The experiment validates the end-to-end path from Suricata JSON logging on Ubuntu to centralized Wazuh event search. It does not validate prevention or blocking.
