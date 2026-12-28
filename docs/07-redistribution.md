# 07 · Route Redistribution

[⬅️ BGP](06-bgp.md) · [🏠 Home](../README.md) · [Next: Comparison ➡️](08-comparison.md)

এক routing source-এর route অন্য protocol-এ inject করাকে **redistribution** বলে (যেমন merger, migration)।

```mermaid
flowchart LR
    A["OSPF domain"] --- B["Border Router<br/>Redistribution"] --- C["EIGRP domain"]
```

## Seed Metric মনে রাখুন

| যেটিতে নিচ্ছেন | Default seed metric |
|---|---|
| RIP | Infinity (metric দিতেই হবে) |
| EIGRP | Infinity (metric দিতেই হবে) |
| OSPF | 20 (BGP থেকে হলে 1), type E2 |
| BGP | IGP metric MED হিসেবে যায় |

## Example: OSPF ↔ EIGRP (loop-safe)

```cisco
route-map OSPF-TO-EIGRP deny 10
 match tag 90
route-map OSPF-TO-EIGRP permit 20
 set tag 110
!
route-map EIGRP-TO-OSPF deny 10
 match tag 110
route-map EIGRP-TO-OSPF permit 20
 set tag 90
!
router eigrp 100
 redistribute ospf 1 metric 1000000 1 255 1 1500 route-map OSPF-TO-EIGRP
!
router ospf 1
 redistribute eigrp 100 subnets route-map EIGRP-TO-OSPF
```

## Static / Connected

```cisco
router ospf 1
 redistribute connected subnets
 redistribute static subnets
!
router rip
 redistribute ospf 1 metric 3
```

## ⚠️ Best Practice

- দুটি border router-এ mutual redistribution করলে **route tag** ব্যবহার করুন।
- সবসময় **route-map / prefix-list** দিয়ে filter করুন।
- পুরো Internet table কখনো IGP-তে redistribute করবেন না।
