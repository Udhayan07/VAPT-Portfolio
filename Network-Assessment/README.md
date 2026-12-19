# Network Security Assessment

## Overview
A network reconnaissance and service enumeration assessment of a Windows host's VMware NAT adapter.

## Scope
- Target: [PRIVATE IP REDACTED]
- Platform: Windows
- Assessment tool: Nmap
- Testing environment: Authorised local lab

## Key Observations
- TCP 135: MSRPC
- TCP 139: NetBIOS
- TCP 445: SMB
- SMB dialects 2.0.2 through 3.1.1 detected.
- NetBIOS computer and workgroup information retrieved.

## Results
No confirmed vulnerabilities were identified during the checks performed.

## Repository Contents
- `report.md` – Assessment report.
- `evidence/` – Raw Nmap scan outputs.

## Disclaimer
This assessment was performed in an authorised local lab environment for educational and portfolio purposes.
