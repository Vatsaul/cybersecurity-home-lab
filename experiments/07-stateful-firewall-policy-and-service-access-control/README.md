# Experiment 07 — Stateful Firewall Policy and Service-Level Access Control

## Objective

Apply and validate a restrictive WAN firewall policy on pfSense so that the external Kali testing host can reach only an explicitly permitted service on the internal Ubuntu host. Verify both permitted and denied traffic using connection tests and pfSense firewall logs.

> **Lab safety:** All testing was performed against systems controlled by the lab owner inside a personal virtualized environment.

---

## Lab Context

| Component | Address | Role |
|---|---|---|
| Kali Linux | `192.168.1.14` | External testing host |
| pfSense WAN | `192.168.1.17` | External firewall interface |
| pfSense LAN | `192.168.10.1` | Internal gateway |
| Ubuntu | `192.168.10.101` | Internal host running Apache/DVWA and SafeLine components |
| Apache/DVWA | `192.168.10.101:8080/TCP` | Permitted HTTP test service |
| SafeLine management mapping | `192.168.10.101:9443/TCP` | Management service used as the denied-port test target |

Kali has a static route for the internal subnet through pfSense:

```bash
sudo ip route add 192.168.10.0/24 via 192.168.1.17
```

The traffic path for both tests is:

```text
Kali (192.168.1.14)
        |
        v
pfSense WAN (192.168.1.17)
        |
   pfSense firewall
        |
        v
pfSense LAN (192.168.10.1)
        |
        v
Ubuntu (192.168.10.101)
```

---

## 1. Baseline WAN Policy Review

The existing WAN rules included access rules for Kali and Ubuntu. The broad rule permitting any IPv4 protocol from Kali (`192.168.1.14`) to Ubuntu (`192.168.10.101`) was disabled. It was retained in the ruleset as a disabled rule rather than deleted.

The resulting relevant policy was:

| Rule | Action | Protocol | Source | Destination | Destination port | State |
|---|---|---|---|---|---|---|
| Allow Kali to Ubuntu DVWA HTTP | Pass | TCP | `192.168.1.14` | `192.168.10.101` | `8080` | Enabled |
| Allow Kali ICMP to DC1 | Pass | ICMP echo request | `192.168.1.14` | `192.168.10.10` | N/A | Enabled |
| Existing Ubuntu ICMP block | Block | ICMP | `192.168.1.14` | `192.168.10.101` | N/A | Disabled |
| Existing Ubuntu TCP block | Block | TCP | `192.168.1.14` | `192.168.10.101` | Any | Disabled |
| Broad Kali-to-Ubuntu allow | Pass | Any IPv4 | `192.168.1.14` | `192.168.10.101` | Any | **Disabled** |

The explicit TCP/8080 pass rule was placed above the other relevant WAN rules. Logging was enabled on this rule. Traffic to other ports on Ubuntu had no matching pass rule and was therefore handled by the WAN default-deny policy.

The LAN rules were also reviewed. The LAN interface retained its default allow rules for LAN-originated IPv4 and IPv6 traffic; this experiment specifically tested inbound traffic arriving on the WAN interface and did not redesign LAN-side policy.

---

## 2. Identify the Ubuntu Services

The Ubuntu listening sockets were inspected with:

```bash
sudo ss -tulpen
```

The output showed, among other listeners:

- Apache listening on TCP/8080.
- Docker publishing TCP/9443 on all IPv4 interfaces (and IPv6), mapped to container port `1443` for `safeline-mgt`.
- An nginx process listening on TCP/65443.
- MariaDB listening only on `127.0.0.1:3306`.

Running containers were reviewed with:

```bash
sudo docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Ports}}"
```

The Docker network and published-port configuration was checked with:

```bash
sudo docker inspect --format '{{.Name}} | Network={{.HostConfig.NetworkMode}} | Ports={{json .NetworkSettings.Ports}}' $(sudo docker ps -q)
```

The SafeLine Tengine container used host networking. Its processes were inspected with:

```bash
sudo docker top safeline-tengine
```

These checks identified the service context for the port tests. The experiment did not attempt to test or expose TCP/65443.

---

## 3. Configure the Explicit HTTP Allow Rule

A WAN pass rule was created with the following settings:

| Field | Value |
|---|---|
| Action | Pass |
| Interface | WAN |
| Address family | IPv4 |
| Protocol | TCP |
| Source | Single host `192.168.1.14` |
| Destination | Single host `192.168.10.101` |
| Destination port | `8080` to `8080` |
| Logging | Enabled |
| Description | `Allow Kali to Ubuntu DVWA HTTP` |

The broad any-protocol Kali-to-Ubuntu pass rule remained disabled. No broad subnet-wide access was introduced.

---

## 4. Validate Permitted Traffic — TCP/8080

From Kali, the HTTP service was tested using:

```bash
curl -I http://192.168.10.101:8080
```

The response was:

```text
HTTP/1.1 200 OK
Server: Apache/2.4.66 (Ubuntu)
Content-Type: text/html;charset=UTF-8
```

This confirms that Kali successfully reached the Apache service on Ubuntu over TCP/8080 and received an HTTP response. The matching pfSense log entry recorded a pass on the named `Allow Kali to Ubuntu DVWA HTTP` rule.

---

## 5. Validate Denied Traffic — TCP/9443

A connection attempt was made from Kali to the SafeLine management port:

```bash
nc -vz -w 3 192.168.10.101 9443
```

The command returned:

```text
192.168.10.101 [192.168.10.101] 9443 (?) : Connection timed out
```

The timeout alone would not establish which device dropped the traffic. The pfSense firewall log provided the corroborating evidence: the TCP SYN attempts from `192.168.1.14` to `192.168.10.101:9443` were blocked by the WAN **Default deny rule IPv4** (`1000000103`).

The captured log showed three blocked SYN attempts at `Dec 19 06:17:17`, `06:17:18`, and `06:17:19`.

---

## 6. Results

| Test | Expected policy | Observed result | Evidence |
|---|---|---|---|
| Kali → Ubuntu TCP/8080 | Explicit pass | HTTP `200 OK`; matching WAN pass log | Screenshots 02 and 03 |
| Kali → Ubuntu TCP/9443 | No pass rule; default deny | Connection timed out; TCP SYNs blocked by WAN default deny | Screenshots 02 and 03 |
| Broad Kali → Ubuntu any-protocol rule | Disabled | Rule visibly disabled in WAN rules | Screenshot 01 |

The tests demonstrate service-level allowlisting at the pfSense WAN boundary: TCP/8080 was explicitly permitted, while TCP/9443 was denied by the default WAN policy.

---

## 7. Security Concepts Demonstrated

- Default-deny firewall policy
- Explicit service allowlisting
- Source and destination host restrictions
- TCP destination-port filtering
- Stateful firewall operation
- Firewall rule ordering
- Firewall logging and packet-level evidence
- Distinguishing application connectivity results from firewall enforcement evidence

---

## 8. Limitations and Scope

- The denied-port test establishes that pfSense blocked the tested TCP/9443 SYN packets. It does not establish that every other untested port or protocol is blocked; those were not individually tested.
- TCP/65443 was identified as an nginx listener associated with the SafeLine Tengine container, but it was not tested in this experiment.
- The experiment did not test access to TCP/9443 from other source hosts.
- The LAN interface's default allow policy was not changed. This experiment concerns traffic initiated by Kali and entering pfSense on WAN.
- The connection timeout was not treated as sufficient proof of firewall enforcement; the matching pfSense default-deny log entries were used as corroboration.

---

## Evidence Index

See [`screenshots/`](screenshots/) and [`evidence-index.md`](evidence-index.md) for the screenshot-to-claim mapping.
