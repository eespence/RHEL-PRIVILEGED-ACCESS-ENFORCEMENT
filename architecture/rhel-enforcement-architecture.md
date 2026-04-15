← [Back to Main README](../README.md)

![Red Hat Enterprise Linux](https://img.shields.io/badge/RHEL-9-red?style=flat\&logo=redhat\&logoColor=white)
![PAM](https://img.shields.io/badge/Privileged_Access_Management-red?style=flat)
![Splunk](https://img.shields.io/badge/Splunk-Enterprise-000000?style=flat\&logo=splunk\&logoColor=white)

**Status:** ✅ Complete

# rhel-enforcement-architecture.md — IAMPAM.LAB

**Author:** Edward E. Spence
**Lab:** IAMPAM.LAB
**Repo:** RHEL-PRIVILEGED-ACCESS-ENFORCEMENT
**Version:** 1.1
**Last Updated:** 2026-04-08

---

## 1. Purpose of the Enforcement Architecture

This document defines the **system-level enforcement architecture** for RHEL systems within the IAMPAM.LAB environment. It explains how identity, access control, privilege enforcement, logging, and monitoring components are integrated to enforce secure administrative access.

---

## 2. Architectural Overview

The RHEL enforcement architecture operates as the **execution layer** where identity-based access decisions are enforced at the operating system level.

```text id="m8hz7v"
Active Directory → SSSD → SSH → sudo → auditd → Splunk
```

For operational flow details, refer to:
`architecture/rhel-access-flow.md`

For implementation details, refer to:
`modules/01-rhel-baseline-hardening.md`
`modules/02-ad-integration-sssd-kerberos.md`
`modules/03-privileged-access-enforcement.md`
`modules/04-audit-logging-siem.md`
`modules/05-access-validation-detection.md`

---

## 3. Systems in Scope

| System    | Role                                | IP Address    |
| --------- | ----------------------------------- | ------------- |
| MGMT01    | Privileged Access Workstation (PAW) | 172.31.100.20 |
| CLIENT01  | Non-privileged workstation          | 172.31.100.30 |
| RHEL01    | Primary enforcement host            | 172.31.100.90 |
| RHELAPP01 | Secondary enforcement host          | 172.31.100.91 |
| DC01      | Active Directory Domain Controller  | 172.31.100.10 |
| SIEM01    | Splunk Enterprise SIEM              | 172.31.100.60 |

---

## 4. Core Enforcement Components

### 4.1 Active Directory (Identity Provider)

Active Directory provides centralized identity management and authentication using Kerberos.

**Responsibilities:**
• User authentication
• Group membership (rhel-admins)
• Credential validation

---

### 4.2 SSSD (Identity Bridge)

SSSD connects RHEL systems to Active Directory and enables identity resolution.

**Responsibilities:**
• User lookup and group resolution
• Kerberos integration
• Identity normalization

**Engineering Note**

SSSD is configured with:

```text id="e1l2n4"
use_fully_qualified_names = False
```

Short-name format is used across SSH and sudo. Fully qualified names would be required if this setting were enabled.

---

### 4.3 SSH (Access Entry Point)

SSH acts as the controlled entry point into RHEL systems.

**Configuration:**

```text id="p7t9kx"
PermitRootLogin no
AllowGroups rhel-admins
```

**Responsibilities:**
• Restrict system access
• Enforce identity-based entry
• Block unauthorized users

---

### 4.4 sudo (Privilege Enforcement Layer)

sudo enforces least privilege and controls administrative actions.

**Configuration:**

```text id="w3o2lm"
%rhel-admins ALL=(ALL) ALL
```

**Responsibilities:**
• Grant controlled privilege escalation
• Prevent unauthorized elevation
• Replace direct root access

---

### 4.5 auditd (Audit and Logging Layer)

auditd captures system-level activity and ensures full traceability.

**Responsibilities:**
• Monitor command execution (execve)
• Track identity and file changes
• Generate forensic audit logs

**Audit Rules Configuration:**

```text id="z7k3n8"
-w /etc/passwd -p wa -k identity_changes
-w /etc/shadow -p wa -k identity_changes
-w /etc/sudoers -p wa -k privilege_changes
-w /var/log/secure -p wa -k auth_logs
-a always,exit -F arch=b64 -S execve -k command_execution
```

---

### 4.6 Splunk Universal Forwarder (Log Transport)

The Splunk Universal Forwarder transmits logs to SIEM01.

**Monitored Log Paths:**

```text id="r5g2hq"
/var/log/audit/audit.log
/var/log/secure
```

**Responsibilities:**
• Monitor audit and authentication logs
• Forward logs to SIEM
• Ensure continuous log delivery

**Engineering Note — Persistence**

```bash id="u9k1rd"
sudo /opt/splunkforwarder/bin/splunk enable boot-start -systemd-managed 1 -user root
```

Ensures forwarder persistence across reboots.

---

### 4.7 Splunk (SIEM Layer)

Splunk provides centralized visibility and detection.

**Responsibilities:**
• Log aggregation
• Event correlation
• Detection of suspicious activity

---

## 5. Trust Boundaries

The architecture enforces multiple trust boundaries:

| Boundary            | Description                        |
| ------------------- | ---------------------------------- |
| Identity Boundary   | Active Directory authentication    |
| Access Boundary     | SSH restricted to authorized users |
| Privilege Boundary  | sudo controls escalation           |
| Logging Boundary    | auditd captures activity           |
| Monitoring Boundary | Splunk centralizes visibility      |

Each boundary reduces attack surface and enforces Zero Trust principles.

---

## 6. Administrative Access Path

```text id="v9q3w1"
MGMT01 → SSH → RHEL → sudo → Command Execution
```

**Approved Path:**
• MGMT01 is the authorized administrative origin

**Restricted Path:**
• CLIENT01 is not an approved administrative system

### Enforcement Reality

Access is identity-based, not source-restricted. Users in `rhel-admins` can authenticate from any system.

**Risk:**
Potential lateral movement if credentials are compromised.

**Mitigation Options:**
• firewalld rules
• Network segmentation
• SSH Match Address configuration

---

## 7. Enforcement Model

| Layer             | Enforcement            |
| ----------------- | ---------------------- |
| Identity          | Active Directory       |
| Authentication    | Kerberos               |
| Authorization     | AD Group (rhel-admins) |
| Access Control    | SSH AllowGroups        |
| Privilege Control | sudo                   |
| Logging           | auditd                 |
| Monitoring        | Splunk                 |

---

## 8. Failure and Misconfiguration Considerations

### SSSD Identity Resolution Failure

Improper SSSD configuration can result in:
• Group resolution failure
• SSH access denial
• sudo authorization failure

**Operational Requirement:**
Post-domain join validation must confirm:
• SSSD running
• Group resolution functional
• Kerberos authentication operational

Reference:
`runbooks/incident-review-sssd-identity-resolution.md`

---

## 9. Security Design Principles

• Identity-driven access control
• Least privilege enforcement
• No implicit trust
• Centralized authentication
• Full auditability
• Continuous monitoring

---

## 10. Key Takeaways

• RHEL systems enforce access decisions defined in IAM/PAM layers
• Identity is the primary control mechanism
• Privilege escalation is tightly controlled
• All activity is captured and observable
• Detection validates enforcement effectiveness

---

## 11. Conclusion

The RHEL enforcement architecture demonstrates how identity, access control, privilege enforcement, logging, and monitoring integrate to form a secure and observable system.

For operational flow behavior, refer to:
`architecture/rhel-access-flow.md`

For implementation detail, refer to the module series within the repository.

---

**E.E. Spence — Identity Engineering | IAMPAM.LAB**
