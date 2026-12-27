# Lab Architecture

This directory documents the VirtualBox network paths and pfSense virtual network attachments used by the completed experiments. The topology is intentionally scoped to systems and interfaces exercised in the documented experiments; it is not a complete inventory of every VM in the wider homelab.

## Current topology

![Experiment-scope network topology](network-topology-current.png)

## Network segments

| Segment | Purpose |
|---|---|
| `192.168.1.0/24` | Home/bridged network shared by Kali and pfSense WAN |
| `192.168.10.0/24` | Internal lab LAN behind pfSense |
| `192.168.56.0/24` | VirtualBox host-only management network between the Windows host and Wazuh management interface |

## Addressing and traffic paths

- Home router: `192.168.1.1`.
- Kali Linux: `192.168.1.14` on the bridged/home network.
- pfSense WAN: `192.168.1.17`; pfSense LAN: `192.168.10.1`.
- DC1: `192.168.10.10` (static), providing AD DS and DNS for `vatsaul.com`.
- Ubuntu: `192.168.10.101`, hosting the Suricata and web-application components used in the experiments.
- Windows 10: `192.168.10.103` (observed DHCP lease), domain-joined client.
- Wazuh Server: `192.168.10.50` on the internal network for agent/event communication.
- Wazuh Server: `192.168.56.10` on the host-only network for dashboard and SSH management from the Windows host.
- Windows host host-only adapter: `192.168.56.1`.

Kali has a static route for `192.168.10.0/24` via `192.168.1.17`. Kali-to-internal-lab test traffic traverses pfSense. The host-only network is a separate management path and is not the Kali-to-LAN test-traffic path.

The lab is segmented, not air-gapped: Kali and pfSense WAN share the bridged/home network. Management and agent services must not be exposed to the public internet.

## pfSense policy scope

The LAN interface retained its default allow rules for LAN-originated IPv4 and IPv6 traffic during the documented firewall experiment. Experiment 07 narrowed selected WAN-originated access from Kali to Ubuntu; it did not redesign the LAN-side policy or claim that all internal hosts are mutually isolated.

## Evidence

- `network-topology-current.png` — current experiment-scope topology diagram, including Wazuh and the host-only management path.
- `network-topology-generated.png` — earlier topology image retained as historical project material.
- `virtualbox-pfsense-wan-adapter.png` — pfSense external adapter configuration.
- `virtualbox-pfsense-lan-adapter.png` — pfSense internal adapter configuration.
- pfSense interface and DHCP screenshots are stored under `configuration/pfsense/`.
