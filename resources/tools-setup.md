# Lab Tools Setup

Start with Packet Tracer. Add the others as the course needs them; don't spend Day 1 fighting installs.

## 1. Cisco Packet Tracer (required, from Day 1)
Free network simulator from Cisco. Perfect for CCNA: switches, routers, PCs, servers and a **Simulation mode** that shows every packet layer by layer.

1. Create a free account at **Cisco Networking Academy** (netacad.com / Skills for All).
2. Enrol in the free course **"Getting Started with Cisco Packet Tracer"**. The download link is inside the course resources.
3. Install the latest version for your OS (Windows, macOS, Ubuntu).
4. On first launch, log in with the same Networking Academy account.

**Know its limits:** Packet Tracer simulates IOS; it doesn't run real IOS. Some commands and newer features (for example parts of IOS XE, Ansible, some security features) are missing. That's when we switch to GNS3/EVE-NG or Cisco's free sandboxes.

## 2. Wireshark (from Week 1)
Free packet analyser. Lets you see real packets on your own computer.

1. Download from **wireshark.org** and install (on Windows, accept the **Npcap** install).
2. Start a capture on your active Wi-Fi/Ethernet adapter.
3. Useful first filters: `arp`, `icmp`, `dns`, `tcp.port == 443`, `ip.addr == 8.8.8.8`

## 3. GNS3 or EVE-NG (from Week 5 or so)
Run real network OS images (Cisco IOSv, IOSvL2, CSR1000v/Cat8000v, plus Linux hosts) for features Packet Tracer can't do.

- **GNS3:** free, from gns3.com. Install the GUI plus the **GNS3 VM** (VMware Workstation Player or VirtualBox).
- **EVE-NG Community:** free, browser-based, runs as a VM.
- Real Cisco images need a licence. Legit options: **Cisco Modeling Labs (CML) Free** tier, or the free **Cisco DevNet Sandbox** labs.
- Needs a PC with at least 16 GB RAM and virtualization (VT-x/AMD-V) enabled in BIOS.

## 4. Other useful tools
| Tool | Why |
|------|-----|
| PuTTY / Windows Terminal / SecureCRT | SSH and console sessions to real or virtual devices |
| A subnetting practice site or app | 10 minutes a day from Week 2 |
| Anki | Flashcards with spaced repetition |
| VS Code + Git | Edit notes and commit to this repo |
| Python + Ansible (WSL on Windows) | Domain 5 automation labs |
