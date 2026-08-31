# Cybersecurity Home Lab: Network Segmentation, Routing, Firewall Testing & IDS Detection

A hands-on virtual cybersecurity lab built with VirtualBox, pfSense, Kali Linux, and Ubuntu.

The lab demonstrates how traffic moves between an external network and an internal network through a pfSense firewall, how routing problems are diagnosed and corrected, how firewall policies affect connectivity, how TCP SYN traffic can be observed at the packet level, and how network reconnaissance can be detected using Suricata.

> **Scope:** All testing was performed against systems controlled by the lab owner in a personal virtualized environment.

---

## Lab Architecture

![Network topology](architecture/network-topology-generated.png)

The lab contains two logical networks:

| Network | Purpose |
|---|---|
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
- `ip route`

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

- Compare firewall-only controls with IDS/IPS detection.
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
└── network/
```
