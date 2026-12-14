# Day 1 Review: Questions & Flashcards (30 min)

Answer each question **before** opening the answer. Record your score at the bottom.

---

## Practice questions

**1.** At which OSI layer does a switch make its forwarding decision, and which address does it use?
<details><summary>Answer</summary>Layer 2 (Data Link), using the <b>destination MAC address</b> in the frame.</details>

**2.** Put these PDUs in order from Layer 1 to Layer 4: packet, segment, bits, frame.
<details><summary>Answer</summary>Bits (L1) → Frame (L2) → Packet (L3) → Segment (L4).</details>

**3.** A packet travels from a PC through three routers to a web server (no NAT). Which of these change at each router hop: source IP, destination IP, source MAC, destination MAC?
<details><summary>Answer</summary>Only the <b>source and destination MAC addresses</b> change. Each router builds a new frame for the next link. The IP addresses stay the same end to end.</details>

**4.** Which TCP/IP layer corresponds to OSI Layers 5, 6 and 7?
<details><summary>Answer</summary>The <b>Application</b> layer.</details>

**5.** Which protocol does a host use to find the MAC address of another host on the same LAN when it already knows the IPv4 address? What destination MAC does the request use?
<details><summary>Answer</summary><b>ARP</b>. The ARP Request is sent to the broadcast MAC <code>FFFF.FFFF.FFFF</code>; the ARP Reply is unicast.</details>

**6.** Name two differences between TCP and UDP, and one application that uses each.
<details><summary>Answer</summary>TCP is connection-oriented (3-way handshake), reliable (acknowledgements, retransmissions, sequencing) and has more overhead; used by HTTPS, SSH. UDP is connectionless, best-effort, low overhead and low delay; used by DNS queries, DHCP, voice/video, syslog.</details>

**7.** In the Ethernet header, what value of the EtherType field tells the receiver the payload is IPv4? What about ARP?
<details><summary>Answer</summary>IPv4 = <code>0x0800</code>. ARP = <code>0x0806</code>. (IPv6 = <code>0x86DD</code>.)</details>

**8.** A user can `ping 8.8.8.8` successfully but cannot open `www.cisco.com` in a browser. `ping www.cisco.com` also fails with "could not find host". Which layer and which service is most likely the problem?
<details><summary>Answer</summary>Layer 7, <b>DNS</b>. IP connectivity (Layers 1-3) is proven by the successful ping to an IP address; name resolution is failing.</details>

**9.** An interface shows link down and the link light is off. Which troubleshooting method is most natural here, and which layer do you check first?
<details><summary>Answer</summary>Bottom-up, starting at <b>Layer 1</b>: cable, connectors, transceiver, port enabled, speed/duplex.</details>

**10.** What does the Ethernet FCS field do?
<details><summary>Answer</summary>It carries a CRC calculated by the sender. The receiver recalculates it; if they don't match, the frame is corrupted and is <b>discarded</b>. Ethernet does not retransmit; upper layers (e.g. TCP) recover.</details>

**11.** Which value in the IPv4 header tells the receiver that the payload is TCP? UDP? ICMP?
<details><summary>Answer</summary>The <b>Protocol</b> field: TCP = 6, UDP = 17, ICMP = 1.</details>

**12.** In today's lab, PC0 (`192.168.1.10/24`) and PC1 (`192.168.2.11/24`) are on the same switch but cannot ping each other. Why?
<details><summary>Answer</summary>They are in <b>different IP networks</b> (192.168.1.0/24 vs 192.168.2.0/24). PC0 decides the destination is remote and needs a default gateway (router), which doesn't exist. Being on the same switch doesn't put hosts in the same Layer 3 network.</details>

**13.** Your browser connects to a web server. The client uses source port 52133 and destination port 443. What are these ports called, and which application protocol is the server running?
<details><summary>Answer</summary>52133 is an <b>ephemeral</b> (dynamic) source port chosen by the client. 443 is the server's <b>well-known</b> port for <b>HTTPS</b>.</details>

**14.** What are the three steps of the TCP 3-way handshake?
<details><summary>Answer</summary>SYN (client → server), SYN-ACK (server → client), ACK (client → server).</details>

**15.** Scenario: A switch receives a frame whose destination MAC is not in its MAC address table. What does it do?
<details><summary>Answer</summary>It <b>floods</b> the frame out all ports except the one it arrived on (within the same VLAN). This is called "unknown unicast flooding". It also learns the source MAC on the incoming port.</details>

**Score:** ___ / 15

---

## Flashcards (add these to Anki)

| Front | Back |
|-------|------|
| OSI layers 1→7 | Physical, Data Link, Network, Transport, Session, Presentation, Application |
| Mnemonic 1→7 | Please Do Not Throw Sausage Pizza Away |
| PDU at L2 / L3 / L4 | Frame / Packet / Segment (TCP) or Datagram (UDP) |
| Address at L2 / L3 / L4 | MAC / IP / Port |
| Device at L1 / L2 / L3 | Hub / Switch / Router |
| TCP/IP 4-layer model | Application, Transport, Internet, Link (Network Access) |
| EtherType IPv4 / ARP / IPv6 | 0x0800 / 0x0806 / 0x86DD |
| IP protocol ICMP / TCP / UDP | 1 / 6 / 17 |
| Broadcast MAC | FFFF.FFFF.FFFF |
| MAC address length | 48 bits (first 24 = OUI, the vendor) |
| What changes at every router hop? | Layer 2 header (MAC addresses); IPs stay the same without NAT |
| Ping uses which protocol? | ICMP: Echo Request (type 8), Echo Reply (type 0) |
| HTTP / HTTPS / SSH / DNS ports | TCP 80 / TCP 443 / TCP 22 / UDP+TCP 53 |

---

## Reflection (2-3 lines)
- What clicked today?
- What's still fuzzy? (Write it in tomorrow's "unsure" list.)
