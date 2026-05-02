# Privileged Access Enforcement — SSH & Sudo Control

**Lab:** IAMPAM.LAB | **Status:** ✅ Complete | **Completed:** April 2026

---

Domain integration alone does not enforce privileged access — it just makes domain identities available on Linux. Without explicit SSH access restrictions and sudo enforcement, any domain user could potentially log in and escalate privileges. This module closes that gap.

This module enforces centralized privileged access control on RHEL01 and RHELAPP01 using Active Directory group-based authorization, SSH access restriction, and sudo privilege enforcement — while eliminating default local privilege escalation paths that would otherwise bypass the controls.

---

## Systems in Scope

| System | Role | IP Address |
|---|---|---|
| RHEL01 | Core Linux Server | 172.31.100.90 |
| RHELAPP01 | Application Server | 172.31.100.91 |
| DC01 | Domain Controller | 172.31.100.10 |

---

## Control Architecture

```text
Authentication  → Active Directory via SSSD and Kerberos
Authorization   → AD Group — rhel-admins
Access Control  → SSH — AllowGroups rhel-admins
Privilege Control → sudo — /etc/sudoers.d/rhel-admins
```

---

## What Was Built

Full privileged access enforcement across both RHEL systems covering:

- SSH access restricted to members of the `rhel-admins` Active Directory group
- Root login disabled via sshd_config
- Sudo privileges granted exclusively through AD group membership
- Local user privilege escalation eliminated — `localadmin` removed from wheel group
- All direct sudo grants audited and removed
- Enforcement validated through authorized access and denial testing
- Configuration consistent across both RHEL systems

---

## Critical Precheck — AD Group Resolution

Before applying SSH restrictions, AD group resolution was validated to confirm SSSD can resolve the `rhel-admins` group. Applying SSH AllowGroups before this is confirmed will lock out all SSH access.

[ SCREENSHOT: module-03_02_rhel_group_resolution ]

---

## SSH Configuration Backup

SSH configuration was backed up before any changes were applied — providing a recovery path if configuration errors cause a lockout.

[ SCREENSHOT: module-03_03_rhel_sshd_backup_created ]

---

## SSH Hardening

The following controls were applied to `/etc/ssh/sshd_config` on both systems:

- `PermitRootLogin no` — direct root SSH access disabled
- `AllowGroups rhel-admins` — SSH access restricted to AD group members only

[ SCREENSHOT: module-03_04_rhel01_sshd_access_policy ]

---

## SSH Syntax Validation and Service Restart

SSH configuration was validated using `sshd -t` before the service was restarted — preventing lockout from syntax errors.

[ SCREENSHOT: module-03_05_rhel01_sshd_syntax_validation ]

---

## Sudo Privilege Enforcement

Sudo privileges were granted exclusively to the `rhel-admins` AD group via `/etc/sudoers.d/rhel-admins`. Short group names were used — not fully qualified domain names — to align with SSSD normalization configured in Module 02.

This ensures:
- Consistent identity resolution across SSSD, SSH, and sudo
- No group mismatch or authorization failures
- Clean SIEM log correlation
- Alignment with enterprise Linux identity management standards

---

## Local Privilege Escalation Eliminated

The `localadmin` account was removed from the wheel group — eliminating the default local privilege escalation path that would otherwise bypass AD-enforced sudo controls.

---

## Validation — Authorized SSH Access

SSH login was validated for `adm-t1-serveradmin` on both systems confirming authorized AD group members can access the systems.

[ SCREENSHOT: module-03_06_rhel01_ssh_admin_success ]

[ SCREENSHOT: module-03_09_rhelapp01_ssh_admin_success ]

---

## Validation — Authorized Sudo Access

Sudo access was validated for the authorized AD group member confirming privilege escalation works correctly for members of `rhel-admins`.

[ SCREENSHOT: module-03_07_rhel01_sudo_admin_success ]

[ SCREENSHOT: module-03_10_rhelapp01_sudo_admin_success ]

---

## Validation — Non-Admin Sudo Denied

A non-privileged local user attempted sudo and was denied — confirming least privilege enforcement is active and unauthorized privilege escalation is blocked and reported.

[ SCREENSHOT: module-03_08_rhel01_nonadmin_sudo_denied ]

---

## Validation Checklist

- AD group resolves correctly via SSSD ✔
- SSH restricted to rhel-admins group ✔
- Root login disabled ✔
- Sudo privileges granted only via AD group ✔
- Local users denied sudo access ✔
- SSH configuration validated before restart ✔
- Backup configuration present ✔
- Enforcement consistent across both systems ✔

---

## Engineering Notes

- SSH AllowGroups must only be applied after AD group resolution is confirmed — applying it before causes complete SSH lockout
- Fully qualified domain names removed from sudoers to align with SSSD `use_fully_qualified_names = False` setting
- Wheel group access removed from localadmin to eliminate privilege bypass path
- SSH configuration backed up before changes — recovery via Proxmox console if lockout occurs
- Configuration standardized and validated across both RHEL systems

---

## Why This Matters

Without these controls any domain user with network access could SSH into a privileged Linux system and potentially escalate to root through the default wheel group. This module closes every privilege path that is not explicitly authorized through Active Directory group membership — ensuring that privileged Linux access is controlled, auditable, and aligned with the enterprise PAM model.

---

👉 **[View Full Module on GitHub](https://github.com/eespence/RHEL-PRIVILEGED-ACCESS-ENFORCEMENT)**

---

**E.E. Spence — Identity Engineering | IAMPAM.LAB**