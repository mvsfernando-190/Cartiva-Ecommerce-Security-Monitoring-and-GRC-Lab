\# Cartiva Digital Commerce

\# Technical Evidence Register



\## 1. Document Information



| Item | Details |

|---|---|

| Project | E-Commerce Security Monitoring, Threat Investigation and GRC Assessment Lab |

| Organisation | Cartiva Digital Commerce (Simulated) |

| Document | Technical Evidence Register |

| Primary Framework | ISO/IEC 27001:2022 |

| Supporting Frameworks | PCI DSS v4.0.1, NIST guidance |

| Project Status | In Progress |

| Documentation Approach | Manual First – Automation Learning |



\## 2. Purpose



This document maintains a structured record of the technical activities performed during the Cartiva security assessment lab.



It connects each project activity with its objectives, commands, collected evidence, observations, security implications and relevant security controls.



The register supports technical traceability and provides a foundation for the final security assessment and GRC report.



\*\*Important:\*\* All assessments are performed within a simulated laboratory environment. This project does not constitute a formal ISO/IEC 27001 certification audit or PCI DSS assessment.



\---



\## 3. Technical Evidence Register



\# ACT-002 – Ubuntu Security Baseline



\### 3.1 Activity Information



| Item | Details |

|---|---|

| Activity ID | ACT-002 |

| Assessment Area | Network Service Enumeration |

| Target System | Cartiva Ubuntu Server |

| Operating System | Ubuntu Server 22.04.5 LTS |

| Assessment Status | Completed |

| Evidence Reference | ACT-002-01 |



\### 3.2 Objective



Identify active listening network services, associated ports, protocols and processes on the Ubuntu server.



The purpose is to establish an initial network service baseline and identify services that require further security assessment.



\### 3.3 Command Executed



```bash

sudo ss -tulpen

```



\### 3.4 Command Explanation



| Option | Function |

|---|---|

| `sudo` | Executes the command with elevated privileges. |

| `ss` | Displays socket and network connection information. |

| `-t` | Displays TCP sockets. |

| `-u` | Displays UDP sockets. |

| `-l` | Displays listening sockets. |

| `-p` | Displays associated processes. |

| `-e` | Displays extended socket information. |

| `-n` | Displays numerical addresses and port numbers. |



\### 3.5 Collected Evidence



\*\*Evidence ID: ACT-002-01 – Ubuntu Listening Network Ports\*\*



!\[Ubuntu Listening Network Ports](11-Screenshots-and-Evidence/ACT-002-Ubuntu-Security-Baseline/ACT-002-01-Listening-Ports.png)



\[View Original Screenshot](11-Screenshots-and-Evidence/ACT-002-Ubuntu-Security-Baseline/ACT-002-01-Listening-Ports.png)



\### 3.6 Results and Observations



The command identified the following listening services:



| Protocol | Port | Service / Process | Observed Configuration |

|---|---:|---|---|

| TCP | 22 | SSH (sshd) | Listening on all IPv4 and IPv6 interfaces. |

| TCP | 80 | NGINX HTTP | Listening on all IPv4 interfaces. |

| TCP | 443 | NGINX HTTPS | Listening on all IPv4 interfaces. |

| TCP/UDP | 53 | systemd-resolved | Bound to the local loopback interface. |

| UDP | 68 | systemd-networkd | DHCP client listening on the NAT interface. |



\*\*Additional observation:\*\*



The Node.js application was not listening on TCP port 3000 during this assessment because its manually started process had been stopped.



When running, the application was configured to bind to `127.0.0.1:3000`, allowing NGINX to communicate with it locally.



\### 3.7 Security Analysis



| Observation | Security Implication | Further Action |

|---|---|---|

| SSH listens on all interfaces. | Remote administration may be accessible through multiple network interfaces, subject to firewall rules. | Review SSH configuration and access restrictions. |

| HTTP listens on port 80. | Unencrypted HTTP requests can reach the web server before redirection. | Verify HTTP-to-HTTPS redirection. |

| HTTPS listens on port 443. | Provides the secure web entry point. | Review TLS configuration and certificate trust. |

| Local DNS resolver is active. | Provides local name resolution. | Confirm it is not unnecessarily exposed. |

| DHCP client is active on NAT interface. | Supports dynamic network configuration. | Verify expected interface configuration. |

| Node.js is not directly listening on port 3000. | The application backend was stopped during this check. | Configure persistent application service management and verify localhost binding. |



\*\*Assessment limitation:\*\* A listening socket does not by itself establish that a service is externally reachable. Firewall rules, routing and network accessibility must also be examined.



\### 3.8 GRC and Auditor Perspective



From a GRC perspective, network service enumeration provides evidence of the server's exposed service footprint.



An auditor or security assessor would consider:



\- Whether each listening service has an authorised business purpose.

\- Whether unnecessary network services are disabled.

\- Whether administrative access is appropriately restricted.

\- Whether web traffic is protected through suitable transport security.

\- Whether network exposure is consistent with documented security requirements.



\### 3.9 ISO/IEC 27001:2022 Control Mapping



| Control | Control Name | Relevance |

|---|---|---|

| A.8.9 | Configuration management | Supports verification of the server's network service configuration. |

| A.8.20 | Networks security | Relevant to network exposure and protection of network services. |

| A.8.21 | Security of network services | Relevant to the security of services operating on the server. |



\*\*Note:\*\* These controls are relevant assessment references, not evidence of compliance or non-compliance by themselves.



\### 3.10 Assessment Conclusion



The initial network service enumeration identified SSH, NGINX HTTP/HTTPS and supporting system network services.



The findings establish a baseline for subsequent firewall, SSH and web server security assessments.



No configuration changes were performed as part of this activity.



\---



\## 4. Future Evidence Entries



The following activities will be documented as evidence is collected.



| Activity ID | Assessment Area | Planned Evidence |

|---|---|---|

| ACT-003 | Firewall Security Assessment | nftables ruleset and traffic policy inspection |

| ACT-004 | SSH Security Assessment | SSH configuration and authentication settings |

| ACT-005 | NGINX Security Assessment | Web server configuration and HTTPS verification |

| ACT-006 | Application Service Management | Node.js service configuration and status |

| ACT-007 | Network Security Investigation | Network connectivity and traffic analysis |



\---



\## 5. Evidence Documentation Standards



All evidence collected during the project should follow these principles:



1\. Each activity must have a unique activity ID.

2\. Screenshots must represent genuine results from the laboratory environment.

3\. Evidence filenames must follow a consistent naming convention.

4\. Each screenshot must have a clear purpose and explanation.

5\. Technical observations must be based on actual collected evidence.

6\. Security implications must be distinguished from confirmed vulnerabilities.

7\. Relevant ISO/IEC 27001:2022 and PCI DSS controls should be mapped where applicable.

8\. No real customer information, credentials or private cryptographic keys should be included.









\---



\*\*Document Status:\*\* In Progress  

\*\*Last Updated:\*\* 19 December 2026

