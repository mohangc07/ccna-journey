# Cisco IOS CLI Cheat Sheet

I add to this every time a lab teaches me a new command.

## CLI modes
| Prompt | Mode | How to get there |
|--------|------|------------------|
| `Switch>` | User EXEC (look, don't touch) | Default on login |
| `Switch#` | Privileged EXEC (all show/debug) | `enable` |
| `Switch(config)#` | Global configuration | `configure terminal` |
| `Switch(config-if)#` | Interface configuration | `interface fa0/1` |
| back one level / all the way out | | `exit` / `end` (or Ctrl+Z) |

## Survival keys
- `?` : context help (`show ?`, `sh ip ?`)
- `Tab` : complete a command
- Commands can be abbreviated: `conf t`, `sh run`, `int fa0/1`
- `do <command>` : run an EXEC command from config mode (`do show ip int brief`)
- Ctrl+Shift+6 : break a stuck ping/traceroute

## Day 1 commands
| Command | What it shows / does |
|---------|----------------------|
| `enable` | Enter privileged EXEC mode |
| `configure terminal` | Enter global config mode |
| `hostname SW1` | Name the device |
| `show running-config` | Config currently in RAM |
| `show startup-config` | Config saved in NVRAM (used at boot) |
| `copy running-config startup-config` | Save your work (also `write memory`) |
| `show mac address-table` | Which MAC addresses the switch learned, on which port |
| `clear mac address-table dynamic` | Flush learned MACs |
| `show interfaces status` | Port, status (connected/notconnect), VLAN, duplex, speed |
| `show version` | IOS version, uptime, model |

## PC commands (Packet Tracer Command Prompt, Windows, macOS/Linux)
| Windows / PT | macOS / Linux | Purpose |
|--------------|---------------|---------|
| `ipconfig /all` | `ip addr` / `ifconfig` | IP, mask, gateway, MAC |
| `ping <ip>` | `ping <ip>` | Test reachability (ICMP echo) |
| `arp -a` | `arp -a` / `ip neigh` | IP-to-MAC cache |
| `tracert <ip>` | `traceroute <ip>` | Path hop by hop |
| `nslookup <name>` | `dig <name>` | DNS lookup |
