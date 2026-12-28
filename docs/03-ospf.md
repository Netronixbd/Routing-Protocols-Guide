# 03 · OSPF (Open Shortest Path First)

[⬅️ RIP](02-rip.md) · [🏠 Home](../README.md) · [Next: EIGRP ➡️](04-eigrp.md)

## OSPF কী কাজ করে?

OSPF একটি open standard **Link State** IGP (IPv4: OSPFv2, IPv6: OSPFv3)। প্রতিটি router নিজের link-এর তথ্য (**LSA**) পুরো area-তে পাঠায়। সবাই একই **LSDB** (map) বানায় এবং **Dijkstra SPF** দিয়ে নিজের shortest path বের করে।

## কাজের ধাপ

```mermaid
flowchart LR
    A["Hello<br/>Neighbor খোঁজা"] --> B["LSA Exchange<br/>Database sync"] --> C["LSDB<br/>পুরো map"] --> D["SPF<br/>Dijkstra"] --> E["Routing Table"]
```

### Neighbor States

```mermaid
stateDiagram-v2
    state "2-Way" as TwoWay
    [*] --> Down
    Down --> Init : Hello পেলো
    Init --> TwoWay : Hello-তে নিজের ID দেখলো
    TwoWay --> ExStart : adjacency দরকার হলে
    ExStart --> Exchange : Master ও Slave ঠিক হলো
    Exchange --> Loading : DBD বিনিময়
    Loading --> Full : LSR ও LSU শেষ
    Full --> [*]
```

> Broadcast segment-এ দুই **DROTHER** router-এর মাঝে state **2-Way** থাকা স্বাভাবিক।

### Packet Types

| Type | Name | কাজ |
|---|---|---|
| 1 | Hello | Neighbor তৈরি ও ধরে রাখা |
| 2 | DBD | Database-এর summary |
| 3 | LSR | নির্দিষ্ট LSA চাওয়া |
| 4 | LSU | LSA পাঠানো |
| 5 | LSAck | প্রাপ্তি স্বীকার |

Multicast: `224.0.0.5` (All SPF routers), `224.0.0.6` (DR/BDR) · IP protocol **89**

## Neighbor হতে যা মিলতে হবে

- [x] Area ID
- [x] Subnet ও mask (broadcast network-এ)
- [x] Hello / Dead timer (Ethernet default 10/40; NBMA 30/120)
- [x] Authentication
- [x] Stub / NSSA flag
- [x] MTU (না মিললে ExStart/Exchange-এ আটকে থাকে)
- [x] Router ID অবশ্যই **unique**

## Cost

```text
Cost = Reference Bandwidth / Interface Bandwidth
```

Default reference **100 Mbps**, তাই 100M, 1G, 10G সবার cost 1 হয়ে যায়। সমাধান (সব router-এ একই):

```cisco
router ospf 1
 auto-cost reference-bandwidth 100000   ! 100 Gbps
```

> এই repo-র lab-এ `10000` ব্যবহার করা হয়েছে, তাই GigabitEthernet cost = **10**।

## Router ID ও DR/BDR

**Router ID:** ① `router-id` command → ② সবচেয়ে বড় loopback IP → ③ সবচেয়ে বড় active interface IP

Ethernet segment-এ সবাই সবার সাথে adjacency করলে অনেক বেশি হয়, তাই **DR** ও **BDR** নির্বাচন হয়।

```mermaid
flowchart TD
    DR["DR"] --- A["DROTHER A"]
    DR --- B["DROTHER B"]
    BDR["BDR"] --- A
    BDR --- B
    DR --- BDR
```

- বেশি **priority** জিতবে (default 1), সমান হলে বেশি Router ID।
- Priority `0` হলে কখনো DR/BDR হবে না।
- Election **non-preemptive**।
- Point-to-point link-এ DR/BDR নেই।

## Area Design

```mermaid
flowchart LR
    subgraph A1["Area 1"]
        I1["Internal Router"]
    end
    subgraph A0["Area 0 Backbone"]
        ABR1["ABR"]
        ABR2["ABR"]
        ASBR["ASBR"]
    end
    subgraph A2["Area 2"]
        I2["Internal Router"]
    end
    I1 --- ABR1 --- ASBR --- ABR2 --- I2
    ASBR --- EXT["External<br/>BGP / Static"]
```

| Router | কাজ |
|---|---|
| Internal | সব interface এক area-তে |
| Backbone | Area 0-তে interface আছে |
| ABR | দুই বা বেশি area যুক্ত করে |
| ASBR | বাইরের route OSPF-এ আনে |

### LSA Types

| LSA | নাম | কে বানায় |
|---|---|---|
| 1 | Router | প্রতিটি router (area-র ভিতরে) |
| 2 | Network | DR |
| 3 | Summary | ABR |
| 4 | ASBR Summary | ABR |
| 5 | AS External | ASBR |
| 7 | NSSA External | NSSA-র ASBR |

### Area Types

| Area | Type 3 | Type 5 | Type 7 | Default route |
|---|---|---|---|---|
| Standard | ✅ | ✅ | ❌ | প্রয়োজনমতো |
| Stub | ✅ | ❌ | ❌ | ✅ |
| Totally Stubby | ❌ | ❌ | ❌ | ✅ |
| NSSA | ✅ | ❌ | ✅ | configure করতে হয় |
| Totally NSSA | ❌ | ❌ | ✅ | ✅ |

## Route Preference

`O` (intra-area) → `O IA` (inter-area) → `O E1 / N1` → `O E2 / N2`

E1-এ internal cost যোগ হয়; E2 (default)-এ শুধু external cost থাকে।

## সুবিধা ও অসুবিধা

| ✅ সুবিধা | ❌ অসুবিধা |
|---|---|
| Open standard, multi-vendor | Design ও troubleshooting তুলনামূলক জটিল |
| দ্রুত convergence | CPU/RAM বেশি লাগে |
| Area দিয়ে scale করা যায় | সব area-কে Area 0-তে যুক্ত হতে হয় |
| Loop-free SPF | Policy control সীমিত |

**কোথায় ব্যবহার হয়:** Enterprise, campus, data center underlay, ISP-র internal network।

## Cisco Configuration (R1)

![Lab Topology](../assets/topology.svg)

```cisco
router ospf 1
 router-id 1.1.1.1
 auto-cost reference-bandwidth 10000
 passive-interface GigabitEthernet0/2
 network 1.1.1.1 0.0.0.0 area 0
 network 10.0.12.0 0.0.0.3 area 0
 network 10.0.13.0 0.0.0.3 area 0
 network 192.168.1.0 0.0.0.255 area 0
!
interface GigabitEthernet0/0
 ip ospf network point-to-point
```

সম্পূর্ণ config: [configs/ospf/](../configs/ospf/)

### Multi-Area, Stub, Summarization

```cisco
! ABR
router ospf 1
 network 10.0.12.0 0.0.0.3 area 0
 network 172.16.0.0 0.0.255.255 area 1
 area 1 stub no-summary          ! Totally stubby
 area 1 range 172.16.0.0 255.255.0.0
! Area 1-এর অন্য router-এ: area 1 stub
```

### Authentication ও Default Route

```cisco
interface GigabitEthernet0/0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 <your-strong-password>
!
router ospf 1
 default-information originate
```

## Verify

```cisco
show ip ospf neighbor
show ip ospf interface brief
show ip ospf database
show ip route ospf
```

**Expected (R1):**

```text
O    192.168.3.0/24 [110/20] via 10.0.13.2, GigabitEthernet0/1
```
