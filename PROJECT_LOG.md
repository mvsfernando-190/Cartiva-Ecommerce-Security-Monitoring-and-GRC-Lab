# Cartiva Digital Commerce – Project Activity Log

## Project Information

| Item | Details |
|---|---|
| Project | E-Commerce Security Monitoring, Threat Investigation and GRC Assessment Lab |
| Organisation | Cartiva Digital Commerce (Simulated) |
| Primary Environment | VMware Workstation Pro 17 |
| Project Status | In Progress |
| Documentation Approach | Manual First – Automation Learning |

## Activity Log

| Activity ID | Activity | Description | Status | Evidence |
|---|---|---|---|---|
| ACT-001 | Project Establishment | Created the project repository, documentation structure, project plan and scope. | Completed | [View Repository](.) |
| ACT-002 | Ubuntu Security Baseline | Identified listening network services and ports using `ss -tulpen` on Ubuntu Server. | Completed | [Listening Ports](11-Screenshots-and-Evidence/ACT-002-Ubuntu-Security-Baseline/ACT-002-01-Listening-Ports.png) |
| ACT-003 | Firewall Security Assessment | Review Ubuntu nftables rules, traffic policies and NAT configuration. | Planned | Pending |
| ACT-004 | SSH Security Assessment | Review SSH service configuration and remote access security. | Planned | Pending |
| ACT-005 | NGINX Security Assessment | Review web server configuration and HTTPS settings. | Planned | Pending |
| ACT-006 | TLS Certificate Assessment | Inspected the TLS certificate details and tested HTTPS certificate verification. Kali client verification remains pending. | Partially Completed | [ACT-006 Evidence](11-Screenshots-and-Evidence/ACT-006-TLS-Certificate-Assessment/) |
| ACT-007 | Network Configuration Assessment | Reviewed network interfaces, IP addresses, routing and gateway configuration. | Completed | [ACT-007 Evidence](11-Screenshots-and-Evidence/ACT-007-Network-Configuration-Assessment/) |
| ACT-008 | User and Privilege Assessment | Reviewed local user accounts, sudo group membership and administrative privileges. | Completed | [ACT-008 Evidence](11-Screenshots-and-Evidence/ACT-008-User-and-Privilege-Assessment/) |
| ACT-009 | File Permission Assessment | Examined SSH configuration, TLS private key and certificate ownership and permissions. | Completed | [ACT-009 Evidence](11-Screenshots-and-Evidence/ACT-009-File-Permission-Assessment/) |
| ACT-010 | System Updates and Package Assessment | Reviewed available package updates and the currently running kernel version. No updates were installed during the assessment. | Completed | [ACT-010 Evidence](11-Screenshots-and-Evidence/ACT-010-System-Updates-and-Package-Assessment/) |
| ACT-011 | Application Service Assessment | Reviewed the Cartiva Node.js process, runtime, application files, permissions, package configuration and systemd service availability. | Completed | [ACT-011 Evidence](11-Screenshots-and-Evidence/ACT-011-Application-Service-Assessment/) |

### Evidence Management

Technical commands, outputs, security observations and assessment results are documented in `SECURITY_ASSESSMENT_AND_EVIDENCE_REGISTER.md`.

Identified weaknesses and planned or implemented security improvements will be documented separately in `SECURITY_HARDENING_AND_REMEDIATION.md` during the remediation stage.

Screenshots and supporting evidence are maintained in `11-Screenshots-and-Evidence/`.
