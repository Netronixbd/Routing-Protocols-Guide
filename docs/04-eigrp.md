# 04 · EIGRP (Enhanced Interior Gateway Routing Protocol)

[⬅️ OSPF](03-ospf.md) · [🏠 Home](../README.md) · [Next: IS-IS ➡️](05-is-is.md)

## EIGRP কী কাজ করে?

EIGRP হলো Cisco-র তৈরি **Advanced Distance Vector** IGP (2016-তে informational RFC 7868 হিসেবে প্রকাশিত)। **DUAL** algorithm দিয়ে আগে থেকেই loop-free backup path রাখতে পারে, তাই convergence খুব দ্রুত।

IP protocol **88** · Multicast `224.0.0.10`

## তিনটি Table

```mermaid
flowchart LR
    N["Neighbor Table"] --> T["Topology Table<br/>সব learned path"] --> R["Routing Table<br/>Successor"]
```

## Packet Types

Hello · Update · Query · Reply · ACK. LAN-এ default Hello **5s**, Hold **15s**।

## DUAL-এর Key Terms

| Term | অর্থ |
|---|---|
| **FD** (Feasible Distance) | আমার থেকে destination পর্যন্ত best metric |
| **RD** (Reported Distance) | Neighbor থেকে destination পর্যন্ত তার metric |
| **Successor** | Best path-এর next-hop |
| **Feasible Successor** | Loop-free backup |

> **Feasibility Condition:** `RD < FD` হলে সেই neighbor Feasible Successor।

```mermaid
flowchart TD
    A["Successor down"] --> B{"Feasible Successor আছে?"}
    B -- "হ্যাঁ" --> C["সাথে সাথে backup path ব্যবহার"]
    B -- "না" --> D["Route Active: neighbor-দের Query"]
    D --> E["সব Reply পেলে নতুন path নির্বাচন"]
```

## Metric (classic, default K values)

```text
Metric = 256 × ( 10^7 / minimum bandwidth(kbps) + total delay(µs) / 10 )
```

**Lab উদাহরণ (R1 → 192.168.3.0/24, সব Gigabit, delay 10µs):**

| Path | হিসাব | Metric |
|---|---|---|
| R1 → R3 (direct) | 256 × (10 + 2) | **3072** |
| R1 → R2 → R3 | 256 × (10 + 3) | 3328 |

এখানে R2-এর RD = 3072 এবং R1-এর FD = 3072। `3072 < 3072` সত্য নয়, তাই R2 **Feasible Successor নয়**। Backup path থাকলেই FS হয় না, condition পূরণ করতে হয়।

## Unequal-Cost Load Balancing

```cisco
router eigrp 100
 variance 2
```

শুধু Feasible Successor path-ই এতে ব্যবহার হয়।

## সুবিধা ও অসুবিধা

| ✅ সুবিধা | ❌ অসুবিধা |
|---|---|
| খুব দ্রুত convergence | কার্যত Cisco-কেন্দ্রিক |
| Configure সহজ | বড় network-এ Stuck-In-Active (SIA) হতে পারে |
| Unequal-cost load balancing | Multi-vendor design-এ অনুপযোগী |
| যেকোনো জায়গায় summarization | Internet routing-এর জন্য নয় |

**কোথায় ব্যবহার হয়:** Cisco-only enterprise, branch ও DMVPN WAN।

## Cisco Configuration (R1)

![Lab Topology](../assets/topology.svg)

```cisco
router eigrp 100
 eigrp router-id 1.1.1.1
 no auto-summary
 passive-interface GigabitEthernet0/2
 network 1.1.1.1 0.0.0.0
 network 10.0.12.0 0.0.0.3
 network 10.0.13.0 0.0.0.3
 network 192.168.1.0 0.0.0.255
```

সম্পূর্ণ config: [configs/eigrp/](../configs/eigrp/)

### Named Mode (আধুনিক পদ্ধতি)

```cisco
router eigrp LAB
 address-family ipv4 unicast autonomous-system 100
  eigrp router-id 1.1.1.1
  network 10.0.12.0 0.0.0.3
  af-interface GigabitEthernet0/2
   passive-interface
  exit-af-interface
 exit-address-family
```

> Named mode **wide metric** ব্যবহার করে, তাই metric-এর সংখ্যা উপরের হিসাবের থেকে আলাদা হবে।

### Summarization, Stub, Authentication

```cisco
interface GigabitEthernet0/0
 ip summary-address eigrp 100 172.16.0.0 255.255.0.0
 ip authentication mode eigrp 100 md5
 ip authentication key-chain eigrp 100 EIGRP-KEY
!
router eigrp 100
 eigrp stub connected summary    ! শুধু spoke/branch router-এ
```

> AS number ও K values না মিললে neighbor হবে না। `EIGRP-KEY` নামের key chain আগে বানাতে হবে।

## Verify

```cisco
show ip eigrp neighbors
show ip eigrp topology
show ip eigrp topology all-links
show ip route eigrp
```

**Expected (R1):**

```text
D    192.168.3.0/24 [90/3072] via 10.0.13.2, GigabitEthernet0/1
```
