← [Back to Main README](../README.md)

![Platform](https://img.shields.io/badge/Platform-RHEL%209-red)
![Domain](https://img.shields.io/badge/Domain-Active%20Directory-blue)
![Access Control](https://img.shields.io/badge/Control-SSH%20%2B%20Sudo-orange)
![Environment](https://img.shields.io/badge/Lab-IAMPAM.LAB-black)

# Module 03 — Linux Privileged Access Control (SSH + Sudo Enforcement)

---

**Module**: 03 - Linux Privileged Access Control (SSH + Sudo Enforcement)
**Status**: ✅ COMPLETE (SSH Access Control, Sudo Enforcement, Privilege Escalation Remediation Confirmed)
**Built by**: Edward E. Spence
**Completed**: April 2026
**Purpose**: Enforce centralized privileged access control on RHEL systems using Active Directory group-based authorization, SSH access restriction, and sudo privilege enforcement while eliminating default local privilege escalation paths within the IAMPAM.LAB environment.

---

## Module Dependencies

• Module 02 complete (SSSD + Kerberos integration verified)
• Domain join successful on RHEL01 and RHELAPP01
• SSSD running and resolving users and groups correctly
• DNS and time synchronization validated
• Administrative AD account available (adm-t1-serveradmin)

---

## 🔐 Control Objectives

• Restrict SSH access to authorized Active Directory users only
• Enforce sudo privileges through AD group membership
• Disable direct root access
• Eliminate local privilege escalation via default Linux configurations
• Ensure consistent enforcement across multiple Linux systems

---

## 🧱 Systems in Scope

| System    | Role               | IP Address    |
| --------- | ------------------ | ------------- |
| RHEL01    | Core Linux Server  | 172.31.100.90 |
| RHELAPP01 | Application Server | 172.31.100.91 |
| DC01      | Domain Controller  | 172.31.100.10 |

---

## 🧠 Architecture Overview

Authentication → Active Directory (SSSD/Kerberos)
Authorization → AD Group (rhel-admins)
Access Control → SSH (AllowGroups)
Privilege Control → sudo (/etc/sudoers.d)

---

# IMPLEMENTATION

---

## Step 01 — Validate AD Group Resolution (CRITICAL PRECHECK)

📍 Run on BOTH systems

```bash
getent group rhel-admins@iampam.lab
```

⚠️ DO NOT PROCEED if no output is returned — SSH access will be locked out if group resolution fails.

![Group Resolution](../screenshots/module-03/module-03_02_rhel_group_resolution.png)

---

## Step 02 — Backup SSH Configuration (MANDATORY)

📍 Run on BOTH systems

```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
ls -l /etc/ssh/sshd_config*
```

⚠️ DO NOT SKIP — Required for recovery if SSH configuration fails.

![SSHD Backup](../screenshots/module-03/module-03_03_rhel_sshd_backup_created.png)

---

## Step 03 — SSH Hardening Configuration

📍 Run on BOTH systems

```bash
sudo vi /etc/ssh/sshd_config
```

Apply:

```text
PermitRootLogin no
AllowGroups rhel-admins
```

![SSH Access Policy](../screenshots/module-03/module-03_04_rhel01_sshd_access_policy.png)

---

## Step 04 — Validate SSH Configuration (MANDATORY — DO NOT SKIP)

📍 Run on BOTH systems

```bash
sudo sshd -t
```

---

## Step 05 — Restart SSH Service

📍 Run on BOTH systems

```bash
sudo systemctl restart sshd
sudo systemctl status sshd
```

![SSHD Validation](../screenshots/module-03/module-03_05_rhel01_sshd_syntax_validation.png)

---

## Step 06 — Configure Sudo Privileges (AD Group Only)

📍 Run on BOTH systems

```bash
sudo visudo -f /etc/sudoers.d/rhel-admins
```

Add:

```text
%rhel-admins ALL=(ALL) ALL
```

### NOTE:

The fully qualified domain format ([rhel-admins@iampam.lab](mailto:rhel-admins@iampam.lab)) was intentionally removed.

SSSD is configured with `use_fully_qualified_names = False`, which normalizes AD identities to short names.

Using short names ensures:
• Consistent identity resolution across SSSD, SSH, and sudo
• Prevents group mismatch and authorization failures
• Improves readability and SIEM log correlation
• Aligns with enterprise Linux identity management standards

Validate and secure:

```bash
sudo visudo -cf /etc/sudoers.d/rhel-admins
sudo chmod 440 /etc/sudoers.d/rhel-admins
```

---

## Step 07 — Remove Default Privilege Escalation (CRITICAL)

📍 Run on BOTH systems

```bash
sudo gpasswd -d localadmin wheel
```

Validate:

```bash
id localadmin
```

Expected:

```text
groups=1000(localadmin)
```

---

## Step 08 — Remove Any Direct Sudo Grants

📍 Run on BOTH systems

```bash
sudo grep -R "localadmin" /etc/sudoers /etc/sudoers.d 2>/dev/null
```

Remove any entries found using visudo.

---

# VALIDATION

---

## Test 01 — SSH Access (Authorized User)

```bash
ssh adm-t1-serveradmin@rhel01
whoami
hostname
```

![RHEL01 SSH Success](../screenshots/module-03/module-03_06_rhel01_ssh_admin_success.png)

---

## Test 02 — Sudo Access (Authorized User)

```bash
sudo whoami
```

![RHEL01 Sudo Success](../screenshots/module-03/module-03_07_rhel01_sudo_admin_success.png)

---

## Test 03 — Sudo Denied (Non-Privileged User)

```bash
su - localadmin
whoami
sudo whoami
```

![RHEL01 Non-Admin Denied](../screenshots/module-03/module-03_08_rhel01_nonadmin_sudo_denied.png)

---

## Test 04 — SSH Access (RHELAPP01)

```bash
ssh adm-t1-serveradmin@rhelapp01
whoami
hostname
```

![RHELAPP01 SSH Success](../screenshots/module-03/module-03_09_rhelapp01_ssh_admin_success.png)

---

## Test 05 — Sudo Access (RHELAPP01)

```bash
sudo whoami
```

![RHELAPP01 Sudo Success](../screenshots/module-03/module-03_10_rhelapp01_sudo_admin_success.png)

---

# 🚨 RECOVERY PROCEDURE (LOCKOUT SCENARIO)

If SSH access is lost:

1. Access system via Proxmox console
2. Restore configuration:

```bash
sudo cp /etc/ssh/sshd_config.bak /etc/ssh/sshd_config
sudo systemctl restart sshd
```

3. Re-test configuration before applying changes again

---

# VALIDATION CHECKLIST

• AD group resolves correctly via SSSD
• SSH restricted to rhel-admins group
• Root login disabled
• Sudo privileges granted only via AD group
• Local users denied sudo access
• SSH configuration validated before restart
• Backup configuration present
• Enforcement consistent across all systems

---

# EXPECTED OUTCOME

RHEL systems enforce privileged access through centralized Active Directory group membership, restrict SSH access to authorized users, and eliminate local privilege escalation paths while maintaining recoverability and consistency across systems.

---

# ENGINEERING NOTES

• SSH access control enforced via AllowGroups
• Sudo privileges controlled via /etc/sudoers.d
• Fully qualified domain names removed to align with SSSD normalization
• Wheel group access removed to eliminate privilege bypass
• Validation steps prevent lockout scenarios
• Configuration standardized across multiple Linux systems

---

# NEXT MODULE

Module 04 — Monitoring, Audit Logging & Privileged Activity Visibility

---

**E.E. Spence — Identity Engineering | IAMPAM.LAB**
