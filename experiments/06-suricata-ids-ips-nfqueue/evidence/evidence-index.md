# Experiment 06 — Evidence Index

The screenshots below are the evidence set supplied for Experiment 06. They are intentionally retained rather than deleting images simply because more than one supports the same stage.

| # | File | Evidence | Priority | Recommended use |
|---|---|---|---|---|
| 01 | `01-kali-static-route.PNG` | Kali route to `192.168.10.0/24` via pfSense | Supporting | Establishes traffic path |
| 02 | `02-kali-http-connectivity.PNG` | Kali successfully reaches Ubuntu HTTP service | Supporting | Establishes baseline connectivity |
| 03 | `03-wireshark-http-get.PNG` | Packet-level TCP/HTTP GET exchange | High | Shows what is inspected |
| 04 | `04-suricata-service-running.PNG` | Suricata service active | High | Establishes IDS engine state |
| 05 | `05-suricata-custom-rule-alert.PNG` | SID `1000001` custom DVWA alert | **Primary** | Strongest IDS detection evidence |
| 06 | `06-suricata-http-alert.PNG` | Suricata HTTP alert from `eve.json` | High | Shows additional HTTP-layer detection |
| 07 | `07-dvwa-baseline-request.PNG` | Baseline DVWA HTTP request | Supporting | Establishes normal application traffic |
| 08 | `08-dvwa-sqlstyle-request.PNG` | SQL-style DVWA request | Supporting | Shows application-layer test variation |

## Evidence not available as screenshot

The final NFQUEUE validation was captured as terminal output in the working session rather than as a screenshot. The exact evidence was:

```text
Features: NFQ ... AF_PACKET ...
AF_PACKET support: yes
NFQueue support: yes

iptables INPUT:
NFQUEUE tcp ... 192.168.1.14 -> 192.168.10.101 tcp dpt:8080 NFQUEUE num 0

Suricata NFQUEUE shutdown:
(RX-NFQ#0) Treated: Pkts 6, Bytes 408, Errors 0
Verdict: Accepted 6, Dropped 0, Replaced 0
```

This should be represented in the README as terminal evidence, not falsely presented as a screenshot.

## Suggested screenshot markup

If adding callouts later, use these exact targets:

- **01:** highlight `192.168.10.0/24 via 192.168.1.17`.
- **02:** highlight `192.168.10.101:8080` and successful HTTP response.
- **03:** highlight the display filter, Kali/Ubuntu addresses, TCP 8080, and HTTP GET.
- **04:** highlight `Active: active (running)` and the AF_PACKET command line.
- **05:** highlight `event_type: alert`, `src_ip`, `dest_ip`, `dest_port: 8080`, `signature_id: 1000001`, and `LOCAL TEST - DVWA IDS Detection`.
- **06:** highlight the HTTP URI and Suricata signature fields.
- **07:** highlight the baseline `302 Found` and `Location: login.php` response.
- **08:** highlight `/DVWA/?id=1%20OR%201=1` and the destination `192.168.10.101:8080`.

## Portfolio interpretation

The most defensible story is not "Suricata blocked an attack." The evidence supports a more precise story:

**Kali generated HTTP traffic → Ubuntu received it → Wireshark showed the packets → Suricata detected HTTP traffic using a local signature → alerts were written to `eve.json` → iptables was then used to place TCP/8080 traffic into NFQUEUE → Suricata processed the queued packets and returned ACCEPT verdicts.**

The HTTP custom-rule match was successful in AF_PACKET IDS mode but was not reproduced during the NFQUEUE test.
