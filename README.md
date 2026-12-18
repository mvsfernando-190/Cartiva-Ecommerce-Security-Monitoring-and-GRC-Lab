# Cartiva Digital Commerce
## E-Commerce Security Monitoring, Threat Investigation and GRC Assessment Lab

**Project Status:** In Progress  
**Project Type:** Practical Cybersecurity and Governance, Risk & Compliance (GRC) Lab  
**Environment:** Isolated Virtual Lab  
**Primary Platform:** VMware Workstation Pro

---

## 1. Project Overview

Cartiva Digital Commerce is a simulated e-commerce environment developed to explore practical cybersecurity operations, security monitoring, vulnerability assessment, threat investigation and Governance, Risk & Compliance (GRC).

The project combines a custom e-commerce application with a dedicated security testing environment, a Security Information and Event Management (SIEM) platform, and structured security assessment documentation.

The objective is to understand how security weaknesses can be identified, investigated, monitored, remediated and evaluated against recognised cybersecurity frameworks.

This is a self-directed practical learning project. It is not a production deployment, formal security audit, PCI DSS certification assessment or ISO/IEC 27001 certification audit.

## 2. Project Objectives

- Assess and improve Linux server security.
- Investigate network and web application security.
- Deploy OWASP Juice Shop as a controlled vulnerable testing environment.
- Perform vulnerability assessments and document findings.
- Implement and evaluate authentication and access control measures.
- Configure Wazuh for security monitoring and detection.
- Investigate security events and analyse supporting evidence.
- Map relevant observed activities to MITRE ATT&CK.
- Develop a structured GRC assessment workbook.
- Assess relevant requirements from PCI DSS v4.0.1.
- Map relevant controls to ISO/IEC 27001:2022.
- Produce a technical assessment report and GitHub portfolio.

## 3. Lab Architecture

The environment uses three virtual machines:

| Virtual Machine | Purpose |
|---|---|
| Kali Linux | Security testing and investigation |
| Ubuntu Server | Cartiva application, NGINX and network services |
| Wazuh Server | Centralised security monitoring and detection |

### Network Configuration

| System | Hostname | Lab Network IP |
|---|---|---|
| Kali Linux | cartiva-kali | 192.168.100.10 |
| Ubuntu Server | cartiva-ubuntu | 192.168.100.20 |
| Wazuh Server | wazuh-server | 192.168.100.30 |

The lab uses an isolated VMware host-only network and an Ubuntu NAT-connected interface for controlled connectivity.

### Application Environment

The Cartiva application uses:

- Node.js
- Express.js
- SQLite
- NGINX
- HTTPS/TLS

OWASP Juice Shop will be deployed separately as an intentionally vulnerable application for authorised security testing.

## 4. Tools and Technologies

| Category | Technologies |
|---|---|
| Virtualisation | VMware Workstation Pro |
| Security Testing | Kali Linux |
| Server Platform | Ubuntu Server |
| Web Server / Reverse Proxy | NGINX |
| Application Backend | Node.js, Express.js |
| Database | SQLite |
| SIEM | Wazuh |
| Vulnerable Application | OWASP Juice Shop |
| Security Framework | MITRE ATT&CK |
| Web Security Guidance | OWASP |
| GRC Documentation | Microsoft Excel |
| Data Visualisation | Microsoft Power BI |
| Version Control | Git and GitHub |
| Assessment Frameworks | PCI DSS v4.0.1, ISO/IEC 27001:2022 |

## 5. Project Workstreams

1. Server security assessment and hardening.
2. Network security investigation.
3. OWASP Juice Shop deployment and testing.
4. Web application security assessment.
5. Authentication and security control implementation.
6. Vulnerability assessment and remediation.
7. Wazuh monitoring and detection configuration.
8. Security event investigation.
9. MITRE ATT&CK mapping.
10. GRC risk and control assessment.
11. PCI DSS and ISO/IEC 27001 control mapping.
12. Technical documentation and final reporting.

## 6. GRC Deliverables

The project will include a structured GRC workbook containing:

- Asset Inventory
- Risk Assessment Register
- Vulnerability Register
- Security Findings Register
- Control Assessment
- Evidence Register
- Risk Treatment Plan
- PCI DSS Mapping
- ISO/IEC 27001:2022 Annex A Mapping
- MITRE ATT&CK Mapping
- Remediation Tracking

Selected assessment data may also be used to develop Power BI dashboards.

## 7. Repository Structure

```text
Cartiva-Ecommerce-Security-Monitoring-and-GRC-Lab/
│
├── README.md
├── PROJECT_PLAN.md
├── PROJECT_LOG.md
├── .gitignore
│
├── 01-Architecture/
├── 02-Server-Security/
├── 03-Network-Security/
├── 04-OWASP-Juice-Shop/
├── 05-Web-Application-Security/
├── 06-Vulnerability-Assessment/
├── 07-Wazuh-Monitoring/
├── 08-Threat-Investigation/
├── 09-MITRE-ATTACK/
├── 10-GRC-Assessment/
├── 11-Screenshots-and-Evidence/
└── 12-Final-Report/
```

## 8. Scope and Limitations

- All security testing will be restricted to the authorised virtual lab.
- No real customer or payment information will be used.
- Vulnerability simulations will be controlled and documented.
- Security findings will be supported by evidence.
- PCI DSS and ISO/IEC 27001 mappings are educational assessment exercises, not certification claims.
- The project will distinguish between simulated findings, validated findings and remediated findings.

## 9. Project Documentation

- `PROJECT_PLAN.md` – Detailed project stages and activities.
- `PROJECT_LOG.md` – Chronological record of practical work.
- Git commit history – Version-controlled project development and documentation.

## 10. Project Status

**Current stage:** Initial security assessment.

Infrastructure, the Cartiva application, HTTPS deployment and initial Wazuh agent integration have been established.

The remaining cybersecurity assessment, monitoring, investigation and GRC activities are in progress.

---

*Cartiva Digital Commerce – Practical Cybersecurity, Threat Investigation and GRC Learning Lab.*
