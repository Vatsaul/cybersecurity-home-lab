# Experiment 02 — Static Routing Troubleshooting

## Objective

Diagnose and correct the path used by Kali to reach the internal Ubuntu subnet.

## Initial State

Kali had the external network route:

```text
192.168.1.0/24
```

and a default gateway through the home router:

```text
192.168.1.1
```

Traffic destined for:

```text
192.168.10.101
```

was therefore not automatically directed to pfSense.

## Diagnosis

The initial path was examined using:

```bash
traceroute 192.168.10.101
```

The first hop was the home router.

## Correction

A static route was added:

```bash
sudo ip route add 192.168.10.0/24 via 192.168.1.17
```

This instructed Kali to use pfSense as the next hop for the internal network.

## Evidence

| Evidence | Description |
|---|---|
| `kali-route-before.png` | Initial Kali routing table |
| `traceroute-before.png` | Initial path before correction |
| `static-route-command-and-route-after.png` | Route addition and resulting route |
| `traceroute-after.png` | Follow-up routing test |

## Learning Outcome

The experiment reinforced the relationship between:

```text
Destination Network
        ↓
Routing Table
        ↓
Next Hop
        ↓
Firewall Processing
        ↓
Final Host
```

Correct routing is a prerequisite for meaningful firewall testing.
