# Cybersecurity Home Lab — Network, Active Directory, Telemetry & Detection

A hands-on cybersecurity lab built with Oracle VirtualBox, pfSense, Kali Linux, Windows Server 2019 Active Directory, Windows 10, Ubuntu/Suricata and Wazuh. The work progresses from routing and firewall validation to network detection, centralized telemetry, endpoint investigation and controlled authentication-event analysis.

> **Scope and safety:** Testing was performed in a personally controlled virtual lab. Kali is attached to the home/bridged `192.168.1.0/24` network; the environment is segmented by pfSense but is **not fully air-gapped or isolated from the physical home network**. Do not expose management or agent services to the public internet.

## Current architecture

![Topology of the systems and network paths used in the documented experiments](architecture/network-topology-current.png)

> **Diagram scope:** This diagram represents the systems, interfaces and network paths used in the experiments documented in this repository. It is not intended to be a complete inventory of every VM in the wider homelab. The addresses shown are the lab addresses recorded during the experiments.

The current design has three relevant network segments/interfaces:

| Segment | Purpose |
|---|---|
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
| DC1 | Internal lab | `192.168.10.10` | Windows Server 2019; AD DS, DNS, DHCP; `vatsaul.com` |
| Ubuntu | Internal lab | `192.168.10.101` | Suricata, Apache/DVWA and SafeLine components |
| Wazuh Server | Internal lab | `192.168.10.50` | Wazuh all-in-one manager/indexer/dashboard; agent event collection |
| Wazuh Server | Host-only | `192.168.56.10` | Dashboard and SSH management from host |
| Windows 10 | Internal lab | `192.168.10.103` (DHCP lease observed) | Domain-joined endpoint |
| Windows host | Host-only | `192.168.56.1` | Host-side management adapter |

The internal DHCP scope is `192.168.10.100–192.168.10.200`; DC1 (`192.168.10.10`) provides DNS to domain clients. Kali has a static route for `192.168.10.0/24` via `192.168.1.17`.

### Diagram validation note

The previously supplied diagram correctly depicts the original pfSense WAN/LAN segmentation, Kali, DC1, Windows 10 and Ubuntu addressing. It is **not a complete current architecture diagram** because it omits the dedicated Wazuh server and its host-only management interface. It also calls the lab “isolated”; “segmented virtual lab” is more accurate because Kali and pfSense WAN share the bridged/home network. The current diagram adds Wazuh and distinguishes the host-only management network from the internal lab traffic path. The topology is scoped to the systems exercised in the documented experiments; do not interpret it as a complete VM inventory.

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
