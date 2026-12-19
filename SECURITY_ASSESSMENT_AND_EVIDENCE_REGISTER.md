# Cartiva Digital Commerce – Security Assessment and Evidence Register

## 1. Document Information

| Item | Details |
|---|---|
| Project | E-Commerce Security Monitoring, Threat Investigation and GRC Assessment Lab |
| Organisation | Cartiva Digital Commerce (Simulated) |
| Document | Security Assessment and Evidence Register |
| Primary Framework | ISO/IEC 27001:2022 |
| Supporting Frameworks | PCI DSS v4.0.1, NIST guidance |
| Project Status | In Progress |
| Documentation Approach | Manual First – Automation Learning |

## 2. Purpose

This register documents the security baseline assessment of the Cartiva laboratory environment.

It records the commands used, evidence collected, actual security observations and areas requiring further review.

The findings will provide a baseline for the later hardening and remediation stage.

> **Scope note:** This is an educational assessment conducted in a simulated environment. It is not a formal ISO/IEC 27001 certification audit or PCI DSS assessment.

---

# 3. Security Assessment Activities

## ACT-002 – Ubuntu Listening Ports Assessment

**Purpose:** Identify active network services, listening ports and associated processes on the Ubuntu server.

**Command:**
```bash
sudo ss -tulpen
```

**Command breakdown:**
- `ss` – Displays socket information.
- `-t` – TCP sockets.
- `-u` – UDP sockets.
- `-l` – Listening sockets.
- `-p` – Associated processes.
- `-e` – Extended information.
- `-n` – Numerical addresses and ports.

**Evidence:**

![ACT-002 Listening Ports](11-Screenshots-and-Evidence/ACT-002-Ubuntu-Security-Baseline/ACT-002-01-Listening-Ports.png)

**Security observations:**

| Observation | Result |
|---|---|
| SSH | TCP 22 listening on all IPv4 and IPv6 interfaces. |
| NGINX HTTP | TCP 80 listening on all IPv4 interfaces. |
| NGINX HTTPS | TCP 443 listening on all IPv4 interfaces. |
| Local DNS | TCP/UDP 53 bound to loopback. |
| DHCP | UDP 68 listening on the NAT interface. |
| Node.js | Port 3000 was not listening because the application process was stopped. |

**Assessment:** The required SSH and NGINX services were identified. Listening on all interfaces requires consideration alongside firewall rules and network exposure.

**Next action:** Review service exposure and restrict access to only required services and interfaces where appropriate.

**ISO/IEC 27001:2022:** A.8.9 – Configuration management; A.8.20 – Networks security; A.8.21 – Security of network services.

---

## ACT-003 – Firewall Security Assessment

**Purpose:** Examine existing firewall rules, traffic policies and network address translation.

**Command:**
```bash
sudo nft list ruleset
```

**Command breakdown:**
- `nft` – Displays nftables configuration.
- `list` – Requests the current configuration.
- `ruleset` – Displays active firewall tables and chains.

**Evidence:**

![ACT-003 Firewall Ruleset](11-Screenshots-and-Evidence/ACT-003-Firewall-Assessment/ACT-003-01-nftables-Ruleset.png)

**Security observations:**

| Component | Observed configuration |
|---|---|
| Input chain | Default policy DROP. |
| Forward chain | Default policy DROP. |
| Output chain | Default policy ACCEPT. |
| ens33 inbound | All traffic accepted through this interface. |
| Forwarding | Traffic from ens33 to ens34 accepted. |
| NAT | Masquerading configured for 192.168.100.0/24 through ens34. |

**Assessment:** Default input and forwarding policies provide a restrictive baseline. However, the broad ens33 acceptance rule and permissive output policy require further review.

**Next action:** Review firewall rules against required services and apply least-privilege traffic policies during remediation.

**ISO/IEC 27001:2022:** A.8.20 – Networks security; A.8.22 – Segregation of networks; A.8.9 – Configuration management.

---

## ACT-004 – SSH Security Assessment

**Purpose:** Examine effective SSH authentication, remote access and administrative settings.

**Command:**
```bash
sudo sshd -T
```

**Command breakdown:**
- `sshd` – OpenSSH server daemon.
- `-T` – Displays the effective SSH configuration.

**Evidence:**

![ACT-004 SSH Configuration](11-Screenshots-and-Evidence/ACT-004-SSH-Security-Assessment/ACT-004-01-SSH-Configuration.png)

**Security observations:**

| Setting | Observed value |
|---|---|
| SSH port | 22 |
| Password authentication | Enabled |
| Public-key authentication | Enabled |
| Root login | without-password |
| Maximum authentication attempts | 6 |
| Empty passwords | Disabled |
| X11 forwarding | Enabled |
| TCP forwarding | Enabled |
| Agent forwarding | Enabled |

**Assessment:** Public-key authentication is available, but password authentication and additional forwarding capabilities remain enabled. These settings require review against the server's administrative requirements.

**Next action:** Review authentication requirements, forwarding permissions and root access. Confirm key-based access before considering any password-authentication changes.

**ISO/IEC 27001:2022:** A.8.2 – Privileged access rights; A.8.5 – Secure authentication; A.8.9 – Configuration management.

---

## ACT-005 – NGINX Configuration Assessment

**Purpose:** Examine the web server's HTTP-to-HTTPS redirection, TLS configuration and reverse proxy settings.

**Command:**
```bash
sudo cat /etc/nginx/sites-available/cartiva
```

**Command breakdown:**
- `cat` – Displays the configuration file.
- `/etc/nginx/sites-available/cartiva` – Cartiva virtual host configuration.

**Evidence:**

![ACT-005 NGINX Configuration](11-Screenshots-and-Evidence/ACT-005-NGINX-Security-Assessment/ACT-005-01-NGINX-Site-Configuration.png)

**Security observations:**

| Setting | Observed configuration |
|---|---|
| HTTP | Port 80 |
| HTTPS | Port 443 |
| HTTP redirection | Redirects requests to HTTPS. |
| TLS protocols | TLS 1.2 and TLS 1.3 |
| Backend | 127.0.0.1:3000 |
| Proxy | HTTP/1.1 |
| Forwarded headers | Host, client IP, forwarded IP and protocol |

**Assessment:** HTTPS redirection and a locally bound application backend are configured. Certificate trust and additional HTTP security settings require separate examination.

**Next action:** Review HTTP security headers, TLS configuration and certificate trust during the relevant assessment and remediation activities.

**ISO/IEC 27001:2022:** A.8.9 – Configuration management; A.8.20 – Networks security.

---

## ACT-006 – TLS Certificate Assessment

**Purpose:** Examine certificate identity, issuer, validity and Subject Alternative Names. Test HTTPS certificate verification.

**Commands:**

Certificate inspection:
```bash
sudo openssl x509 -in /etc/nginx/ssl/cartiva/cartiva-server.crt -noout -subject -issuer -dates -ext subjectAltName
```

HTTPS verification:
```bash
curl -Iv https://cartiva.local
```

**Command breakdown:**
- `openssl x509` – Reads the X.509 certificate.
- `-subject` – Displays certificate identity.
- `-issuer` – Displays the issuing CA.
- `-dates` – Displays validity dates.
- `-ext subjectAltName` – Displays DNS and IP identities.
- `curl -Iv` – Tests HTTPS and displays detailed connection information.

**Evidence:**

![ACT-006 Certificate Assessment](11-Screenshots-and-Evidence/ACT-006-TLS-Certificate-Assessment/ACT-006-01-Certificate-and-HTTPS-Verification.png)

**Security observations:**

| Property | Observed result |
|---|---|
| Certificate subject | Cartiva Digital Commerce, CN=cartiva.local |
| Issuer | Cartiva Local Root CA |
| Validity | 15 December 2026 – 15 December 2027 |
| DNS SAN | cartiva.local |
| IP SAN | 192.168.100.20 |
| Ubuntu HTTPS connection | Server reachable on port 443. |
| Certificate verification | Failed with `unable to get local issuer certificate`. |

**Assessment:** The certificate contains the expected hostname and server IP. However, the Ubuntu client could not establish trust in the issuing CA. This is a client trust verification issue and does not, by itself, establish a server certificate configuration failure.

**Next action:** Complete HTTPS trust verification from Kali and review the CA trust configuration. Do not bypass certificate verification during testing.

**ISO/IEC 27001:2022:** A.8.24 – Use of cryptography; A.8.9 – Configuration management.

**Status:** Partially completed – Kali client verification pending.

---

## ACT-007 – Network Configuration Assessment

**Purpose:** Examine network interfaces, assigned IP addresses, routing and gateway configuration.

**Commands:**
```bash
ip -br addr
ip route
```

**Command breakdown:**
- `ip -br addr` – Displays network interfaces and IP addresses in brief format.
- `ip route` – Displays the routing table.

**Evidence:**

![ACT-007 Network Configuration](11-Screenshots-and-Evidence/ACT-007-Network-Configuration-Assessment/ACT-007-01-Network-Interfaces-and-Routes.png)

**Security observations:**

| Interface | Address | Network |
|---|---|---|
| ens33 | 192.168.100.20/24 | Host-only network |
| ens34 | 192.168.174.132/24 | NAT network |
| Default gateway | 192.168.174.2 | NAT interface |

The Ubuntu server has connectivity to both the isolated laboratory network and the NAT network.

**Assessment:** The dual-interface configuration supports the laboratory's network design. Its routing and firewall rules must be considered together to maintain appropriate network separation.

**Next action:** Review forwarding rules and confirm that access between network segments is limited to required traffic.

**ISO/IEC 27001:2022:** A.8.20 – Networks security; A.8.22 – Segregation of networks.

---

## ACT-008 – User and Privilege Assessment

**Purpose:** Review local user accounts, sudo group membership and administrative privileges.

**Commands:**
```bash
getent passwd sysadmin
getent group sudo
sudo -l
```

**Command breakdown:**
- `getent passwd sysadmin` – Retrieves the sysadmin account entry.
- `getent group sudo` – Displays members of the sudo group.
- `sudo -l` – Displays the current user's permitted sudo privileges.

**Evidence:**

![ACT-008 User and Sudo Privileges](11-Screenshots-and-Evidence/ACT-008-User-and-Privilege-Assessment/ACT-008-01-User-and-Sudo-Privileges.png)

**Security observations:**

| Observation | Result |
|---|---|
| Administrative user | sysadmin |
| Sudo group membership | sysadmin |
| Sudo privileges | `(ALL : ALL) ALL` |
| Empty-password setting | Not assessed by these commands. |

The sysadmin account can execute commands as any user or group through sudo.

**Assessment:** Administrative access is available through a dedicated user account. However, the account has unrestricted sudo privileges, which should be reviewed against least-privilege requirements.

**Next action:** Review whether full administrative privileges are necessary and whether additional administrative accounts or access restrictions are required.

**ISO/IEC 27001:2022:** A.5.15 – Access control; A.5.18 – Access rights; A.8.2 – Privileged access rights.

---

## ACT-009 – File Permission Assessment

**Purpose:** Examine ownership and permissions of important SSH and TLS files.

**Commands:**
```bash
sudo stat -c '%A %a %U:%G %n' /etc/ssh/sshd_config
sudo stat -c '%A %a %U:%G %n' /etc/nginx/ssl/cartiva/cartiva-server.key
sudo stat -c '%A %a %U:%G %n' /etc/nginx/ssl/cartiva/cartiva-server.crt
```

**Command breakdown:**
- `stat` – Displays file metadata.
- `%A` – Symbolic permissions.
- `%a` – Numeric permissions.
- `%U:%G` – Owner and group.
- `%n` – Filename.

**Evidence:**

![ACT-009 File Permissions](11-Screenshots-and-Evidence/ACT-009-File-Permission-Assessment/ACT-009-01-SSH-and-TLS-File-Permissions.png)

**Security observations:**

| File | Owner | Permission | Assessment |
|---|---|---:|---|
| sshd_config | root:root | 644 | Root can modify; other users can read. |
| cartiva-server.key | root:root | 600 | Restrictive access to the private key. |
| cartiva-server.crt | root:root | 644 | Public read access is acceptable for a certificate. |

**Assessment:** The inspected TLS private key has restrictive permissions and is owned by root. The SSH configuration and public certificate permissions are also appropriate for their intended use.

**Next action:** No immediate permission changes identified from these three checks. Review application directory and file permissions separately.

**ISO/IEC 27001:2022:** A.5.15 – Access control; A.8.24 – Use of cryptography.

---

## ACT-010 – System Updates and Package Assessment

**Purpose:** Identify available software updates and record the currently running kernel version.

**Commands:**
```bash
sudo apt list --upgradable
uname -r
```

**Command breakdown:**
- `apt list --upgradable` – Lists packages with available updates.
- `uname -r` – Displays the currently running kernel version.

**Evidence:**

![ACT-010 Pending Package Updates](11-Screenshots-and-Evidence/ACT-010-System-Updates-and-Package-Assessment/ACT-010-01-Pending-Package-Updates.png)

![ACT-010 Running Kernel](11-Screenshots-and-Evidence/ACT-010-System-Updates-and-Package-Assessment/ACT-010-02-Running-Kernel-Version.png)

**Security observations:**

- Multiple package updates were available, including system and security-related components.
- The running kernel version was `5.15.0-208-generic`.
- No package updates were installed during this assessment.

**Assessment:** Pending updates require review. Their presence alone does not confirm that the system has a specific exploitable vulnerability.

**Next action:** Review update requirements, assess package impact and apply approved updates during the remediation stage. Verify the running kernel after any required restart.

**ISO/IEC 27001:2022:** A.8.8 – Management of technical vulnerabilities; A.8.9 – Configuration management.

---

## ACT-011 – Application Service Assessment

**Purpose:** Examine the Cartiva Node.js application process, runtime, application files, permissions and service management configuration.

**Commands:**

Check running Node.js processes:
```bash
ps aux | grep '[n]ode'
```

Check Node.js version and executable:
```bash
node --version
which node
command -v nvm
```

Check application directory permissions:
```bash
ls -ld ~/cartiva-app
```

Inspect application files:
```bash
ls -la ~/cartiva-app
```

Inspect package configuration:
```bash
cat ~/cartiva-app/package.json
```

Check for a dedicated systemd service:
```bash
systemctl list-unit-files --type=service | grep -i cartiva
```

**Command breakdown:**
- `ps aux` – Displays running processes.
- `grep` – Filters matching process information.
- `node --version` – Displays the installed Node.js version.
- `which node` – Displays the Node.js executable path.
- `ls -ld` – Displays directory permissions and ownership.
- `ls -la` – Displays directory contents and file permissions.
- `cat` – Displays package configuration.
- `systemctl list-unit-files` – Lists installed systemd service units.

**Evidence:**

![ACT-011 Node.js Process Assessment](11-Screenshots-and-Evidence/ACT-011-Application-Service-Assessment/ACT-011-01-NodeJS-Process-Assessment.png)

![ACT-011 Node.js Runtime](11-Screenshots-and-Evidence/ACT-011-Application-Service-Assessment/ACT-011-02-NodeJS-and-NVM-Version.png)

![ACT-011 Application Directory Permissions](11-Screenshots-and-Evidence/ACT-011-Application-Service-Assessment/ACT-011-03-Application-Directory-Permissions.png)

![ACT-011 Application File Structure](11-Screenshots-and-Evidence/ACT-011-Application-Service-Assessment/ACT-011-04-Application-File-Structure.png)

![ACT-011 Package Configuration](11-Screenshots-and-Evidence/ACT-011-Application-Service-Assessment/ACT-011-05-NodeJS-Package-Configuration.png)

![ACT-011 Systemd Service Check](11-Screenshots-and-Evidence/ACT-011-Application-Service-Assessment/ACT-011-06-Cartiva-Systemd-Service-Check.png)

**Security observations:**

| Area | Observed result |
|---|---|
| Node.js process | No running process found during the check. |
| Node.js version | v24.24.0 |
| Installation | NVM-managed installation. |
| Application directory | Owned by sysadmin:sysadmin. |
| Directory permissions | 775 – Group write access is enabled. |
| Application files | Mostly owned by sysadmin with 664 permissions. |
| Package configuration | No application start script defined. |
| systemd service | No dedicated Cartiva service unit found. |

The application is manually launched using `node server.js`. The Node.js executable is located under the user's NVM directory.

**Assessment:** The application currently relies on manual startup rather than a dedicated service. Group write permissions on the application directory and files also require review.

**Next action:** Review application file permissions and establish an appropriate service-management configuration during remediation. Account for the NVM-managed Node.js executable when configuring systemd.

**ISO/IEC 27001:2022:** A.8.9 – Configuration management; A.8.15 – Logging; A.8.16 – Monitoring activities.

---

# 4. Baseline Assessment Summary

| Activity | Assessment Area | Current Assessment | Next Stage |
|---|---|---|---|
| ACT-002 | Listening ports | Services identified; interface exposure requires review. | Service exposure review |
| ACT-003 | Firewall | Broad inbound and permissive outbound rules require review. | Firewall least-privilege review |
| ACT-004 | SSH | Password authentication and forwarding options require review. | SSH access hardening |
| ACT-005 | NGINX | HTTPS redirection and reverse proxy configured. | Web server security review |
| ACT-006 | TLS | Certificate details inspected; Ubuntu client trust verification failed. | Complete Kali verification and review CA trust |
| ACT-007 | Network | Dual-interface configuration identified. | Network segmentation review |
| ACT-008 | User privileges | sysadmin has unrestricted sudo privileges. | Privileged access review |
| ACT-009 | File permissions | Inspected SSH and TLS file permissions appear appropriate. | Review remaining application permissions |
| ACT-010 | System updates | Multiple updates available. | Patch assessment and controlled updates |
| ACT-011 | Application service | Manual startup, NVM runtime and group write permissions identified. | Service management and permission review |

---

# 5. Evidence Management

- Screenshots must represent genuine outputs from the Cartiva laboratory.
- Each activity must use a unique activity ID and evidence filename.
- Commands and outputs must be recorded accurately.
- Findings must distinguish observed configurations from confirmed vulnerabilities.
- No real customer data, passwords, credentials or private cryptographic keys should be included in evidence.
- Baseline evidence must be retained for comparison with future remediation results.

## 6. Assessment Status

**Current Stage:** Ubuntu Server Security Baseline Assessment

**Overall Status:** In Progress

The baseline assessment has identified configurations requiring further security review. No remediation changes are documented in this register.

The next stage will address the identified weaknesses, record changes and verify the resulting security improvements.

**Document Last Updated:** 19 December 2026