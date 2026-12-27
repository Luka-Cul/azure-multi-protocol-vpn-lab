# 03 · Packet Analysis & Security Validation

![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-000000?style=for-the-badge&logo=gnu-bash&logoColor=white)
![tcpdump](https://img.shields.io/badge/tcpdump-4EAA25?style=for-the-badge&logo=gnu-bash&logoColor=white)

Perimeter exposure checks, NAT translation verification, routing diagnostics, and packet-level inspection of TLS 1.3 and L2TP/IPsec handshakes.

---

## Protocol Comparison

| Feature | SoftEther SSL-VPN | OpenVPN (L3 Clone) | L2TP / IPsec |
| :--- | :--- | :--- | :--- |
| **Transport & Ports** | `TCP 443` | `UDP 1194` | `UDP 500` & `UDP 4500` (NAT-T) |
| **Encryption / Handshake** | TLS 1.3 (`TLS_AES_256_GCM_SHA384`) | TLS/SSL control channel + encrypted tunnel (cipher not captured) | IKEv1 Phase 1 (`AES-CBC 256`, `SHA2-256`, `DH14`) + ESP-in-UDP |
| **Authentication** | Username / Password | Server Cert + User/Pass | PSK + User/Pass |
| **Client Tested** | Kali Linux VM (ARM64 CLI) | iOS (OpenVPN Connect) | macOS (built-in client) |
| **Firewall / NAT Traversal** | Excellent (blends with HTTPS) | Good (single UDP port) | Requires UDP 500 & 4500 + NAT-T |
| **Key Takeaway** | Best for bypassing restrictive firewalls | Simple, mobile-friendly L3 tunnel | Zero third-party software needed |

---

## 1. Perimeter Exposure (`nmap`)

A targeted TCP scan against the Windows VPN gateway during initial SSL-VPN deployment (before adding the `IPSec_500_4500` and `OpenVPN_1194` NSG rules) confirmed the active firewall policy:

```bash
nmap -Pn -p 22,443,3389 <public-ip>
```

- **Open:** `TCP 443` (SSL-VPN) and `TCP 3389` (RDP, open to `Any` for lab access)
- **Filtered:** `TCP 22` (blocked by the NSG's default `DenyAllInBound` rule)
- **Internal VMs:** `Ubuntu` (`10.25.0.5`) and `Ubuntu2` (`10.25.0.6`) have no public IP addresses and remain unreachable from the internet.

![Nmap Scan](../assets/nmap-scan.png)

---

## 2. Internal Service Isolation

- **With VPN connected:** `http://10.25.0.6` (Python HTTP server on `Ubuntu2`) loaded in Firefox on the Kali client.
- **With VPN disconnected:** Firefox immediately returned `Unable to connect`, confirming private-only reachability.

---

## 3. NAT Translation (`tcpdump` vs. Wireshark)

Running `sudo tcpdump -i eth0 -n icmp` on `Ubuntu` (`10.25.0.5`) and Wireshark (filter: `icmp`) on the Windows gateway (`10.25.0.4`) while running `ping -c 4 10.25.0.5` from Kali (`192.168.30.10`) confirmed how **SecureNAT** translates traffic:

- Both captures recorded `10.25.0.4 -> 10.25.0.5` (echo request, `TTL=63`) and `10.25.0.5 -> 10.25.0.4` (echo reply, `TTL=64`), with `0%` packet loss (`~121 ms` avg RTT at the client).
- The client's VPN IP (`192.168.30.10`) **never appears** inside the Azure subnet. SecureNAT rewrites the source address to `10.25.0.4` before forwarding packets and reverse-translates replies back into the tunnel.

---

## 4. Routing Verification (`traceroute`)

- **Tunnel routing check:** `ip route get 10.25.0.5` returned `via 192.168.30.1 dev vpn_vpn src 192.168.30.10`, confirming private VNet traffic entered the tunnel.
- **External path (VPN off):** `traceroute -n <public-ip>` traversed ~18 hops across the ISP and Microsoft's backbone before showing `* * *` (probes dropped by the NSG). Running `sudo traceroute -n -T -p 443 <public-ip>` reported only 2 hops because VMware's NAT (`192.168.147.2`) answered the TCP probes directly, a useful catch when verifying hop counts in virtualized labs.
- **Internal path (VPN on):** `sudo traceroute -n -T -p 22 10.25.0.5` showed only `* * *` because SecureNAT terminates and re-originates TCP connections rather than decrementing TTL hop-by-hop.
- **Internet egress check:** `traceroute -n 8.8.8.8` (and `<public-ip>`) started with the same hops (`192.168.147.2` → `172.20.10.1`) with the VPN both connected and disconnected, confirming the Kali client kept its default route on `eth0` and only routed `10.25.0.0/24` through the tunnel.

---

## 5. Wireshark Capture Findings

To avoid exposing raw public IPs, MAC addresses, and packet metadata in screenshots, the verified Wireshark findings are summarized below.

### SoftEther SSL-VPN (TLS 1.3 Cipher Test)
- **Connection setup:** 3-way TCP handshake on `TCP 443`, followed by a TLS 1.3 `Client Hello` (SNI: `<ddns>.softether.net`) and `Server Hello` (`key_share: x25519`).
- **Fallback probes:** Capture 1 sent DNS (`DNSKEY`) and ICMP (echo and information request) probes alongside the handshake; Capture 2 sent earlier and more frequent DNS, ICMP, and UDP probes. These are SoftEther's built-in mechanisms for traversing restrictive firewalls.
- **`/tcp` mode test:** Appending `/tcp` to the server address (`/SERVER:<ddns>.softether.net/tcp`) eliminated all DNS, ICMP, and UDP probes, leaving pure `TCP 443` / TLS 1.3 traffic.

| Test Run | Server Cipher Setting | Negotiated Protocol | Negotiated Cipher Suite |
| :--- | :--- | :--- | :--- |
| **Capture 1** | `AES128-SHA` (default) | TLS 1.3 | `TLS_AES_256_GCM_SHA384` |
| **Capture 2** | `AES256-SHA` | TLS 1.3 | `TLS_AES_256_GCM_SHA384` |

> **Conclusion:** Changing SoftEther's cipher setting had no effect because both sides negotiated **TLS 1.3**, whose cipher suites are separate from the legacy TLS 1.2 (and older) cipher list controlled by SoftEther's `Encryption and Network` menu.

### L2TP / IPsec (IKEv1 + NAT-T)
*(Frame numbers refer to my original capture.)*

- **Phase 1 (Main Mode on `UDP 500`, frames 10 to 15):** The macOS client (`172.20.10.3`) proposed 14 transform suites (ordered strongest to weakest, including legacy fallbacks like `3DES`, `MD5`, and `DH2`/`DH5`), plus Vendor IDs advertising NAT-T (`RFC 3947`) and DPD. The server selected the strongest proposal: **`AES-CBC 256`**, **`SHA2-256`**, **`PSK`**, **`DH Group 14`** (2048-bit MODP), `3600s` lifetime.
- **NAT detection:** Starting at frame 14, the exchange automatically floated from `UDP 500` to **`UDP 4500`** (NAT-Traversal).
- **Phase 2 (Quick Mode, frames 17 to 19) & Data (frame 20+):** Traffic moved into encrypted **ESP-in-UDP `4500`** packets (`SPI 0xce5b2df2` / `0x0652e38c`), encrypting all inner L2TP/PPP and ICMP payloads.
- **Failure test:** Temporarily removing `UDP 4500` from `Windows10Pro-nsg` let Main Mode on `UDP 500` complete, but the switch to `UDP 4500` was dropped. The exchange stalled with repeated `154`/`422`-byte retransmissions and the connection failed before reaching Quick Mode. The rule was restored afterward.

> **Conclusion:** Unlike SSL-VPN's single `TCP 443` handshake, L2TP/IPsec negotiates in two UDP phases with visible Phase 1 proposals and requires both `UDP 500` and `UDP 4500` open to function behind NAT.

---

## Navigation
← [02 · SoftEther & VPN Clients](02-softether-config.md) · Next → [04 · Troubleshooting Log](04-troubleshooting.md)
