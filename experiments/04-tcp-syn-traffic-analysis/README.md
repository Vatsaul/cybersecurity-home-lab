# Experiment 04 — TCP SYN Traffic Analysis

## Objective

Generate TCP SYN traffic in the controlled lab environment and observe the resulting packets using Wireshark.

## Command Used

```bash
sudo hping3 --flood -S -p 80 192.168.10.101
```

## Command Breakdown

| Option | Meaning |
|---|---|
| `-S` | Set the TCP SYN flag |
| `-p 80` | Target TCP port 80 |
| `--flood` | Generate packets at a very high rate |
| `192.168.10.101` | Target Ubuntu host |

## Packet Analysis

Wireshark was used to observe the generated TCP traffic.

The relevant traffic characteristic was:

```text
TCP SYN
```

The capture provides packet-level evidence of the traffic generated toward the Ubuntu host.

## Observed Impact

The Ubuntu virtual machine became unresponsive during the unrestricted high-rate test.

This result should be interpreted within the context of the lab's virtualized and resource-constrained environment.

## Evidence

- `hping3-command.png`
- `wireshark-syn-traffic.png`
- `ubuntu-system-impact.png`

## Safer Repeatable Test

For future experiments, a controlled packet rate is preferable:

```bash
sudo hping3 -S -p 80 -i u1000 192.168.10.101
```

This allows packet capture and firewall testing without immediately overwhelming the virtual machine.

## Future Detection Extension

A useful next step would be to deploy an IDS such as Suricata and compare:

```text
Generated Traffic
        ↓
Firewall
        ↓
IDS Detection
        ↓
Alert / Log
        ↓
Investigation
```
