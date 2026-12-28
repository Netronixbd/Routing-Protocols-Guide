# 01 · Static & Default Routing

[⬅️ Fundamentals](00-routing-basics.md) · [🏠 Home](../README.md) · [Next: RIP ➡️](02-rip.md)

Administrator হাতে route লিখে দেয়। ছোট network, stub site এবং backup path-এর জন্য আদর্শ।

| ✅ সুবিধা | ❌ অসুবিধা |
|---|---|
| CPU/RAM/bandwidth প্রায় লাগে না | বড় network-এ manage করা কঠিন |
| পুরো control আপনার হাতে | Topology change-এ নিজে থেকে adapt করে না |
| কোনো protocol advertisement নেই | ভুল config-এ loop হতে পারে |

## Syntax

```cisco
ip route <destination> <mask> {next-hop | exit-interface} [AD]
```

```cisco
! Normal static route
ip route 192.168.3.0 255.255.255.0 10.0.13.2
! Default route (Gateway of last resort)
ip route 0.0.0.0 0.0.0.0 10.0.13.2
! Floating static: primary fail করলে active হবে
ip route 192.168.3.0 255.255.255.0 10.0.12.2 10
```

## Failover with IP SLA

Link up কিন্তু ISP-এর ভিতরে সমস্যা থাকলে সাধারণ static route বুঝতে পারে না। IP SLA tracking সেটা ধরে।

```cisco
ip sla 1
 icmp-echo 8.8.8.8 source-interface GigabitEthernet0/0
 frequency 5
ip sla schedule 1 life forever start-time now
track 1 ip sla 1 reachability
!
ip route 8.8.8.8 255.255.255.255 10.0.12.2
ip route 0.0.0.0 0.0.0.0 10.0.12.2 track 1
ip route 0.0.0.0 0.0.0.0 10.0.13.2 10
```

## Verify

```cisco
show ip route static
show track
show ip sla statistics
```
