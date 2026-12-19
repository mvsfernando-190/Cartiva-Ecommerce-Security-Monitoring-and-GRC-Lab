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
<<<<<<< HEAD
| ACT-003 | Firewall Security Assessment | Review Ubuntu nftables rules, traffic policies and NAT configuration. | Planned | Pending |
| ACT-004 | SSH Security Assessment | Review SSH service configuration and remote access security. | Planned | Pending |
| ACT-005 | NGINX Security Assessment | Review web server configuration and HTTPS settings. | Planned | Pending |
| ACT-006 | TLS Certificate Assessment | Inspected the TLS certificate details and tested HTTPS certificate verification. Kali client verification remains pending. | Partially Completed | [ACT-006 Evidence](11-Screenshots-and-Evidence/ACT-006-TLS-Certificate-Assessment/) |
| ACT-007 | Network Configuration Assessment | Reviewed network interfaces, IP addresses, routing and gateway configuration. | Completed | [ACT-007 Evidence](11-Screenshots-and-Evidence/ACT-007-Network-Configuration-Assessment/) |
| ACT-008 | User and Privilege Assessment | Reviewed local user accounts, sudo group membership and administrative privileges. | Completed | [ACT-008 Evidence](11-Screenshots-and-Evidence/ACT-008-User-and-Privilege-Assessment/) |
| ACT-009 | File Permission Assessment | Examined SSH configuration, TLS private key and certificate ownership and permissions. | Completed | [ACT-009 Evidence](11-Screenshots-and-Evidence/ACT-009-File-Permission-Assessment/) |
| ACT-010 | System Updates and Package Assessment | Reviewed available package updates and the currently running kernel version. No updates were installed during the assessment. | Completed | [ACT-010 Evidence](11-Screenshots-and-Evidence/ACT-010-System-Updates-and-Package-Assessment/) |
| ACT-011 | Application Service Assessment | Reviewed the Cartiva Node.js process, runtime, application files, permissions, package configuration and systemd service availability. | Completed | [ACT-011 Evidence](11-Screenshots-and-Evidence/ACT-011-Application-Service-Assessment/) |
| ACT-012 | SSH Security Hardening | Implemented SSH key-based authentication, disabled password and direct root login, restricted authentication attempts, and disabled unnecessary SSH forwarding. Verified effective configuration, SSH service status and remote access. | Completed | [Hardening Configuration](11-Screenshots-and-Evidence/ACT-012-SSH-Security-Hardening/ssh-hardening-configuration.png) · [Technical Documentation](SECURITY_HARDENING_AND_REMEDIATION.md) |
=======
| ACT-003 | Firewall Security Assessment | Examined Ubuntu nftables rules, traffic policies and NAT configuration. | Completed | [Firewall Ruleset](11-Screenshots-and-Evidence/ACT-003-Firewall-Assessment/ACT-003-01-nftables-Ruleset.png) |
| ACT-004 | SSH Security Assessment | Examined effective SSH configuration, authentication settings and remote access options. | Completed | [SSH Configuration](11-Screenshots-and-Evidence/ACT-004-SSH-Security-Assessment/ACT-004-01-SSH-Configuration.png) |
| ACT-005 | NGINX Security Assessment | Reviewed NGINX site configuration, HTTPS redirection, TLS protocols and reverse proxy settings. | Completed | [NGINX Configuration](11-Screenshots-and-Evidence/ACT-005-NGINX-Security-Assessment/ACT-005-01-NGINX-Site-Configuration.png) |
| ACT-006 | TLS Certificate Assessment | Examined certificate details and tested HTTPS connectivity and certificate verification from Ubuntu. | Completed | [Certificate and HTTPS Verification](11-Screenshots-and-Evidence/ACT-006-TLS-Certificate-Assessment/ACT-006-01-Certificate-and-HTTPS-Verification.png) |
>>>>>>> f26a1dc (ACT completion and SECURITY_ASSESSMENT_AND_EVIDENCE_REGISTER upload)

### Evidence Management

Technical commands, outputs, security observations and assessment results are documented in `SECURITY_ASSESSMENT_AND_EVIDENCE_REGISTER.md`.

<<<<<<< HEAD
Identified weaknesses and planned or implemented security improvements will be documented separately in `SECURITY_HARDENING_AND_REMEDIATION.md` during the remediation stage.

Screenshots and supporting evidence are maintained in `11-Screenshots-and-Evidence/`.
=======
Technical commands, outputs, assessment results and observations are maintained in the Technical Evidence Register and Security Observations Register.

All evidence is collected from the simulated laboratory environment.
>>>>>>> f26a1dc (ACT completion and SECURITY_ASSESSMENT_AND_EVIDENCE_REGISTER upload)
