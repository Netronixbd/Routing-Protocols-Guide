# 02 · RIP (Routing Information Protocol)

[⬅️ Static](01-static-routing.md) · [🏠 Home](../README.md) · [Next: OSPF ➡️](03-ospf.md)

## RIP কী কাজ করে?

RIP সবচেয়ে সহজ **Distance Vector** IGP। এর metric শুধু **hop count**, অর্থাৎ destination-এ যেতে কতটি router পার হতে হবে। Maximum **15**; **16 মানে unreachable**।

## Version

| Feature | RIPv1 | RIPv2 | RIPng |
|---|---|---|---|
| IP | IPv4 | IPv4 | IPv6 |
| Classless (VLSM) | ❌ | ✅ | ✅ |
| Update | Broadcast | Multicast `224.0.0.9` | Multicast `FF02::9` |
| Authentication | ❌ | ✅ | IPv6 IPsec-এর উপর নির্ভর |
| Port | UDP 520 | UDP 520 | UDP 521 |

## কীভাবে কাজ করে

```mermaid
sequenceDiagram
    participant R1
    participant R2
    participant R3
    R3->>R2: 192.168.3.0 (metric 1)
    Note over R2: table-এ hop 1 হিসেবে রাখে
    R2->>R1: 192.168.3.0 (metric 2)
    Note over R1: table-এ hop 2 হিসেবে রাখে
    loop প্রতি ৩০ সেকেন্ডে
        R3->>R2: Full routing update
    end
```

### Timers

| Timer | Default | কাজ |
|---|---|---|
| Update | 30s | Table পাঠানো |
| Invalid | 180s | Update না পেলে route invalid |
| Holddown | 180s | কিছু সময় খারাপ তথ্য গ্রহণ না করা |
| Flush | 240s | Table থেকে মুছে ফেলা |

### Loop Prevention

- **Split Horizon:** যে interface থেকে route শিখেছে, সেখানে আবার পাঠায় না।
- **Route Poisoning:** down route-কে metric 16 দিয়ে advertise করে।
- **Poison Reverse:** শেখা interface-এ metric 16 দিয়ে ফেরত জানায়।
- **Triggered Update:** change হলে 30s অপেক্ষা করে না।
- **Holddown Timer:** flapping থেকে রক্ষা।

## সুবিধা ও অসুবিধা

| ✅ সুবিধা | ❌ অসুবিধা |
|---|---|
| Configure করা খুব সহজ | 15 hop limit |
| কম knowledge-এ চালানো যায় | Bandwidth দেখে না (10M আর 10G সমান) |
| প্রায় সব vendor support করে | Convergence ধীর |
| ছোট lab-এর জন্য ভালো | প্রতি 30s-এ full update |

**কোথায় ব্যবহার হয়:** lab, শেখা, খুব ছোট বা legacy network। আধুনিক production-এ সাধারণত OSPF ব্যবহার করা ভালো।

## Topology

![Lab Topology](../assets/topology.svg)

## Cisco Configuration (R1)

```cisco
router rip
 version 2
 no auto-summary
 network 10.0.0.0
 network 192.168.1.0
 network 1.0.0.0
 passive-interface GigabitEthernet0/2
```

> `network` command-এ **classful** network দিতে হয়। `passive-interface` দিলে LAN-এ update পাঠানো বন্ধ হয়, কিন্তু network advertise হয়।

সম্পূর্ণ config: [configs/rip/](../configs/rip/)

### Authentication (MD5)

```cisco
key chain RIP-KEY
 key 1
  key-string <your-strong-password>
!
interface GigabitEthernet0/0
 ip rip authentication mode md5
 ip rip authentication key-chain RIP-KEY
```

### RIPng (IPv6)

```cisco
ipv6 unicast-routing
ipv6 router rip LAB
!
interface GigabitEthernet0/0
 ipv6 address 2001:DB8:12::1/64
 ipv6 rip LAB enable
```

## Verify

```cisco
show ip protocols
show ip route rip
show ip rip database
debug ip rip        ! lab-এ; শেষে undebug all
```

**Expected (R1):**

```text
R    192.168.3.0/24 [120/1] via 10.0.13.2, GigabitEthernet0/1
```
