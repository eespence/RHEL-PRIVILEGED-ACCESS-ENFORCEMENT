← [Back to Main README](../README.md)

**Status:** ✅ Complete

# ssh-access-denied-investigation.md — IAMPAM.LAB

**Author:** Edward E. Spence
**Lab:** IAMPAM.LAB
**Repo:** RHEL-PRIVILEGED-ACCESS-ENFORCEMENT
**Version:** 1.1
**Last Updated:** 2026-04-08

---

## 1. Purpose

This runbook provides a **structured procedure to investigate and resolve SSH access denied issues** on RHEL systems within the IAMPAM.LAB environment.

---

## 2. Scope

| System    | Role                                | IP Address    |
| --------- | ----------------------------------- | ------------- |
| RHEL01    | Primary enforcement host            | 172.31.100.90 |
| RHELAPP01 | Secondary enforcement host          | 172.31.100.91 |
| MGMT01    | Privileged Access Workstation (PAW) | 172.31.100.20 |
| CLIENT01  | Workstation (Non-Privileged)        | 172.31.100.30 |
| DC01      | Active Directory Domain Controller  | 172.31.100.10 |

---

## 3. Trigger Conditions

• SSH login returns “Permission denied”
• Valid user unable to access system
• Intermittent SSH failures
• Access works for some users but not others

---

## 4. Investigation Workflow

---

### 4.1 Confirm SSH Connectivity (Run from MGMT01)

Execute from the PAW:

```bash id="a1x4m2"
ssh adm-t1-serveradmin@rhel01.iampam.lab
```

If connection fails immediately:
👉 Possible network or SSH service issue

---

### 4.2 Verify SSH Service

```bash id="b7n2p6"
systemctl status sshd
```

If stopped:

```bash id="c9q5t1"
sudo systemctl start sshd
```

---

### 4.3 Validate SSH Configuration

```bash id="d3k8r4"
sudo grep -E "PermitRootLogin|AllowGroups" /etc/ssh/sshd_config
```

Expected:

```text id="e6h2v9"
PermitRootLogin no
AllowGroups rhel-admins
```

Restart if modified:

```bash id="f1w7z8"
sudo systemctl restart sshd
```

---

### 4.4 Validate Identity Resolution

```bash id="g4m0y3"
id adm-t1-serveradmin
getent passwd adm-t1-serveradmin
```

If no output:
👉 SSSD failure

Reference:
`runbooks/sssd-ad-integration-failure.md`

---

### 4.5 Validate Group Membership

```bash id="h8r3c2"
id adm-t1-serveradmin
getent group rhel-admins
```

User must be in `rhel-admins`

---

### 4.6 Validate Kerberos Authentication

```bash id="i2p9l6"
kinit adm-t0-administrator@IAMPAM.LAB
klist
```

Failure indicates:
• Time sync issue
• Domain communication issue

---

### 4.7 Check Time Synchronization

```bash id="j6u1x5"
timedatectl
chronyc sources
```

If `^?` appears:
👉 Chrony rejecting DC01

Fix:

```bash id="k9v4e7"
sudo vi /etc/chrony.conf
```

Ensure:

```bash id="l5b2n8"
server 172.31.100.10 iburst
maxdistance 16.0
```

Then:

```bash id="m3t8q0"
sudo systemctl restart chronyd
```

---

### 4.8 Review Authentication Logs

```bash id="n7s6d1"
sudo tail -f /var/log/secure
```

Look for:
• Permission denied
• PAM errors
• user not allowed

---

### 4.9 Check auditd Logs

```bash id="o4z9h2"
sudo ausearch -k auth_logs -ts today
```

---

## 5. Common Failure Scenarios

---

### 5.1 User Not in AllowGroups

Symptoms:
• SSH denied despite valid credentials

Check:

```bash id="p2e7k3"
grep AllowGroups /etc/ssh/sshd_config
```

Fix:
• Add user to `rhel-admins` in AD
• Restart SSSD:

```bash id="q5c1v9"
sudo systemctl restart sssd
```

---

### 5.2 SSSD Failure

Symptoms:
• User not recognized
• SSH denied

Fix:

```bash id="r8d3x6"
sudo sss_cache -E
sudo systemctl restart sssd
```

Reference:
`runbooks/sssd-ad-integration-failure.md`

---

### 5.3 Time Synchronization Failure

Symptoms:
• Authentication fails
• Kerberos errors

Fix:

```bash id="s1m4w8"
sudo systemctl restart chronyd
chronyc tracking
```

---

### 5.4 SSH Misconfiguration (CRITICAL RECOVERY PATH)

Symptoms:
• All users denied
• Locked out of SSH

Check:

```bash id="t6n2b0"
sudo cat /etc/ssh/sshd_config
```

If misconfigured and SSH access is lost:

👉 **Recovery via console (Proxmox):**

```bash id="u9x7k4"
cp /etc/ssh/sshd_config.bak /etc/ssh/sshd_config
sudo systemctl restart sshd
```

Reference:
`modules/03-privileged-access-enforcement.md`

---

### 5.5 Root Login Attempt (EXPECTED BEHAVIOR)

Symptoms:
• root login denied

Expected result:

```text id="v3p1y7"
Permission denied
```

**Note:**
This is intentional security enforcement (`PermitRootLogin no`).
No remediation required.

---

## 6. Validation (ACCESS + PRIVILEGE)

All steps must succeed:

```bash id="w5q2r8"
ssh adm-t1-serveradmin@rhel01.iampam.lab
```

```bash id="x8c6n1"
sudo whoami
```

Expected:

```text id="y4h9z2"
root
```

---

## 7. Post-Incident Verification

```bash id="z1k3v6"
sudo ausearch -k auth_logs -ts today
/opt/splunkforwarder/bin/splunk status
```

Confirm:
• Authentication events logged
• No continued failures
• Forwarder operational

---

## 8. Root Cause Analysis

### 8.1 Identity Resolution Failure

```bash id="aa3m9d"
id <user>
getent passwd <user>
```

---

### 8.2 Group Membership Issue

```bash id="bb7n2e"
id <user>
getent group rhel-admins
```

---

### 8.3 SSH Configuration Issue

```bash id="cc1p6f"
sudo cat /etc/ssh/sshd_config
```

---

### 8.4 Time Sync Issue

```bash id="dd4t8g"
chronyc tracking
```

---

## 9. Escalation and Documentation

• Document issue and resolution
• Capture commands executed
• Record logs and timestamps

Escalate if:
• Multiple systems impacted
• Persistent SSH failures
• Domain integration issues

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
runbooks/sssd-ad-integration-failure.md
runbooks/privilege-escalation-investigation.md
modules/03-privileged-access-enforcement.md

---

## 12. Key Takeaways

• SSH access depends on identity resolution and group membership
• SSSD is a critical dependency
• Time synchronization affects authentication
• Backup configurations enable rapid recovery
• Logs provide clear indicators of failure

---

## 13. Conclusion

This runbook provides a complete process to diagnose and resolve SSH access failures. By validating SSH configuration, identity resolution, Kerberos authentication, and system logs, access issues can be quickly identified and corrected.

---

**E.E. Spence — Identity Engineering | IAMPAM.LAB**
