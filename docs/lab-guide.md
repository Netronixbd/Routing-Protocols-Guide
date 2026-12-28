# 🧪 Lab Guide

[🏠 Home](../README.md)

![Lab Topology](../assets/topology.svg)

## Platform

| Tool | RIP | OSPF | EIGRP | IS-IS | BGP lab (route-map সহ) |
|---|:-:|:-:|:-:|:-:|:-:|
| EVE-NG / GNS3 (IOSv) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Packet Tracer | ✅ | ✅ | ✅ | ❌ | ❌ (সীমিত BGP) |

## IP Plan

| Device | G0/0 | G0/1 | G0/2 (LAN) | Loopback0 |
|---|---|---|---|---|
| R1 | 10.0.12.1/30 → R2 | 10.0.13.1/30 → R3 | 192.168.1.1/24 | 1.1.1.1/32 |
| R2 | 10.0.12.2/30 → R1 | 10.0.23.1/30 → R3 | 192.168.2.1/24 | 2.2.2.2/32 |
| R3 | 10.0.23.2/30 → R2 | 10.0.13.2/30 → R1 | 192.168.3.1/24 | 3.3.3.3/32 |

> ⚠️ R3-তে **G0/0 → R2** এবং **G0/1 → R1**। Cable ঠিকভাবে connect করুন।
> BGP lab-এ IP আলাদা: LAN/Loopback-এ documentation prefix ব্যবহার হয়েছে ([BGP chapter](06-bgp.md))।

## Steps

1. তিনটি router যোগ করে উপরের মতো cable করুন।
2. `configs/<protocol>/` থেকে প্রতিটি router-এ config paste করুন।
3. প্রতিটি protocol আলাদা **fresh** lab-এ করুন।
4. LAN interface up রাখতে প্রতিটি G0/2-তে একটি switch বা PC connect করুন।
5. Neighbor, route ও ping verify করুন:

```cisco
ping 192.168.3.1 source GigabitEthernet0/2
```

## 🔥 Failover Test

```cisco
! R1
interface GigabitEthernet0/1
 shutdown
! এখন দেখুন: route R2 (10.0.12.2) হয়ে যাচ্ছে কি না
do show ip route 192.168.3.0
 no shutdown
```

## ✅ Challenge

- [ ] OSPF cost বদলে traffic R2 হয়ে পাঠান
- [ ] EIGRP-তে interface `delay` বদলে একটি Feasible Successor তৈরি করুন
- [ ] IS-IS-এ দুটি area ও L1/L2 বানান
- [ ] BGP-তে ISP-A link বন্ধ করে ISP-B failover দেখুন
