# 01 · Azure Infrastructure Setup

![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Region](https://img.shields.io/badge/Region-Denmark_East-00A4EF?style=for-the-badge)
![Security](https://img.shields.io/badge/Public_Exposure-1_VM-2EA44F?style=for-the-badge)

Cloud network architecture, virtual machines, and Network Security Group (NSG) rules deployed to isolate internal servers behind a single VPN gateway.

---

## Network Architecture

- **Virtual Network (VNet):** `InterPracticalNetwork_lc` (`10.25.0.0/16`)
- **Subnet:** `ServersNetwork` (`10.25.0.0/24`)
- **Design Goal:** Only the VPN gateway VM exposes a public IP. Both internal Ubuntu servers sit strictly inside the private subnet with **no public IPs** and **no direct inbound internet access**.

![Logical Topology](../assets/logical-topology.png)

---

## Virtual Machines

| VM Name | OS | Private IP | Public IP | Role |
| :--- | :--- | :--- | :--- | :--- |
| `Windows10Pro` | Windows 10 Enterprise | `10.25.0.4` | Dynamic (`<ddns>.softether.net`) | SoftEther VPN Gateway & SecureNAT router |
| `Ubuntu` | Ubuntu 24.04 LTS | `10.25.0.5` | None | Internal test server (SSH / ICMP / `tcpdump`) |
| `Ubuntu2` | Ubuntu 24.04 LTS | `10.25.0.6` | None | Internal web server (`python3 -m http.server 80`) |

> **Cost & Isolation Trade-off:** Because the internal Ubuntu VMs have no public IP or Azure NAT Gateway attached, they have no outbound internet access for package updates (`apt update`, documented as **P12** in the troubleshooting log). Rather than paying for a NAT Gateway in a student lab, I accepted this limitation and used Python's built-in HTTP server for internal testing.

---

## Network Security Group (NSG) Rules

Inbound traffic to the gateway (`Windows10Pro-nsg`) is restricted to the ports each service needs, with a default `DenyAllInBound` rule at the bottom. *(Sources are set to `Any` for lab access; see the hardening notes in the troubleshooting doc for production alternatives.)*

| Priority | Rule Name | Port | Protocol | Source | Action | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `300` | `RDP` | `3389` | TCP | `Any` | Allow | Remote administration of the Windows gateway *(lab only)* |
| `310` | `SoftEther_443` | `443` | TCP | `Any` | Allow | SoftEther SSL-VPN traffic |
| `330` | `IPSec_500_4500` | `500,4500` | UDP | `Any` | Allow | L2TP/IPsec key exchange (IKEv1) & NAT Traversal |
| `340` | `OpenVPN_1194` | `1194` | Any | `Any` | Allow | OpenVPN tunnel traffic |

![NSG Rules](../assets/nsg-rules.png)

---

## Navigation
← [Back to Main README](../README.md) · Next → [02 · SoftEther & VPN Clients](02-softether-config.md)
