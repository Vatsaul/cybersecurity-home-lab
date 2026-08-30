# Experiment 06 — Suricata IDS/IPS and NFQUEUE Inline Inspection

## Objective

Demonstrate Suricata as a network IDS and then test its inline NFQUEUE integration using traffic generated from Kali against the Ubuntu/DVWA host.

The experiment has two evidence tracks:

1. **IDS detection:** Suricata running in AF_PACKET mode detects HTTP traffic and records alerts in `eve.json`.
2. **Inline NFQUEUE path:** Linux `iptables` sends TCP/8080 traffic to NFQUEUE 0, and Suricata processes the queued packets and returns verdicts.

The second track was successfully validated at the packet/verdict level, but the custom HTTP URI rule did not reproduce an alert while Suricata was manually run in NFQUEUE mode. This limitation is retained in the documentation rather than treating the test as a successful HTTP IPS block.

> **Lab safety:** All testing was performed against systems controlled by the lab owner inside a personal virtualized environment.

---

## Lab Context

| Component | Address / Interface | Role |
|---|---|---|
| Kali Linux | `192.168.1.14` | Traffic-generation / testing host |
| pfSense | WAN `192.168.1.17`, LAN `192.168.10.1` | Router / firewall |
| Ubuntu | `192.168.10.101` / `enp0s3` | Suricata + DVWA host |
| DVWA | `192.168.10.101:8080` | HTTP application target |

Traffic from Kali to the internal Ubuntu host is routed through pfSense.

---

## 1. Baseline Connectivity

A static route on Kali directs the internal subnet through pfSense:

```bash
sudo ip route add 192.168.10.0/24 via 192.168.1.17
```

The resulting routing table is captured in `screenshots/01-kali-static-route.PNG`.

HTTP connectivity to the Ubuntu web service was then verified from Kali. `screenshots/02-kali-http-connectivity.PNG` shows the HTTP request/response exchange.

---

## 2. Packet-Level HTTP Observation

Wireshark was used on Ubuntu to observe the HTTP conversation between Kali and the DVWA host.

The capture in `screenshots/03-wireshark-http-get.PNG` provides packet-level evidence of the TCP/HTTP exchange and demonstrates what Suricata is expected to inspect at the network layer.

---

## 3. Suricata IDS Validation

Suricata was configured with a local detection rule targeting the DVWA URI:

```text
alert http any any -> any any (msg:"LOCAL TEST - DVWA IDS Detection"; http.uri; content:"/DVWA/"; sid:1000001; rev:1;)
```

The rule was loaded from:

```text
/var/lib/suricata/rules/local.rules
```

and the configuration included both:

```yaml
rule-files:
  - suricata.rules
  - local.rules
```

The Suricata service was confirmed running in AF_PACKET mode in `screenshots/04-suricata-service-running.PNG`.

The custom rule subsequently generated an alert in `eve.json`. `screenshots/05-suricata-custom-rule-alert.PNG` is the primary evidence for successful local-rule detection.

The alert contains the important fields:

- Source: `192.168.1.14`
- Destination: `192.168.10.101`
- Destination port: `8080`
- Signature ID: `1000001`
- Signature: `LOCAL TEST - DVWA IDS Detection`
- Application protocol: HTTP
- URI: `/DVWA/`

An additional HTTP-related Suricata alert is captured in `screenshots/06-suricata-http-alert.PNG`.

---

## 4. DVWA Request Variations

A normal DVWA request was captured in `screenshots/07-dvwa-baseline-request.PNG`.

A request containing a SQL-style query string was also generated:

```text
/DVWA/?id=1%20OR%201=1
```

The request is visible in `screenshots/08-dvwa-sqlstyle-request.PNG`.

This request was useful for demonstrating that Suricata sees application-layer HTTP traffic, but the experiment does **not** claim that the SQL-style request itself was detected as SQL injection. The observed Suricata alert associated with this traffic was `SURICATA HTTP Response excessive header repetition`, not an SQL-injection signature.

---

## 5. NFQUEUE Inline Test

Suricata was confirmed to have NFQUEUE support:

```text
Features: NFQ ... AF_PACKET ...
AF_PACKET support: yes
NFQueue support: yes
```

The service unit normally starts Suricata with AF_PACKET:

```text
/usr/bin/suricata --af-packet -c /etc/suricata/suricata.yaml ...
```

For the inline test, an iptables rule was inserted to send Kali TCP/8080 traffic to NFQUEUE 0:

```bash
sudo iptables -I INPUT 1 -p tcp -s 192.168.1.14 -d 192.168.10.101 --dport 8080 -j NFQUEUE --queue-num 0
```

The rule counter increased when Kali generated traffic, demonstrating that packets reached the NFQUEUE path.

Suricata was then run in NFQUEUE mode:

```bash
sudo suricata -q 0 -c /etc/suricata/suricata.yaml
```

On shutdown, Suricata reported:

```text
(RX-NFQ#0) Treated: Pkts 6, Bytes 408, Errors 0
Verdict: Accepted 6, Dropped 0, Replaced 0
```

This proves that six packets entered NFQUEUE, were processed by Suricata, and received an **ACCEPT** verdict without processing errors.

### Important limitation

The NFQUEUE run did **not** produce the custom HTTP URI alert. Repeated validation showed that the configuration loaded successfully and the queue received traffic, while the HTTP-specific local rule did not fire during the NFQUEUE test.

Therefore this experiment concludes:

> **NFQUEUE packet interception and verdict processing were successfully demonstrated; an HTTP-layer custom-rule detection was successfully demonstrated separately in AF_PACKET IDS mode, but an HTTP-layer alert was not reproduced in the NFQUEUE test.**

This distinction is intentional and should remain visible in the portfolio documentation.

---

## 6. What This Experiment Demonstrates

### Demonstrated successfully

- Suricata deployment on Ubuntu.
- Local Suricata rule creation.
- Rule loading and configuration validation.
- HTTP traffic visibility at packet level.
- Signature-based IDS detection.
- Alert generation in `eve.json`.
- Suricata operation using AF_PACKET.
- NFQUEUE support verification.
- iptables-to-NFQUEUE packet forwarding.
- Suricata processing packets from NFQUEUE.
- ACCEPT verdict generation in inline mode.

### Not demonstrated

- A successful HTTP-specific Suricata rule match while operating in NFQUEUE mode.
- Dropping/blocking the DVWA HTTP request through an NFQUEUE verdict.

---

## 7. Key Security Concepts

- IDS vs IPS
- Signature-based detection
- Application-layer protocol inspection
- AF_PACKET capture
- Netfilter / iptables
- NFQUEUE
- Inline packet processing
- Packet verdicts: ACCEPT vs DROP
- Security event logging
- `eve.json`
- Evidence-based troubleshooting

---

## Evidence Index

See [`evidence/evidence-index.md`](evidence/evidence-index.md) for the screenshot-to-claim mapping and recommended GitHub presentation.


## Evidence Handling Note

The supplied screenshots were captured during the Experiment 06 workflow and are retained as evidence of the stages they show.

During later NFQUEUE troubleshooting, the local rule SID was changed while isolating the issue. That later NFQUEUE run did not produce a successful HTTP-specific custom-rule alert.

The final conclusion is therefore evidence-based: the custom HTTP rule was successfully demonstrated in AF_PACKET IDS mode, while NFQUEUE interception and ACCEPT verdict processing were demonstrated separately. No claim of successful HTTP blocking through NFQUEUE is made.
