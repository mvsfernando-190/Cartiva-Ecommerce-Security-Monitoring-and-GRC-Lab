# ACT-012 – SSH Security Hardening

## 1. Objective

Strengthen SSH remote administration security on the Cartiva Ubuntu server by implementing key-based authentication, restricting unnecessary SSH capabilities and preventing unauthorised access.

Kali Linux is used as the SSH client to remotely administer the Ubuntu server through an encrypted SSH connection.

## 2. Initial Assessment

**Command (Ubuntu):**

```bash
sudo sshd -T | grep -E 'permitrootlogin|maxauthtries|pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|permitemptypasswords|x11forwarding|allowtcpforwarding|allowagentforwarding'
```

**Purpose:** Displays the effective SSH configuration.

**Initial output:**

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

**Identified weaknesses:**
- Password authentication was enabled.
- Direct root login using SSH keys was permitted.
- Authentication attempts were higher than the intended limit.
- Unnecessary SSH forwarding capabilities were enabled.

## 3. Remediation

### 3.1 Implement SSH Key-Based Authentication

An Ed25519 key pair was generated on Kali.

**Command (Kali):**

```bash
ssh-keygen -t ed25519
```

**Purpose:** Generates a public/private key pair for SSH authentication.

The generated files were:

- `~/.ssh/id_ed25519` – Private key, retained securely on Kali.
- `~/.ssh/id_ed25519.pub` – Public key, installed on Ubuntu.

The public key was installed using:

```bash
ssh-copy-id sysadmin@192.168.100.20
```

**Purpose:** Installs the Kali public key in Ubuntu's authorised keys list.

Public-key authentication was tested before disabling password authentication:

```bash
ssh -o PreferredAuthentications=publickey -o PasswordAuthentication=no sysadmin@192.168.100.20
```

**Result:** Successful authentication without requesting the Ubuntu account password.

### 3.2 Back Up SSH Configuration

**Command (Ubuntu):**

```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.backup-before-hardening
```

**Purpose:** Creates a backup of the original SSH configuration for recovery.

**Verification:**

```bash
ls -l /etc/ssh/sshd_config.backup-before-hardening
```

**Output:**

```text
-rw-r--r-- 1 root root 3254 Dec 19 18:36 /etc/ssh/sshd_config.backup-before-hardening
```

### 3.3 Resolve Configuration Conflict

During assessment, the following cloud-init configuration was identified:

**Command:**

```bash
sudo cat /etc/ssh/sshd_config.d/50-cloud-init.conf
```

**Output:**

```text
PasswordAuthentication yes
```

Although the main SSH configuration contained `PasswordAuthentication no`, the effective configuration still enabled password authentication.

To manage Cartiva's security settings separately, the following file was created:

`/etc/ssh/sshd_config.d/00-cartiva-hardening.conf`

**Command:**

```bash
sudo nano /etc/ssh/sshd_config.d/00-cartiva-hardening.conf
```

**Implemented configuration:**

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

The `00-` prefix ensures that the Cartiva configuration is read before `50-cloud-init.conf`, allowing the intended settings to take precedence.

The cloud-init configuration was left unchanged.

### 3.4 Purpose of Implemented Settings

| Setting | Purpose |
|---|---|
| `PermitRootLogin no` | Prevents direct root SSH login. |
| `MaxAuthTries 3` | Limits authentication attempts per connection. |
| `PubkeyAuthentication yes` | Enables public-key authentication. |
| `PasswordAuthentication no` | Disables password-based SSH authentication. |
| `KbdInteractiveAuthentication no` | Disables interactive authentication challenges. |
| `PermitEmptyPasswords no` | Prevents authentication using empty passwords. |
| `X11Forwarding no` | Disables unnecessary graphical forwarding. |
| `AllowTcpForwarding no` | Disables SSH TCP tunnelling. |
| `AllowAgentForwarding no` | Prevents SSH agent forwarding. |

These changes reduce unnecessary SSH capabilities and follow the principle of least privilege.

## 4. Verification

### 4.1 Validate Configuration Syntax

**Command:**

```bash
sudo sshd -t
```

**Purpose:** Checks the SSH configuration for syntax errors.

**Result:** No errors were reported.

### 4.2 Verify Effective Configuration

**Command:**

```bash
sudo sshd -T | grep -E 'permitrootlogin|maxauthtries|pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|permitemptypasswords|x11forwarding|allowtcpforwarding|allowagentforwarding'
```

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

**Result:** All nine SSH settings showed the intended effective values.

### 4.3 Reload SSH Service

**Command:**

```bash
sudo systemctl reload ssh
```

**Purpose:** Applies the updated SSH configuration without deliberately terminating existing sessions.

**Verification command:**

```bash
sudo systemctl status ssh --no-pager
```

**Actual output (relevant lines):**

```text
Active: active (running)
ExecReload=/usr/sbin/sshd -t (code=exited, status=0/SUCCESS)
ExecReload=/bin/kill -HUP $MAINPID (code=exited, status=0/SUCCESS)
```

**Result:** SSH reloaded successfully and remained active.

### 4.4 Test Remote Authentication

**Command (Kali):**

```bash
ssh sysadmin@192.168.100.20
```

**Result:** Successfully connected to Ubuntu without being prompted for the account password, confirming that public-key authentication remained operational after hardening.

## 5. Security Outcome

The SSH hardening activity achieved the following:

- Implemented Ed25519 public-key authentication.
- Disabled password-based SSH authentication.
- Prevented direct root SSH login.
- Reduced authentication attempts from six to three.
- Disabled unnecessary SSH forwarding capabilities.
- Resolved the cloud-init configuration precedence issue.
- Verified the effective SSH configuration and service status.
- Confirmed successful remote access after remediation.

### ISO/IEC 27001:2022 Mapping

| Control | Relevance |
|---|---|
| A.8.5 – Secure authentication | SSH public-key authentication and restricted password access. |
| A.8.9 – Configuration management | Controlled SSH configuration changes and effective configuration verification. |
| A.8.2 – Privileged access rights | Restriction of direct root SSH access. |
| A.8.20 – Networks security | Secure remote administration through SSH. |

These mappings indicate relevant security control areas; they do not represent formal compliance certification.

## 6. Evidence

**ACT-012 – SSH Security Hardening**

| Evidence ID | Description | Evidence |
|---|---|---|
| EVD-012-01 | Implemented SSH hardening configuration | [View SSH Hardening Configuration](11-Screenshots-and-Evidence/ACT-012-SSH-Security-Hardening/ssh-hardening-configuration.png) |

The screenshot shows the contents of `/etc/ssh/sshd_config.d/00-cartiva-hardening.conf`.

All other verification evidence, including effective SSH settings, configuration syntax validation, service status and successful public-key authentication, is documented through commands and actual outputs in this report.

**Activity Status:** Completed.



**Activity Status:** Completed.
