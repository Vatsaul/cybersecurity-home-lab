# Experiment 05 — Nmap Reconnaissance Detection with Suricata

## Objective

Perform a controlled Nmap SYN scan against the Ubuntu host and observe whether Suricata detects the reconnaissance activity.

## Command Used

```bash
sudo nmap -sS -Pn -p 22,80,443,8080 192.168.10.101
```

## Command Breakdown

| Option | Meaning |
| ---------------- | -------------------------------- |
| `-sS` | Perform a TCP SYN scan |
| `-Pn` | Treat the target host as online and skip host discovery |
| `-p 22,80,443,8080` | Scan the specified TCP ports |
| `192.168.10.101` | Target Ubuntu host |

## Scan Results

The Nmap scan identified the Ubuntu host as up.

The observed port states were:

```text
22/tcp    closed
80/tcp    closed
443/tcp   closed
8080/tcp  open
```

The scan demonstrated controlled reconnaissance against the Ubuntu host.

## Suricata Detection

Suricata was running on the Ubuntu host and monitoring the network traffic.

The resulting alert was recorded in:

```text
/var/log/suricata/eve.json
```

The relevant Suricata alert was:

```text
SID: 2024364
ET SCAN Possible Nmap User-Agent Observed
```

The alert identified the traffic between:

```text
Source:      192.168.1.14
Destination: 192.168.10.101
```

This provides evidence that the reconnaissance activity generated an IDS alert.

## Detection Flow

```text
Kali
  │
  │ Nmap SYN Scan
  ↓
Ubuntu
  │
  │ Network Traffic
  ↓
Suricata IDS
  │
  │ Alert
  ↓
eve.json
  │
  └── ET SCAN Possible Nmap User-Agent Observed
```

## Evidence

- `01-nmap-syn-scan.png`
- `02-suricata-nmap-alert.png`

## Key Learning

This experiment demonstrates the relationship between offensive reconnaissance and defensive detection.

Nmap generates reconnaissance traffic against the target, while Suricata analyzes the traffic and records a corresponding alert for investigation.

## Relationship to Experiment 04

Experiment 04 demonstrated TCP SYN traffic generation and packet-level analysis using Wireshark.

This experiment extends that work by introducing an IDS and demonstrating how reconnaissance activity can be detected and recorded as a security alert.
