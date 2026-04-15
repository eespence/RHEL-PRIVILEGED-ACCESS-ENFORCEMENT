← [Back to Main README](../README.md)

**Status:** ✅ Complete

# privilege-escalation-investigation.md — IAMPAM.LAB

**Author:** Edward E. Spence
**Lab:** IAMPAM.LAB
**Repo:** RHEL-PRIVILEGED-ACCESS-ENFORCEMENT
**Version:** 1.1
**Last Updated:** 2026-04-08

---

## 1. Purpose

This runbook provides a **step-by-step procedure to investigate privilege escalation attempts** on RHEL systems within the IAMPAM.LAB environment.

---

## 2. Scope

| System    | Role                       | IP Address    |
| --------- | -------------------------- | ------------- |
| RHEL01    | Primary enforcement host   | 172.31.100.90 |
| RHELAPP01 | Secondary enforcement host | 172.31.100.91 |
| SIEM01    | Splunk Enterprise          | 172.31.100.60 |

---

## 3. Trigger Conditions

• Splunk alert for sudo misuse
• Unauthorized privilege escalation attempt
• Suspicious auditd activity
• Unexpected administrative command execution

---

## 4. Investigation Workflow

---

### 4.1 Identify Suspicious Activity (Splunk)

```spl
index=* (host="rhel01.iampam.lab" OR host="rhelapp01.iampam.lab") sourcetype=linux_secure sudo
```

**Look for:**

* `user NOT in sudoers`
* Repeated failures
* Unknown users executing privileged commands

---

### 4.2 Identify User and Command

Example:

```text
localadmin : user NOT in sudoers ; COMMAND=/sbin/useradd hacked_user
```

Capture:
• Username
• Command
• Timestamp

---

### 4.3 Access Target System

```bash
ssh adm-t1-serveradmin@rhel01.iampam.lab
```

---

### 4.4 Validate Sudo Permissions

```bash
sudo -l -U <username>
```

---

### 4.5 Verify Group Membership

```bash
id <username>
```

---

### 4.6 Review auditd Logs

```bash
sudo ausearch -k command_execution -ts today
sudo ausearch -k identity_changes -ts today
```

---

### 4.7 Correlate Activity

• Was execution successful?
• Was it blocked?
• Was it repeated?

---

## 5. Containment Actions

---

### 5.1 Disable Account

```bash
sudo passwd -l <username>
```

---

### 5.2 Remove from Privileged Group

```bash
sudo gpasswd -d <username> rhel-admins
```

---

### 5.3 Terminate Active Sessions

```bash
w
who
sudo pkill -u <username>
```

---

## 6. Validation

```bash
su - <username>
sudo whoami
```

Expected:

```text
not in the sudoers file
```

---

## 7. Post-Incident Verification

```bash
sudo ausearch -k identity_changes -ts today
sudo ausearch -k command_execution -ts today
```

```bash
/opt/splunkforwarder/bin/splunk status
```

Confirm:
• Account lock event logged
• No further sudo activity
• Forwarder running and logs flowing

---

## 8. Root Cause Analysis

### 8.1 Was access legitimate?

Check login history:

```bash
last <username>
```

---

### 8.2 Was account compromised?

Review auth logs:

```bash
sudo grep <username> /var/log/secure
```

---

### 8.3 Was group membership incorrect?

```bash
id <username>
getent group rhel-admins
```

---

### 8.4 Was sudo policy altered?

```bash
sudo cat /etc/sudoers.d/rhel-admins
```

Expected:

```text
%rhel-admins ALL=(ALL) ALL
```

---

## 9. Escalation and Documentation

After containment:

• Document findings
• Record commands executed
• Capture timeline of activity
• Update incident log or ticket system

If required:
• Escalate to IAM/PAM engineering team
• Review AD group membership centrally

---

## 10. Related Logs

| Source    | Path                       |
| --------- | -------------------------- |
| auditd    | /var/log/audit/audit.log   |
| auth logs | /var/log/secure            |
| Splunk    | linux_secure / linux_audit |

---

## 11. Related Documents

architecture/rhel-access-flow.md
architecture/rhel-enforcement-architecture.md
modules/03-privileged-access-enforcement.md
modules/05-access-validation-detection.md

---

## 12. Key Takeaways

• Privilege escalation is controlled through sudo
• Identity determines access
• auditd + Splunk provide full visibility
• Rapid containment reduces risk

---

## 13. Conclusion

This runbook provides a structured approach to detecting and responding to privilege escalation attempts. By combining system-level validation, audit logging, and SIEM detection, unauthorized activity can be quickly identified and contained.

---

**E.E. Spence — Identity Engineering | IAMPAM.LAB**