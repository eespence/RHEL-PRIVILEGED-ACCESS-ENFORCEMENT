← [Back to Main README](../README.md)

![Red Hat Enterprise Linux](https://img.shields.io/badge/RHEL-9-red?style=flat\&logo=redhat\&logoColor=white)
![Configuration](https://img.shields.io/badge/Configuration-Files-blue?style=flat)
![Splunk](https://img.shields.io/badge/Splunk-Enterprise-000000?style=flat\&logo=splunk\&logoColor=white)
![Zero Trust](https://img.shields.io/badge/Zero_Trust-Enforced-blue?style=flat)

**Status:** ✅ Complete

# config/README.md — IAMPAM.LAB

**Author:** Edward E. Spence
**Lab:** IAMPAM.LAB
**Repo:** RHEL-PRIVILEGED-ACCESS-ENFORCEMENT
**Version:** 1.1
**Last Updated:** 2026-04-08

---

## 1. Purpose of the Configuration Directory

This directory contains **core system configuration files** used throughout the RHEL Privileged Access Enforcement lab. These files represent the actual configurations applied to enforce identity-based access control, privilege management, audit logging, time synchronization, and SIEM integration.

All configurations are derived from working implementations within the IAMPAM.LAB environment and align with the modules documented in this repository.

---

## 2. Directory Structure

```bash id="v0m8xk"
configs/
├── auditd/
│   └── audit.rules
├── chrony/
│   └── chrony.conf
├── splunk/
│   ├── inputs.conf
│   └── outputs.conf
├── ssh/
│   └── sshd_config
├── sssd/
│   └── sssd.conf
├── sudo/
│   └── rhel-admins
```

---

## 3. Configuration Overview

### 3.1 SSH Configuration

**File:** `ssh/sshd_config`

Defines access control for system entry.

**Key Controls:**

* Root login disabled
* Access restricted to AD group (`rhel-admins`)

```text id="j6vxla"
PermitRootLogin no
AllowGroups rhel-admins
```

---

### 3.2 SSSD Configuration

**File:** `sssd/sssd.conf`

Integrates RHEL systems with Active Directory and provides centralized identity resolution.

**Key Controls:**

* Centralized authentication
* Group-based authorization
* Identity normalization
* Local credential caching

```ini id="pq8bca"
[sssd]
services = nss, pam
domains = iampam.lab

[domain/iampam.lab]
id_provider = ad
access_provider = ad
fallback_homedir = /home/%u
default_shell = /bin/bash
use_fully_qualified_names = False
cache_credentials = True
```

**Operational Note**

This file was directly tied to the identity resolution incident encountered during implementation. Realm join and SSSD reconfiguration can overwrite or alter expected behavior, so this file must be validated after domain integration work.

Reference:
`runbooks/incident-review-sssd-identity-resolution.md`

---

### 3.3 Sudo Policy Configuration

**File:** `sudo/rhel-admins`

Defines privilege escalation rules.

**Key Controls:**

* Least privilege enforcement
* AD group-based administrative access

```text id="jlwm91"
%rhel-admins ALL=(ALL) ALL
```

---

### 3.4 Auditd Configuration

**File:** `auditd/audit.rules`

Defines system-level audit logging rules.

**Key Controls:**

* Identity change tracking
* Command execution logging
* Authentication monitoring

```text id="9n8zg5"
-w /etc/passwd -p wa -k identity_changes
-w /etc/shadow -p wa -k identity_changes
-w /etc/sudoers -p wa -k privilege_changes
-w /var/log/secure -p wa -k auth_logs
-a always,exit -F arch=b64 -S execve -k command_execution
```

---

### 3.5 Splunk Forwarder Configuration

**Files:**

* `splunk/inputs.conf`
* `splunk/outputs.conf`

**Purpose:**
Enables centralized logging and SIEM visibility.

**inputs.conf**

```ini id="isavdj"
[monitor:///var/log/secure]
sourcetype = linux_secure

[monitor:///var/log/audit/audit.log]
sourcetype = linux_audit
```

**outputs.conf**

```ini id="l6h426"
[tcpout]
defaultGroup = default-autolb-group

[tcpout:default-autolb-group]
server = 172.31.100.60:9997
```

---

### 3.6 Chrony Configuration

**File:** `chrony/chrony.conf`

Provides time synchronization required for Kerberos authentication and reliable domain operations.

**Key Controls:**

* Synchronization to domain time source
* Increased acceptable root distance for lab conditions
* Reliable time alignment across Linux hosts

```conf id="54qaku"
server 172.31.100.10 iburst
maxdistance 16.0

driftfile /var/lib/chrony/drift
rtcsync
```

**Engineering Note**

The `maxdistance 16.0` setting was required in this environment to stabilize time synchronization under lab conditions. This is not a standard enterprise default, but it was necessary to maintain reliable Kerberos authentication and prevent time-based access failures.

---

## 4. Firewall Handling

Firewall rules are enforced through `firewall-cmd` during system configuration and are not represented here as a dedicated static configuration file.

Examples include:

* SSH service allowance
* Interface and zone controls
* Access restrictions aligned with system role

For this repository, firewall enforcement is documented operationally in the module files rather than maintained as a standalone config artifact.

---

## 5. Relationship to Modules

Each configuration file directly supports implementation steps in the module series:

| Module    | Configuration                              |
| --------- | ------------------------------------------ |
| Module 01 | chrony.conf, firewall operational settings |
| Module 02 | sssd.conf                                  |
| Module 03 | sshd_config, rhel-admins                   |
| Module 04 | audit.rules, inputs.conf, outputs.conf     |
| Module 05 | Validation of all configurations           |

---

## 6. Operational Notes

• All configurations reflect **short-name identity format** (`use_fully_qualified_names = False`)
• Configurations are **intentionally minimal** to highlight core enforcement logic
• Files are structured for **readability and reproducibility**
• These configurations represent **lab-validated working states**, not default templates
• Splunk Universal Forwarder persistence is handled through boot-start registration
• Kerberos reliability depends on correct chrony synchronization

---

## 7. Security Considerations

• SSH access is identity-based and not source-restricted
• Privilege escalation is controlled through sudo group enforcement
• Audit logging provides full traceability of system activity
• Centralized logging ensures detection and visibility
• Time drift can break Kerberos authentication and indirectly impact access enforcement

---

## 8. Usage Guidance

These configuration files can be:

• Applied manually to RHEL systems
• Used as reference for automation (Ansible, scripting)
• Reviewed for understanding IAM/PAM enforcement mechanisms
• Extended for enterprise-scale deployments

---

## 9. Key Takeaways

• Configuration files represent the **enforcement layer of IAM/PAM**
• Identity integration drives access decisions
• Privilege escalation is tightly controlled
• Logging and SIEM integration provide visibility
• Time synchronization is foundational to identity reliability
• Clean configuration design improves security and maintainability

---

## 10. Conclusion

The configuration directory provides a **practical implementation layer** for the RHEL Privileged Access Enforcement lab. These files demonstrate how identity, access control, logging, monitoring, and time synchronization are enforced at the system level, supporting a secure and observable environment aligned with enterprise IAM/PAM practices.

---

**E.E. Spence — Identity Engineering | IAMPAM.LAB**
 