# NFQUEUE Terminal Evidence

This file preserves the final NFQUEUE evidence from the experiment session.

## NFQUEUE capability

```text
Features: NFQ PCAP_SET_BUFF AF_PACKET HAVE_PACKET_FANOUT LIBCAP_NG LIBNET1.1 HAVE_HTP_URI_NORMALIZE_HOOK PCRE_JIT HAVE_NSS HTTP2_DECOMPRESSION HAVE_LUA HAVE_JA3 HAVE_JA4 HAVE_LIBJANSSON TLS TLS_C11 MAGIC RUST POPCNT64
  AF_PACKET support:                       yes
  NFQueue support:                         yes
```

## iptables queue rule

```text
Chain INPUT (policy ACCEPT ...)
 pkts bytes target     prot opt in     out     source               destination
    6   409 NFQUEUE    tcp  --  *      *       192.168.1.14         192.168.10.101       tcp dpt:8080 NFQUEUE num 0
```

## Suricata NFQUEUE processing

```text
i: nfq: (RX-NFQ#0) Treated: Pkts 6, Bytes 408, Errors 0
i: nfq: (RX-NFQ#0) Verdict: Accepted 6, Dropped 0, Replaced 0
```

## Interpretation

Six TCP/8080 packets reached NFQUEUE and were processed by Suricata without queue-processing errors. All six received an ACCEPT verdict. This demonstrates the inline packet-processing path, but not HTTP-specific blocking.
