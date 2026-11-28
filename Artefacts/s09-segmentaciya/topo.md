# Network Topology
 
The lab has two Debian virtual machines: Gateway and Server.
 
## Gateway
 
- WAN (enp0s3) – Internet through VirtualBox NAT, 10.0.2.15 (DHCP).
- LAN1 (enp0s8) – lab network, 192.168.80.1/24.
- LAN2 (enp0s9) – not used.
IPv4 forwarding is enabled. The firewall is nftables (`Artefacts/s09-segmentaciya/moi.nft`), default deny.
 
## Server
 
Connected to LAN1 with static IP 192.168.80.50/24, default gateway 192.168.80.1. Runs SSH (key only) and Keycloak (port 8080).
 
## Company segments (Lesson 9)
 
Network namespaces on the Gateway (`Artefacts/s09-segmentaciya/09-autodeal.conf`):
 
| Segment | Network | Services |
|---|---|---|
| hq | 10.80.0.0/24 | DMS 8080, Finance 7443 (10.80.0.10) |
| dmz | 10.80.50.0/24 | Web 80, 443 (10.80.50.50) |
| ruse | 10.81.0.0/24 | sales terminal (10.81.0.20) |
| pleven | 10.82.0.0/24 | sales terminal (10.82.0.20) |
| inet | 203.0.113.0/24 | "Internet"; public IP 203.0.113.1, DNAT to the Web server |
 
## Changes
 
| Date | Change |
|---|---|
| 23.09.2026 | Initial lab: LAN1 10.80.0.0/24 (Server 10.80.0.50). |
| 28.11.2026 | LAN1 changed to 192.168.80.0/24, because 10.80.0.0/24 is the hq segment of the scenario. |
