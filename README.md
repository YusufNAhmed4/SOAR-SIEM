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


## Virtual Machine Configuration

So far, there are 2 VMS: the machine which controls pfSense (fw01-pfSense) and the machine simulating an Ubuntu server (web01-ubuntu). 

### fw01-pfSense

| Parameter | Configuration |
|---|---|
| Operating System | pfSense CE 2.9.2 |
| RAM | 1024 MB |
| Virtual Disk | 16 GB |
| Hostname | fw01.enterprise.test |
| Network Adapters | 3 |

| Adapter | Attachment Type | Network | Purpose |
|---|---|---|---|
| Adapter 1 | NAT | VirtualBox NAT | WAN connectivity |
| Adapter 2 | Host-only Adapter | VirtualBox Host-Only Ethernet Adapter #2 | Internal LAN and administration |
| Adapter 3 | Internal Network | DMZ_NET | Isolated DMZ |

### web01-ubuntu

| Parameter | Configuration |
|---|---|
| Operating System | Ubuntu Server 24.04.5 LTS |
| RAM | 1024 MB |
| Virtual Disk | 20 GB |
| Hostname | web01 |
| Static IP | 10.10.20.10/24 |
| Default Gateway | 10.10.20.1 |
| DNS Server | 10.10.20.1 |
| NTP Server | 10.10.20.1 |
| Network Adapters | 1 |

| Adapter | Attachment Type | Network | Purpose |
|---|---|---|---|
| Adapter 1 | Internal Network | DMZ_NET | Isolated application hosting |

The Ubuntu server intentionally has no direct NAT or bridged network
adapter. All traffic leaving its subnet must traverse pfSense.


## pfSense Configuration

### Interface Assignments

| Interface | Network Port | IPv4 Address | Configuration |
|---|---|---|---|
| WAN | em0 | 10.0.2.15/24 | DHCP |
| LAN | em1 | 10.10.10.1/24 | Static IPv4 |
| DMZ | em2 | 10.10.20.1/24 | Static IPv4 |
| VPN | tun_wg0 | 10.10.30.1/24 | Static IPv4 |

The VPN interface is a logical WireGuard tunnel interface and does
not require an additional VirtualBox network adapter.

### Network Address Assignments

| Device | Interface | IP Address |
|---|---|---|
| VirtualBox NAT Gateway | WAN | 10.0.2.2 |
| pfSense | WAN | 10.0.2.15 |
| pfSense | LAN | 10.10.10.1 |
| Windows Administrator | LAN | 10.10.10.2 |
| pfSense | DMZ | 10.10.20.1 |
| Ubuntu Web Server | DMZ | 10.10.20.10 |
| pfSense | VPN | 10.10.30.1 |
| Windows Remote Employee | VPN | 10.10.30.2 |

### Firewall Aliases

| Alias | Type | Values |
|---|---|---|
| PRIVATE_NETWORKS | Network(s) | 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 |
| WEB_PORTS | Port(s) | 80, 443 |

### Firewall Rules

pfSense uses stateful packet filtering. Ordinary interface rules
are evaluated on incoming traffic using first-match semantics.
Rules are listed below in their intended evaluation order.

#### WAN Rules

| # | Action | Protocol | Source | Destination | Port | Logging |
|---|---|---|---|---|---|---|
| 1 | Pass | UDP IPv4 | Any | WAN address | 51820 | Yes |
| 2 | Implicit Deny | Any | Any | Any | Any | Yes |

Additional WAN settings:

- Block private networks: Disabled.
- Block bogon networks: Disabled.
- WAN operates behind VirtualBox NAT.
- No port forwarding to the vulnerable web application.

Private network blocking is disabled because the simulated WAN
uses private IPv4 addresses.

#### LAN Rules

| # | Action | Protocol | Source | Destination | Port | Logging |
|---|---|---|---|---|---|---|
| 1 | Pass | TCP | LAN | LAN address | Management ports | Automatic anti-lockout |
| 2 | Pass | TCP IPv4 | 10.10.10.2 | 10.10.20.10 | 22 | Yes |
| 3 | Pass | TCP IPv4 | 10.10.10.2 | 10.10.20.10 | 3000 | Yes |
| 4 | Block | Any IPv4 | LAN subnets | DMZ subnets | Any | Yes |
| 5 | Pass | Any IPv4 | LAN subnets | Any | Any | Default |
| 6 | Disabled | Any IPv6 | LAN subnets | Any | Any | N/A |
| 7 | Implicit Deny | Any | Any | Any | Any | Yes |

The LAN rules permit the designated administrator to access SSH
and Juice Shop while restricting other LAN-to-DMZ connections.

#### DMZ Rules

| # | Action | Protocol | Source | Destination | Port | Logging |
|---|---|---|---|---|---|---|
| 1 | Block | Any IPv4 | DMZ subnets | LAN subnets | Any | Yes |
| 2 | Pass | TCP/UDP IPv4 | DMZ subnets | DMZ address | 53 | Not verified |
| 3 | Pass | UDP IPv4 | DMZ subnets | DMZ address | 123 | Not verified |
| 4 | Block | Any IPv4 | DMZ subnets | This Firewall | Any | Yes |
| 5 | Block | Any IPv4 | DMZ subnets | PRIVATE_NETWORKS | Any | Yes |
| 6 | Disabled | TCP IPv4 | DMZ subnets | Any | WEB_PORTS | N/A |
| 7 | Implicit Deny | Any | Any | Any | Any | Yes |

The DMZ rules isolate the vulnerable application server from
internal networks and the internet while permitting essential
DNS and NTP services.

The disabled outbound web traffic rule is retained for controlled
maintenance, package updates, and Docker image downloads.

#### VPN Rules

| # | Action | Protocol | Source | Destination | Port | Logging |
|---|---|---|---|---|---|---|
| 1 | Pass | TCP IPv4 | 10.10.30.2 | 10.10.20.10 | 3000 | Yes |
| 2 | Block | Any | Any | Any | Any | Yes |
| 3 | Implicit Deny | Any | Any | Any | Any | Yes |

The VPN rules enforce least-privilege remote employee access.
VPN users can access Juice Shop but cannot access SSH,
firewall management services, or other unauthorized destinations
through the tunnel.

### VirtualBox NAT Port Forwarding

| Parameter | Value |
|---|---|
| Rule Name | WireGuard |
| Protocol | UDP |
| Host IP | 127.0.0.1 |
| Host Port | 51820 |
| Guest IP | 10.0.2.15 |
| Guest Port | 51820 |

Binding the forwarding rule to the loopback address prevents
the VPN endpoint from being directly exposed to external networks.

### WireGuard Configuration

| Parameter | Value |
|---|---|
| Tunnel Interface | tun_wg0 |
| Description | Enterprise Remote Access VPN |
| Listen Port | UDP 51820 |
| VPN Subnet | 10.10.30.0/24 |
| Server Address | 10.10.30.1/24 |
| Client Address | 10.10.30.2/32 |
| Authentication | Public/private key pairs |
| Pre-shared Key | None |
| Server-side Peer Endpoint | Dynamic |
| VPN Routing | Split tunnel |
| Persistent Keepalive | 25 seconds |
| Server-side Allowed IPs | 10.10.30.2/32 |

#### Windows WireGuard Client Configuration (Sanitized)

```ini
[Interface]
PrivateKey = <REDACTED>
Address = 10.10.30.2/32

[Peer]
PublicKey = <PFSENSE_PUBLIC_KEY>
AllowedIPs = 10.10.20.0/24, 10.10.30.0/24
Endpoint = 127.0.0.1:51820
PersistentKeepalive = 25
```

### Additional pfSense Services

| Service | Configuration | Purpose |
|---|---|---|
| DNS Resolver | LAN and DMZ listening interfaces | Centralized DNS resolution |
| DNS Resolver Outgoing Interface | WAN | External DNS resolution |
| NTP | Available to DMZ | Centralized time synchronization |
| Stateful Packet Filtering | Enabled | Connection-aware access control |
| Outbound NAT | Automatic | Internet connectivity when permitted |
| Firewall Logging | Enabled | Security event generation |
| WireGuard | Enabled | Encrypted remote access |
| Configuration Backups | Generated | Infrastructure recovery |

Centralized time synchronization enables accurate event
correlation during subsequent SIEM and incident response phases.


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

### Linux Audit Monitoring

Deployed auditd on the Ubuntu DMZ web server (`web01`) and integrated Linux kernel audit telemetry with the centralized Wazuh SIEM.

Persistent audit rules are stored in `/etc/audit/rules.d/50-web01-monitoring.rules`.

| Audit Key | Monitored Activity |
|---|---|
| `user_exec` | Nonprivileged process execution by regular login users |
| `privileged_exec` | Root-privileged process execution by regular login users |
| `identity` | User and group configuration writes and attribute changes |
| `privilege_config` | Sudoers configuration writes and attribute changes |
| `ssh_config` | SSH server configuration writes and attribute changes |

The Wazuh agent collects audit records from `/var/log/audit/audit.log` and forwards them to the SIEM through a restricted pfSense firewall rule over TCP port 1517.

Validated capabilities:

- Centralized privileged and nonprivileged process monitoring.
- Sensitive file attribute-change auditing.
- Security event decoding and normalization.
- Built-in MITRE ATT&CK technique mapping.
- NIST and ISO 27001 control mapping.
- Threat hunting using DQL.
- Separation of underlying security events from generated security findings.
### Docker Container Security Monitoring

Implemented automated Docker runtime event collection
on web01 to monitor container activity within the DMZ.

- Created a persistent systemd service
  (`docker-events.service`) to collect Docker Engine events.
- Developed a Bash event collector using jq to transform
  native Docker JSON events into the format expected by
  the Wazuh 5.0 Docker decoder.
- Configured the Wazuh agent to monitor
  `/var/log/docker-events.json`.
- Enabled the Docker integration in Wazuh Ruleset
  Management.
- Validated automated event collection, normalization,
  forwarding, and indexing in the SIEM.

#### Event Collector

Location: `/usr/local/bin/docker-event-collector.sh`

```bash
#!/bin/bash

set -euo pipefail

/usr/bin/docker events --format '{{json .}}' |
    /usr/bin/jq --unbuffered -c '{integration: "docker", docker: .}'
```

#### Systemd Service

Location: `/etc/systemd/system/docker-events.service`

```ini
[Unit]
Description=Docker Security Event Collector
After=docker.service
Requires=docker.service

[Service]
Type=simple
ExecStart=/usr/local/bin/docker-event-collector.sh
Restart=always
RestartSec=5
StandardOutput=append:/var/log/docker-events.json
StandardError=journal
NoNewPrivileges=true

[Install]
WantedBy=multi-user.target
```

#### Wazuh Agent Configuration

```xml
<localfile>
  <log_format>json</log_format>
  <location>/var/log/docker-events.json</location>
</localfile>
```

#### Event Ingestion Pipeline

```mermaid
flowchart TD
    A["Docker Engine"] --> B["Bash Event Collector"]
    B --> C["jq JSON Transformation"]
    C --> D["docker-events.json"]
    D --> E["Wazuh Agent - web01"]
    E --> F["pfSense - TCP 1517"]
    F --> G["Wazuh Manager"]
    G --> H["Docker Decoder"]
    H --> I["Wazuh Indexer"]
    I --> J["Wazuh Dashboard"]
```

#### Validation

Generated container execution events using:

```bash
sudo docker exec juice-shop /nodejs/bin/node -e \
'console.log("Docker ingestion validation")'
```

Successfully observed three corresponding events in
Wazuh Discover using the following filters:

- `event.dataset: docker.events`
- `container.name: juice-shop`

Normalized telemetry includes container names, container
IDs, image hashes, image versions, event codes, timestamps,
and originating agent information.

### HTTP Application Monitoring

- Configured native Wazuh Apache access-log collection
  for OWASP Juice Shop running inside Docker.
- Configured date-based log collection to accommodate
  daily application log rotation.
- Integrated the Wazuh apache-http integration and
  Apache access-log decoder.
- Validated end-to-end HTTP event collection,
  forwarding, normalization, and SIEM indexing.
- Enabled centralized threat hunting using structured
  HTTP telemetry, including:
  - Source IP addresses
  - HTTP request methods
  - Response status codes
  - Requested URL paths
  - Response body sizes
  - User-agent information
  - Event timestamps
- ### HTTP Application Security Monitoring

Integrated OWASP Juice Shop HTTP access logs with
Wazuh SIEM for centralized application-layer security
monitoring and attack-pattern detection.

#### Configuration

- Application: OWASP Juice Shop (Docker)
- Host: web01 (10.10.20.10)
- Application port: TCP 3000
- Log path: /opt/juice-shop/logs/access.log.%Y-%m-%d
- Wazuh log format: apache
- Wazuh integration: apache-http
- Decoder: decoder/apache-access/0
- Event dataset: apache-access

#### Collected Telemetry

- Source IP addresses
- HTTP request methods
- URL paths and query parameters
- HTTP response status codes
- Response body sizes
- User-Agent strings
- HTTP referrers
- Event timestamps

#### Detection Validation

| Attack Pattern | Severity | Result |
|---|---|---|
| Source code enumeration | Medium | Passed |
| Cross-site scripting (XSS) | High | Passed |
| Reconnaissance tools | Medium | Passed |
| SQL injection | High | Passed |
| Path traversal | Medium | Passed |
| Server-side template injection | High | Passed |

All six attack-pattern detections were validated
end-to-end using controlled HTTP requests against
the isolated DMZ application.

Native Wazuh detection rules were used without
modification. Both normalized events and security
findings were verified in the SIEM dashboard.

These tests validate detection of suspicious request
patterns, not successful exploitation or automated
attack prevention.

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
