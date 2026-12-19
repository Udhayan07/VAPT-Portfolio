# Network Security Assessment

## 1. Assessment Overview

- **Assessment Type:** Network Vulnerability Assessment
- **Target IP:** [PRIVATE IP REDACTED]
- **Target:** Windows Host (VMware NAT Adapter)
- **Testing Platform:** Kali Linux
- **Tool:** Nmap
- **Assessment Date:** 19 December 2026

## 2. Objective

Identify accessible network services, enumerate their configurations, and check for potential security weaknesses on the authorised target.

## 3. Port Scan Results

| Port | Service | State |
|---|---|---|
| 135/tcp | MSRPC | Open |
| 139/tcp | NetBIOS | Open |
| 445/tcp | SMB | Open |

Of the 1,000 default TCP ports scanned, 3 were open and 997 were filtered.

## 4. Service Enumeration

### Port 135 – MSRPC
- Microsoft RPC service detected.
- No additional RPC information retrieved.

### Port 139 – NetBIOS
- NetBIOS service detected.
- Computer name: [REDACTED]
- Workgroup: [REDACTED]

### Port 445 – SMB
- SMB service detected.
- Supported dialects: SMB 2.0.2, 2.1, 3.0, 3.0.2 and 3.1.1.
- SMBv1 was not listed in the scan results.
- No additional SMB security details retrieved.

## 5. Methodology

1. Checked target network reachability.
2. Performed TCP port scanning using Nmap.
3. Identified accessible network services.
4. Enumerated SMB protocol versions.
5. Retrieved NetBIOS information.
6. Reviewed scan results for potential security concerns.

## 6. Findings Summary

| Finding | Classification |
|---|---|
| Open MSRPC port (135) | Informational |
| Open NetBIOS port (139) | Informational |
| Open SMB port (445) | Informational |
| NetBIOS information disclosure | Informational |

No confirmed security vulnerabilities were identified.

## 7. Conclusion

Three Windows network services were accessible during the assessment. NetBIOS enumeration revealed computer and workgroup information. SMB supported dialects from SMB 2.0.2 through SMB 3.1.1.

No confirmed vulnerabilities were identified within the scope of the checks performed.

## 8. Limitations

- Assessment covered only [PRIVATE IP REDACTED].
- Testing was limited to basic Nmap scanning and service enumeration.
- The target was the Windows host's VMware NAT adapter, not a full assessment of the Windows system.
- No exploitation or authenticated testing was performed.
