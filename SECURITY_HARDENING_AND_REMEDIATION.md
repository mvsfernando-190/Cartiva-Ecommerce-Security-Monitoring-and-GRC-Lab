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
