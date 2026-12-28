# Routing Protocols Master Guide
### বাংলা + Professional English | Cisco IOS / IOS-XE | CCNA → CCNP → ISP Operations

> A practical, diagram-driven routing protocol handbook covering **Static Routing, RIP, OSPF, EIGRP, IS-IS, and BGP**.  
> Language: Bangla explanations with standard English networking terminology.

![Routing](https://img.shields.io/badge/Networking-Routing%20Protocols-2563eb)
![Platform](https://img.shields.io/badge/Platform-Cisco%20IOS%2F IOS--XE-0ea5e9)
![Level](https://img.shields.io/badge/Level-Beginner%20to%20Professional-16a34a)

---

## 📚 What you'll learn

এই repository-তে প্রতিটি protocol-এর জন্য একই learning structure রাখা হয়েছে, যাতে তুলনা করা সহজ হয়।

- Routing কী, route table কীভাবে কাজ করে
- Static vs Dynamic Routing
- Distance Vector, Link-State, Path Vector concepts
- RIP, OSPF, EIGRP, IS-IS এবং BGP-এর purpose ও operation
- কোথায় কোন protocol deploy করা হয়
- Advantages, limitations এবং design considerations
- Cisco IOS/IOS-XE configuration examples
- Verification, troubleshooting commands এবং common mistakes
- Mermaid network diagrams এবং hands-on labs
- Route selection, Administrative Distance, metric, redistribution ও route policy

## 🗂 Repository structure

```text
routing-protocols-bangla-guide/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── docs/
│   ├── 01-routing-fundamentals.md
│   ├── 02-static-routing.md
│   ├── 03-rip.md
│   ├── 04-ospf.md
│   ├── 05-eigrp.md
│   ├── 06-is-is.md
│   ├── 07-bgp.md
│   ├── 08-protocol-comparison.md
│   ├── 09-redistribution-and-policy.md
│   └── 10-troubleshooting.md
├── labs/
│   ├── lab-01-static-and-rip.md
│   ├── lab-02-ospf-single-area.md
│   ├── lab-03-eigrp.md
│   ├── lab-04-is-is.md
│   └── lab-05-ebgp-ibgp.md
├── configs/
│   ├── rip-ios.txt
│   ├── ospf-ios.txt
│   ├── eigrp-ios.txt
│   ├── isis-ios.txt
│   └── bgp-ios.txt
└── diagrams/
    └── protocol-selection.md
```

## 🧭 Learning path

1. **Foundation:** Read `01-routing-fundamentals.md` and `02-static-routing.md`.
2. **Enterprise IGP:** Learn OSPF first, then EIGRP.
3. **Service Provider IGP:** Learn IS-IS and understand why large providers use it.
4. **Inter-domain routing:** Learn BGP deeply. Focus on attributes, policy, peering and troubleshooting.
5. **Operations:** Practice labs and troubleshooting before touching production networks.

## ⚡ Quick protocol map

| Protocol | Type | Main job | Typical use |
|---|---|---|---|
| Static | Manually configured | Explicit route | Stub, default, small networks |
| RIP v2 | Distance Vector | Small-network dynamic routing | Legacy / training labs |
| OSPFv2/v3 | Link State | Internal routing | Enterprise campus/DC |
| EIGRP | Advanced Distance Vector | Internal routing | Cisco-heavy networks |
| IS-IS | Link State | Internal routing | Service provider / large backbone |
| BGP-4 | Path Vector | Exchange routes between ASes; policy | ISP, Internet edge, multi-homing |

## 🧪 Cisco lab safety

- Configurations are **educational templates**, not production-ready change plans.
- Interface names, IP addresses, process IDs, ASNs and passwords must be adapted.
- Verify platform and software support before using a command. Cisco syntax can differ across IOS, IOS-XE, IOS-XR and NX-OS.
- Always use a lab (Packet Tracer, CML, EVE-NG, GNS3) first.
- On a live router, follow change control, save a rollback configuration and confirm out-of-band access.

## 🖥️ Useful verification commands

```text
show ip route
show ip protocols
show ip interface brief
show running-config
show ip ospf neighbor
show ip ospf database
show ip eigrp neighbors
show isis neighbors
show ip bgp summary
show ip bgp
traceroute <destination>
ping <destination>
```

## 🎯 Who is this for?

- CCNA / CCNP learners
- Network Engineers and NOC Engineers
- Enterprise network administrators
- ISP / Service Provider engineers
- Anyone building routing labs with Cisco routers

## 🤝 Contributing

Found a typo, platform-specific syntax difference or better lab? Open an issue or submit a pull request. See [CONTRIBUTING.md](CONTRIBUTING.md).

## ⚖️ Disclaimer

This is an independent educational project. Cisco, IOS, IOS-XE and related names are trademarks of their respective owners. This repository is not affiliated with or endorsed by Cisco. Validate all commands against official documentation for your exact platform and release.

---
**Maintained as a practical learning resource.**
