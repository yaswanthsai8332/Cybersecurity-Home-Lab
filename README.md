# Cybersecurity Home Lab

## Network Security and Vulnerability Assessment

A practical cybersecurity home lab designed to demonstrate
network reconnaissance, vulnerability assessment, controlled
security testing, packet analysis and technical reporting
within an isolated virtual environment.

## Project Objectives

- Build an isolated cybersecurity testing environment.
- Perform network discovery and port scanning.
- Identify services and operating systems.
- Research potential security vulnerabilities.
- Validate insecure service configurations.
- Analyze plaintext network traffic.
- Collect and verify technical evidence.
- Develop remediation recommendations.

## Lab Environment

| Component | Configuration |
|---|---|
| Host Operating System | Windows 11 |
| Virtualization | Oracle VirtualBox |
| Testing Machine | Kali Linux |
| Target Machine | Metasploitable 2 |
| Network | CyberLab Internal Network |
| Subnet | 192.168.50.0/24 |
| Kali Linux IP | 192.168.50.10 |
| Metasploitable IP | 192.168.50.20 |

## Network Architecture

![CyberLab Network Architecture](diagrams/network_architecture.svg)

```mermaid
flowchart TD
    A[Windows 11 Host] --> B[Oracle VirtualBox]
    B --> C[Kali Linux]
    B --> D[Metasploitable 2]
    C --> E[Isolated CyberLab Network]
    D --> E
```

## Tools and Technologies

- Kali Linux
- Metasploitable 2
- Oracle VirtualBox
- Nmap
- SearchSploit
- Wireshark
- Tcpdump
- cURL
- Linux CLI
- SSH
- SHA-256

## Project Methodology

1. Virtual lab environment setup
2. Internal network configuration
3. Network connectivity verification
4. Host discovery
5. TCP port scanning
6. Service and version detection
7. Operating system detection
8. Vulnerability research
9. Security configuration validation
10. Network packet analysis
11. Evidence integrity verification
12. Technical reporting

## Project Results

| Metric | Result |
|---|---:|
| Hosts discovered | 2 |
| Open TCP ports on target | 30 |
| Confirmed security findings | 7 |
| Unverified CVE candidates | 5 |
| Total vulnerability register entries | 12 |
| Packets captured | 103 |
| Packets dropped | 0 |
| Evidence integrity checks passed | 7/7 |

## Validated Security Findings

| ID | Service | Finding | Preliminary Severity |
|---|---|---|---|
| VULN-001 | FTP | Anonymous login allowed | High |
| VULN-002 | FTP | Plaintext communication | High |
| VULN-003 | SMB | Message signing disabled | High |
| VULN-004 | SSH | Legacy key exchange | Medium |
| VULN-005 | SSH | Weak encryption algorithms | Medium |
| VULN-006 | SSH | Legacy host key algorithms | Medium |
| VULN-012 | SMB | Legacy SMBv1 protocol | High |

Severity ratings are preliminary and are not formal CVSS scores.

## Controlled Security Testing

### FTP Security

Anonymous FTP access and plaintext credential transmission
were validated using cURL, Tcpdump and Wireshark.

Only synthetic test credentials were used.

### SMB Security

SMBv1 protocol support and disabled message signing
were confirmed through Nmap security enumeration.

### SSH Security

Legacy key exchange, encryption and host key algorithms
were identified through SSH security enumeration.

## Evidence Integrity

SHA-256 checksums were generated for seven evidence files.
All seven integrity verification checks passed.

## Project Directory Structure

```text
CyberLab/
├── README.md
├── diagrams/
├── documentation/
├── reports/
├── scans/
├── screenshots/
├── testing/
│   ├── evidence/
│   └── logs/
└── vulnerabilities/
```

## Remediation Recommendations

- Disable unnecessary anonymous FTP access.
- Replace plaintext FTP with SFTP or FTPS.
- Disable SMBv1.
- Require SMB message signing.
- Disable outdated SSH algorithms.
- Upgrade outdated software packages.
- Maintain network segmentation.
- Monitor security logs.

## Skills Demonstrated

- Network Security
- Vulnerability Assessment
- Network Reconnaissance
- TCP/IP Networking
- Service Enumeration
- Linux Administration
- Packet Capture and Analysis
- Security Configuration Assessment
- Evidence Integrity Verification
- Technical Documentation

## Testing Limitations

- Testing was limited to the isolated virtual lab.
- No external systems were targeted.
- No destructive exploitation was performed.
- Five CVE candidates remain unverified.
- Remediation recommendations were not implemented.
- UDP services were not comprehensively assessed.

## Ethical and Legal Disclaimer

This project was conducted for educational purposes
within an authorized and isolated virtual lab environment.

The techniques documented in this repository must only
be used on systems owned by the tester or systems for
which explicit authorization has been obtained.

## Conclusion

This project demonstrates practical cybersecurity skills
through a structured vulnerability assessment workflow,
controlled security validation, network traffic analysis,
evidence management and technical documentation.
