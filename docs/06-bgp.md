# 06 · BGP (Border Gateway Protocol)

[⬅️ IS-IS](05-is-is.md) · [🏠 Home](../README.md) · [Next: Redistribution ➡️](07-redistribution.md)

## BGP কী কাজ করে?

BGP-4 (RFC 4271) হলো **Internet-এর routing protocol**। এটি এক **AS** থেকে আরেক AS-এ prefix আদান-প্রদান করে। শুধু shortest path নয়, **business policy** অনুযায়ী path বাছাই করা যায়।

**বাংলাদেশ context:** ISP-রা APNIC থেকে ASN ও IP নিয়ে upstream (IIG)-এর সাথে BGP peering করে, এবং local traffic-এর জন্য **BDIX**-এ peer করে।

## ASN

| Range | ব্যবহার |
|---|---|
| 1 – 64495 (কিছু reserved বাদে) | Public |
| 64496 – 64511 | Documentation |
| 64512 – 65534 | Private |
| 4200000000 – 4294967294 | Private (4-byte) |

## eBGP vs iBGP

| | eBGP | iBGP |
|---|---|---|
| Peer | আলাদা AS | একই AS |
| AD | 20 | 200 |
| Default TTL | 1 | 255 |
| Next-hop | বদলায় | বদলায় না (দরকারে `next-hop-self`) |
| Loop prevention | AS_PATH | iBGP থেকে শেখা route আরেক iBGP peer-কে দেয় না |

iBGP-তে তাই **full mesh** লাগে: `n(n-1)/2` session। সমাধান: **Route Reflector** বা **Confederation**।

## Session States

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Connect : start
    Connect --> OpenSent : TCP 179 সফল
    Connect --> Active : TCP ব্যর্থ
    Active --> OpenSent : TCP সফল
    OpenSent --> OpenConfirm : OPEN গ্রহণ
    OpenConfirm --> Established : KEEPALIVE গ্রহণ
    Established --> Idle : error বা NOTIFICATION
```

> `Active` মানে "ভালো" নয়। Router TCP connection করার চেষ্টা করছে কিন্তু পারছে না।

**Messages:** OPEN · UPDATE · KEEPALIVE · NOTIFICATION · ROUTE-REFRESH
**Cisco default timers:** Keepalive 60s, Hold 180s

## Path Attributes

| Category | Attributes |
|---|---|
| Well-known mandatory | ORIGIN, AS_PATH, NEXT_HOP |
| Well-known discretionary | LOCAL_PREF, ATOMIC_AGGREGATE |
| Optional transitive | AGGREGATOR, COMMUNITY |
| Optional non-transitive | MED, ORIGINATOR_ID, CLUSTER_LIST |

## Best Path Selection (Cisco)

Next-hop reachable হতে হবে, তারপর:

| ক্রম | Criteria | কে জিতবে |
|---|---|---|
| 1 | Weight (Cisco, local router) | বেশি |
| 2 | Local Preference | বেশি |
| 3 | Locally originated | হ্যাঁ |
| 4 | AS_PATH length | ছোট |
| 5 | Origin | IGP > EGP > Incomplete |
| 6 | MED | কম |
| 7 | eBGP vs iBGP | eBGP |
| 8 | IGP metric to next-hop | কম |
| 9 | পুরোনো eBGP route | বেশি পুরোনো |
| 10 | Router ID | কম |
| 11 | Cluster list | ছোট |
| 12 | Neighbor address | কম |

> 🧠 মনে রাখুন: **W**e **L**ove **O**ranges **AS** **O**ranges **M**ean **P**ure **R**efreshment (Weight, LocalPref, Originate, AS_PATH, Origin, MED, Paths, Router ID)

### Traffic Engineering

| দিক | Tool |
|---|---|
| **Outbound** (আমার থেকে বাইরে) | Local Preference, Weight |
| **Inbound** (বাইরে থেকে আমার দিকে) | AS-path prepend, MED, Community, More-specific prefix |

## Lab: Dual-Homed Setup

```mermaid
flowchart TD
    R1["R1 · AS 65001<br/>203.0.113.0/24<br/>আমাদের network"]
    R2["R2 · AS 65010<br/>ISP-A primary<br/>198.51.100.0/24"]
    R3["R3 · AS 65020<br/>ISP-B backup<br/>192.0.2.0/24"]
    R1 -- "10.0.12.0/30" --- R2
    R1 -- "10.0.13.0/30" --- R3
    R2 -- "10.0.23.0/30" --- R3
```

**Goal:**
1. Outbound traffic ISP-A দিয়ে (`local-preference 200`)
2. Inbound-ও ISP-A দিয়ে আসতে উৎসাহ দেওয়া (ISP-B-কে prepend)
3. আমরা যেন দুই ISP-র মাঝে **transit** না হয়ে যাই

## Cisco Configuration (R1)

```cisco
ip prefix-list OUR-PREFIX seq 5 permit 203.0.113.0/24
!
route-map ISPA-IN permit 10
 set local-preference 200
route-map ISPB-IN permit 10
 set local-preference 100
!
route-map ISPA-OUT permit 10
 match ip address prefix-list OUR-PREFIX
route-map ISPB-OUT permit 10
 match ip address prefix-list OUR-PREFIX
 set as-path prepend 65001 65001
!
router bgp 65001
 bgp router-id 1.1.1.1
 bgp log-neighbor-changes
 neighbor 10.0.12.2 remote-as 65010
 neighbor 10.0.12.2 description ISP-A
 neighbor 10.0.12.2 route-map ISPA-IN in
 neighbor 10.0.12.2 route-map ISPA-OUT out
 neighbor 10.0.13.2 remote-as 65020
 neighbor 10.0.13.2 description ISP-B
 neighbor 10.0.13.2 route-map ISPB-IN in
 neighbor 10.0.13.2 route-map ISPB-OUT out
 network 203.0.113.0 mask 255.255.255.0
```

> `network` command-এর prefix ও mask routing table-এ **হুবহু** থাকতে হবে, নাহলে advertise হবে না।

সম্পূর্ণ config: [configs/bgp/](../configs/bgp/)

### iBGP with Loopback

```cisco
router bgp 65001
 neighbor 4.4.4.4 remote-as 65001
 neighbor 4.4.4.4 update-source Loopback0
 neighbor 4.4.4.4 next-hop-self
! 4.4.4.4-এ IGP দিয়ে reachability থাকতে হবে
! Route Reflector হলে: neighbor 4.4.4.4 route-reflector-client
```

## 🔐 BGP Security Checklist

- [x] Inbound ও outbound **prefix filtering** (filter ছাড়া peering করবেন না)
- [x] `neighbor x.x.x.x maximum-prefix <limit> 80`
- [x] `neighbor x.x.x.x password <strong-password>`
- [x] TTL security: `neighbor x.x.x.x ttl-security hops 1`
- [x] Bogon ও private prefix block
- [x] **RPKI / ROA** তৈরি ও validation
- [x] BCP38 (source address filtering)

## সুবিধা ও অসুবিধা

| ✅ সুবিধা | ❌ অসুবিধা |
|---|---|
| Internet scale | Configure ও design জটিল |
| অত্যন্ত শক্তিশালী policy control | Default convergence ধীর |
| Multihoming ও redundancy | Full table-এ অনেক memory লাগে |
| MPLS VPN, EVPN ইত্যাদি বহন করে | ভুল filter পুরো Internet-এ প্রভাব ফেলতে পারে (route leak) |

## Verify

```cisco
show ip bgp summary
show ip bgp
show ip bgp 192.0.2.0
show ip bgp neighbors 10.0.12.2 advertised-routes
show ip route bgp
clear ip bgp * soft
```

**কী দেখবেন:** R1-এ `192.0.2.0/24`-এর best path **ISP-A** (`65010 65020`) হবে, যদিও ISP-B-র path ছোট। কারণ Local Preference, AS_PATH-এর আগে বিবেচিত হয়। R3-এ `203.0.113.0/24` ISP-A হয়ে যাবে, কারণ direct path prepend-এর কারণে লম্বা।
