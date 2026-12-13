# CCNA Journey 🛠️🌐

My hands-on path to the **Cisco CCNA (200-301)** certification. Every day is documented here: concept notes, Packet Tracer labs, device configs, screenshots, and honest notes on what broke and how I fixed it.

> **Study rhythm:** 3 hours a day
> - **1 h Concepts:** read, watch, and take notes in my own words
> - **1.5 h Lab:** Cisco Packet Tracer first, then Wireshark, GNS3/EVE-NG and the real CLI
> - **30 min Review:** flashcards, practice questions, and writing up the day's entry

---

## Which exam version am I studying for?

Cisco has published **CCNA 200-301 v2.0**, which replaces v1.1 on **3 February 2027**. The exam code, length (120 min), and price stay the same. Because a 12-week plan started in December 2026 finishes after that date, **this repo follows the v2.0 blueprint**.

| # | v2.0 Domain | Weight |
|---|-------------|--------|
| 1 | Network Infrastructure and Connectivity | 25% |
| 2 | Switching and Network Access | 25% |
| 3 | IP Routing | 20% |
| 4 | Network Services and Security | 20% |
| 5 | AI, and Network Operations and Management | 10% |

v2.0 shifts most objectives from *"describe"* to *"troubleshoot"* and *"configure"*. That means reading `show` output and fixing broken labs matters more than memorising definitions. This plan is lab-heavy for that reason.

Official blueprint: [200-301 CCNA v2.0 Exam Topics (Cisco PDF)](https://learningcontent.cisco.com/documents/marketing/exam-topics/200-301_CCNA_v2.0_Exam_Topics_PDF.pdf)

> 🔎 Always re-check the official Cisco exam page before booking. If you book before 3 Feb 2027 you sit v1.1, which still includes topics such as NTP, QoS, REST/JSON and SDN.

---

## Repository layout

```
ccna-journey/
├── README.md                          ← you are here: roadmap + progress tracker
├── templates/
│   └── daily-entry.md                 ← copy this for every new day
├── resources/
│   ├── tools-setup.md                 ← Packet Tracer, Wireshark, GNS3, EVE-NG
│   └── ios-cli-cheatsheet.md          ← commands I learn, collected in one place
├── 01-network-infrastructure/         ← Domain 1 (Weeks 1-3)
│   └── day-01-how-networks-work/
│       ├── notes.md                   ← concepts in my own words
│       ├── lab.md                     ← step-by-step lab guide + results
│       ├── review.md                  ← practice questions + flashcards
│       ├── labs/                      ← .pkt / GNS3 project files
│       ├── configs/                   ← show run output, saved configs
│       └── screenshots/
├── 02-switching-network-access/       ← Domain 2 (Weeks 4-6)
├── 03-ip-routing/                     ← Domain 3 (Weeks 7-8)
├── 04-network-services-security/      ← Domain 4 (Weeks 9-10)
├── 05-ai-operations-management/       ← Domain 5 (Week 11)
└── 06-final-review/                   ← Week 12: mock exams + capstone lab
```

---

## 12-week roadmap

| Week | Domain | Focus | Key labs |
|------|--------|-------|----------|
| 1 | 1 | How networks work, OSI & TCP/IP, Ethernet, cabling (copper/fibre), interface errors, TCP/UDP basics, ARP | First LAN, simulation mode, Wireshark capture, cable faults |
| 2 | 1 | IPv4 addressing, **subnetting (drill daily from here on)**, VLSM | Subnet a company, fix bad addressing |
| 3 | 1 | IPv6 addressing & prefixes, virtualization (VMs, containers), wireless principles, DHCPv4 client/server/relay, client troubleshooting | Dual-stack LAN, DHCP server + relay |
| 4 | 2 | Switch CLI, MAC learning, VLANs, access ports, trunks (802.1Q), native VLAN | Multi-VLAN office |
| 5 | 2 | Inter-VLAN routing (router-on-a-stick, SVIs), CDP & LLDP, EtherChannel (LACP), PoE | Validate a topology with CDP/LLDP, build port-channels |
| 6 | 2 | Rapid PVST+ (root, port roles/states, PortFast, BPDU guard, root guard), L2/L3 troubleshooting with ping, traceroute, packet capture | Break and fix STP, troubleshooting tickets |
| 7 | 3 | Routing table logic, longest prefix match, administrative distance, IPv4/IPv6 static & default routes, floating statics | Multi-site static routing |
| 8 | 3 | Single-area OSPFv2 & OSPFv3, HSRP & VRRP operational status | OSPF network, first-hop redundancy |
| 9 | 4 | Local users, AAA (TACACS+/RADIUS), SFTP/SCP, NAT/PAT, DNS records (A, AAAA, CNAME, MX, NS, PTR) | NAT/PAT to the internet, DNS faults |
| 10 | 4 | IPv4 ACLs (standard/extended), IPsec VPN concepts, L2 security (port security, DHCP snooping, DAI, storm control, RA guard) | Secure the campus |
| 11 | 5 | Agentic AI & prompting for network ops, management approaches, SNMP, syslog, Ansible | Syslog + SNMP lab, first Ansible playbook |
| 12 | All | Full review, timed practice exams, capstone lab, weak-spot repair | Build an entire branch network from scratch |

**Every day:** 10 minutes of subnetting practice from Week 2 onward. Speed at subnetting is the single biggest exam time-saver.

---

## Progress tracker

### Weekly

- [ ] Week 1: Networking foundations, OSI/TCP-IP, Ethernet & cabling
- [ ] Week 2: IPv4 & subnetting
- [ ] Week 3: IPv6, virtualization, wireless, DHCP
- [ ] Week 4: VLANs & trunking
- [ ] Week 5: Inter-VLAN routing, CDP/LLDP, EtherChannel
- [ ] Week 6: Rapid PVST+ & L2/L3 troubleshooting
- [ ] Week 7: Static routing
- [ ] Week 8: OSPFv2/v3, HSRP/VRRP
- [ ] Week 9: AAA, SFTP/SCP, NAT, DNS
- [ ] Week 10: ACLs, VPNs, L2 security
- [ ] Week 11: AI, SNMP, syslog, Ansible
- [ ] Week 12: Final review & mock exams
- [ ] 🎯 Exam booked
- [ ] 🏆 CCNA passed

### Daily log

| Day | Date | Topic | Notes | Lab | Hours | Confidence (1-5) |
|-----|------|-------|-------|-----|-------|------------------|
| 1 | | How networks work, OSI & TCP/IP | [notes](01-network-infrastructure/day-01-how-networks-work/notes.md) | [lab](01-network-infrastructure/day-01-how-networks-work/lab.md) | | |

*(Add one row per day. Confidence = how well I could teach this topic to someone else.)*

---

## How I document each day

1. Copy [`templates/daily-entry.md`](templates/daily-entry.md) into a new `day-XX-topic/` folder inside the current domain.
2. Write notes **in my own words**. If I can't explain it simply, I don't understand it yet.
3. Save the `.pkt` file in `labs/`, `show running-config` output in `configs/`, and screenshots in `screenshots/`.
4. Fill in **"What broke and how I fixed it"**. This is the most valuable part for interviews.
5. Update the daily log above and commit: `git commit -m "Day 1: OSI and TCP/IP models + first PT lab"`.

## Tools

See [resources/tools-setup.md](resources/tools-setup.md) for install steps: Cisco Packet Tracer, Wireshark, GNS3, EVE-NG.
