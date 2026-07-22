# Experiment 01 — Connectivity and Routing Validation

## Objective

Validate connectivity between the lab components and identify the path used by traffic between the external and internal networks.

## Network Path

```text
Kali
192.168.1.14
    |
    v
pfSense WAN
192.168.1.17
    |
    v
pfSense LAN
192.168.10.1
    |
    v
Ubuntu
192.168.10.101
```

## Key Observation

The initial problem was not simply a firewall-rule problem. Traffic from Kali destined for `192.168.10.0/24` initially followed Kali's default route toward the home router.

This demonstrated an important troubleshooting principle:

> A firewall rule cannot process traffic that never reaches the firewall.

The routing issue was addressed by adding a route on Kali through the pfSense WAN address.

See the detailed evidence in:

- `../02-static-routing/`
