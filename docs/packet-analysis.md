# Packet Capture Analysis

Detailed summary of the 7 `.pcapng` captures recorded on client `192.168.100.30` (gateway `192.168.100.1`).

## 1. `captures/01_dhcp.pcapng` (4 packets)
- **Protocols:** UDP/DHCP (`68 -> 67` and `67 -> 68`)
- **Addresses:** `0.0.0.0`, `255.255.255.255`, `192.168.100.1`
- **Summary:** Complete 4-packet DHCP DORA lease negotiation assigning the client IP on the `192.168.100.0/24` subnet.

## 2. `captures/02_dns.pcapng` (9 packets)
- **Protocols:** UDP/DNS (port `53`)
- **Addresses:** `192.168.100.30` <-> `9.9.9.9` (Quad9)
- **Queries Observed:** `9.9.9.9.in-addr.arpa`, `example.com`, `gmail.com`

## 3. `captures/03_icmp_ip.pcapng` (41 packets)
- **Protocols:** ICMP over IPv4
- **Addresses:** `192.168.100.30` -> `8.8.8.8`
- **Intermediate Hops Observed:** `192.168.100.1`, `10.253.12.88`, `10.253.13.6`, `59.103.245.196`, `103.163.254.90`

## 4. `captures/04_http.pcapng` (11 packets)
- **Protocols:** HTTP (`HEAD / HTTP/1.1`) over TCP port `80`
- **Addresses:** `192.168.100.30` <-> `104.20.23.154`, `34.223.124.45`

## 5. `captures/05_tcp_udp.pcapng` (4 packets)
- **Protocols:** TCP (`53245 <-> 80`)
- **Addresses:** `192.168.100.30` <-> `104.20.23.154`

## 6. `captures/06_tls.pcapng` (341 packets)
- **Protocols:** TLS / HTTPS over TCP port `443`
- **Addresses:** `192.168.100.30` <-> `150.171.109.163`, `172.217.112.4`, `172.217.117.4`, `3.108.107.38`

## 7. `captures/07_ethernet_arp.pcapng` (4 packets)
- **Protocols:** Ethernet / ICMP
- **Addresses:** `192.168.100.30` <-> `192.168.100.1`
