← [Back to Main README](../README.md)

**Status:** ✅ Complete

# rhel-access-failure-shooting.md — IAMPAM.LAB

**Author:** Edward E. Spence
**Lab:** IAMPAM.LAB
**Repo:** RHEL-PRIVILEGED-ACCESS-ENFORCEMENT
**Version:** 1.1
**Last Updated:** 2026-04-08

---

## 1. Purpose

This runbook provides a **systematic troubleshooting process for RHEL access failures** within the IAMPAM.LAB environment.

---

## 2. Scope

| System    | Role                       | IP Address    |
| --------- | -------------------------- | ------------- |
| RHEL01    | Primary enforcement host   | 172.31.100.90 |
| RHELAPP01 | Secondary enforcement host | 172.31.100.91 |
| DC01      | Active Directory           | 172.31.100.10 |

---

## 3. Trigger Conditions

• SSH login fails
• User denied access unexpectedly
• Sudo fails for valid users
• Domain users cannot authenticate
• Intermittent login issues observed

---

## 4. Troubleshooting Workflow

---

### 4.1 Verify Network Connectivity

```bash
ping -c 3 172.31.100.10
nc -zv 172.31.100.10 88
```

---

### 4.2 Verify Hostname and DNS

```bash
hostname
hostname -f
nslookup rhel01.iampam.lab
```

---

### 4.3 Check Time Synchronization (CRITICAL)

```bash
timedatectl
chronyc sources
```

**Check:**
• System time aligned with DC01
• No large drift

**Engineering Note**

If `chronyc sources` shows `^?`, the system is rejecting the time source due to root distance.

Fix requires updating:

```bash
sudo vi /etc/chrony.conf
```

Ensure:

```bash
server 172.31.100.10 iburst
maxdistance 16.0
```

Then:

```bash
sudo systemctl restart chronyd
```

---

### 4.4 Verify SSSD Service

```bash
systemctl status sssd
```

If stopped:

```bash
sudo systemctl restart sssd
```

---

### 4.5 Test Identity Resolution

```bash
id adm-t1-serveradmin
getent passwd adm-t1-serveradmin
```

---

### 4.6 Check Domain Join Status (FULL RECOVERY PROCESS)

```bash
realm list
```

If domain is missing or broken:

```bash
sudo realm leave iampam.lab
sudo rm -rf /var/lib/sss/db/*
sudo rm -rf /var/lib/sss/mc/*
sudo rm -f /etc/krb5.keytab

sudo realm join iampam.lab -U adm-t0-administrator
```

---

### 4.7 Post-Rejoin SSSD Validation (CRITICAL)

Immediately validate configuration:

```bash
sudo cat /etc/sssd/sssd.conf
```

Ensure:

```bash
use_fully_qualified_names = False
```

Then refresh:

```bash
sudo sss_cache -E
sudo systemctl restart sssd
```

---

### 4.8 Validate SSH Configuration

```bash
sudo cat /etc/ssh/sshd_config | grep AllowGroups
```

Expected:

```text
AllowGroups rhel-admins
```

---

### 4.9 Verify Group Membership

```bash
id adm-t1-serveradmin
getent group rhel-admins
```

---

### 4.10 Check Authentication Logs

```bash
sudo tail -f /var/log/secure
```

---

### 4.11 Review auditd Logs

```bash
sudo ausearch -k auth_logs -ts today
```

---

## 5. Common Failure Scenarios

---

### 5.1 SSSD Misconfiguration

Symptoms:
• `id <user>` fails
• SSH access denied

Fix:

```bash
sudo vi /etc/sssd/sssd.conf
# ensure:
# use_fully_qualified_names = False

sudo sss_cache -E
sudo systemctl restart sssd
```

Reference:
`runbooks/incident-review-sssd-identity-resolution.md`

---

### 5.2 Time Drift (Kerberos Failure)

Symptoms:
• Authentication fails with valid credentials

Fix:

```bash
sudo systemctl restart chronyd
chronyc tracking
```

---

### 5.3 Incorrect Group Membership

```bash
id <user>
getent group rhel-admins
```

---

### 5.4 SSH Access Denied

```bash
grep AllowGroups /etc/ssh/sshd_config
```

---

## 6. Validation

```bash
ssh adm-t1-serveradmin@rhel01.iampam.lab
sudo whoami
```

Expected:

```text
root
```

---

## 7. Post-Incident Verification

```bash
sudo ausearch -k auth_logs -ts today
/opt/splunkforwarder/bin/splunk status
```

---

## 8. Root Cause Analysis

### 8.1 Identity Resolution Failure

```bash
id <user>
getent passwd <user>
```

---

### 8.2 Domain Join Failure

```bash
realm list
```

---

### 8.3 Time Sync Issue

```bash
timedatectl
chronyc tracking
```

---

### 8.4 SSH Configuration Issue

```bash
sudo cat /etc/ssh/sshd_config
```

---

### 8.5 Sudo Policy Validation

```bash
sudo cat /etc/sudoers.d/rhel-admins
```

Expected:

```text
%rhel-admins ALL=(ALL) ALL
```

---

## 9. Escalation and Documentation

• Document issue and resolution
• Capture timeline and commands
• Record logs

Escalate if:
• Domain join repeatedly fails
• Multiple hosts impacted
• Kerberos failures persist

---

## 10. Related Logs

| Source    | Path                     |
| --------- | ------------------------ |
| auth logs | /var/log/secure          |
| auditd    | /var/log/audit/audit.log |

---

## 11. Related Documents

architecture/rhel-access-flow.md
architecture/rhel-enforcement-architecture.md
modules/02-ad-integration-sssd-kerberos.md
modules/03-privileged-access-enforcement.md

---

## 12. Key Takeaways

• Most access failures relate to SSSD, time sync, or group membership
• Domain rejoin must include full cleanup steps
• Chrony configuration is critical for Kerberos
• Logs provide clear indicators of failure

---

## 13. Conclusion

This runbook provides a structured approach to diagnosing and resolving RHEL access failures using validated troubleshooting techniques aligned with real-world IAM/PAM environments.

---

**E.E. Spence — Identity Engineering | IAMPAM.LAB**
