# 08 · Comparison & Design Guide

[⬅️ Redistribution](07-redistribution.md) · [🏠 Home](../README.md) · [Next: Troubleshooting ➡️](09-troubleshooting.md)

## Scenario অনুযায়ী

| Scenario | Recommendation | কারণ |
|---|---|---|
| ছোট office, এক ISP | Static default | সহজ, overhead নেই |
| দুই WAN link, BGP নেই | Static + IP SLA | সাধারণ failover |
| Campus / Enterprise | OSPF | Open, scalable |
| Cisco-only branch WAN | EIGRP | দ্রুত, stub feature |
| ISP core | IS-IS বা OSPF + iBGP | IGP infrastructure, BGP customer route |
| Multihoming | eBGP | Policy ও redundancy |
| BDIX peering | eBGP | AS-to-AS exchange |

## ISP Design (typical)

```mermaid
flowchart TD
    UP1["Upstream A"] -- eBGP --> E["Edge Router"]
    UP2["Upstream B"] -- eBGP --> E
    IX["IX Peering"] -- eBGP --> E
    E -- "OSPF/IS-IS + iBGP" --> C["Core"]
    C --> D1["Distribution / BRAS"]
    D1 --> CU["Customers<br/>PPPoE / Corporate"]
```

**Golden rule:** IGP বহন করবে **loopback ও infrastructure link**; BGP বহন করবে **customer ও Internet prefix**।

## Feature Matrix

| Feature | RIPv2 | OSPF | EIGRP | IS-IS | BGP |
|---|:-:|:-:|:-:|:-:|:-:|
| VLSM / CIDR | ✅ | ✅ | ✅ | ✅ | ✅ |
| Hierarchy | ❌ | Area | Stub / Summary | Level | AS / RR |
| Fast backup | ❌ | LFA | Feasible Successor | LFA | PIC |
| Unequal-cost LB | ❌ | ❌ | ✅ | ❌ | link-bandwidth সহ |
| Multi-vendor | ✅ | ✅ | সীমিত | ✅ | ✅ |
