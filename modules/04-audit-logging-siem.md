← [Back to Main README](../README.md)

![Platform](https://img.shields.io/badge/Platform-RHEL%209-red)
![Logging](https://img.shields.io/badge/Logging-auditd-blue)
![SIEM](https://img.shields.io/badge/SIEM-Splunk-orange)
![Environment](https://img.shields.io/badge/Lab-IAMPAM.LAB-black)

# Module 04 — Audit and Logging Configuration (auditd + Splunk)

---

**Module**: 04 - Audit and Logging Configuration (auditd + Splunk)

**Status**: ✅ COMPLETE (Auditd Logging, Splunk Forwarding, SIEM Visibility and Command Execution Detection Confirmed)

**Built by**: Edward E. Spence

**Completed**: April 2026

**Purpose**: Establish centralized audit logging and monitoring on RHEL systems using auditd and Splunk Universal Forwarder to capture, forward, and analyze authentication activity, privilege escalation, identity changes, and command execution events within the IAMPAM.LAB environment.

---

## Module Overview

This module implements the **monitoring and detection layer** of the IAMPAM.LAB architecture.

Following enforcement of privileged access controls (Module 03), this module ensures:

• Security-relevant activity is captured locally via auditd
• Logs are forwarded securely to SIEM01 (Splunk Enterprise)
• Events are searchable and correlated centrally

MGMT01 is used as a **controlled software distribution point**, aligning with enterprise PAM practices.

---

## Systems in Scope

| System Name | Role                    | IP Address    |
| ----------- | ----------------------- | ------------- |
| RHEL01      | Privileged Linux Server | 172.31.100.90 |
| RHELAPP01   | Application Host        | 172.31.100.91 |
| SIEM01      | Splunk Enterprise       | 172.31.100.60 |
| MGMT01      | Admin Workstation       | 172.31.100.20 |

---

## Scope Clarification

RHELAPP01 follows the **same auditd and Splunk forwarder configuration** as RHEL01.

To avoid duplication, full implementation is demonstrated on RHEL01.
In production, this configuration would be deployed across systems via automation.

---

## Module Dependencies

• Module 01 — Baseline
• Module 02 — Domain Integration
• Module 03 — Access Enforcement
• Splunk receiving port 9997 configured
• Splunk Universal Forwarder staged on MGMT01

---

## Step 01 — Configure Splunk Receiving (SIEM01)

![Splunk Receiving Port](../screenshots/module-04/module-04_01_siem01_splunk_receiving_port_9997.png)

```bash id="zzjpl4"
sudo ss -tulnp | grep 9997 | awk '{print $1, $5, $7}'
```

---

## Step 02 — Verify auditd Installed

![Auditd Installed](../screenshots/module-04/module-04_02_rhel01_auditd_verified_installed.png)

```bash id="jjszqz"
rpm -qa | grep audit
```

---

## Step 03 — Verify auditd Service Running

![Auditd Running](../screenshots/module-04/module-04_03_rhel01_auditd_service_running.png)

```bash id="b9n8rg"
systemctl status auditd
```

---

## Step 04 — Configure Audit Rules

![Audit Rules Configured](../screenshots/module-04/module-04_04_rhel01_audit_rules_configured.png)

```bash id="7k6a2n"
vi /etc/audit/rules.d/audit.rules
```

```bash id="w1r2tk"
-w /etc/passwd -p wa -k identity_changes
-w /etc/shadow -p wa -k identity_changes
-w /etc/sudoers -p wa -k privilege_changes
-w /var/log/secure -p wa -k auth_logs
-a always,exit -F arch=b64 -S execve -k command_execution
```

---

## Step 05 — Load Audit Rules

![Audit Rules Loaded](../screenshots/module-04/module-04_05_rhel01_audit_rules_loaded.png)

```bash id="3p5r4l"
augenrules --load
auditctl -l
```

---

## Step 06 — Generate Audit Events

![Audit Events Generated](../screenshots/module-04/module-04_06_rhel01_audit_events_generated.png)

```bash id="axnqpg"
sudo useradd audit_test
sudo passwd audit_test
sudo whoami
sudo userdel -r audit_test
```

---

## Step 07 — Verify Audit Logs

![Audit Logs Verified](../screenshots/module-04/module-04_07_rhel01_audit_logs_verified.png)

```bash id="f9c5v1"
ausearch -k identity_changes -ts today
ausearch -k command_execution -ts today
```

---

## Step 08 — Audit Report Summary

![Audit Report Summary](../screenshots/module-04/module-04_08_rhel01_audit_report_summary.png)

```bash id="7k4rhp"
sudo aureport -x --summary
```

---

## Step 09 — Transfer and Extract Splunk Forwarder

![Forwarder Extracted](../screenshots/module-04/module-04_09_rhel01_forwarder_extracted.png)

```bash id="0z0x0j"
scp adm-t1-serveradmin@172.31.100.20:"C:/Software/Splunk/splunkforwarder-9.2.x-Linux-x86_64.tgz" /tmp/
sudo tar -xzvf /tmp/splunkforwarder-*.tgz -C /opt
```

---

## Step 10 — Start Splunk Forwarder

![Forwarder Started](../screenshots/module-04/module-04_10_rhel01_forwarder_started.png)

```bash id="6g1jzl"
sudo /opt/splunkforwarder/bin/splunk start --accept-license
```

---

## Step 11 — Configure Inputs

![Inputs Configured](../screenshots/module-04/module-04_11_rhel01_inputs_configured.png)

```bash id="2zz1cn"
sudo vi /opt/splunkforwarder/etc/system/local/inputs.conf
```

```ini id="x5c9hb"
[monitor:///var/log/secure]
sourcetype = linux_secure

[monitor:///var/log/audit/audit.log]
sourcetype = linux_audit
```

---

## Step 12 — Configure Forwarding to SIEM01

![Forwarder Connected](../screenshots/module-04/module-04_12_rhel01_forwarder_connected.png)

```bash id="w5xgzt"
sudo /opt/splunkforwarder/bin/splunk add forward-server 172.31.100.60:9997
```

```bash id="sh8kfd"
nc -zv 172.31.100.60 9997
```

```bash id="8t5rqy"
sudo /opt/splunkforwarder/bin/splunk enable boot-start
sudo /opt/splunkforwarder/bin/splunk restart
```

---

## Step 13 — Validate Audit Data in Splunk

![Audit Command Execution Summary](../screenshots/module-04/module-04_13_rhel-audit-command-execution-summary.png)

```spl id="u1hbfb"
index=* sourcetype=linux_audit host="rhel01.iampam.lab"
| stats count by key
```

---

## Step 14 — Reboot and Validate Persistence

![Persistence Validated — RHEL01 CLI](../screenshots/module-04/module-04_14_persistence_validated_siem01_cli.png)

```bash id="jtv91q"
sudo reboot
```

After reboot:

```bash id="rs4dcb"
hostname
whoami
systemctl status auditd
sudo /opt/splunkforwarder/bin/splunk status
```

![Persistence Validated — SIEM01 Dashboard](../screenshots/module-04/module-04_15_persistence_validated_siem01_dashboard.png)

```spl id="5yb0b9"
index=* host="rhel01.iampam.lab" earliest=-5m
```

**Note:** RHELAPP01 ingestion was validated after initial capture and confirmed via SIEM host aggregation queries.

---

## Validation Checklist

• auditd installed and running
• audit rules configured and loaded
• audit events generated
• logs verified locally
• forwarder installed and configured
• connectivity validated
• logs visible in Splunk
• persistence confirmed after reboot

---

## Expected Outcome

RHEL systems generate and forward security telemetry to SIEM01, enabling centralized detection of:

• authentication activity
• privilege escalation
• identity changes
• command execution

---

## Engineering Notes

• Splunk Universal Forwarder did not persist after initial reboot because it was started manually and not registered with systemd

• Resolved by enabling systemd-managed boot persistence:

sudo /opt/splunkforwarder/bin/splunk enable boot-start -systemd-managed 1 -user root

• After enabling boot-start, the forwarder successfully persisted across reboots

• Splunk Universal Forwarder was deployed via tarball (.tgz) due to restricted network conditions and absence of pre-staged RPM packages on MGMT01

• In production environments, RPM-based installation is preferred for package management, version control, and automation via configuration management tools

• auditd rules are intentionally verbose to maximize visibility for detection validation within the lab environment

• execve logging generates high-volume telemetry and should be tuned in production to reduce noise and optimize SIEM performance

• MGMT01 acts as a controlled software distribution point, aligning with privileged access management and restricted network design principles

• RHEL systems operate without direct internet access, enforcing centralized package staging and controlled software distribution

---

**E.E. Spence — Identity Engineering | IAMPAM.LAB**
