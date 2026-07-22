# IP Addressing Plan

| Device | Interface | IP Address | Network | Purpose |
|---|---|---|---|---|
| Home Router | LAN | `192.168.1.1` | `192.168.1.0/24` | Upstream gateway |
| Kali Linux | `eth0` | `192.168.1.14` | `192.168.1.0/24` | External testing host |
| pfSense | WAN / `em0` | `192.168.1.17` | `192.168.1.0/24` | External interface |
| pfSense | LAN / `em1` | `192.168.10.1` | `192.168.10.0/24` | Internal gateway |
| Ubuntu | `enp0s3` | `192.168.10.101` | `192.168.10.0/24` | Internal host |

## Static Route

The route added on Kali was:

```bash
sudo ip route add 192.168.10.0/24 via 192.168.1.17
```

This tells Kali to forward traffic destined for the internal subnet through the pfSense WAN address.
