# Lab Addressing Plan

| Device | Address | Network | Role |
|---|---|---|---|
| Home router | `192.168.1.1` | `192.168.1.0/24` | Upstream gateway |
| Kali Linux | `192.168.1.14` | `192.168.1.0/24` | Controlled external testing host |
| pfSense WAN | `192.168.1.17` | `192.168.1.0/24` | WAN interface |
| pfSense LAN | `192.168.10.1` | `192.168.10.0/24` | Internal gateway |
| DC1 | `192.168.10.10` | `192.168.10.0/24` | AD DS, DNS, DHCP; `vatsaul.com` |
| Ubuntu | `192.168.10.101` | `192.168.10.0/24` | Suricata, Apache/DVWA, SafeLine |
| Wazuh Server | `192.168.10.50` | `192.168.10.0/24` | Wazuh internal/agent interface |
| Wazuh Server | `192.168.56.10` | `192.168.56.0/24` | Host-only dashboard/SSH interface |
| Windows 10 | `192.168.10.103` | `192.168.10.0/24` | DHCP client, domain joined |
| Windows host adapter | `192.168.56.1` | `192.168.56.0/24` | Host-only management endpoint |

Kali's static route: `192.168.10.0/24` via `192.168.1.17`. Internal DHCP range: `192.168.10.100–192.168.10.200`; DNS server: DC1 (`192.168.10.10`). The Wazuh host-only network is used for management access, not as the lab's attack-traffic path.
