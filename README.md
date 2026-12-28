<p align="center">
  <img src="assets/banner.svg" alt="Routing Protocols Guide" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Cisco-IOS-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white" alt="Cisco IOS">
  <img src="https://img.shields.io/badge/Protocols-RIP%20%7C%20OSPF%20%7C%20EIGRP%20%7C%20IS--IS%20%7C%20BGP-0F766E?style=for-the-badge" alt="Protocols">
  <img src="https://img.shields.io/badge/Language-বাংলা%20%2B%20English-7C3AED?style=for-the-badge" alt="Language">
  <img src="https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge" alt="MIT License">
</p>

<p align="center"><b>Concept → Working Process → Diagram → Cisco Configuration → Verification → Troubleshooting</b><br>
সব routing protocol এক জায়গায়, সহজ বাংলা + professional English-এ।</p>

---

## 📚 Table of Contents

| # | Chapter | কী শিখবেন | Level |
|---|---------|-----------|-------|
| 00 | [Routing Fundamentals](docs/00-routing-basics.md) | Routing table, AD, Metric, LPM, DV vs LS vs PV | 🟢 Beginner |
| 01 | [Static & Default Routing](docs/01-static-routing.md) | Static, Default, Floating route | 🟢 Beginner |
| 02 | [RIP / RIPv2 / RIPng](docs/02-rip.md) | Hop count, Timers, Loop prevention | 🟢 Beginner |
| 03 | [OSPF](docs/03-ospf.md) | SPF, LSA, Area, DR/BDR | 🟡 Intermediate |
| 04 | [EIGRP](docs/04-eigrp.md) | DUAL, Successor, Feasible Successor | 🟡 Intermediate |
| 05 | [IS-IS](docs/05-is-is.md) | NET address, Level 1/2, DIS | 🔴 Advanced |
| 06 | [BGP](docs/06-bgp.md) | AS, Path Attributes, Best Path, Policy | 🔴 Advanced |
| 07 | [Redistribution](docs/07-redistribution.md) | এক protocol-এর route অন্যটিতে নেওয়া | 🔴 Advanced |
| 08 | [Comparison & Design Guide](docs/08-comparison.md) | কোথায় কোনটা ব্যবহার করবেন | 🟡 Intermediate |
| 09 | [Troubleshooting](docs/09-troubleshooting.md) | Flowchart, show commands, common issues | 🟡 Intermediate |
| 10 | [Interview Q&A](docs/10-interview-qa.md) | NOC / Network Engineer interview প্রস্তুতি | 🟡 Intermediate |
| 11 | [Cheat Sheet](docs/11-cheatsheet.md) | Quick revision | ⚡ Quick |
| 🧪 | [Lab Guide](docs/lab-guide.md) | EVE-NG / GNS3 / Packet Tracer lab | 🛠️ Hands-on |

---

## 🗺️ Big Picture

```mermaid
flowchart TD
    A["IP Routing"] --> B["Static Routing"]
    A --> C["Dynamic Routing"]
    C --> D["IGP<br/>একই AS-এর ভিতরে"]
    C --> E["EGP<br/>AS থেকে AS"]
    D --> F["Distance Vector"]
    D --> G["Link State"]
    F --> F1["RIP"]
    F --> F2["EIGRP<br/>Advanced DV"]
    G --> G1["OSPF"]
    G --> G2["IS-IS"]
    E --> H["Path Vector"]
    H --> H1["BGP-4"]
```

## ⚡ এক নজরে (At a Glance)

| Feature | RIPv2 | OSPF | EIGRP | IS-IS | BGP |
|---|---|---|---|---|---|
| Type | Distance Vector | Link State | Advanced DV | Link State | Path Vector |
| Category | IGP | IGP | IGP | IGP | EGP (iBGP সহ) |
| Algorithm | Bellman-Ford | Dijkstra SPF | DUAL | Dijkstra SPF | Best Path Selection |
| Metric | Hop count | Cost | Bandwidth + Delay | Cost (default 10) | Path Attributes |
| Cisco AD | 120 | 110 | 90 / 170 | 115 | 20 / 200 |
| Transport | UDP 520 | IP 89 | IP 88 | Layer 2 (IP নয়) | TCP 179 |
| Convergence | ধীর | দ্রুত | খুব দ্রুত | দ্রুত | তুলনামূলক ধীর |
| Scalability | ছোট (15 hop) | বড় | বড় | অনেক বড় | Internet scale |
| Standard | Open | Open | Cisco-origin (RFC 7868) | ISO 10589 | Open (RFC 4271) |

## 🎯 কোনটা কখন ব্যবহার করবেন?

```mermaid
flowchart TD
    S{"অন্য organization / ISP-এর<br/>সাথে route exchange?"}
    S -- "হ্যাঁ" --> BGP["BGP"]
    S -- "না" --> Q{"Network কত বড়?"}
    Q -- "১-২টা router, একটাই path" --> ST["Static / Default route"]
    Q -- "Enterprise / ISP" --> V{"Multi-vendor?"}
    V -- "হ্যাঁ" --> O{"বড় SP backbone?"}
    V -- "শুধু Cisco" --> EI["EIGRP অথবা OSPF"]
    O -- "হ্যাঁ" --> IS["IS-IS অথবা OSPF"]
    O -- "না" --> OS["OSPF"]
    Q -- "Lab / শেখা / legacy" --> R["RIPv2"]
```

## 🧭 Learning Roadmap

```mermaid
flowchart LR
    A["Fundamentals"] --> B["Static"] --> C["RIP"] --> D["OSPF"] --> E["EIGRP"] --> F["IS-IS"] --> G["BGP"] --> H["Redistribution"]
```

## 📁 Repository Structure

```text
routing-protocols-guide/
├── README.md
├── LICENSE
├── assets/              # banner ও topology diagram
├── docs/                # সব chapter
└── configs/             # copy-paste ready Cisco config
    ├── rip/     (R1, R2, R3)
    ├── ospf/    (R1, R2, R3)
    ├── eigrp/   (R1, R2, R3)
    ├── isis/    (R1, R2, R3)
    └── bgp/     (R1, R2, R3)
```

> ⚠️ **Note:** সব configuration শেখা ও lab-এর জন্য। Production network-এ apply করার আগে নিজের lab-এ test করুন, backup নিন এবং change window follow করুন।

## 👨‍💻 Author

**Amir Hosan** · GitHub: [@Netronixbd](https://github.com/Netronixbd)

⭐ Repo-টি কাজে লাগলে একটি star দিন।
