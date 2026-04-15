← [Back to Main README](../README.md)

![Red Hat Enterprise Linux](https://img.shields.io/badge/RHEL-9-red?style=flat\&logo=redhat\&logoColor=white)
![PAM](https://img.shields.io/badge/Privileged_Access_Management-red?style=flat)
![Splunk](https://img.shields.io/badge/Splunk-Enterprise-000000?style=flat\&logo=splunk\&logoColor=white)

**Status:** ✅ Complete

# rhel-threat-model.md — IAMPAM.LAB

**Author:** Edward E. Spence
**Lab:** IAMPAM.LAB
**Repo:** RHEL-PRIVILEGED-ACCESS-ENFORCEMENT
**Version:** 1.1
**Last Updated:** 2026-04-08

---

## 1. Purpose of the Threat Model

This document defines the **threat model for RHEL enforcement systems** within the IAMPAM.LAB environment. It identifies key threats, attack paths, and mitigations related to identity-based access, privileged operations, and system-level enforcement.

---

## 2. Threat Model Overview

The RHEL enforcement layer is responsible for executing access control decisions defined by IAM and PAM systems. As such, it is a **high-value target** for attackers attempting to gain or escalate privileged access.

```text id="2x9c7k"
Threat Actor → Credential Access → SSH Access → Privilege Escalation → Persistence → Lateral Movement
```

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

## 4. Assets to Protect

| Asset                      | Description                          |
| -------------------------- | ------------------------------------ |
| Administrative Credentials | AD accounts with privileged access   |
| RHEL Systems               | Enforcement hosts controlling access |
| Sudo Privileges            | Mechanism for privilege escalation   |
| Audit Logs                 | Forensic record of activity          |
| SIEM Data                  | Centralized detection and monitoring |

---

## 5. Threat Categories

### 5.1 Credential Theft

**MITRE ATT&CK:** T1003

**Threat:**
Attackers obtain valid credentials through phishing, keylogging, or memory scraping.

**Impact:**
Unauthorized SSH access to RHEL systems.

**Mitigation:**
• Kerberos-based authentication
• No local account authentication
• Privileged access restricted to AD groups

---

### 5.2 Unauthorized SSH Access

**MITRE ATT&CK:** T1021

**Threat:**
Attackers attempt to access systems using compromised or unauthorized accounts.

**Attack Path:**

```text id="k8n4pz"
Attacker → SSH → RHEL → Attempt Access
```

**Mitigation:**
• SSH restricted via `AllowGroups rhel-admins`
• Root login disabled
• Identity-based access control

**Operational Consideration**

SSSD misconfiguration or identity resolution failure can impact SSH access enforcement.

Reference:
`runbooks/incident-review-sssd-identity-resolution.md`

---

### 5.3 Privilege Escalation

**MITRE ATT&CK:** T1078

**Threat:**
User attempts to elevate privileges beyond authorized level.

**Attack Path:**

```text id="q3d7fm"
User → sudo → Unauthorized Command Execution
```

**Example:**

```bash id="y2n8v1"
sudo useradd hacked_user
```

**Mitigation:**
• sudo restricted to `rhel-admins`
• Removal of localadmin from wheel group
• No direct root access

---

### 5.4 Lateral Movement

**MITRE ATT&CK:** T1021

**Threat:**
Compromised credentials used to access multiple systems.

**Attack Path:**

```text id="v9r6tx"
Compromised User → SSH → RHEL01 → RHELAPP01
```

**Current State**

Access is identity-based and **not source-restricted**. Users in `rhel-admins` can authenticate from any system.

**Mitigation (Current vs Target)**

• Current:

* Identity-based access control (SSSD + AD)

• Target (Enterprise Model):

* PAW (MGMT01) enforced administrative access
* firewalld restrictions
* Network segmentation
* SSH Match Address configuration

---

### 5.5 Persistence Mechanisms

**MITRE ATT&CK:** T1136

**Threat:**
Attackers maintain access after initial compromise.

**Examples:**
• Unauthorized user creation
• Backdoor services
• Scheduled tasks

**Mitigation:**
• auditd monitoring of identity changes
• Splunk detection of suspicious activity
• Regular review of system accounts

---

### 5.6 Log Tampering or Evasion

**MITRE ATT&CK:** T1562

**Threat:**
Attackers attempt to disable logging or remove evidence.

**Mitigation:**
• auditd captures low-level events
• Logs forwarded to Splunk (centralized)
• SIEM retains independent log copy

---

## 6. MITRE ATT&CK Mapping Summary

| Threat                  | Technique |
| ----------------------- | --------- |
| Credential Theft        | T1003     |
| Unauthorized SSH Access | T1021     |
| Privilege Escalation    | T1078     |
| Lateral Movement        | T1021     |
| Persistence             | T1136     |
| Log Tampering           | T1562     |

---

## 7. Detection Capabilities

| Activity                | Detection Method          |
| ----------------------- | ------------------------- |
| Failed sudo attempts    | Splunk (linux_secure)     |
| Command execution       | auditd (execve)           |
| Identity changes        | auditd (identity_changes) |
| Authentication activity | /var/log/secure           |

### Example Detection Query

```spl id="r5n8kp"
index=* host="rhel01.iampam.lab" sourcetype=linux_secure sudo
```

---

## 8. Residual Risks

• SSH not restricted by source system
• Credential compromise enables access
• Limited host-based segmentation
• No MFA implemented in lab environment

### MFA Consideration (Enterprise Context)

In a production environment, MFA could be implemented using:

• SSSD with smart card authentication
• RADIUS-based MFA integration
• Conditional access policies via identity provider

These controls would significantly reduce the risk of credential-based attacks.

---

## 9. Trust Boundaries

| Boundary            | Description                     |
| ------------------- | ------------------------------- |
| Identity Boundary   | Active Directory authentication |
| Access Boundary     | SSH entry point                 |
| Privilege Boundary  | sudo enforcement                |
| Logging Boundary    | auditd                          |
| Monitoring Boundary | Splunk SIEM                     |

---

## 10. Security Design Alignment

This model aligns with:

• Zero Trust Architecture
• NIST 800-53 (AC, AU controls)
• DISA STIG for RHEL
• CIS Linux benchmarks

---

## 11. Companion Documents

For architecture details:
`architecture/rhel-enforcement-architecture.md`

For access flow:
`architecture/rhel-access-flow.md`

For implementation:
`modules/01-rhel-baseline-hardening.md`
`modules/02-ad-integration-sssd-kerberos.md`
`modules/03-privileged-access-enforcement.md`
`modules/04-audit-logging-siem.md`
`modules/05-access-validation-detection.md`

---

## 12. Key Takeaways

• Identity compromise is the primary attack vector
• Privilege escalation is tightly controlled but must be monitored
• Logging and SIEM integration provide visibility
• Enforcement layer is critical to security posture
• Detection validates control effectiveness

---

## 13. Conclusion

The RHEL threat model identifies key risks associated with identity-driven access and privileged operations. By combining identity enforcement, least privilege, audit logging, and SIEM detection, the environment provides strong protection against common attack vectors while maintaining visibility and control.

---

**E.E. Spence — Identity Engineering | IAMPAM.LAB**
