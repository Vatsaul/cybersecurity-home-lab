# pfSense Configuration

This directory contains evidence of the pfSense configuration used in the lab.

## Interface Roles

| Interface | pfSense Device | Address | Role |
|---|---|---|---|
| WAN | `em0` | `192.168.1.17` | External/home network; receives traffic from Kali |
| LAN | `em1` | `192.168.10.1` | Internal lab gateway |

## LAN DHCP and DNS

- DHCP is enabled on LAN.
- Address pool: `192.168.10.100`–`192.168.10.200`.
- DNS server advertised to DHCP clients: DC1 at `192.168.10.10`.
- DC1 provides DNS for the `vatsaul.com` Active Directory domain.

## Firewall Policy Context

The LAN rules retain the default allow rules for LAN-originated IPv4 and IPv6 traffic. WAN rules control traffic arriving from the external network. Experiment 07 documents a narrow WAN pass rule from Kali (`192.168.1.14`) to Ubuntu (`192.168.10.101`) on TCP/8080, while the broad any-protocol Kali-to-Ubuntu pass rule is disabled. The test to TCP/9443 was blocked by the WAN default-deny rule.

## Configuration Evidence

- `interface-assignment.png` — interface mapping.
- `wan-configuration.png` — WAN configuration.
- `lan-configuration.png` — LAN configuration.
- `dhcp-configuration.png` — DHCP configuration for the internal network.

The screenshots document the interface and DHCP settings captured during configuration. The experiment-specific firewall rules and traffic evidence are documented under `experiments/`.
