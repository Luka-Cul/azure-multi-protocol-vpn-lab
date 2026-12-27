# 04 · Troubleshooting Log & Lessons Learned

![Troubleshooting](https://img.shields.io/badge/Focus-Root_Cause_Analysis-orange?style=for-the-badge)
![Hardening](https://img.shields.io/badge/Production-Hardening_Notes-2EA44F?style=for-the-badge)

Key technical issues encountered during deployment and testing, along with their root causes, fixes, and production hardening recommendations.

---

## Azure & Environment Setup

| # | Issue / Symptom | Root Cause | Resolution |
| :--- | :--- | :--- | :--- |
| **P1** | Region, VM size, and OS images unavailable | Azure for Students policy blocked West Europe, `Windows 10 Pro`, and `Standard_D2s_v3`; `Ubuntu 20.04 LTS` required paid Ubuntu Pro | Deployed in **Denmark East** using `Windows 10 Enterprise 22H2` (`DS2_v2`) and `Ubuntu 24.04 LTS` (`DS1_v2`) |
| **P2** | Sponsorship balance page showed an error | Azure for Students uses a different billing view than standard sponsorships | Verified active subscription status under **Subscriptions** and tracked usage via **Cost Management** |
| **P3** | `.rdp` file wouldn't open on macOS | macOS lacks a built-in RDP client | Installed Microsoft's **Windows App** |

---

## Networking, Firewall & Clients

| # | Issue / Symptom | Root Cause | Resolution |
| :--- | :--- | :--- | :--- |
| **P4** | Ping from Ubuntu to Windows hung | Windows Firewall blocks ICMP Echo Requests by default | Disabled Private/Public firewall profiles for lab testing *(see production hardening below)* |
| **P5** | Windows Defender flagged SoftEther installer | Generic false-positive detection (`Trojan:Win32/Pomal!rfn`) on `vpnbridge_x64.exe` | Verified official source (`softether-download.com`), installed only the VPN Server component, and allowed it on the lab VM |
| **P6** | SoftEther CLI adapter error `31` on macOS | Architecture build mismatch (`arch -x86_64 make`), then Apple Silicon blocked the legacy kernel extension for virtual tap adapters | Compiled and ran the native ARM64 SoftEther client inside a **Kali Linux VM** instead |
| **P7** | Client stuck in `Retrying` (`0` sessions) | Verified DDNS/`nslookup` and tested `https://<public-ip>` from two clients; isolated block to Azure NSG (`DenyAllInBound` blocked `TCP 443`) | Added inbound NSG rule `SoftEther_443` (`TCP 443`, Allow, priority `310`) |
| **P8** | `dhclient` command not found on Kali | Newer Kali Linux builds omit `dhclient` by default | Requested the VPN lease with `sudo dhcpcd vpn_vpn` |
| **P9** | ICMP failed over SSL-VPN while SSH worked | Suspected SecureNAT ICMP handling and/or Kali's `ufw` firewall (`INPUT` policy `DROP`) | Disabled `ufw` during testing and closed a pending SoftEther server settings window; ICMP replies succeeded immediately after |
| **P10** | One SSH session froze through the tunnel | Unidentified (transient) | Closed the terminal and reconnected; subsequent sessions worked normally |
| **P11** | VPN client config appeared empty (error `36`) | Unidentified (`AccountList`/`NicList` returned empty) | Restarting the Kali VM restored the saved account and virtual adapter |
| **P12** | `apt update` and outbound checks failed on private Ubuntu VMs (`10.25.0.5`, `10.25.0.6`) | No Public IP or Azure NAT Gateway attached for outbound internet access | Accepted the limitation to avoid NAT Gateway costs while keeping internal servers isolated; used `sudo python3 -m http.server 80` for internal web testing |

---

## Lab Shortcuts vs. Production Hardening

Some shortcuts were taken to stay within student credits and complete testing quickly. In a real production deployment, I would:

- **Keep Host Firewalls Enabled:** Replace disabled Windows Firewall profiles with explicit allow-rules scoped to the internal subnet (`10.25.0.0/24`) and required VPN ports.
- **Restrict Management Access (`RDP 3389`):** Limit source IPs to trusted admin networks or replace exposed RDP with **Azure Bastion / Just-In-Time (JIT) access**.
- **Deploy a NAT Gateway:** Provide controlled outbound internet access for private Ubuntu VMs so security updates (`apt upgrade`) stay current without exposing inbound ports.
- **Upgrade Authentication & Protocols:** Replace lab pre-shared keys (PSKs) and password logins with certificate-based authentication and MFA, and prefer modern protocols (e.g., IKEv2 or WireGuard) over L2TP/IPsec.
- **Preserve Client Attribution in Logs:** Because SecureNAT masks VPN client IPs behind `10.25.0.4` on internal servers, forward SoftEther hub logs to a central syslog/SIEM collector, or disable SecureNAT in favor of routed traffic, for accurate incident attribution.

---

## Navigation
← [03 · Packet Analysis & Security](03-packet-analysis.md) · [Back to Main README](../README.md)
