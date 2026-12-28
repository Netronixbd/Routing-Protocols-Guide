# 05 · IS-IS (Intermediate System to Intermediate System)

[⬅️ EIGRP](04-eigrp.md) · [🏠 Home](../README.md) · [Next: BGP ➡️](06-bgp.md)

## IS-IS কী কাজ করে?

IS-IS একটি **Link State** IGP (ISO/IEC 10589), পরে IP support যোগ হয় (Integrated IS-IS, RFC 1195)। এটি IP-এর উপর চলে না, **সরাসরি Layer 2**-তে চলে। বড় ISP backbone-এ খুব জনপ্রিয়।

> **Intermediate System** মানে Router।

## NET Address

```text
49.0001.0000.0000.0001.00
│  │    │              └─ NSEL (router-এর জন্য 00)
│  │    └─ System ID (6 bytes, unique)
│  └─ Area ID
└─ AFI 49 (private)
```

## Level

| Level | কাজ | OSPF-এর সাথে তুলনা |
|---|---|---|
| L1 | Area-র ভিতরে | Totally stubby-র internal router-এর মতো |
| L2 | Area-র মাঝে (backbone) | Backbone router |
| L1/L2 | দুটোই (Cisco default) | ABR |

```mermaid
flowchart LR
    subgraph AR1["Area 49.0001"]
        A["L1"] --- B["L1/L2"]
    end
    subgraph AR2["Area 49.0002"]
        C["L1/L2"] --- D["L1"]
    end
    B -- "L2 backbone" --- C
```

## কীভাবে কাজ করে

1. **IIH** (Hello) দিয়ে adjacency।
2. **LSP** flood করে link-state তথ্য ছড়ানো।
3. **CSNP** (database summary) ও **PSNP** (request/ack) দিয়ে sync।
4. SPF চালিয়ে routing table তৈরি।

### DIS

Broadcast LAN-এ **DIS** নির্বাচন হয় (OSPF DR-এর মতো)। পার্থক্য: কোনো backup DIS নেই, election **preemptive**, default priority 64, এবং LAN-এর সব router একে অন্যের সাথে adjacency রাখে।

## IS-IS vs OSPF

| Point | IS-IS | OSPF |
|---|---|---|
| চলে | Layer 2 | IP 89 |
| Area boundary | Link-এর উপর | Router (ABR)-এর ভিতরে |
| নতুন feature | TLV দিয়ে সহজে যোগ | নতুন LSA / version লাগে |
| IPv6 | একই protocol-এ TLV | OSPFv3 |
| Default metric | প্রতি interface 10 | Bandwidth-based |

## সুবিধা ও অসুবিধা

| ✅ সুবিধা | ❌ অসুবিধা |
|---|---|
| অনেক বড় network-এ stable | Enterprise-এ কম পরিচিত |
| IP-ভিত্তিক attack থেকে তুলনামূলক নিরাপদ | NET address নতুনদের কাছে অচেনা |
| TLV-এর কারণে extensible | Default metric bandwidth দেখে না |
| IPv4 ও IPv6 একসাথে | Learning resource কম |

**কোথায় ব্যবহার হয়:** Tier-1/Tier-2 ISP core, MPLS / Segment Routing backbone, বড় data center।

## Cisco Configuration (R1)

![Lab Topology](../assets/topology.svg)

```cisco
router isis
 net 49.0001.0000.0000.0001.00
 is-type level-2-only
 metric-style wide
 log-adjacency-changes
 passive-interface Loopback0
 passive-interface GigabitEthernet0/2
!
interface GigabitEthernet0/0
 ip router isis
 isis network point-to-point
!
interface GigabitEthernet0/1
 ip router isis
 isis network point-to-point
```

সম্পূর্ণ config: [configs/isis/](../configs/isis/)

### Authentication ও Metric

```cisco
key chain ISIS-KEY
 key 1
  key-string <your-strong-password>
!
interface GigabitEthernet0/0
 isis authentication mode md5
 isis authentication key-chain ISIS-KEY
 isis metric 100
```

## Verify

```cisco
show isis neighbors
show isis database
show isis database detail
show clns interface
show ip route isis
```

**Expected (R1):**

```text
i L2  192.168.3.0/24 [115/20] via 10.0.13.2, GigabitEthernet0/1
```
