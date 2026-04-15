← [Back to Main README](../README.md)

**Status:** ✅ Complete

# sssd-ad-integration-failure.md — IAMPAM.LAB

**Author:** Edward E. Spence
**Lab:** IAMPAM.LAB
**Repo:** RHEL-PRIVILEGED-ACCESS-ENFORCEMENT
**Version:** 1.1
**Last Updated:** 2026-04-08

---

## 1. Purpose

This runbook provides a **structured procedure to diagnose and resolve SSSD and Active Directory integration failures** on RHEL systems.

---

## 2. Scope

| System    | Role                               | IP Address    |
| --------- | ---------------------------------- | ------------- |
| RHEL01    | Primary enforcement host           | 172.31.100.90 |
| RHELAPP01 | Secondary enforcement host         | 172.31.100.91 |
| DC01      | Active Directory Domain Controller | 172.31.100.10 |

---

## 3. Trigger Conditions

• `id <user>` returns no result
• SSH login fails for domain users
• Sudo access fails unexpectedly
• Domain users not recognized on system
• Authentication broken after domain join

---

## 4. Symptoms

• Domain users cannot log in
• SSSD running but not resolving users
• `getent passwd <user>` returns nothing
• SSH access denied despite valid credentials

---

## 5. Investigation Workflow

---

### 5.1 Verify SSSD Service

```bash id="7l2dba"
systemctl status sssd
```

If not running:

```bash id="d1y6y8"
sudo systemctl restart sssd
```

---

### 5.2 Test Identity Resolution (BROAD VALIDATION)

```bash id="1z9nfu"
id adm-t1-serveradmin
id administrator
getent passwd adm-t1-serveradmin
```

If any fail:
👉 Identity resolution is broken

---

### 5.3 Check Domain Join Status

```bash id="v1o8jz"
realm list
```

---

### 5.4 Validate Kerberos Authentication (REAL INCIDENT METHOD)

```bash id="p6sn7q"
kinit adm-t0-administrator@IAMPAM.LAB
klist
```

**Note:**
Use fully qualified realm format to match AD Kerberos behavior.

Failure indicates:
• Time sync issue
• DNS issue
• Domain connectivity problem

---

### 5.5 Check Time Synchronization

```bash id="0p4jtk"
timedatectl
chronyc sources
```

If `^?` appears:
👉 Chrony rejecting DC01

Fix:

```bash id="2r8ypt"
sudo vi /etc/chrony.conf
```

Ensure:

```bash id="t4dy7v"
server 172.31.100.10 iburst
maxdistance 16.0
```

Then:

```bash id="v0q5yd"
sudo systemctl restart chronyd
```

---

### 5.6 Validate SSSD Configuration (CRITICAL)

```bash id="s6m0tt"
sudo cat /etc/sssd/sssd.conf
```

Ensure:

```bash id="l8nt3k"
use_fully_qualified_names = False
```

---

### 5.7 Clear SSSD Cache

```bash id="4qslr3"
sudo sss_cache -E
sudo systemctl restart sssd
```

---

## 6. Full Recovery Procedure (DOMAIN REJOIN)

```bash id="6q8vcs"
sudo realm leave iampam.lab

sudo rm -rf /var/lib/sss/db/*
sudo rm -rf /var/lib/sss/mc/*
sudo rm -f /etc/krb5.keytab

sudo realm join iampam.lab -U adm-t0-administrator
```

---

## 7. Post-Rejoin Validation (CRITICAL STEP)

```bash id="w8rjv6"
sudo cat /etc/sssd/sssd.conf
```

Ensure:

```bash id="9o9b6q"
use_fully_qualified_names = False
```

Then:

```bash id="z2g0hm"
sudo sss_cache -E
sudo systemctl restart sssd
```

---

## 8. Validation (ACCESS + PRIVILEGE CHAIN)

All steps below must succeed:

```bash id="8i3d7w"
id adm-t1-serveradmin
getent passwd adm-t1-serveradmin
```

```bash id="v6k4xh"
ssh adm-t1-serveradmin@rhel01.iampam.lab
```

```bash id="3l2g9c"
sudo whoami
```

Expected:

```text id="n9y1gf"
root
```

**Note:**
If sudo fails after access is restored, refer to:

`runbooks/privilege-escalation-investigation.md`

---

## 9. Post-Incident Verification

```bash id="z7k1yf"
sudo ausearch -k auth_logs -ts today
/opt/splunkforwarder/bin/splunk status
```

Confirm:
• Authentication events logged
• No continued failures
• Forwarder operational

---

## 10. Root Cause Analysis

### 10.1 SSSD Configuration Issue

```bash id="y7d4e0"
sudo cat /etc/sssd/sssd.conf
```

---

### 10.2 Cache Corruption

```bash id="m8v1xq"
ls /var/lib/sss/db/
sudo sss_cache -E
```

---

### 10.3 Domain Join Failure

```bash id="c3q9dp"
realm list
```

---

### 10.4 Time Synchronization Issue

```bash id="r2l6vk"
chronyc tracking
```

---

## 11. Escalation and Documentation

• Document issue and resolution
• Capture commands executed
• Record timestamps and logs

Escalate if:
• Domain rejoin fails repeatedly
• Kerberos authentication fails
• Multiple systems impacted

---

## 12. Related Logs

| Source    | Path                     |
| --------- | ------------------------ |
| auth logs | /var/log/secure          |
| auditd    | /var/log/audit/audit.log |

---

## 13. Related Documents

architecture/rhel-access-flow.md
architecture/rhel-enforcement-architecture.md
modules/02-ad-integration-sssd-kerberos.md
runbooks/incident-review-sssd-identity-resolution.md
runbooks/privilege-escalation-investigation.md

---

## 14. Key Takeaways

• SSSD is the identity enforcement backbone
• Kerberos requires strict time synchronization
• Domain rejoin requires full cleanup procedure
• Configuration must be validated post-rejoin
• Identity and privilege validation must be chained

---

## 15. Conclusion

This runbook provides a complete process to diagnose and recover from SSSD and Active Directory integration failures. By validating identity resolution, Kerberos authentication, configuration integrity, and privilege access, systems can be restored to a fully operational state.

---

**E.E. Spence — Identity Engineering | IAMPAM.LAB**
