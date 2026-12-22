**Path:** TryHackMe Cyber Security 101, Networking module, room 1
**Completed:** December 2026

**What it covered:** The two models used to describe how data moves across a network (OSI and TCP/IP), how devices are addressed with IPv4, and how TCP and UDP carry data between applications.

## Key takeaways
- **Layered models.** The OSI model splits networking into seven layers, from the physical cable up to the application. TCP/IP is the four-layer model the Internet actually runs on. Each layer only has to do its own job, which makes problems easier to isolate. A Wi-Fi fault and a DNS fault live at different layers.
- **IPv4 addresses** are 32 bits, written as four numbers from 0 to 255. Every device needs a unique address on its network to be reachable.
- **Subnet masks** split an address into a network part and a host part. With `255.255.255.0`, devices sharing the first three numbers can talk directly; anything else goes via a router.
- **Private ranges** (`10.x.x.x`, `172.16–31.x.x`, `192.168.x.x`) are for internal networks. They reach the Internet through a router using NAT, which shares one public address between many devices.
- **Routers** work at layer 3. They read the destination IP address and pass each packet one step closer to where it is going.
- **TCP vs UDP.** TCP sets up a connection first (the SYN, SYN-ACK, ACK handshake) and numbers its data so lost or repeated pieces can be detected, which makes it reliable. UDP just sends, with no connection or delivery check, which makes it faster and lighter. Both use port numbers (1 to 65535) to reach the right application.
- **Encapsulation.** As data goes down the layers, each one wraps it with its own header: application data becomes a TCP segment or UDP datagram, then an IP packet, then an Ethernet or Wi-Fi frame. The receiver unwraps it in reverse.

## Commands and tools
- `ipconfig` (Windows), `ip a` or `ifconfig` (Linux): show a device's IP address and subnet mask

## Why it matters
- **IT support:** "Is it the cable, the Wi-Fi, the IP settings or the app?" is a walk up the layers. Checking `ipconfig` is usually the first step when someone cannot connect.
- **SOC analyst:** every alert is described in these terms: source and destination IPs, ports and protocols. Knowing that a private address is internal, or that a burst of SYN packets with no completed handshake can mean a port scan, is basic triage.
