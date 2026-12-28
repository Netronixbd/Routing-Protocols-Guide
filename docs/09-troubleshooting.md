# 09 · Troubleshooting

[⬅️ Comparison](08-comparison.md) · [🏠 Home](../README.md) · [Next: Interview Q&A ➡️](10-interview-qa.md)

## General Flow

```mermaid
flowchart TD
    A["Destination unreachable"] --> B{"Interface up/up?"}
    B -- "না" --> B1["Cable, SFP, shutdown check"]
    B -- "হ্যাঁ" --> C{"Neighbor IP ping হয়?"}
    C -- "না" --> C1["IP, VLAN, ACL, ARP check"]
    C -- "হ্যাঁ" --> D{"Protocol neighbor up?"}
    D -- "না" --> D1["Parameter mismatch check"]
    D -- "হ্যাঁ" --> E{"Route table-এ আছে?"}
    E -- "না" --> E1["network, filter, AD check"]
    E -- "হ্যাঁ" --> F["Return route, ACL, NAT check"]
```

## প্রথমেই যে command

```cisco
show ip interface brief
show ip protocols
show ip route <destination>
ping <destination> source <interface>
traceroute <destination>
show logging
```

## Common Issues

| Protocol | Symptom | সম্ভাব্য কারণ |
|---|---|---|
| RIP | Route আসে না | Version mismatch, `network` বাদ, passive-interface, authentication |
| OSPF | Neighbor নেই | Area, timer, subnet, authentication, passive, ACL-এ protocol 89 block |
| OSPF | ExStart/Exchange stuck | MTU mismatch, duplicate Router ID |
| OSPF | Full কিন্তু route নেই | Network type mismatch, stub area, filter |
| EIGRP | Neighbor নেই | AS number, K values, authentication, subnet |
| EIGRP | Stuck-In-Active | Unstable link, বড় query domain (summary/stub দিন) |
| IS-IS | Adjacency নেই | Level mismatch, L1 area mismatch, MTU, authentication |
| IS-IS | Route নেই | Duplicate System ID, metric-style mismatch |
| BGP | Idle | Neighbor-এর route নেই, neighbor shutdown |
| BGP | Active | TCP 179 block, ভুল IP, update-source |
| BGP | Route আছে কিন্তু best নয় | Next-hop unreachable, policy |
| BGP | Advertise হয় না | `network` mask মেলে না, outbound filter |

## Debug (সাবধানে)

```cisco
debug ip ospf adj
debug eigrp packets hello
debug isis adj-packets
debug ip bgp
undebug all
```

> ⚠️ Busy production router-এ debug CPU বাড়িয়ে দিতে পারে।
