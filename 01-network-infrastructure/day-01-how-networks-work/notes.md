# Day 1: How Networks Work, and the OSI & TCP/IP Models

**Date:** ____  **Week:** 1  **Domain:** 1.0 Network Infrastructure and Connectivity
**Why this matters:** every later topic (VLANs, OSPF, ACLs, NAT) lives at a specific layer. Engineers who think in layers troubleshoot in minutes; engineers who don't, guess for hours.
**Time plan:** Concepts 1 h (this file) · Lab 1.5 h ([lab.md](lab.md)) · Review 30 min ([review.md](review.md))

---

## 1. What is a network, really?

A network is **two or more devices connected so they can exchange data**. That's it. Everything else in CCNA is about doing that *reliably, at scale, securely, and fast*.

Two kinds of things live on a network:

| Type | Examples | Job |
|------|----------|-----|
| **End devices (hosts)** | PCs, laptops, phones, servers, printers, IP cameras | Create and consume data. They are the source or destination. |
| **Intermediary (network) devices** | Switches, routers, firewalls, wireless access points | Move data between hosts. They are rarely the final destination. |

And they connect over **media**: copper (UTP Ethernet cables), fibre optic (light), or wireless (radio).

### The core devices you must know cold

| Device | Works mainly at | What it does | Real-world analogy |
|--------|-----------------|--------------|--------------------|
| **Switch** | Layer 2 | Connects devices **inside the same LAN**. Forwards frames using **MAC addresses**. Learns which MAC lives on which port. | The mail room inside one office building |
| **Router** | Layer 3 | Connects **different networks** together. Forwards packets using **IP addresses** and a routing table. Your home "Wi-Fi router" is a router + switch + access point + firewall in one box. | The postal service moving letters between cities |
| **Access point (AP)** | Layer 2 | Bridges wireless clients onto the wired LAN | A door from the street into the mail room |
| **Firewall** | Layers 3-7 | Permits or denies traffic based on security policy | Security guard checking every parcel |
| **Server** | Layer 7 (it's a host) | Provides services: web, DNS, DHCP, files | The company that answers your letter |

> 🧓 **Mentor's note:** Early in my career a "network down" ticket turned out to be someone's unplugged switch uplink under a desk. Device roles and *where* things connect are the first thing you check, before any fancy protocol.

### LAN vs WAN
- **LAN (Local Area Network):** one building or campus, owned and run by you. Fast, cheap bandwidth. Built mostly with switches.
- **WAN (Wide Area Network):** connects LANs across distance, usually over a service provider (internet, MPLS, leased lines). Built with routers.
- **The internet** is a WAN of WANs: thousands of independently run networks that agree to use the same protocols.

---

## 2. Why do we need layered models?

Sending a web page from a server in another country to your laptop involves hundreds of problems: voltages on a wire, finding the right computer, picking a path through dozens of routers, re-sending lost data, encryption, and showing HTML. No single protocol could solve all of that.

So engineers **split the job into layers**. Each layer:
- solves **one** kind of problem,
- **serves the layer above** it and **uses the layer below** it,
- can be changed without breaking the others (you can swap Wi-Fi for Ethernet and your browser never notices).

Two models describe these layers:
- **OSI model (7 layers):** a *reference* model. Nobody runs "OSI protocols" today, but everyone in the industry **speaks** in OSI layer numbers: "it's a Layer 1 problem", "a Layer 3 switch", "a Layer 7 firewall".
- **TCP/IP model:** the model the internet *actually runs on*.

You need both for the exam and for the job.

---

## 3. The OSI model, layer by layer

Mnemonic, bottom to top (1→7): **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way
Top to bottom (7→1): **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing

| # | Layer | Main job | PDU (data name) | Address used | Protocols / examples | Devices |
|---|-------|----------|-----------------|--------------|----------------------|---------|
| 7 | **Application** | Interface between network and the app that needs it | Data | (names, URLs) | HTTP/HTTPS, DNS, DHCP, SSH, SMTP, SNMP, FTP | Hosts, L7 firewalls |
| 6 | **Presentation** | Format, encrypt, compress the data | Data | | TLS encryption, JPEG, ASCII/UTF-8 | |
| 5 | **Session** | Open, manage and close conversations | Data | | Session setup and teardown (part of apps today) | |
| 4 | **Transport** | End-to-end delivery between **applications**; reliability, ordering, flow control, segmentation | **Segment** (TCP) / **Datagram** (UDP) | **Port numbers** | TCP, UDP | Hosts, firewalls |
| 3 | **Network** | Logical addressing and **routing between networks** (best path) | **Packet** | **IP address** | IPv4, IPv6, ICMP, OSPF | **Routers**, L3 switches |
| 2 | **Data Link** | Delivery **on the local link** (hop to hop), framing, error detection | **Frame** | **MAC address** | Ethernet (802.3), Wi-Fi (802.11), ARP*, PPP | **Switches**, APs, NICs |
| 1 | **Physical** | Turn bits into signals: voltage, light, radio | **Bits** | | Cables, connectors (RJ45, LC), pins, signals, 1000BASE-T | Cables, hubs, repeaters, transceivers |

\* ARP sits between Layers 2 and 3. It uses Layer 2 frames to find a Layer 2 address for a Layer 3 address. Exams usually call it Layer 2; some books say 2.5.

### What each layer *really* means in practice

**Layer 1, Physical: "Is there a signal?"**
Cables, connectors, transceivers, link lights, speed/duplex. Most real outages start here: a bad cable, a loose SFP, a damaged fibre, interference on Wi-Fi.
Symptoms: link light off, interface `down/down`, CRC errors.

**Layer 2, Data Link: "Can I reach the device next to me?"**
Ethernet wraps the packet in a **frame** with a destination MAC, a source MAC, and a trailer called the **FCS** (Frame Check Sequence, a CRC) to detect corruption. Switches read the destination MAC and send the frame out the right port. **MAC addresses** are 48 bits, written in hex like `00:1A:2B:3C:4D:5E` (Cisco writes `001a.2b3c.4d5e`). The first 24 bits identify the manufacturer (OUI). Burned into the NIC, only meaningful on the local segment.

**Layer 3, Network: "How do I get to a different network?"**
**IP addresses** are logical: assigned by you or by DHCP, and they encode *which network* a host is in (like a postcode + street). Routers look at the destination IP, check their **routing table**, and forward the packet one hop closer. ICMP (used by `ping` and `traceroute`) lives here.

**Layer 4, Transport: "Which application gets this, and did it all arrive?"**
**Port numbers** identify the application: web server on TCP 443 (HTTPS) or 80 (HTTP), DNS on UDP/TCP 53, SSH on TCP 22. Your PC picks a random high **source port** (ephemeral port) so replies come back to the right browser tab.
- **TCP:** connection-oriented. 3-way handshake (SYN → SYN-ACK → ACK), sequence numbers, acknowledgements, retransmission, flow control. Reliable but more overhead. Used for web, email, file transfer, SSH.
- **UDP:** connectionless, "fire and forget". No handshake, no retransmission. Low overhead and low delay. Used for DNS queries, DHCP, voice/video, SNMP, syslog.

**Layers 5-7, Session / Presentation / Application: "What does the user actually want?"**
In the real world these three are usually handled together inside the application (your browser does HTTP + TLS encryption + session handling). For CCNA, know the names and examples; you won't configure them separately.

---

## 4. The TCP/IP model

| TCP/IP layer (Cisco's 5-layer version) | Maps to OSI | Examples |
|------------------------------|-------------|----------|
| Application | 7, 6, 5 | HTTP, DNS, DHCP, SSH, SNMP |
| Transport | 4 | TCP, UDP |
| Network (Internet) | 3 | IPv4, IPv6, ICMP |
| Data Link | 2 | Ethernet, 802.11 Wi-Fi |
| Physical | 1 | UTP, fibre, radio |

The original RFC 1122 model has **4 layers** and combines Data Link + Physical into one **Link / Network Access** layer. Cisco materials usually show the 5-layer version above. Know both: if a question says "TCP/IP model, 4 layers", the bottom one is *Link/Network Access*.

**OSI vs TCP/IP in one sentence:** OSI is the *language* we troubleshoot in; TCP/IP is the *protocol suite* that actually runs.

---

## 5. Encapsulation: the most important idea today

When you send data, each layer **adds its own header** (and Ethernet also adds a trailer) in front of what it got from the layer above. This is **encapsulation**. The receiver strips them off in reverse order: **de-encapsulation**.

### Example: you open `https://example.com` on your laptop

```
Layer 7  Application   [ HTTP GET request (encrypted by TLS) ]                       = DATA
Layer 4  Transport     [ TCP hdr | DATA ]                                             = SEGMENT
                         src port 51544 (random), dst port 443 (HTTPS)
Layer 3  Network       [ IP hdr | TCP hdr | DATA ]                                    = PACKET
                         src IP 192.168.1.10 (you), dst IP 203.0.113.10 (server, example)
Layer 2  Data Link     [ Eth hdr | IP hdr | TCP hdr | DATA | FCS ]                    = FRAME
                         src MAC = your laptop, dst MAC = your DEFAULT GATEWAY (router)
Layer 1  Physical      1011000101110100... as voltage / light / radio                 = BITS
```

Key facts to lock in:

1. **Each header has a "next protocol" field** so the receiver knows what's inside:
   - Ethernet **EtherType**: `0x0800` = IPv4, `0x86DD` = IPv6, `0x0806` = ARP
   - IP **Protocol** field: `1` = ICMP, `6` = TCP, `17` = UDP
   - TCP/UDP **destination port**: which application (443, 53, 22, ...)
2. **Same-layer interaction:** the TCP header your laptop writes is read by the **server's** TCP layer. Each layer "talks" to its peer layer on the other device.
3. **Adjacent-layer interaction:** on the same device, each layer hands its result to the layer below (sending) or above (receiving).

### The golden rule of forwarding: MACs change, IPs don't

As a packet crosses routers:
- The **IP addresses stay the same end to end** (source = you, destination = server). The exception is NAT, which you'll study in Week 9.
- The **MAC addresses are rewritten at every router hop**. A router removes the old frame, looks at the IP packet, picks the next hop, and builds a **brand new frame** for the next link.

```
 Laptop ----- Switch ----- Router A ======(WAN)====== Router B ----- Server
 Frame 1: src MAC=Laptop  dst MAC=RouterA      IP: Laptop → Server
                          Frame 2: src MAC=RouterA  dst MAC/addr=RouterB   IP: Laptop → Server
                                           Frame 3: src MAC=RouterB  dst MAC=Server   IP: Laptop → Server
```

A switch does **not** rewrite MACs; it only forwards the frame. This one rule answers a surprising number of exam questions.

---

## 6. Putting it together: what happens when PC-A pings PC-B on the same LAN

This is exactly what you will watch in today's lab.

Setup: PC-A `192.168.1.10/24` and PC-B `192.168.1.11/24`, both plugged into one switch.

1. You type `ping 192.168.1.11` on PC-A.
2. PC-A compares the destination with its own IP and mask: same network (`192.168.1.0/24`), so it can deliver **directly**, with no router needed.
3. To build a frame it needs PC-B's **MAC**. It checks its **ARP cache**. It's empty.
4. PC-A sends an **ARP Request**: *"Who has 192.168.1.11? Tell 192.168.1.10."* Destination MAC is broadcast `FFFF.FFFF.FFFF`.
5. The **switch** receives it on port Fa0/1 and **learns** "PC-A's MAC is on Fa0/1" in its MAC address table. Because it's a broadcast, it **floods** the frame out every other port.
6. PC-B recognises its IP and sends an **ARP Reply** *unicast* straight back to PC-A: *"192.168.1.11 is at <PC-B MAC>."* The switch learns PC-B's MAC on Fa0/2 and forwards the reply **only** to Fa0/1, because it already knows where PC-A is.
7. PC-A stores the answer in its ARP cache and sends the **ICMP Echo Request** (IP protocol 1) inside a frame addressed to PC-B's MAC.
8. PC-B replies with an **ICMP Echo Reply**. Ping succeeds.

If PC-B were on a **different** network, step 2 would decide "not local", and PC-A would ARP for its **default gateway's** MAC instead and send the frame to the router. That's tomorrow's thinking.

---

## 7. Using the layers to troubleshoot

Two methods every engineer uses:

- **Bottom-up (start at Layer 1):** cable plugged in? link light? interface up/up? → right VLAN? MAC learned? → right IP/mask/gateway? ping the gateway? → port open / service running? → application OK?
  Best when you have no idea what's wrong. Most real faults are Layer 1-3.
- **Divide and conquer (start in the middle, usually Layer 3):** `ping` the destination. If it works, Layers 1-3 are fine: look up (firewall, port, application). If it fails, look down.

| Symptom | Likely layer |
|---------|--------------|
| No link light, interface `down/down`, rising CRC errors | 1 |
| Link up but can't reach a host on the same LAN; MAC not in table; wrong VLAN | 2 |
| Can reach local hosts but not other networks; wrong gateway/mask; missing route | 3 |
| `ping` works but website doesn't load; a port is blocked | 4 / 7 |
| `ping 8.8.8.8` works but `ping google.com` fails | 7 (DNS) |

---

## 8. Key terms

| Term | Meaning |
|------|---------|
| Host | Any end device that sends or receives data |
| PDU | Protocol Data Unit: the name of data at a given layer (bits, frame, packet, segment, data) |
| Encapsulation | Adding a layer's header (and trailer) around the data from the layer above |
| MAC address | 48-bit Layer 2 hardware address, local to one link |
| IP address | Layer 3 logical address that identifies host + network; end to end |
| Port number | Layer 4 identifier for an application (0-65535) |
| Ephemeral port | Temporary high-numbered source port picked by the client |
| ARP | Finds the MAC address for a known IPv4 address on the local network |
| Broadcast | Frame sent to everyone on the LAN (`FFFF.FFFF.FFFF`) |
| Unicast | Frame or packet sent to exactly one destination |
| FCS | Frame Check Sequence: Ethernet trailer used to detect corrupted frames |
| Default gateway | The router a host uses to reach any network that isn't local |

---

## 9. Exam tips 🎯

- Know the **PDU names** per layer: bits → frames → packets → segments (TCP) / datagrams (UDP) → data.
- Know **which device works at which layer**: hub = L1, switch = L2, router = L3.
- Know the **address per layer**: MAC = L2, IP = L3, port = L4.
- "Which address changes hop by hop?" → **MAC**. "Which stays the same end to end?" → **IP** (without NAT).
- TCP = reliable, connection-oriented, 3-way handshake. UDP = connectionless, best-effort, low overhead.
- The v2.0 exam is **troubleshooting-heavy**: expect to read output and decide *which layer* is broken.

## 10. My own summary (write this yourself after the lab)
> _In my own words, a network works by..._
