← [Back to Main README](../README.md)

![Platform](https://img.shields.io/badge/Platform-RHEL%209-red)
![Focus](https://img.shields.io/badge/Focus-Access%20Validation-blue)
![Detection](https://img.shields.io/badge/Detection-SIEM-orange)
![Environment](https://img.shields.io/badge/Lab-IAMPAM.LAB-black)

# Module 05 — Access Validation and Detection (Enforcement + SIEM Detection)

---

**Module**: 05 - Access Validation and Detection (Enforcement + SIEM Detection)
**Status**: ✅ COMPLETE (Identity Enforcement, Privilege Control, Audit Logging, SIEM Ingestion, Detection, and Persistence Validation Confirmed)
**Built by**: Edward E. Spence
**Completed**: April 2026
**Purpose**: Validate identity-based access controls, privileged access enforcement, audit logging, and SIEM detection by simulating authorized and unauthorized activity across RHEL systems and confirming full visibility and persistence within the IAMPAM.LAB environment.

---

## 🔗 Module Dependencies

This module requires successful completion of:

* Module 01 — Base System Configuration
* Module 02 — Identity Integration (AD + SSSD)
* Module 03 — Access Control Enforcement (SSH + Sudo)
* Module 04 — Audit and Logging Configuration (auditd + Splunk)

All identity, sudo, auditd, and Splunk forwarder configurations must be operational prior to execution.

---

## 🖥️ Systems in Scope

| System    | Role                                | IP Address    |
| --------- | ----------------------------------- | ------------- |
| MGMT01    | Privileged Access Workstation (PAW) | 172.31.100.20 |
| CLIENT01  | Standard User Workstation           | 172.31.100.30 |
| RHEL01    | Primary Linux Server                | 172.31.100.90 |
| RHELAPP01 | Secondary Linux Server              | 172.31.100.91 |
| SIEM01    | Splunk Enterprise SIEM              | 172.31.100.60 |

---

## 🧠 Module Overview

This module validates that identity and privilege enforcement controls are functioning as designed. It confirms that access is governed by Active Directory group membership, privilege escalation is restricted, all activity is logged via auditd, logs are forwarded to Splunk, and suspicious behavior is detectable within the SIEM. Persistence across system reboot is also verified.

---

## 🧪 Phase A — Authorized Access Validation

### Control Demonstrated

Identity-based SSH access and privileged command execution via sudo.

### Actions Performed

* SSH from MGMT01 → RHEL01 using `adm-t1-serveradmin`
* Verified identity (`whoami`, `hostname`)
* Validated sudo privileges (`sudo -l`, `sudo whoami`)

### Result

Authorized access successful. Sudo privileges confirmed. Identity resolution via SSSD verified.

### Evidence

![Authorized SSH Success](../screenshots/module-05/module-05_01_authorized_ssh_success.png)
![Authorized Sudo Success](../screenshots/module-05/module-05_02_authorized_sudo_success.png)

---

## 🚫 Phase B — Access Enforcement Validation

### Control Demonstrated

Privilege escalation restriction and identity-based access enforcement.

### Actions Performed

* SSH from CLIENT01 → RHEL01 using `adm-t1-serveradmin`
* Switched to `localadmin`
* Attempted `sudo whoami`

### Result

SSH access allowed based on identity (AD group membership). Non-privileged user denied sudo access. Privilege escalation prevention confirmed.

### ⚠️ Residual Risk / Engineering Note

SSH access is not restricted by source system. Any user within the authorized AD group (`rhel-admins`) can access the system from any host, including CLIENT01. This introduces potential lateral movement risk.

Mitigation would require:

* Host-based firewall rules (firewalld)
* Network segmentation
* SSH AllowUsers / Match Address configuration

This behavior is expected within the current lab scope and highlights the distinction between IAM enforcement and full PAM/network enforcement.

### Evidence

![Identity Access Validated](../screenshots/module-05/module-05_03_identity_access_validated.png)
![Non-Privileged Sudo Denied](../screenshots/module-05/module-05_04_nonpriv_sudo_denied.png)

---

## 🟡 Phase C — Audit Logging Validation

### Control Demonstrated

Auditd event capture and system-level logging.

### Actions Performed

* Generated events:

  * `sudo useradd audit_test`
  * `sudo passwd audit_test`
* Queried logs:

  * `ausearch -k identity_changes -ts today`
  * `ausearch -k command_execution -ts today`

### Result

Audit logs captured identity changes, authentication activity, and command execution at syscall level.

### Cleanup

```bash id="n3yptk"
sudo userdel -r audit_test
```

Temporary test account removed to maintain system integrity.

### Evidence

![Audit Events Generated](../screenshots/module-05/module-05_05_audit_events_generated.png)
![Local Audit Logs Verified](../screenshots/module-05/module-05_06_local_audit_logs_verified.png)

---

## 💥 Phase D — SIEM Visibility and Detection

### Control Demonstrated

Centralized logging and detection of privilege escalation attempts.

### SPL Queries Used

```spl id="9m8o7q"
index=* host="rhel01.iampam.lab" sourcetype=linux_audit
```

```spl id="8k2cva"
index=* host="rhel01.iampam.lab" sourcetype=linux_secure sudo
```

### Actions Performed

* Queried audit and authentication logs in Splunk
* Simulated attack:

```bash id="c6xk4n"
sudo useradd hacked_user
```

### Result

Logs successfully ingested. Failed sudo attempt detected showing `localadmin` is not in sudoers. Command attempt recorded and visible in SIEM.

### Evidence

![Splunk Logs Visible](../screenshots/module-05/module-05_07_splunk_logs_visible.png)
![Failed Sudo Attempt](../screenshots/module-05/module-05_08_failed_sudo_attempt.png)
![Failed Sudo Detected](../screenshots/module-05/module-05_09_failed_sudo_detected.png)

---

## 🔁 Phase E — Persistence Validation

### Control Demonstrated

Service persistence and continued SIEM ingestion after reboot.

### Actions Performed

* Rebooted RHEL01
* Verified services:

```bash id="z2h0kg"
systemctl status auditd
/opt/splunkforwarder/bin/splunk status
```

* Verified ingestion:

```spl id="4s2g5q"
index=* host="rhel01.iampam.lab" earliest=-5m
```

### Result

Auditd and Splunk forwarder remained active. Logging and SIEM ingestion continued successfully after reboot.

---

## 🧩 RHELAPP01 Scope Validation

RHELAPP01 inherits the same configuration as RHEL01 (SSSD, sudo policy, auditd, Splunk forwarder). Validation confirms consistent enforcement and logging behavior across multiple Linux systems within the environment.

---

## 🔗 End-to-End Validation

| Layer                                    | Validation |
| ---------------------------------------- | ---------- |
| Identity Control (AD + SSSD)             | ✅          |
| Privileged Access (sudo)                 | ✅          |
| Enforcement (non-privileged restriction) | ✅          |
| Audit Logging (auditd)                   | ✅          |
| Log Forwarding (Splunk UF)               | ✅          |
| SIEM Ingestion (Splunk)                  | ✅          |
| Detection (Privilege Escalation Attempt) | ✅          |
| Persistence (Post-Reboot Validation)     | ✅          |

---

## 🧠 Key Engineering Insights

* Identity-based access does not equate to full privileged access control
* Source-based restrictions require additional network or host-level enforcement
* Audit logs capture low-level system activity rather than human-readable commands
* Splunk enables centralized visibility and detection
* Detection capability validates enforcement effectiveness

---

## 🔐 Security Outcome

The environment demonstrates controlled administrative access, enforced least privilege, full audit visibility, centralized logging, detection of suspicious activity, and persistence of controls across system restarts.

---

## 🧾 Conclusion

Module 05 confirms that identity enforcement, privilege control, audit logging, SIEM ingestion, detection, and persistence are fully operational within the IAMPAM.LAB environment. The system enforces access controls, captures all relevant activity, and provides centralized detection capabilities for privilege-related events.

---

## 🏁 Final Module Completion

This module represents the final validation phase of the RHEL Privileged Access Enforcement lab. All core identity, access control, logging, and detection capabilities have been successfully implemented and verified.
