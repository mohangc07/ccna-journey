# Day 1 Lab: Build Your First LAN and Watch the OSI Layers in Action

**Tool:** Cisco Packet Tracer (plus optional Wireshark on your own PC)
**Time:** ~1.5 hours
**Goal:** Build a small LAN, prove connectivity, then use **Simulation mode** to *see* ARP, ICMP, TCP and HTTP move through the layers you studied in [notes.md](notes.md).

---

## Topology

```
            [Server0]  192.168.1.100/24
                |  Fa0/4
                |
 [PC0] ---- Fa0/1 [ SW1 (2960) ] Fa0/3 ---- [PC2]
 .10            Fa0/2                       .12
                |
              [PC1] .11
```

### Addressing table

| Device | Interface | IPv4 address | Subnet mask | Default gateway |
|--------|-----------|--------------|-------------|-----------------|
| PC0 | Fa0 | 192.168.1.10 | 255.255.255.0 | (blank for today) |
| PC1 | Fa0 | 192.168.1.11 | 255.255.255.0 | (blank) |
| PC2 | Fa0 | 192.168.1.12 | 255.255.255.0 | (blank) |
| Server0 | Fa0 | 192.168.1.100 | 255.255.255.0 | (blank) |
| SW1 | — | no IP needed today (Layer 2 device) | | |

> No router today, so no gateway is needed: every device is on the same network `192.168.1.0/24`.

---

## Part 1: Build the topology (15 min)

1. Open Packet Tracer → **File → New**.
2. Bottom-left device panel → **Network Devices → Switches** → drag a **2960** onto the canvas.
3. **End Devices** → drag **3 × PC** and **1 × Server**.
4. **Connections** (lightning bolt icon) → choose **Copper Straight-Through** (solid black line).
   - PC0 FastEthernet0 → SW1 Fa0/1
   - PC1 FastEthernet0 → SW1 Fa0/2
   - PC2 FastEthernet0 → SW1 Fa0/3
   - Server0 FastEthernet0 → SW1 Fa0/4
5. Watch the link lights. They start **amber** and turn **green** after ~30 seconds.
   > ❓ **Why the wait?** The switch runs Spanning Tree Protocol (STP) and checks each new port for loops before forwarding (listening + learning states). You'll master this in Week 6. In real life, `spanning-tree portfast` on host ports removes this delay.
6. Rename devices: click a device → **Config** tab → **Display Name** (PC0, PC1, PC2, Server0, SW1).

**Layer 1 checkpoint:** all link lights green? ✅ Layer 1 is working.

---

## Part 2: Configure IP addresses (10 min)

For each PC and the server:
1. Click the device → **Desktop** tab → **IP Configuration**.
2. Select **Static**, enter the IP and subnet mask from the table.

Then on **PC0** → **Desktop → Command Prompt**:
```
C:\> ipconfig /all
```
📝 Write down PC0's **Physical Address (MAC)** and IPv4 address in your results table below. Do the same on PC1.

---

## Part 3: Name the switch and explore the CLI (10 min)

Click **SW1** → **CLI** tab. Press Enter if prompted, and answer `no` to the initial configuration dialog.

```
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW1
SW1(config)# end
SW1# show running-config
SW1# show interfaces status
SW1# show mac address-table
SW1# copy running-config startup-config
```

**Questions to answer in your results:**
- `show interfaces status`: which ports are `connected`? What speed and duplex?
- `show mac address-table`: is it empty, or has the switch already learned some MACs? (Packet Tracer hosts can be quiet until they send traffic.)

---

## Part 4: First ping, and watch the switch learn (10 min)

1. On SW1, flush the table so you start clean:
   ```
   SW1# clear mac address-table dynamic
   SW1# show mac address-table
   ```
2. On PC0's Command Prompt:
   ```
   C:\> arp -a
   C:\> ping 192.168.1.11
   C:\> arp -a
   ```
   - Before the ping, `arp -a` should show no entries.
   - After: PC0 has learned PC1's MAC. **That's ARP at work.**
   - The very first ping reply can occasionally time out while ARP resolves. That's normal.
3. Back on SW1:
   ```
   SW1# show mac address-table
   ```
   You should see PC0's MAC on **Fa0/1** and PC1's MAC on **Fa0/2**, type `DYNAMIC`.
   Compare those MACs with what `ipconfig /all` showed. They match. 🎉

**Layer 2 + 3 checkpoint:** ping successful? ✅ Physical, Data Link and Network layers all work.

---

## Part 5: Simulation mode, seeing the layers (30 min) ⭐ the most important part

1. Bottom-right corner → click **Simulation** (the stopwatch icon next to Realtime).
2. In the Simulation panel → **Edit Filters** → untick everything, then tick only **ARP** and **ICMP**.
3. Clear the ARP cache so ARP happens again. On PC0's Command Prompt: `arp -d`
4. Ping from PC0 to **PC2**: `ping 192.168.1.12`
5. Press **Capture / Forward** (▶|) one step at a time and watch the envelopes move.

### What to observe

**a) The ARP Request (broadcast)**
- Click the envelope at PC0 → **OSI Model** tab. Note the layers used on the way out (Layer 2 and Layer 1, with ARP).
- Click **Outbound PDU Details**: destination MAC is `FFFF.FFFF.FFFF` (broadcast). EtherType is `0x0806` (ARP).
- Step forward: the switch **floods** the request out **every port except the one it came in on**. PC1 and Server0 receive it too, and drop it because the IP isn't theirs.

**b) The ARP Reply (unicast)**
- PC2 replies **only** to PC0. The switch now knows where PC0 lives and forwards the reply out Fa0/1 only.

**c) The ICMP Echo Request and Reply**
- Click an ICMP envelope → **OSI Model** tab: Layer 3 shows source and destination IP; Layer 2 shows source and destination MAC.
- **Outbound PDU Details**: find the Ethernet header (MACs, EtherType `0x0800` = IPv4), the IP header (Protocol = `0x01` = ICMP, TTL), and the ICMP part (type 8 = Echo Request, type 0 = Echo Reply).

📸 Take screenshots of: the ARP broadcast being flooded, and one ICMP PDU's OSI Model tab. Save them in `screenshots/`.

---

## Part 6: TCP and HTTP, Layers 4 and 7 (15 min)

1. Click **Server0** → **Services** tab → **HTTP**: make sure HTTP is **On** (it is by default).
2. Still in Simulation mode → **Edit Filters** → tick **TCP** and **HTTP** (untick ARP/ICMP to reduce noise).
3. On **PC1** → **Desktop → Web Browser** → URL `http://192.168.1.100` → **Go**.
4. Step through with **Capture / Forward** and observe:
   - **The TCP 3-way handshake:** SYN (PC1 → Server), SYN+ACK (Server → PC1), ACK (PC1 → Server). Check the TCP flags in the PDU details.
   - **Ports:** source port on PC1 is a random high number (ephemeral); destination port is **80** (HTTP).
   - **The HTTP request and response:** the web page arrives in PC1's browser.
5. Switch back to **Realtime** mode when done.

📝 In your results, write the **source port** and **destination port** you saw, and the 3 handshake flags in order.

---

## Part 7: Break it on purpose 🔧 (10 min)

Real engineers learn the most from failures. Try each fault, note the symptom, then fix it.

| # | Break it | Predict first, then test | Fix |
|---|----------|--------------------------|-----|
| 1 | Delete the cable between PC2 and SW1 | What does `ping 192.168.1.12` from PC0 do? Which layer failed? | Reconnect the cable |
| 2 | Change PC1's IP to `192.168.2.11` (keep mask /24) | Can PC0 ping it? Why not, even though they're on the same switch? | Change it back to `192.168.1.11` |
| 3 | Change PC1's mask to `255.255.255.240` (keep IP .11) | From PC1, ping PC0 (`.10`) and then Server0 (`.100`). Which works? Why only one? | Restore `255.255.255.0` |
| 4 | Turn **HTTP Off** on Server0 | Does `ping 192.168.1.100` still work? Does the web page load? Which layer failed? | Turn HTTP On |

> 💡 **Hints (look only after you predict):**
> 1. Layer 1: no link, request timed out.
> 2. Layer 3: PC0 thinks `192.168.2.11` is on a *different* network and has no gateway to send it to, so it gives up. Same switch doesn't mean same network.
> 3. Layer 3: with a /28 mask, PC1 thinks its network is `192.168.1.0 – .15`. PC0 (`.10`) is inside that range, so it works. Server0 (`.100`) is outside it, so PC1 wants a gateway, has none, and fails. A wrong mask gives **partial** connectivity, one of the most confusing real-world faults. Each host decides "local or remote" using **its own** mask.
> 4. Layer 7: the network is fine (ping works), the *service* is down. Classic "the network is fine, it's the app" ticket.

---

## Part 8: Save your work (5 min)

1. **File → Save As** → `labs/day01-first-lan.pkt` (inside this folder of your repo).
2. On SW1: `show running-config` → copy the output into `configs/SW1-running-config.txt`.
3. Put your screenshots in `screenshots/`.
4. Fill in the results below and commit.

---

## ⭐ Bonus (optional): Wireshark on your real computer (15 min)

1. Install Wireshark (see [tools-setup.md](../../resources/tools-setup.md)) and start a capture on your Wi-Fi/Ethernet adapter.
2. In a terminal: `ping 8.8.8.8`, then browse to any website.
3. Filters to try: `icmp`, `arp`, `dns`, `tcp.flags.syn == 1`.
4. Click any packet. The middle pane lists **Frame → Ethernet II → Internet Protocol → TCP/UDP → Application**. That list **is** the encapsulation stack from today's notes, on real traffic.

---

## My results (fill this in)

| Item | Value |
|------|-------|
| PC0 MAC | |
| PC1 MAC | |
| SW1 port where PC0's MAC was learned | |
| ARP request destination MAC | |
| ARP EtherType | |
| ICMP IP protocol number | |
| TCP source port (PC1 → Server) | |
| TCP destination port | |
| Handshake flags in order | |

### What broke and how I fixed it 🔧

| Symptom | What I checked | Root cause | Fix |
|---------|----------------|------------|-----|
| | | | |

### Fault-injection results (Part 7)
1.
2.
3.
4.
