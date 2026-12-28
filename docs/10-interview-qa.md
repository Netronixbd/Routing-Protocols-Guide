# 10 · Interview Questions & Answers

[⬅️ Troubleshooting](09-troubleshooting.md) · [🏠 Home](../README.md) · [Next: Cheat Sheet ➡️](11-cheatsheet.md)

> প্রশ্নে click করলে উত্তর দেখা যাবে।

## General

<details>
<summary><b>Q1. AD ও Metric-এর পার্থক্য কী?</b></summary>

AD দিয়ে আলাদা routing source তুলনা হয়; Metric দিয়ে একই protocol-এর path তুলনা হয়।

</details>

<details>
<summary><b>Q2. Longest Prefix Match কী?</b></summary>

Destination-এর সাথে মেলা route-গুলোর মধ্যে সবচেয়ে specific prefix বেছে নেওয়া।

</details>

<details>
<summary><b>Q3. IGP ও EGP-এর পার্থক্য?</b></summary>

IGP একটি AS-এর ভিতরে, EGP (BGP) AS-এর মাঝে কাজ করে।

</details>

<details>
<summary><b>Q4. Floating static route কী?</b></summary>

বেশি AD দেওয়া backup static route; primary চলে গেলে table-এ আসে।

</details>

<details>
<summary><b>Q5. ECMP কী?</b></summary>

সমান cost-এর একাধিক path-এ traffic ভাগ করা।

</details>

## RIP

<details>
<summary><b>Q6. RIP-এর maximum hop কত?</b></summary>

15; 16 মানে unreachable।

</details>

<details>
<summary><b>Q7. RIPv1 ও RIPv2-এর পার্থক্য?</b></summary>

v2 classless, multicast 224.0.0.9 এবং authentication support করে।

</details>

<details>
<summary><b>Q8. Split horizon কী?</b></summary>

যে interface থেকে route শিখেছে, সেখানে সেটি আবার advertise না করা।

</details>

## OSPF

<details>
<summary><b>Q9. OSPF Full state কী বোঝায়?</b></summary>

দুই router-এর LSDB সম্পূর্ণ synchronized।

</details>

<details>
<summary><b>Q10. DR/BDR কেন লাগে?</b></summary>

Multi-access segment-এ adjacency ও flooding কমানোর জন্য।

</details>

<details>
<summary><b>Q11. 2-Way state-এ আটকে থাকা কি সমস্যা?</b></summary>

দুই DROTHER-এর মাঝে হলে স্বাভাবিক।

</details>

<details>
<summary><b>Q12. ExStart-এ আটকে থাকলে কী দেখবেন?</b></summary>

প্রথমে MTU, তারপর duplicate Router ID।

</details>

<details>
<summary><b>Q13. Area 0 কেন জরুরি?</b></summary>

Inter-area route backbone হয়ে যায়, যা loop এড়ায়।

</details>

<details>
<summary><b>Q14. Type 1 ও Type 3 LSA?</b></summary>

Type 1 router-এর নিজের link; Type 3 ABR-এর দেওয়া অন্য area-র summary।

</details>

<details>
<summary><b>Q15. E1 ও E2-এর পার্থক্য?</b></summary>

E1-এ internal cost যোগ হয়, E2-তে হয় না।

</details>

## EIGRP

<details>
<summary><b>Q16. Feasibility condition কী?</b></summary>

Neighbor-এর RD আমার FD থেকে কম হতে হবে।

</details>

<details>
<summary><b>Q17. Successor ও Feasible Successor?</b></summary>

Successor primary next-hop; FS আগে থেকে যাচাই করা loop-free backup।

</details>

<details>
<summary><b>Q18. EIGRP neighbor-এর জন্য কী মিলতে হবে?</b></summary>

AS number, K values, subnet ও authentication।

</details>

<details>
<summary><b>Q19. variance কী করে?</b></summary>

Feasible Successor path দিয়ে unequal-cost load balancing।

</details>

## IS-IS

<details>
<summary><b>Q20. IS-IS কোন layer-এ চলে?</b></summary>

সরাসরি Layer 2-তে; IP-এর উপর নয়।

</details>

<details>
<summary><b>Q21. NET address-এর অংশ কী কী?</b></summary>

Area ID, 6-byte System ID ও NSEL 00।

</details>

<details>
<summary><b>Q22. DIS ও DR-এর পার্থক্য?</b></summary>

DIS preemptive এবং এর কোনো backup নেই।

</details>

<details>
<summary><b>Q23. ISP কেন IS-IS পছন্দ করে?</b></summary>

Stable, scalable এবং TLV দিয়ে সহজে extend করা যায়।

</details>

## BGP

<details>
<summary><b>Q24. BGP কোন port ব্যবহার করে?</b></summary>

TCP 179।

</details>

<details>
<summary><b>Q25. BGP Active state মানে কী?</b></summary>

TCP session তৈরি করতে না পেরে চেষ্টা চলছে।

</details>

<details>
<summary><b>Q26. iBGP-তে full mesh কেন?</b></summary>

iBGP থেকে শেখা route আরেক iBGP peer-কে পাঠানো হয় না।

</details>

<details>
<summary><b>Q27. Route Reflector কী?</b></summary>

iBGP route অন্য iBGP peer-দের reflect করে full mesh-এর প্রয়োজন কমায়।

</details>

<details>
<summary><b>Q28. next-hop-self কেন দেয়?</b></summary>

eBGP next-hop iBGP peer-এর কাছে unreachable হতে পারে।

</details>

<details>
<summary><b>Q29. Local Preference বনাম MED?</b></summary>

Local Pref নিজের AS-এর outbound ঠিক করে; MED পাশের AS-কে inbound entry point সম্পর্কে ইঙ্গিত দেয়।

</details>

<details>
<summary><b>Q30. Weight বনাম Local Preference?</b></summary>

Weight শুধু ওই router-এ; Local Pref পুরো AS-এ।

</details>

<details>
<summary><b>Q31. AS-path prepend কেন?</b></summary>

Path লম্বা দেখিয়ে inbound traffic অন্য link-এ আনতে উৎসাহ দেওয়া।

</details>

<details>
<summary><b>Q32. Route leak ঠেকাবেন কীভাবে?</b></summary>

Prefix filter, max-prefix, AS-path filter ও RPKI।

</details>

