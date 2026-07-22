# Experiment 03 — Firewall Policy Enforcement

## Objective

Test how pfSense firewall rules affect connectivity between the external Kali host and the internal Ubuntu host.

## Traffic Flow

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

## Policy Tests

The experiment compared:

### Pass Policy

Traffic from the Kali host to the Ubuntu host was permitted.

Expected result:

```text
PASS
 ↓
Traffic permitted
 ↓
Connectivity succeeds
```

### Block Policy

Traffic was blocked by the firewall policy.

Expected result:

```text
BLOCK
 ↓
Traffic denied
 ↓
Connectivity fails
```

## Evidence

- `firewall-pass-rule.png`
- `ping-allowed.png`
- `firewall-block-rule.png`
- `ping-blocked.png`

## Learning Outcome

The experiment demonstrated that firewall policy changes can produce directly observable changes in network connectivity.

The test also reinforced that firewall rules must be interpreted together with routing and interface configuration.
