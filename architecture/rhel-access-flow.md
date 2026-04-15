← [Back to Main README](../README.md)

![Red Hat Enterprise Linux](https://img.shields.io/badge/RHEL-9-red?style=flat\&logo=redhat\&logoColor=white)
![PAM](https://img.shields.io/badge/Privileged_Access_Management-red?style=flat)
![Splunk](https://img.shields.io/badge/Splunk-Enterprise-000000?style=flat\&logo=splunk\&logoColor=white)

**Status:** ✅ Complete

# rhel-access-flow.md — IAMPAM.LAB

**Author:** Edward E. Spence
**Lab:** IAMPAM.LAB
**Repo:** RHEL-PRIVILEGED-ACCESS-ENFORCEMENT
**Version:** 1.1
**Last Updated:** 2026-04-08

---

## 1. Purpose of the Access Flow

This document defines the **end-to-end access flow** for RHEL systems within the IAMPAM.LAB environment. It demonstrates how identity authentication, authorization, privileged access enforcement, audit logging, and SIEM detection operate together to control and monitor system access.

---

## 2. High-Level Access Flow

```text id="q1t8yv"
User → MGMT01 → SSH → RHEL (SSSD → Active Directory) → sudo → Command Execution → auditd → Splunk
```

This flow represents the full lifecycle of access from identity authentication to detection.

---

## 3. Systems and Components

| Component               | Role                                          |
| ----------------------- | --------------------------------------------- |
| MGMT01                  | Privileged Access Workstation (PAW)           |
| CLIENT01                | Non-privileged workstation                    |
| RHEL01 / RHELAPP01      | Enforcement systems                           |
| Active Directory (DC01) | Identity provider                             |
| SSSD                    | Identity resolution and authentication bridge |
| SSH                     | Controlled entry point                        |
| sudo                    | Privilege enforcement                         |
| auditd                  | Local audit logging                           |
| Splunk (SIEM01)         | Centralized monitoring and detection          |

---

## 4. Authentication Flow (Identity Validation)

1. User initiates SSH connection from MGMT01:

```bash id="e8d3mr"
ssh adm-t1-serveradmin@rhel01.iampam.lab
```

2. RHEL forwards authentication request to SSSD
3. SSSD communicates with Active Directory using Kerberos
4. Active Directory validates credentials
5. Authentication success → session established

### Operational Consideration

Following domain join or realm reconfiguration, **sssd.conf may be reset**, which can impact identity resolution and access enforcement. Post-join validation of SSSD configuration is required to ensure correct group resolution and authentication behavior.

Refer to incident documentation:
`runbooks/incident-review-sssd-identity-resolution.md`

### Result

• Centralized identity authentication
• No local account authentication
• Kerberos-based validation enforced

---

## 5. Authorization Flow (Access Control)

1. After authentication, SSSD resolves group membership:

```bash id="zsvv6b"
getent group rhel-admins
```

2. SSH evaluates access policy:

```text id="rjnnq3"
AllowGroups rhel-admins
```

### Engineering Note — Identity Format

Short name format (`rhel-admins`) is used intentionally based on:

```text id="h3bhx5"
use_fully_qualified_names = False
```

If set to True, the configuration would require:

```text
rhel-admins@iampam.lab
```

This behavior aligns with SSSD normalization and ensures consistent identity resolution across SSH and sudo.

3. Access decision:
   • Member of `rhel-admins` → Access granted
   • Not a member → Access denied

### Result

• Access controlled through Active Directory
• No static local authorization rules
• Identity-driven access enforcement

---

## 6. Privilege Enforcement Flow (sudo)

1. User executes privileged command:

```bash id="v3o8cv"
sudo whoami
```

2. sudo checks:

```text id="g4m6yo"
/etc/sudoers.d/rhel-admins
```

3. Policy applied:

```text id="4fg4v6"
%rhel-admins ALL=(ALL) ALL
```

### Engineering Note — Identity Format Consistency

Short name format is used for sudo to match SSSD configuration:

```text
use_fully_qualified_names = False
```

Using fully qualified names would be required if this setting were enabled, otherwise sudo authorization would fail.

4. Enforcement:
   • Authorized → Privilege granted
   • Unauthorized → Privilege denied

Example failure:

```text id="h4l3t1"
localadmin is not in the sudoers file
```

### Result

• Least privilege enforced
• Root login disabled
• Privilege escalation controlled

---

## 7. Unauthorized Access Scenario (Enforcement Validation)

1. User logs in as non-privileged account:

```bash id="r8v9b6"
localadmin
```

2. Attempts privilege escalation:

```bash id="l9b3hm"
sudo useradd test_user
```

3. System response:

```text id="gcv9w2"
localadmin is not in the sudoers file
```

### Result

• Privilege escalation blocked
• Enforcement validated
• Event logged for detection

---

## 8. Audit Logging Flow (auditd)

1. Command executed:

```bash id="vbhz7h"
sudo useradd audit_test
```

2. auditd captures:
   • execve (command execution)
   • File modification (/etc/passwd)

3. Events tagged:

```text id="d7s8vj"
identity_changes
command_execution
```

4. Logs stored:

```bash id="mj2k5v"
/var/log/audit/audit.log
```

### Result

• Full traceability of system activity
• Low-level (syscall) visibility
• Supports forensic analysis

---

## 9. Log Forwarding Flow (Splunk)

1. Splunk Universal Forwarder monitors:

```text id="h7l8bc"
/var/log/audit/audit.log
/var/log/secure
```

2. Logs forwarded to:

```text id="k4v9rz"
172.31.100.60:9997
```

3. Indexed as:

```spl id="t7q4me"
sourcetype=linux_audit
sourcetype=linux_secure
```

### Engineering Note — Persistence

The Splunk Universal Forwarder is configured for persistence using:

```bash id="k6d2za"
sudo /opt/splunkforwarder/bin/splunk enable boot-start -systemd-managed 1 -user root
```

This ensures log forwarding continues after system reboot.

### Result

• Centralized logging
• Real-time ingestion
• Persistent forwarding across reboots

---

## 10. Detection Flow (SIEM Validation)

Example detection query:

```spl id="4m2xtb"
index=* host="rhel01.iampam.lab" sourcetype=linux_secure sudo
```

Detection event:

```text id="s4l7kp"
localadmin : user NOT in sudoers
```

### Result

• Privilege escalation attempt detected
• User and command context visible
• Enables investigation and response

---

## 11. End-to-End Flow Summary

| Stage                 | Control                     |
| --------------------- | --------------------------- |
| Authentication        | Active Directory (Kerberos) |
| Authorization         | AD Group (rhel-admins)      |
| Access Control        | SSH (AllowGroups)           |
| Privilege Enforcement | sudo                        |
| Logging               | auditd                      |
| Forwarding            | Splunk Universal Forwarder  |
| Detection             | Splunk SIEM                 |

---

## 12. Security Considerations

• SSH access is identity-based, not source-restricted
• Credential compromise could enable lateral movement
• Additional controls may include:

* firewalld restrictions
* PAM host restrictions
* Strict PAW enforcement

Related operational scenario:
`runbooks/incident-review-sssd-identity-resolution.md`

---

## 13. Key Takeaways

• Identity is the control plane
• Enforcement occurs at the system level
• Privilege is granted, not assumed
• All activity is logged and observable
• Detection validates enforcement

---

## 14. Conclusion

The RHEL access flow demonstrates how identity authentication, access control, privilege enforcement, audit logging, and SIEM detection function as a unified system. This model ensures all access is controlled, traceable, and observable, aligning with enterprise IAM/PAM and Zero Trust principles.

---

**E.E. Spence — Identity Engineering | IAMPAM.LAB**
