# SOAR-SIEM
SOAR on a toy network with a SIEM, responding to vulnerabilities in accordance with NIST/MITRE ATT&amp;CK schemas.

## Network Architecture:
```mermaid
flowchart TD
    WAN["Internet / VirtualBox NAT"]
    WIN["Windows 11 Host"]
    FW["pfSense Firewall"]
    LAN["LAN — 10.10.10.0/24"]
    DMZ["DMZ — 10.10.20.0/24"]
    VPN["VPN — 10.10.30.0/24"]
    WEB["Ubuntu Server — 10.10.20.10"]
    JS["Docker / OWASP Juice Shop"]

    WAN --- FW
    WIN -->|Host-only adapter| LAN
    WIN -->|Encrypted WireGuard via NAT| FW
    FW --- LAN
    FW --- DMZ
    FW --- VPN
    DMZ --- WEB
    WEB --- JS
```

There are three main security zones:

- **LAN:** Internal network used for administrative access.
- **DMZ:** Isolated network hosting an intentionally vulnerable web application.
- **VPN:** Encrypted remote employee access with restricted permissions.

## Technology Stack

| Tool | Purpose |
|---|---|
| VirtualBox | Virtualized network infrastructure |
| pfSense | Firewall, routing, NAT, DNS, and NTP |
| Ubuntu Server | Hardened Linux application server |
| Docker | Containerized application deployment |
| OWASP Juice Shop | Intentionally vulnerable web application |
| WireGuard | Encrypted remote-access VPN |
| OpenSSH | Secure remote administration |
| Wireshark / tcpdump | Packet analysis and network troubleshooting |
| PowerShell / Bash | Administration and security validation |

## Security Validation Matrix

| Source | Destination | Service | Expected | Actual | Result |
|---|---|---|---|---|---|
| LAN admin | DMZ | SSH (TCP 22) | Allow | Allow | Pass |
| LAN admin | DMZ | Juice Shop (TCP 3000) | Allow | Allow | Pass |
| LAN admin | DMZ | ICMP | Block | Block | Pass |
| DMZ | LAN | ICMP | Block | Block | Pass |
| DMZ | Internet | HTTPS | Block | Block | Pass |
| DMZ | pfSense | DNS | Allow | Allow | Pass |
| DMZ | pfSense | NTP | Allow | Allow | Pass |
| VPN employee | DMZ | Juice Shop (TCP 3000) | Allow | Allow | Pass |
| VPN employee | DMZ | SSH (TCP 22) | Block | Block | Pass |
| VPN employee | DMZ | HTTP (TCP 80) | Block | Block | Pass |
| VPN employee | DMZ | ICMP | Block | Block | Pass |
| VPN employee | VPN gateway | HTTPS | Block | Block | Pass |
| VPN employee | LAN gateway | HTTPS | Block | Block | Pass |
| VPN employee | LAN gateway | ICMP | Block | Block | Pass |

## Security Controls

- Stateful firewall filtering with pfSense.
- Network segmentation between LAN, DMZ, and VPN.
- Restricted DMZ outbound internet access.
- SSH public-key authentication using Ed25519.
- Disabled SSH password authentication and root login.
- Least-privilege VPN access policies.
- Centralized DNS and NTP services.
- Docker container resource limits and log rotation.
- Firewall logging for authorized and unauthorized connections.
- Loopback-only VPN port forwarding to prevent public exposure.

## Design Constraints

- Infrastructure runs locally on a laptop with 8 GB of RAM.
- The Windows host serves as both the administrator and simulated VPN employee.
- Remote VPN connectivity is simulated using VirtualBox NAT port forwarding.
- The vulnerable web application is not publicly accessible.

## Project Progress

- [x] Virtualized network infrastructure
- [x] Firewall configuration
- [x] Network segmentation
- [x] Linux server hardening
- [x] Vulnerable web application deployment
- [x] VPN configuration
- [x] Security control validation
- [ ] Centralized log ingestion
- [ ] SIEM deployment
- [ ] IDS deployment
- [ ] Custom detection rules
- [ ] MITRE ATT&CK mapping
- [ ] SOAR deployment
- [ ] Automated incident response
- [ ] Attack simulation and evaluation
VPN employee |	LAN gateway |	ICMP |	Block |	Pass
