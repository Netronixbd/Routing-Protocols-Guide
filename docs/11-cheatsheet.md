# 11 · Cheat Sheet

[⬅️ Interview Q&A](10-interview-qa.md) · [🏠 Home](../README.md) · [🧪 Lab Guide](lab-guide.md)

| Protocol | AD | Transport | Multicast | Hello / Hold |
|---|---|---|---|---|
| RIPv2 | 120 | UDP 520 | 224.0.0.9 | Update 30 / Invalid 180 |
| OSPF | 110 | IP 89 | 224.0.0.5, .6 | 10 / 40 |
| EIGRP | 90, 170 | IP 88 | 224.0.0.10 | 5 / 15 |
| IS-IS | 115 | Layer 2 | 01:80:C2:00:00:14, :15 | 10 / 30 |
| BGP | 20, 200 | TCP 179 | Unicast | 60 / 180 |

## Enable Commands

```cisco
router rip                  ! version 2
router ospf <process-id>
router eigrp <as-number>
router isis                 ! net + interface-এ ip router isis
router bgp <as-number>
```

## Wildcard Mask

`wildcard = 255.255.255.255 − subnet mask`

| Prefix | Mask | Wildcard |
|---|---|---|
| /24 | 255.255.255.0 | 0.0.0.255 |
| /27 | 255.255.255.224 | 0.0.0.31 |
| /30 | 255.255.255.252 | 0.0.0.3 |
| /32 | 255.255.255.255 | 0.0.0.0 |

## Show Commands

| Protocol | Neighbor | Database |
|---|---|---|
| RIP | `show ip protocols` | `show ip rip database` |
| OSPF | `show ip ospf neighbor` | `show ip ospf database` |
| EIGRP | `show ip eigrp neighbors` | `show ip eigrp topology` |
| IS-IS | `show isis neighbors` | `show isis database` |
| BGP | `show ip bgp summary` | `show ip bgp` |

## Save Config

```cisco
copy running-config startup-config
```
