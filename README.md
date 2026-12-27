# Cybersecurity Home Lab — Network, Active Directory, Telemetry & Detection

A hands-on cybersecurity lab built with Oracle VirtualBox, pfSense, Kali Linux, Windows Server 2019 Active Directory, Windows 10, Ubuntu/Suricata and Wazuh. The work progresses from routing and firewall validation to network detection, centralized telemetry, endpoint investigation and controlled authentication-event analysis.

> **Scope and safety:** Testing was performed in a personally controlled virtual lab. Kali is attached to the home/bridged `192.168.1.0/24` network; the environment is segmented by pfSense but is **not fully air-gapped or isolated from the physical home network**. Do not expose management or agent services to the public internet.

## Current architecture

![Topology of the systems and network paths used in the documented experiments](architecture/network-topology-current.png)

> **Diagram scope:** This diagram represents the systems, interfaces and network paths used in the experiments documented in this repository. It is not intended to be a complete inventory of every VM in the wider homelab. The addresses shown are the lab addresses recorded during the experiments.

The current design has three relevant network segments/interfaces:

| Segment | Purpose |
|---|---|
<<<<<<< HEAD
| `192.168.1.0/24` | External/home network |
| `192.168.10.0/24` | Internal network behind pfSense |

Traffic from Kali to Ubuntu is intended to traverse pfSense.

```text
Kali Linux
192.168.1.14
     |
     | 192.168.1.0/24
     |
pfSense WAN
192.168.1.17
     |
pfSense
Routing + Firewall
     |
pfSense LAN
192.168.10.1
     |
     | 192.168.10.0/24
     |
Ubuntu
192.168.10.101
```

---

## Addressing Plan

| Device | Interface | IP Address | Network | Role |
|---|---|---|---|---|
| Home Router | LAN | `192.168.1.1` | `192.168.1.0/24` | Upstream gateway |
| Kali Linux | `eth0` | `192.168.1.14` | `192.168.1.0/24` | External testing host |
| pfSense | WAN / `em0` | `192.168.1.17` | `192.168.1.0/24` | External firewall interface |
| pfSense | LAN / `em1` | `192.168.10.1` | `192.168.10.0/24` | Internal gateway |
| Ubuntu | `enp0s3` | `192.168.10.101` | `192.168.10.0/24` | Internal host |

The internal network uses pfSense as its gateway.

---

# Experiments

## 1. Connectivity and Routing

The initial objective was to validate communication between the external host, pfSense, and the internal Ubuntu host.

The key troubleshooting issue was that Kali initially used the home router as its default gateway for traffic destined for the Ubuntu subnet.

The relevant route was then added:

```bash
sudo ip route add 192.168.10.0/24 via 192.168.1.17
```

This directed traffic for the internal subnet toward the pfSense WAN interface.

See:

- [`01-connectivity-and-routing`](experiments/01-connectivity-and-routing/README.md)

---

## 2. Static Routing Troubleshooting

The routing experiment documented:

1. The initial routing table.
2. The failed path observed using `traceroute`.
3. The static route added on Kali.
4. The updated routing table.
5. The subsequent routing test.

This experiment demonstrated that a firewall rule cannot process traffic that never reaches the firewall in the first place.

See:

- [`02-static-routing`](experiments/02-static-routing/README.md)

---

## 3. Firewall Policy Enforcement

Firewall policies were tested by comparing allowed and blocked traffic between Kali and Ubuntu.

The experiment included:

- A pass rule.
- A block rule.
- Successful connectivity when traffic was permitted.
- Failed connectivity when traffic was blocked.

See:

- [`03-firewall-policy-enforcement`](experiments/03-firewall-policy-enforcement/README.md)

---

## 4. TCP SYN Traffic Analysis

TCP SYN traffic was generated toward the Ubuntu host using:

```bash
sudo hping3 --flood -S -p 80 192.168.10.101
```

The traffic was observed using Wireshark.

The experiment documented:

- The packet-generation command.
- SYN traffic visible in the capture.
- The observed impact on the Ubuntu virtual machine.

See:

- [`04-tcp-syn-traffic-analysis`](experiments/04-tcp-syn-traffic-analysis/README.md)

> The unrestricted flood command caused the Ubuntu VM to become unresponsive in this resource-constrained lab. This is documented as an observed lab outcome, not as a general benchmark of denial-of-service resistance.

---

## 5. Nmap Reconnaissance Detection with Suricata

Nmap was used from the Kali Linux testing host to perform TCP SYN-based service reconnaissance against the Ubuntu host.

Suricata was configured as a network IDS on Ubuntu and monitored the traffic entering the host. The experiment demonstrated the relationship between reconnaissance activity, packet-level traffic, and IDS detection.

The experiment documented:

- Nmap SYN scanning against the Ubuntu host.
- TCP SYN packets observed on the Ubuntu interface.
- Suricata detection of reconnaissance-related traffic.
- Suricata alerts recorded in `eve.json`.

See:

- [`05-nmap-suricata-detection`](experiments/05-nmap-suricata-detection/README.md)

---

## 6. Suricata IDS/IPS and NFQUEUE Inline Inspection

Suricata was extended from the reconnaissance-detection work in Experiment 05 into a dedicated IDS/inline-inspection experiment.

The experiment demonstrated:

- Custom Suricata HTTP signature creation and validation.
- HTTP traffic observation with Wireshark.
- Successful local-rule IDS detection recorded in `eve.json`.
- Suricata operation using AF_PACKET.
- NFQUEUE support verification.
- iptables forwarding of TCP/8080 traffic to NFQUEUE 0.
- Suricata processing of queued packets and returning ACCEPT verdicts.

The HTTP custom-rule match was successfully demonstrated in AF_PACKET IDS mode. During the NFQUEUE test, packets were successfully intercepted and accepted, but the HTTP-specific custom rule did not reproduce an alert; therefore no HTTP blocking claim is made.

See:

- [`06-suricata-ids-ips-nfqueue`](experiments/06-suricata-ids-ips-nfqueue/README.md)


# Tools Used

- VirtualBox
- pfSense
- Kali Linux
- Ubuntu
- Wireshark
- hping3
- Nmap
- Suricata
- ping
- traceroute
- ip route

---

# Key Concepts Practiced

- Network segmentation
- Routing tables
- Static routes
- Default gateways
- Firewall policy enforcement
- Stateful firewall behavior
- ICMP connectivity testing
- TCP SYN traffic
- Packet capture and analysis
- Network reconnaissance
- Port scanning
- IDS monitoring
- Signature-based detection
- Security event logging
- Network troubleshooting

---

# Future Improvements

- Investigate additional Suricata signatures and detection scenarios.
- Add a Windows Server Active Directory environment.
- Add a Windows client machine.
- Centralize logs using a SIEM platform.
- Create repeatable attack-and-detection scenarios.
- Document incident-response workflows.

---

# Repository Structure

```text
cybersecurity-home-lab/
├── README.md
├── architecture/
├── configuration/
├── experiments/
│   ├── 01-connectivity-and-routing/
│   ├── 02-static-routing/
│   ├── 03-firewall-policy-enforcement/
│   ├── 04-tcp-syn-traffic-analysis/
│   └── 05-nmap-suricata-detection/
│   └── 06-suricata-ids-ips-nfqueue/
└── network/
```
=======
| `192.168.1.0/24` | Home/bridged WAN-side network containing Kali and pfSense WAN |
| `192.168.10.0/24` | Internal lab LAN behind pfSense |
| `192.168.56.0/24` | VirtualBox host-only management path between the Windows host and Wazuh dashboard/SSH interface |

Kali reaches internal lab targets through a static route to pfSense. The Wazuh server has an internal-LAN interface for agent communication and a host-only interface for dashboard/SSH management from the host. The host-only interface is a management path; it is not the transit path for Kali-to-LAN test traffic.

### Addressing plan

| Device | Interface / network | Address | Role |
|---|---|---:|---|
| Home router | Home LAN | `192.168.1.1` | Upstream gateway |
| Kali Linux | Bridged / home LAN | `192.168.1.14` | Controlled testing host |
| pfSense WAN | Home LAN | `192.168.1.17` | Firewall WAN |
| pfSense LAN | Internal lab | `192.168.10.1` | Internal gateway / DHCP |
| DC1 | Internal lab | `192.168.10.10` | Windows Server 2019; AD DS and DNS; `vatsaul.com` |
| Ubuntu | Internal lab | `192.168.10.101` | Suricata, Apache/DVWA and SafeLine components |
| Wazuh Server | Internal lab | `192.168.10.50` | Wazuh all-in-one manager/indexer/dashboard; agent event collection |
| Wazuh Server | Host-only | `192.168.56.10` | Dashboard and SSH management from host |
| Windows 10 | Internal lab | `192.168.10.103` (DHCP lease observed) | Domain-joined endpoint |
| Windows host | Host-only | `192.168.56.1` | Host-side management adapter |

The internal DHCP scope is `192.168.10.100–192.168.10.200`; DC1 (`192.168.10.10`) provides DNS to domain clients. Kali has a static route for `192.168.10.0/24` via `192.168.1.17`.

### Diagram scope

The current diagram is the authoritative experiment-scope topology. It includes Wazuh and its host-only management interface, and distinguishes that management path from Kali-to-LAN test traffic. It is not a complete inventory of every VM in the wider homelab.

## Experiments

| # | Experiment | Main result |
|---:|---|---|
| 01 | [Connectivity and Routing](experiments/01-connectivity-and-routing/README.md) | Initial connectivity and routing validation |
| 02 | [Static Routing Troubleshooting](experiments/02-static-routing/README.md) | Added Kali route for `192.168.10.0/24` via pfSense |
| 03 | [Firewall Policy Enforcement](experiments/03-firewall-policy-enforcement/README.md) | Compared permitted and blocked traffic |
| 04 | [TCP SYN Traffic Analysis](experiments/04-tcp-syn-traffic-analysis/README.md) | Captured generated SYN traffic; unrestricted test affected VM responsiveness |
| 05 | [Nmap Reconnaissance Detection](experiments/05-nmap-suricata-detection/README.md) | Suricata generated reconnaissance alert |
| 06 | [Suricata IDS and NFQUEUE](experiments/06-suricata-ids-ips-nfqueue/README.md) | AF_PACKET custom HTTP URI alert and separate NFQUEUE ACCEPT verdict test; no successful blocking claim |
| 07 | [Stateful Firewall Policy and Service Access Control](experiments/07-stateful-firewall-policy-and-service-access-control/README.md) | Explicit TCP/8080 pass and TCP/9443 default-deny validation |
| 08 | [Suricata-to-Wazuh Integration](experiments/08-suricata-to-wazuh-integration/README.md) | Suricata `eve.json` event collected and searchable in Wazuh |
| 09 | [Windows Sysmon and Security Telemetry](experiments/09-windows-sysmon-and-security-telemetry/README.md) | Windows process and Security events collected in Wazuh |
| 10 | [Domain Controller Security Telemetry](experiments/10-domain-controller-security-telemetry/README.md) | DC1 agent, account creation and failed-authentication events validated |
| 11 | [Multi-Source Authentication Investigation](experiments/11-multi-source-authentication-investigation/README.md) | Win10 process/authentication telemetry and independent DC1 event inspection; no remote cross-host correlation established |

## Core technologies

- Virtualization and segmentation: VirtualBox, pfSense
- Testing and packet analysis: Kali Linux, Nmap, hping3, curl, Wireshark, tcpdump
- Network detection: Suricata, `eve.json`, custom signatures, NFQUEUE testing
- Windows telemetry: Windows Server 2019, Active Directory, Windows 10, Sysmon, Windows Security auditing
- Centralized visibility: Wazuh 5.x agents, manager, indexer and dashboard
- Web application test environment: Apache, DVWA and SafeLine components

## Evidence and documentation conventions

Each experiment README distinguishes observed results from limitations. Screenshots are stored in the corresponding experiment's `screenshots/` directory with an evidence index where applicable. Search syntax shown for Wazuh Discover uses the observed DQL fields, such as `wazuh.agent.name`, `event.code`, `event.dataset` and `process.name`.

## Important interpretation limits

- Suricata `allowed` alerts are detection evidence, not prevention evidence.
- NFQUEUE ACCEPT verdicts do not demonstrate packet blocking.
- A Windows Event ID alone does not establish malicious activity.
- A local `4625` event with loopback source (`::1`) and local workstation name does not prove a remote authentication attempt from another host.
- Experiment 11 explicitly records that a Windows 10-to-DC1 remote authentication correlation was not established.
>>>>>>> 7d48324 (Finalize homelab documentation for experiments 1-11)
