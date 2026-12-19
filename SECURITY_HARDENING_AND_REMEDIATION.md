# ACT-012 – SSH Security Hardening

## 1. Activity Information

| Item | Details |
|---|---|
| Activity ID | ACT-012 |
| Activity | SSH Security Hardening |
| Target Server | Cartiva Ubuntu Server |
| Operating System | Ubuntu Server 22.04.5 LTS |
| Server IP | 192.168.100.20 |
| SSH Client | Kali Linux |
| SSH Service | OpenSSH |
| Status | Remediation completed; verification successful |

## 2. Objective

The objective of this activity was to strengthen SSH remote administration security on the Cartiva Ubuntu server by:

- Implementing SSH public-key authentication.
- Disabling password-based SSH authentication.
- Preventing direct root login.
- Restricting authentication attempts.
- Disabling unnecessary SSH forwarding capabilities.
- Verifying the effective SSH configuration.
- Confirming that SSH remains operational after applying the changes.

SSH (Secure Shell) provides an encrypted communication channel for remotely accessing and administering the Ubuntu server.

In this lab, Kali Linux acts as the SSH client, while Ubuntu acts as the remote server.

## 3. Initial Security Assessment

The initial SSH assessment identified several settings that required improvement.

### 3.1 Baseline Effective Configuration

**Command:**

```bash
sudo sshd -T | grep -E 'permitrootlogin|maxauthtries|pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|permitemptypasswords|x11forwarding|allowtcpforwarding|allowagentforwarding'
```

**Purpose:**

Displays the effective SSH server configuration rather than relying only on the contents of individual configuration files.

**Actual output:**

```text
maxauthtries 6
permitrootlogin without-password
pubkeyauthentication yes
passwordauthentication yes
kbdinteractiveauthentication no
x11forwarding yes
permitemptypasswords no
allowtcpforwarding yes
allowagentforwarding yes
```

### 3.2 Identified Security Weaknesses

| Setting | Initial Value | Security Concern |
|---|---|---|
| PermitRootLogin | without-password | Direct root login using public keys was still permitted. |
| MaxAuthTries | 6 | Allowed more authentication attempts per connection. |
| PasswordAuthentication | yes | Allowed password-based SSH authentication and increased exposure to password-guessing attacks. |
| PubkeyAuthentication | yes | Already enabled. |
| KbdInteractiveAuthentication | no | Already disabled. |
| X11Forwarding | yes | Allowed unnecessary graphical forwarding. |
| PermitEmptyPasswords | no | Already configured securely. |
| AllowTcpForwarding | yes | Allowed SSH TCP tunnelling. |
| AllowAgentForwarding | yes | Allowed SSH agent forwarding. |

**Security observation:**

The initial configuration permitted several SSH capabilities that were unnecessary for the intended remote administration requirements.

The objective was to reduce the SSH attack surface while retaining secure administrative access.

## 4. Remediation – SSH Key-Based Authentication

### 4.1 Generate an SSH Key Pair on Kali

Before disabling password authentication, an SSH key pair was generated on Kali Linux.

**Command (Kali):**

```bash
ssh-keygen -t ed25519
```

**Purpose:**

Generates an Ed25519 public/private key pair for SSH authentication.

**Actual output:**

```text
Generating public/private ed25519 key pair.

Your identification has been saved in /home/kali/.ssh/id_ed25519
Your public key has been saved in /home/kali/.ssh/id_ed25519.pub

The key fingerprint is:
SHA256:TmORFBrcUprue7Ong/tfThTrqK6K0AuaCQcYD/2IKf8 kali@cartiva-kali
```

### 4.2 Understanding the Generated Keys

| Key | Location | Purpose |
|---|---|---|
| Private key | Kali: `~/.ssh/id_ed25519` | Used by Kali to prove its identity during SSH authentication. |
| Public key | Kali: `~/.ssh/id_ed25519.pub` | Installed on Ubuntu to recognise and authenticate the corresponding Kali client. |

The private key remains on Kali and must never be shared or copied to the Ubuntu server.

The public key is installed on Ubuntu in the authorised keys list.

### 4.3 Install the Public Key on Ubuntu

**Command (Kali):**

```bash
ssh-copy-id sysadmin@192.168.100.20
```

**Purpose:**

Copies the Kali public key to the Ubuntu user's `~/.ssh/authorized_keys` file.

This allows Ubuntu to authenticate the Kali client using the corresponding public key.

**Verification result:**

The subsequent forced public-key authentication test initially produced an unsuccessful result because it was executed from the Ubuntu server itself rather than from Kali.

After returning to Kali and installing the public key, the user successfully established an SSH connection without entering the Ubuntu account password.

### 4.4 Test Public-Key Authentication

**Command (Kali):**

```bash
ssh -o PreferredAuthentications=publickey -o PasswordAuthentication=no sysadmin@192.168.100.20
```

**Purpose:**

Forces SSH to use public-key authentication and prevents password authentication from being used as a fallback.

**Verification result:**

Successful login to Ubuntu was confirmed without requesting the Ubuntu account password.

This established that public-key authentication was working before password authentication was disabled on the server.

## 5. SSH Configuration Backup

Before modifying the SSH configuration, a backup was created.

**Command (Ubuntu):**

```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.backup-before-hardening
```

**Purpose:**

Creates a copy of the original SSH server configuration to support recovery if an incorrect configuration change affects SSH access.

**Verification command:**

```bash
ls -l /etc/ssh/sshd_config.backup-before-hardening
```

**Actual output:**

```text
-rw-r--r-- 1 root root 3254 Dec 19 18:36 /etc/ssh/sshd_config.backup-before-hardening
```

**Result:**

The backup file was successfully created and owned by root.

## 6. SSH Configuration Review and Conflict Identification

### 6.1 Review the Main SSH Configuration

**Command:**

```bash
sudo nano /etc/ssh/sshd_config
```

**Purpose:**

Opens the main SSH server configuration file for reviewing and modifying SSH security settings.

The following settings were identified in the main configuration:

```text
PasswordAuthentication no
PermitEmptyPasswords no
KbdInteractiveAuthentication no
AllowAgentForwarding no
AllowTcpForwarding no
X11Forwarding no
PermitRootLogin no
MaxAuthTries 3
PubkeyAuthentication yes
```

### 6.2 Identify the Cloud-init Configuration

Ubuntu uses cloud-init to automate initial system configuration.

Cloud-init can supply configuration settings for SSH, networking, users and other system components.

The main SSH configuration contained the following directive:

```text
Include /etc/ssh/sshd_config.d/*.conf
```

This allows SSH to load additional configuration files.

**Command:**

```bash
sudo cat /etc/ssh/sshd_config.d/50-cloud-init.conf
```

**Actual output:**

```text
PasswordAuthentication yes
```

### 6.3 Verify the Effective Configuration

Although the main configuration contained the intended security settings, the effective SSH configuration still showed less restrictive values.

This demonstrated that inspecting only the main configuration file was insufficient.

OpenSSH generally uses the first obtained value for each configuration directive. Therefore, configuration file ordering and included settings must be considered.

**Auditor observation:**

The discrepancy between the main configuration and effective SSH configuration demonstrated the importance of validating the settings applied by the running service.

## 7. Implement SSH Hardening

To maintain a clear separation between the original configuration, cloud-init settings and Cartiva security settings, a dedicated SSH configuration file was created.

**Configuration file:**

`/etc/ssh/sshd_config.d/00-cartiva-hardening.conf`

**Command:**

```bash
sudo nano /etc/ssh/sshd_config.d/00-cartiva-hardening.conf
```

**Purpose:**

Creates a dedicated configuration file containing the SSH security settings required for the Cartiva server.

### 7.1 Implemented Configuration

The following configuration was added:

```text
PermitRootLogin no
MaxAuthTries 3
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitEmptyPasswords no
X11Forwarding no
AllowTcpForwarding no
AllowAgentForwarding no
```

The `00-` filename prefix ensures that this configuration file is read before `50-cloud-init.conf`.

This allows the Cartiva settings to take precedence over the cloud-init password authentication setting.

The cloud-init configuration file was left unchanged.

### 7.2 Purpose of Each Security Setting

| Configuration | Implemented Value | Purpose and Security Benefit |
|---|---|---|
| PermitRootLogin | no | Prevents direct SSH login using the root account. Administrators must authenticate using their own accounts and use sudo when privileged access is required. |
| MaxAuthTries | 3 | Limits authentication attempts per connection, reducing opportunities for password or key-guessing attempts. |
| PubkeyAuthentication | yes | Enables public-key authentication for secure remote administration. |
| PasswordAuthentication | no | Disables password-based SSH authentication, reducing exposure to password-guessing and brute-force attacks. |
| KbdInteractiveAuthentication | no | Disables interactive keyboard-based authentication challenges. |
| PermitEmptyPasswords | no | Prevents SSH authentication using accounts with empty passwords. |
| X11Forwarding | no | Disables graphical application forwarding because it is unnecessary for this server administration setup. |
| AllowTcpForwarding | no | Prevents SSH TCP tunnelling, which is not required for the intended administration activities. |
| AllowAgentForwarding | no | Prevents forwarding the SSH authentication agent to remote systems. |

### 7.3 Why These Changes Were Necessary

Leaving unnecessary SSH capabilities enabled can increase the server's attack surface.

For example:

- Allowing direct root login increases exposure of the highest-privileged account.
- Allowing password authentication creates additional opportunities for password-guessing attacks.
- Allowing more authentication attempts increases the number of attempts available per connection.
- Unnecessary forwarding capabilities can provide additional pathways for accessing services or authentication agents.

The implemented configuration follows the principle of least privilege by disabling SSH features that are not required for the Cartiva administration environment.

## 8. Configuration Validation

Before applying the configuration, its syntax and effective values were checked.

### 8.1 SSH Configuration Syntax Test

**Command:**

```bash
sudo sshd -t
```

**Purpose:**

Checks the SSH server configuration for syntax errors before applying changes.

A successful syntax check produces no output.

### 8.2 Verify Effective SSH Settings

**Command:**

```bash
sudo sshd -T | grep -E 'permitrootlogin|maxauthtries|pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|permitemptypasswords|x11forwarding|allowtcpforwarding|allowagentforwarding'
```

**Purpose:**

Displays the effective SSH configuration after processing the main configuration and included configuration files.

**Actual output:**

```text
maxauthtries 3
permitrootlogin no
pubkeyauthentication yes
passwordauthentication no
kbdinteractiveauthentication no
x11forwarding no
permitemptypasswords no
allowtcpforwarding no
allowagentforwarding no
```

**Result:**

All nine settings showed the intended values.

The cloud-init configuration conflict was successfully addressed through the dedicated Cartiva configuration file.

## 9. Apply the Configuration

After confirming the effective settings, the SSH service was reloaded.

**Command:**

```bash
sudo systemctl reload ssh
```

**Purpose:**

Applies the updated SSH configuration without deliberately terminating existing SSH sessions.

### 9.1 Verify SSH Service Status

**Command:**

```bash
sudo systemctl status ssh --no-pager
```

**Actual output (relevant lines):**

```text
● ssh.service - OpenBSD Secure Shell server
Loaded: loaded (/lib/systemd/system/ssh.service; enabled; vendor preset: enabled)
Active: active (running)
Process: 24125 ExecReload=/usr/sbin/sshd -t (code=exited, status=0/SUCCESS)
Process: 24126 ExecReload=/bin/kill -HUP $MAINPID (code=exited, status=0/SUCCESS)
Main PID: 1006 (sshd)
```

Additional service log entries confirmed:

```text
Reloaded OpenBSD Secure Shell server.
Server listening on 0.0.0.0 port 22.
Server listening on :: port 22.
```

**Result:**

The SSH service remained active and the reload completed successfully.

The service reload also executed an SSH configuration syntax check successfully.

## 10. Final SSH Authentication Verification

After reloading the SSH service, a new SSH connection was initiated from Kali.

**Command (Kali):**

```bash
ssh sysadmin@192.168.100.20
```

**Actual verification result:**

The Ubuntu 22.04.5 LTS welcome message appeared and the user successfully accessed the server without being prompted for the Ubuntu account password.

This confirmed that public-key authentication continued to work after password authentication was disabled.

No separate login screenshot was captured. The successful authentication result is documented textually.

## 11. Final Security Configuration Comparison

| SSH Setting | Initial Configuration | Final Configuration |
|---|---|---|
| PermitRootLogin | without-password | no |
| MaxAuthTries | 6 | 3 |
| PubkeyAuthentication | yes | yes |
| PasswordAuthentication | yes | no |
| KbdInteractiveAuthentication | no | no |
| PermitEmptyPasswords | no | no |
| X11Forwarding | yes | no |
| AllowTcpForwarding | yes | no |
| AllowAgentForwarding | yes | no |

## 12. Security Outcome

The SSH hardening activity successfully implemented the following improvements:

- Generated an Ed25519 SSH key pair on Kali.
- Installed the public key on the Ubuntu server.
- Confirmed public-key authentication before disabling password authentication.
- Created a backup of the original SSH configuration.
- Prevented direct root SSH login.
- Reduced the maximum authentication attempts from six to three.
- Disabled password-based SSH authentication.
- Disabled unnecessary SSH forwarding capabilities.
- Resolved the cloud-init configuration precedence issue.
- Verified all nine effective SSH settings.
- Reloaded the SSH service successfully.
- Confirmed that remote SSH access remained operational using public-key authentication.

The private key remains on Kali and was not transferred to or stored on the Ubuntu server.

## 13. ISO/IEC 27001:2022 Mapping

| Control | Control Name | Relevance to This Activity |
|---|---|---|
| A.8.5 | Secure authentication | Implementation of SSH public-key authentication and restriction of password-based remote access. |
| A.8.9 | Configuration management | Management, separation and verification of SSH configuration settings. |
| A.8.2 | Privileged access rights | Restriction of direct root SSH access and use of individual administrative accounts. |
| A.8.20 | Networks security | Protection of remote administration through encrypted SSH communication. |

These mappings demonstrate the relevance of the implemented technical measures to selected ISO/IEC 27001:2022 controls. They do not represent formal compliance certification.

## 14. Auditor Perspective

An auditor or security assessor should not rely solely on the presence of security settings in a configuration file.

The following checks provide stronger evidence:

| Command | What It Demonstrates | Expected Secure Result |
|---|---|---|
| `sudo sshd -T` | Effective SSH configuration | Intended security settings are applied. |
| `sudo sshd -t` | Configuration syntax validation | No configuration errors. |
| `sudo systemctl status ssh --no-pager` | SSH service operational status | Active and running. |
| `sudo cat /etc/ssh/sshd_config.d/00-cartiva-hardening.conf` | Implemented security configuration | All nine intended settings are present. |
| `ssh sysadmin@192.168.100.20` | Remote authentication from Kali | Successful key-based login without an account password prompt. |

**Important assessment lesson:**

A configuration file may contain the correct security settings while the SSH service applies different values because of included configuration files and configuration precedence.

Therefore, effective configuration verification is essential when assessing technical security controls.

## 15. Evidence Management

**Screenshot folder:**

`11-Screenshots-and-Evidence/ACT-012-SSH-Security-Hardening/`

**Screenshot filename:**

`ssh-hardening-verification.png`

**Screenshot evidence:**

The screenshot contains the final effective SSH configuration output from:

```bash
sudo sshd -T | grep -E 'permitrootlogin|maxauthtries|pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|permitemptypasswords|x11forwarding|allowtcpforwarding|allowagentforwarding'
```

The successful Kali-to-Ubuntu SSH login verification is recorded textually in this document.

No screenshot of private-key generation, public-key installation or intermediate inspection commands is required.

**Sensitive information protection:**

Private SSH key contents and authentication passwords must never be included in screenshots, GitHub documentation or shared evidence.

## 16. Activity Conclusion

ACT-012 successfully strengthened SSH remote administration security on the Cartiva Ubuntu server.

Public-key authentication was implemented and verified before password authentication was disabled. The effective SSH configuration was checked, the service was reloaded successfully, and a new remote login from Kali confirmed that administrative access remained operational.

The activity demonstrates practical implementation and verification of secure authentication, privileged access restrictions and secure configuration management within the simulated Cartiva environment.
