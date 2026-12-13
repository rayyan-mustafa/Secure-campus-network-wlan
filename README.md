# Secure Campus Network WLAN

A secure campus wireless LAN (WLAN) architecture designed and simulated in **Cisco Packet Tracer**, paired with **Wireshark** packet captures (`.pcapng`) validating Layer 2 through Layer 7 network behavior across DHCP, DNS, ICMP/IP, HTTP, TCP/UDP, TLS, and local gateway traffic.

## Repository Structure

```text
Secure-campus-network-wlan/
├── .gitignore
├── LICENSE
├── README.md
├── docs/
│   └── packet-analysis.md       # Detailed breakdown of all 7 packet captures
├── topology/
│   └── campus_P3_final.pkt      # Cisco Packet Tracer campus WLAN topology
└── captures/
    ├── 01_dhcp.pcapng           # DHCP lease negotiation (UDP 67/68)
    ├── 02_dns.pcapng            # DNS resolution via Quad9 (9.9.9.9)
    ├── 03_icmp_ip.pcapng        # ICMP reachability & traceroute hops to 8.8.8.8
    ├── 04_http.pcapng           # Unencrypted HTTP/TCP port 80 exchange
    ├── 05_tcp_udp.pcapng        # TCP transport session flow
    ├── 06_tls.pcapng            # Encrypted HTTPS/TLS port 443 sessions
    └── 07_ethernet_arp.pcapng   # Local subnet gateway frames (192.168.100.30 <-> 192.168.100.1)
```

## Packet Capture Summary

All captures were recorded from client host `192.168.100.30` behind gateway `192.168.100.1`. See [`docs/packet-analysis.md`](docs/packet-analysis.md) for per-file flow details.

| Capture File | Packets | Primary Protocol(s) | Key Endpoints Observed |
| :--- | :---: | :--- | :--- |
| `01_dhcp.pcapng` | 4 | DHCP (UDP 67/68) | `0.0.0.0`, `255.255.255.255`, `192.168.100.1` |
| `02_dns.pcapng` | 9 | DNS (UDP 53) | `192.168.100.30` <-> `9.9.9.9` (`example.com`, `gmail.com`) |
| `03_icmp_ip.pcapng` | 41 | ICMP / IPv4 | `192.168.100.30` -> `8.8.8.8` (via `192.168.100.1` & ISP hops) |
| `04_http.pcapng` | 11 | HTTP / TCP (80) | `192.168.100.30` <-> `104.20.23.154`, `34.223.124.45` |
| `05_tcp_udp.pcapng` | 4 | TCP (53245 <-> 80) | `192.168.100.30` <-> `104.20.23.154` |
| `06_tls.pcapng` | 341 | TLS / HTTPS (443) | `192.168.100.30` <-> `150.171.109.163`, `172.217.112.4`, `172.217.117.4`, `3.108.107.38` |
| `07_ethernet_arp.pcapng` | 4 | Ethernet / ICMP | `192.168.100.30` <-> `192.168.100.1` |

## Prerequisites & Usage

- **Cisco Packet Tracer** (8.x or newer recommended) to open and simulate `topology/campus_P3_final.pkt`.
- **Wireshark** or **tshark** to inspect the `.pcapng` files in `captures/`.

### Opening the Topology

1. Launch Cisco Packet Tracer.
2. Select **File > Open** and choose `topology/campus_P3_final.pkt`.
3. Switch between **Realtime** and **Simulation** modes to inspect wireless associations, routing, and security policies.

### Inspecting Packet Captures

Open any capture directly in Wireshark, or inspect from the command line with `tshark`:

```bash
tshark -r captures/01_dhcp.pcapng
```

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
