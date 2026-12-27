# Azure Multi-Protocol VPN & Network Lab

![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![SoftEther](https://img.shields.io/badge/SoftEther_VPN-1A73E8?style=for-the-badge&logo=openvpn&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)
![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Apple](https://img.shields.io/badge/macOS_%2F_iOS-000000?style=for-the-badge&logo=apple&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-000000?style=for-the-badge&logo=gnu-bash&logoColor=white)

Isolated Microsoft Azure network lab with a **SoftEther VPN gateway** and **two private-only Ubuntu servers** (no public IPs). Built to practice cloud networking, Linux/Windows sysadmin fundamentals, and **cybersecurity** validation by configuring, comparing, and packet-inspecting three VPN protocols across multiple operating systems.

![Architecture Diagram](assets/logical-topology.png)

---

## Lab At a Glance

| Infrastructure | Protocols Tested | Clients | Security & Privacy |
| :--- | :--- | :--- | :--- |
| Azure VNet (`10.25.0.0/16`)<br>1 Gateway + 2 Private VMs | SSL-VPN (`TCP 443`)<br>OpenVPN (`UDP 1194`)<br>L2TP/IPsec (`UDP 500/4500`) | Kali Linux (ARM64 CLI)<br>macOS (Built-in Client)<br>iOS (Cellular / 5G) | No public IPs on internal VMs<br>Port-restricted NSG rules *(RDP 3389 open to Any for lab)*<br>Public IP & DDNS masked |

---

## Key Findings

- **SSL-VPN & TLS 1.3 (`TCP 443`):** Changing SoftEther's cipher setting between `AES128-SHA` and `AES256-SHA` had no effect, as both negotiated TLS 1.3 (`TLS_AES_256_GCM_SHA384`), proving the protocol overrides legacy cipher lists. Appending `/tcp` eliminated SoftEther's fallback DNS, ICMP, and UDP probes.
- **L2TP/IPsec & NAT-T (`UDP 500/4500`):** Behind NAT, IKEv1 Main Mode (`UDP 500`) automatically transitioned to `UDP 4500` for ESP encapsulation; blocking `UDP 4500` in the Azure NSG let Main Mode complete on `UDP 500` but broke the switch to `UDP 4500`, so the connection failed before Quick Mode.
- **OpenVPN Clone (`UDP 1194`):** A single-port Layer-3 (`tun`) profile traversed cellular NAT (5G) cleanly and connected simultaneously alongside the Kali Linux SSL-VPN client with peer-to-peer reachability across the virtual subnet.
- **SecureNAT Source Masking:** Simultaneous `tcpdump` and Wireshark captures confirmed internal servers only ever see the gateway's private IP (`10.25.0.4`), never the client's VPN address (`192.168.30.10`).

---

## What I Built & Tested

- **Isolated Cloud Network:** Azure VNet (`10.25.0.0/16`) with a single subnet (`10.25.0.0/24`) hosting a Windows VPN gateway and two internal-only Ubuntu servers.
- **Three VPN Protocols:** SSL-VPN (`TCP 443`), OpenVPN (`UDP 1194`), and L2TP/IPsec (`UDP 500/4500` with NAT-T).
- **Cross-Platform Clients:** Simultaneous multi-client testing across Kali Linux, macOS, and iOS (over cellular 5G).
- **Packet & Security Validation:** Verified TLS 1.3 negotiation, IKEv1/ESP handshakes, NAT translation, and perimeter port exposure using Wireshark, `tcpdump`, and `nmap`.

---

## Documentation

| Section | Focus |
| :--- | :--- |
| [01 · Azure Infrastructure Setup](docs/01-azure-setup.md) | VNet, subnets, NSG rules, and VM layout |
| [02 · SoftEther & VPN Clients](docs/02-softether-config.md) | Gateway setup, SecureNAT, and client configs |
| [03 · Packet Analysis & Security](docs/03-packet-analysis.md) | `nmap`, `tcpdump`, Wireshark findings, and protocol comparison |
| [04 · Troubleshooting Log](docs/04-troubleshooting.md) | Key issues encountered, root causes, fixes, and hardening notes |

---

<sub>*Note: Public IP addresses and DDNS hostnames have been masked across all documentation and diagrams for operational security.*</sub>
