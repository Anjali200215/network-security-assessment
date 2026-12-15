# Network Security Assessment (Nmap)

A network discovery and service enumeration assessment of my home security lab, performed with Nmap from Kali Linux.

## Objective
Identify live hosts, open ports and running services in the lab network, then document the security risks and recommend fixes.

## Scope and Rules
- Target: lab subnet `10.0.1.0/24` (VirtualBox, isolated lab)
- Only my own lab machines were scanned.
- Date of assessment: 15 December 2026

## Lab Environment

| IP | Machine | Role |
|----|---------|------|
| 10.0.1.1 | pfSense | Firewall / DHCP / Gateway |
| 10.0.1.2 | DESKTOP-S6VLKLB (Windows 11) | Splunk server |
| 10.0.1.10 | ECORP-DC (Windows Server) | Active Directory Domain Controller (ECorp.local) |
| 10.0.1.101 | Kali Linux | Scanner |

## Tools
- Nmap 7.99
- Kali Linux, VirtualBox

## Methodology

1. Host discovery:
   `sudo nmap -sn 10.0.1.0/24 -oN network-discovery.txt`
2. Service and version detection on each host:
   `sudo nmap -sV -T4 -oN <output-file>.txt <target-ip>`

Raw outputs are in the repository:
`network-discovery.txt`, `pfsense-scan.txt`, `host-10.0.1.2-scan.txt`, `host-10.0.1.10-scan.txt`

## Findings

### 1. pfSense (10.0.1.1)
- 997 ports filtered, 3 open: 53 (DNS, Unbound), 80 (HTTP, nginx), 443 (HTTPS, nginx).
- Filtered ports mean the firewall drops traffic silently, which is good practice.
- Ports 80/443 are likely the pfSense web interface (not verified).

### 2. Windows 11 with Splunk (10.0.1.2)
- 994 ports closed, 6 open: 135 (RPC), 139 (NetBIOS), 445 (SMB), 5432 (PostgreSQL), 8000 (Splunk Web, HTTP), 8089 (Splunk management).
- Closed ports reply with a reset, so the host does not hide itself and its open ports are easy to see.

### 3. Domain Controller ECORP-DC (10.0.1.10)
- 988 ports filtered, 12 open: 53, 88 (Kerberos), 135, 139, 389 (LDAP), 445 (SMB), 464, 593, 636 (LDAPS), 3268/3269 (Global Catalog), 5985 (WinRM over HTTP).
- This is the expected port set for a Domain Controller.

## Risk Observations

| Host | Observation | Risk | Recommendation |
|------|-------------|------|----------------|
| 10.0.1.2 | SMB (445) open | SMB is a common attack target | Restrict with Windows Firewall to trusted hosts |
| 10.0.1.2 | PostgreSQL (5432) reachable over network | Database exposed to the network | Bind to localhost or restrict by IP |
| 10.0.1.2 | Splunk Web on HTTP (8000) | Credentials sent without encryption | Enable HTTPS for Splunk Web |
| 10.0.1.2 | Splunk management port (8089) open | Admin interface reachable | Allow only admin IPs |
| 10.0.1.1 | HTTP (80) open | Unencrypted web access | Use HTTPS only, redirect HTTP |
| 10.0.1.10 | LDAP (389) and WinRM HTTP (5985) | Unencrypted traffic possible | Prefer LDAPS (636) and WinRM over HTTPS |

## Key Takeaway
The Domain Controller and pfSense were well protected (filtered ports), while the Windows 11 Splunk host exposed more services with no firewall filtering.

## Limitations
- Only Nmap's default top 1000 TCP ports were scanned (no UDP).
- No vulnerability scripts or authenticated scans were used.

## Next Steps
- Run a vulnerability scan (OpenVAS) on the same hosts.
- Apply the recommendations and re-scan to compare results.

## Screenshots
### 1. Network Discovery
![Network discovery](00-network-discovery.png)

### 2. pfSense Scan
![pfSense scan](01-pfsense-scan.png)

### 3. Windows 11 (Splunk) Scan
![Windows 11 scan](02-windows11-scan.png)

### 4. Domain Controller Scan
![Domain Controller scan](03-domain-controller-scan.png)
