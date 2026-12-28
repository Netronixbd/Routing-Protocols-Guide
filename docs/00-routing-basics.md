# 00 · Routing Fundamentals

[🏠 Home](../README.md) · [Next: Static Routing ➡️](01-static-routing.md)

## Routing কী?

**Routing** হলো এক network থেকে অন্য network-এ packet পাঠানোর জন্য best path নির্বাচন করা। এই কাজ করে **Router** (বা Layer 3 switch)।

```mermaid
flowchart LR
    PC["PC<br/>192.168.1.10"] --> R1["R1"] --> R2["R2"] --> S["Server<br/>192.168.3.10"]
```

- **Routing** (control plane): কোন path ভালো, সেই সিদ্ধান্ত ও routing table তৈরি।
- **Forwarding** (data plane): table দেখে packet আসলে পাঠানো।

## Routing Table পড়া

```text
O    192.168.3.0/24 [110/20] via 10.0.13.2, 00:05:12, GigabitEthernet0/1
│         │            │  │          │          │            └─ Exit interface
│         │            │  │          │          └─ route-টি কতক্ষণ ধরে আছে
│         │            │  │          └─ Next-hop
│         │            │  └─ Metric
│         │            └─ Administrative Distance (AD)
│         └─ Destination network
└─ Code (C=connected, L=local, S=static, R=RIP, O=OSPF, D=EIGRP, i=IS-IS, B=BGP)
```

## Router কীভাবে route বাছাই করে?

```mermaid
flowchart TD
    A["Packet এলো"] --> B["1. Longest Prefix Match<br/>সবচেয়ে specific route"]
    B --> C["2. একই prefix একাধিক protocol থেকে?<br/>কম AD জিতবে"]
    C --> D["3. একই protocol-এ একাধিক path?<br/>কম Metric জিতবে"]
    D --> E["4. Metric সমান?<br/>ECMP load balancing"]
```

> 💡 AD ও Metric ব্যবহার হয় route **table-এ install** করার সময়। Packet forward করার সময় আগে দেখা হয় **Longest Prefix Match**।

**উদাহরণ:** Destination `10.1.1.5`

| Route | Source | ফল |
|---|---|---|
| `10.0.0.0/8` | Static (AD 1) | ❌ |
| `10.1.0.0/16` | EIGRP (AD 90) | ❌ |
| `10.1.1.0/24` | RIP (AD 120) | ✅ সবচেয়ে লম্বা prefix |

## Administrative Distance (Cisco default)

| Source | AD |
|---|---|
| Connected | 0 |
| Static | 1 |
| EIGRP summary | 5 |
| eBGP | 20 |
| EIGRP internal | 90 |
| OSPF | 110 |
| IS-IS | 115 |
| RIP | 120 |
| EIGRP external | 170 |
| iBGP | 200 |
| Unusable | 255 |

## IGP বনাম EGP

- **AS (Autonomous System):** একটি organization-এর নিয়ন্ত্রণে থাকা network ও তার routing policy।
- **IGP:** AS-এর **ভিতরে** (RIP, OSPF, EIGRP, IS-IS)।
- **EGP:** দুই AS-এর **মাঝে** (BGP)।

## Distance Vector vs Link State vs Path Vector

| | Distance Vector | Link State | Path Vector |
|---|---|---|---|
| Router কী জানে | Neighbor যা বলে ("routing by rumor") | পুরো area-র topology map | কোন AS হয়ে যেতে হবে |
| Update | Route list | LSA / LSP flooding | Prefix + attributes |
| Loop prevention | Split horizon ইত্যাদি | SPF tree | AS_PATH |
| উদাহরণ | RIP, EIGRP | OSPF, IS-IS | BGP |

## Convergence কী?

Network-এ কোনো change (link down/up) হলে সব router-এর নতুন সঠিক তথ্যে পৌঁছানোকে **convergence** বলে। যত দ্রুত, outage তত কম।
