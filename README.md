# Network infrastructure: DHCP and DNS on Linux and Windows Server

Lab project from my ASIX course (Network Systems Administration) at La Salle Gràcia, Barcelona, module 0375 *Network Services and Internet*.

I built the same infrastructure twice: once on **Ubuntu Server** and once on **Windows Server**, and tested both from client machines.

## DHCP with relay

One DHCP server hands out addresses to **3 networks** (red0, red1, red2). The networks without their own DHCP server get their addresses through a **DHCP relay agent**.

| | Linux (Ubuntu Server) | Windows Server |
|---|---|---|
| DHCP server | `isc-dhcp-server`, address pools in `/etc/dhcp/dhcpd.conf` | DHCP role: one scope per network, with options 003 (router) and 006 (DNS) |
| Relay | `isc-dhcp-relay` | Routing and Remote Access: DHCP Relay Agent |
| Routing | Interfaces configured with netplan | Static route to 172.10.2.0/24, routing and NAT |

**Testing:** clients on 172.10.0.0/24 and 172.10.2.0/24 receive an address (`ip a`) and reach the internet through the routers with NAT (`mtr google.es`).

Results with screenshots: [`dhcp-relay-results.pdf`](dhcp-relay-results.pdf)

## DNS master/slave

Two domains: the main zone `savage.local` (network 10.0.2.0/24), with forward resolution (name → IP) and reverse resolution (IP → name).

| Machine | Role | IP |
|---|---|---|
| master / win-master | Primary DNS server | 10.0.2.5 |
| slave / win-slave | Secondary DNS server | 10.0.2.6 |
| client | Ubuntu client for testing | 10.0.2.20 |

- **Records:** SOA, NS, A records for each machine, CNAME aliases (`www`, `mail`, `ftp`) and PTR records in the reverse zone `2.0.10.in-addr.arpa`.
- **Zone transfer:** the slave doesn't have any zone file written by hand. It downloads the zone from the master. The SOA serial (date format, `2026101801`) tells the slave when to copy it again.
- **Security:** `allow-transfer` limits zone transfers to the slave only, so nobody else can download the full list of machines.
- **Redundancy:** the same queries give the same answers on the master and the slave, so if the master goes down, the slave keeps resolving.
- **Second domain:** a second zone, `walker.local` (network 10.0.3.0), also resolved by both the master and the slave.
- Done with **BIND9** on Ubuntu Server and with the **DNS role** on Windows Server.

Report with screenshots: [`dns-master-slave-report.pdf`](dns-master-slave-report.pdf) (in Catalan)

## Skills

Linux · Windows Server · DHCP · DHCP relay · DNS (BIND9) · Routing and NAT · netplan · VirtualBox
