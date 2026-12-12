# Nmap Network Security Assessment

## Project Overview
This project demonstrates network discovery, TCP port scanning, service identification, and basic security assessment using Nmap on a Windows 11 system.

The assessment was conducted on a personal network using an Android mobile hotspot.

## Objectives
- Identify active devices on the local network.
- Discover open TCP ports.
- Identify services running on discovered ports.
- Understand potential security risks associated with exposed services.
- Document findings and basic security recommendations.

## Tools and Environment
- Operating System: Windows 11
- Network Scanning Tool: Nmap
- Supporting Tool: Windows PowerShell
- Network Environment: Personal Android mobile hotspot

## Methodology

### 1. Host Discovery

**Command:**
```bash
nmap -sn 192.0.2.0/24 -oN host-discovery.txt
```

**Purpose:** Identify active hosts on the local network.

### 2. TCP SYN Scan

**Command:**
```bash
nmap -sS 192.0.2.10 192.0.2.1 -oN tcp-syn-scan.txt
```

**Purpose:** Identify open TCP ports on the selected hosts.

### 3. Service Version Detection

**Command:**
```bash
nmap -sV -p 135,139,445,902,912,2869,6646 192.0.2.10 -oN service-version-scan.txt
```

**Purpose:** Identify services associated with the discovered ports.

## Key Findings
- Two active hosts were identified during host discovery.
- Several TCP ports were found open on the Windows laptop.
- Identified services included Microsoft RPC, NetBIOS, SMB, VMware authentication, and Microsoft HTTPAPI.
- Port 6646 was reported closed during the service-version scan.
- Windows Firewall profiles were enabled during the assessment.

## Security Observations
- SMB and NetBIOS services should be restricted to trusted networks.
- VMware authentication services should only be accessible where required.
- Firewall rules should restrict unnecessary inbound connections.
- Open ports do not automatically indicate vulnerabilities; service configuration, authentication, and network exposure must also be assessed.

## Limitations
- The assessment covered only the local network.
- Only the observed hosts and selected TCP ports were examined.
- No vulnerability exploitation or penetration testing was performed.
- Results represent network conditions at the time of scanning.

## Data Privacy and Sanitisation
This project was conducted in a controlled personal lab environment.

For privacy and security:
- Actual local IP addresses have been replaced with documentation-only example addresses.
- MAC addresses have been redacted.
- Personal device names and usernames have been removed.
- Original scan files are retained separately and are not included in this public repository.

**Note:** The IP addresses shown in the published scan records and commands are documentation placeholders. They are not the actual scan targets.

The published results are sanitised records, not unmodified original Nmap output.

## Conclusion
This exercise provided practical experience with network discovery, TCP SYN scanning, service identification, and basic network security analysis using Nmap.
