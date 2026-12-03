# Cisco Packet Tracer – Networking Labs

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?logo=cisco&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-Networking-blue)
![Labs](https://img.shields.io/badge/Labs-7%20folders-success)
![License](https://img.shields.io/badge/License-MIT-green)

A hands-on portfolio of networking labs built in **Cisco Packet Tracer** while studying Software Engineering. The repository covers LAN design, wireless routers, **DHCP**, **NAT**, and traffic analysis in routed networks, with the original `.pka` simulation files and a write-up of what each lab demonstrates.

> Activities are based on the Cisco Networking Academy (NetAcad) curriculum. The configurations, tests and documentation here are my own study work.

---

## Table of Contents

- [Labs](#labs)
- [Skills Demonstrated](#skills-demonstrated)
- [Repository Structure](#repository-structure)
- [How to Open the Labs](#how-to-open-the-labs)
- [Key Concepts](#key-concepts)
- [Roadmap](#roadmap)
- [Author](#author)
- [License and Credits](#license-and-credits)

---

## Labs

| # | Lab | Focus | Files |
|---|-----|-------|-------|
| 01 | [Create a LAN](labs/01-create-a-lan/) | Building a LAN topology, end-device addressing | `.pka` x2 |
| 02 | [Wireless Router and Client](labs/02-wireless-router-and-client/) | Configuring a wireless router (SSID, security) and connecting a wireless client | `.pka` |
| 03 | [DHCP on a Wireless Router](labs/03-dhcp-wireless-router/) | Changing router IP, customizing the DHCP pool, verifying leases | write-up |
| 04 | [NAT on a Wireless Router](labs/04-nat-wireless-router/) | Inspecting NAT/PAT translation in Simulation mode | write-up |
| 05 | [Traffic Flow in a Routed Network](labs/05-traffic-flow-routed-network/) | Following packets hop by hop across routers | `.pka` |
| 06 | [Networking Essentials – Chapter 5](labs/06-networking-essentials-ch5/) | Chapter activity and checkpoint exercise | `.pka` x2 |
| 07 | [Other NetAcad Activities](labs/07-netacad-activities/) | Additional Packet Tracer activities | `.pka` x2 |

## Skills Demonstrated

- **IP addressing:** private vs. public ranges, default gateways, static vs. dynamic assignment
- **DHCP:** server enablement, pool start address, maximum users, lease renewal on clients
- **NAT / PAT:** private-to-public translation, inspecting inbound and outbound PDUs
- **Wireless networking:** home/SOHO wireless router configuration
- **Troubleshooting:** `ipconfig`, `ping`, web-based router GUI, Simulation mode event filters
- **Documentation:** reproducible lab write-ups with objectives, steps, and verification

## Repository Structure

```text
Cisco-packet-tracer-networking-labs/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── key-concepts.md          # DHCP, NAT, private ranges, pool math
│   └── how-to-open-pka.md       # Installing Packet Tracer and opening labs
└── labs/
    ├── 01-create-a-lan/
    ├── 02-wireless-router-and-client/
    ├── 03-dhcp-wireless-router/
    ├── 04-nat-wireless-router/
    ├── 05-traffic-flow-routed-network/
    ├── 06-networking-essentials-ch5/
    └── 07-netacad-activities/
```

Each lab folder contains a `README.md` (objective, topology, steps, verification) and, where available, the `.pka` file.

## How to Open the Labs

1. Install **Cisco Packet Tracer** (free with a Cisco Networking Academy account).
2. Clone the repository:
   ```bash
   git clone https://github.com/rafaelfbs0310-beep/Cisco-packet-tracer-networking-labs.git
   cd Cisco-packet-tracer-networking-labs
   ```
3. Open any `.pka` file with Packet Tracer (`File > Open`).

More detail in [docs/how-to-open-pka.md](docs/how-to-open-pka.md).

## Key Concepts

A short reference lives in [docs/key-concepts.md](docs/key-concepts.md). Highlights:

- **DHCP pool math:** start address `192.168.5.126` with 75 users gives the range `192.168.5.126 – 192.168.5.200`.
- **NAT:** hosts on private addresses (RFC 1918) cannot cross the Internet; the router rewrites the source address to its public one.

## Roadmap

- [ ] Add topology screenshots to every lab
- [ ] Add router/switch CLI configuration files (`.txt`) per lab
- [ ] Add VLAN and inter-VLAN routing labs
- [ ] Add static routing and OSPF labs
- [ ] Add ACL and basic network-security labs

## Author

**Rafael Ferreira Barbosa Santos**
Software Engineering student (UNINTER), São Bernardo do Campo, SP, Brazil.
Focus: networking, cybersecurity, Python and AI. Looking for internship opportunities in IT.

GitHub: [@rafaelfbs0310-beep](https://github.com/rafaelfbs0310-beep)

## License and Credits

Released under the [MIT License](LICENSE). Cisco, Cisco Packet Tracer and Networking Academy are trademarks of Cisco Systems, Inc. Lab scenarios originate from the Cisco Networking Academy curriculum; this repository is an independent educational portfolio and is not affiliated with or endorsed by Cisco.
