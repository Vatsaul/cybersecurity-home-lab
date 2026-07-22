# Architecture

This directory contains the high-level network topology and VirtualBox network configuration evidence.

## Topology

The lab uses an external network and an internal network separated by pfSense.

```text
External Network
192.168.1.0/24
        |
        |--- Kali Linux: 192.168.1.14
        |
        |--- pfSense WAN: 192.168.1.17
                    |
                 pfSense
                    |
        Internal Network
        192.168.10.0/24
                    |
             pfSense LAN
             192.168.10.1
                    |
             Ubuntu
             192.168.10.101
```

## Evidence

- `network-topology-generated.png` — high-level topology diagram.
- `virtualbox-pfsense-wan-adapter.png` — pfSense external adapter configuration.
- `virtualbox-pfsense-lan-adapter.png` — pfSense internal adapter configuration.

The VirtualBox screenshots are supporting evidence for the virtual network attachment. The pfSense interface screenshots under `configuration/pfsense/` document the resulting interface assignment and IP configuration.
