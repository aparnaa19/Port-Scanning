# Port Scanning Lab

A hands-on look at how port scanning actually works on the wire. I scanned my lab network with Nmap and Zenmap, watched the packets in Wireshark, and then crafted SYN, ACK and FIN packets by hand with hping3 to see how a Windows server responds to each one.

The full write-up with screenshots is in [report.pdf](report.pdf).

## Lab setup

- **Scanner:** Kali Linux
- **Targets:** Windows Server 2016 (192.168.1.40) and other VMs on 192.168.1.0/24

## What I did

**Nmap basics**
- Scanned single hosts, IP ranges and the whole subnet, then single ports, port ranges, the top 100 ports and all 65,535
- Used `--packet-trace` to see exactly which packets Nmap sends

**Scan types**
- TCP SYN (`-sS`, half-open), full TCP connect (`-sT`), FIN (`-sF`) and IP protocol scans (`-sO`)
- OS and service detection with `-A`, `-O` and `-sV`, including turning `--version-intensity` up and down to trade accuracy for noise

**Firewall on vs off (Zenmap)**
- With Windows Firewall blocking all inbound traffic, every port came back filtered. The firewall silently drops packets, so the scanner just times out.
- With the firewall off, ports 135, 139 and 445 showed up as open straight away

**Watching it in Wireshark**
- A ping sweep on a local network shows up as a burst of ARP "who has" broadcasts, not ICMP
- Filtering on `tcp.port == 135` showed the full three-way handshake followed by a reset

**Crafting packets with fping and hping3**
- `ping` said the Windows host was down because ICMP was blocked, but hping3 to port 80 proved it was up
- I sent SYN, ACK and FIN packets to a closed port (80) and an open port (135) and compared the replies:

| Packet | Port 80 (closed) | Port 135 (open) |
|---|---|---|
| SYN | RST + ACK | SYN + ACK |
| ACK | RST | RST |
| FIN | RST + ACK | RST + ACK |

That difference in replies is exactly what scanners use to work out which ports are open, closed or filtered.

## What I took away from it

- "Host down" in a ping doesn't mean the host is down. It often just means ICMP is filtered.
- A firewall that drops packets looks very different to a scanner than one that rejects them
- Seeing the raw packets made the different Nmap scan types make sense in a way the man page didn't

## Tools

Nmap, Zenmap, Wireshark, tcpdump, fping, hping3

This was a college assignment for my Master's in Cybersecurity at Illinois Tech. All testing was done in an isolated lab on machines I controlled.
