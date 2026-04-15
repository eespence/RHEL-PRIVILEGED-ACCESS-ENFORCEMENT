← [Back to Main README](../README.md)

![Red Hat](https://img.shields.io/badge/Red_Hat_Enterprise_Linux-9-red?style=flat\&logo=redhat\&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active_Directory-0078D4?style=flat\&logo=microsoft\&logoColor=white)
![Kerberos](https://img.shields.io/badge/Kerberos-Authentication-blue?style=flat)

---

# Module 02 — Active Directory Integration (SSSD + Kerberos)

---

**Module**: 02 - Active Directory Integration (SSSD + Kerberos)
**Status**: ✅ COMPLETE (Domain Integration, Kerberos Auth & SSSD Validation Confirmed)
**Built by**: Edward E. Spence
**Completed**: April 2026
**Purpose**: Integrate RHEL systems into Active Directory using SSSD and Kerberos to enable centralized authentication, identity resolution, and enterprise-aligned access control within the IAMPAM.LAB environment.

---

## Module Overview

This module integrates RHEL01 and RHELAPP01 into the IAMPAM.LAB Active Directory domain using SSSD and Kerberos. The goal is to establish centralized authentication, identity resolution, and group-based access control aligned with enterprise IAM and PAM practices.

This phase ensures Linux systems no longer rely on local authentication and instead enforce identity through Active Directory, enabling consistent access control, auditability, and policy enforcement.

---

## Systems in Scope

| System Name | Role                    | OS       | IP Address    |
| ----------- | ----------------------- | -------- | ------------- |
| RHEL01      | Privileged Linux Server | RHEL 9.4 | 172.31.100.90 |
| RHELAPP01   | Application Target Host | RHEL 9.4 | 172.31.100.91 |

---

## Module Dependencies

• Hostname configured correctly (FQDN)
• DNS configured to DC01 (172.31.100.10)
• Time synchronization working (Chrony → DC01)
• Network connectivity verified

---

## Module Objectives

• Join RHEL systems to Active Directory
• Configure SSSD + Kerberos
• Enable centralized authentication
• Validate domain login + identity resolution
• Ensure persistence after reboot

---

# IMPLEMENTATION

---

## Step 01 — Verify Identity Packages

📍 Run on BOTH systems (RHEL01 → then RHELAPP01)

```bash
rpm -qa | egrep "realmd|sssd|adcli|krb5|oddjob"
```

![Packages Verified](../screenshots/module-02/module-02_01_rhel_packages_verified.png)

---

## Step 02 — Enable Required Services

📍 Run on BOTH systems

```bash
systemctl enable oddjobd
systemctl start oddjobd
systemctl enable sssd
```

![Services Enabled](../screenshots/module-02/module-02_02_rhel_services_enabled.png)

---

## Step 03 — Verify DNS

📍 Run on BOTH systems

```bash
cat /etc/resolv.conf
getent hosts dc01.iampam.lab
```

![DNS Validation](../screenshots/module-02/module-02_03_rhel_dns_validation.png)

---

## Step 04 — Verify Time Sync (CRITICAL)

📍 Run on BOTH systems

```bash
chronyc tracking
```

![Time Validation](../screenshots/module-02/module-02_04_rhel_time_validation.png)

---

## Step 05 — Discover Domain

📍 Run on BOTH systems

```bash
realm discover iampam.lab
```

![Realm Discover](../screenshots/module-02/module-02_05_rhel_realm_discover.png)

---

## Step 06 — Join Domain

📍 Run on BOTH systems (separately)

```bash
realm join iampam.lab -U Administrator
```

⚠️ NOTE (LAB VS PRODUCTION)
Administrator account is used for lab simplicity and validation.
In production, a **dedicated domain join account with least privilege** should be used.

![RHEL01 Join](../screenshots/module-02/module-02_06_rhel01_domain_join.png)
![RHELAPP01 Join](../screenshots/module-02/module-02_06_rhelapp01_domain_join.png)

---

## Step 07 — Verify Domain Membership

📍 Run on BOTH systems

```bash
realm list
```

![RHEL Realm](../screenshots/module-02/module-02_07_rhel_realm_list.png)

---

## Step 08 — Validate Kerberos

📍 Run on RHEL01 ONLY

```bash
cat /etc/krb5.conf
```

![Kerberos Config](../screenshots/module-02/module-02_08_rhel_krb5_config.png)

---

## Step 09 — Validate SSSD

📍 Run on RHEL01 ONLY

```bash
sudo cat /etc/sssd/sssd.conf
```

Expected configuration:

```ini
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

⚠️ IMPORTANT
Because `use_fully_qualified_names = False`, users MUST log in as:

```bash
user
```

NOT:

```bash
user@iampam.lab
```

Apply permissions and restart:

```bash
sudo chmod 600 /etc/sssd/sssd.conf
systemctl restart sssd
```

![SSSD Config](../screenshots/module-02/module-02_09_rhel_sssd_config.png)

---

## Step 10 — Enable Home Directory Creation

📍 Run on BOTH systems

```bash
authselect select sssd with-mkhomedir --force
systemctl restart sssd
```

![mkhomedir Enabled](../screenshots/module-02/module-02_10_rhel_mkhomedir_enabled.png)

---

## Step 11 — Validate Identity Resolution

📍 Run on BOTH systems

```bash
id administrator
```

![RHEL01 ID](../screenshots/module-02/module-02_11_rhel01_id_lookup.png)
![RHELAPP01 ID](../screenshots/module-02/module-02_11_rhelapp01_id_lookup.png)

---

## Step 12 — Test Domain Login

📍 Run on BOTH systems

```bash
su - administrator
```

![RHEL01 Login](../screenshots/module-02/module-02_12_rhel01_domain_login.png)
![RHELAPP01 Login](../screenshots/module-02/module-02_12_rhelapp01_domain_login.png)

---

## Step 13 — Validate Domain Connectivity

📍 Run on RHEL01 ONLY (as localadmin)

```bash
nc -zv dc01.iampam.lab 88
nc -zv dc01.iampam.lab 389
nc -zv dc01.iampam.lab 464
nc -zv dc01.iampam.lab 3268
```

![Port Connectivity](../screenshots/module-02/module-02_13_rhel_port_connectivity.png)

---

## Step 14 — Reboot and Validate Persistence

📍 Run on BOTH systems

```bash
reboot
```

Post-reboot:

```bash
id administrator
realm list
systemctl status sssd
```

![Persistence](../screenshots/module-02/module-02_14_rhel_persistence_validation.png)

---

## Troubleshooting Notes

If issues occur:

```bash
journalctl -u sssd
ls /var/log/sssd/
```

Enable debug:

```ini
debug_level = 7
```

Restart:

```bash
systemctl restart sssd
```

---

# VALIDATION CHECKLIST

• Domain successfully joined
• DNS + time sync validated
• Kerberos authentication working
• SSSD running and configured
• Domain login successful
• Home directories created
• Group membership visible
• Connectivity to AD ports confirmed
• Persistence after reboot verified

---

# EXPECTED OUTCOME

RHEL systems are fully integrated into Active Directory with centralized identity, authentication, and access control.

---

# ENGINEERING NOTES

• Time source = **DC01 (172.31.100.10)**
• Connectivity tested as **localadmin** (network isolation validation)
• Administrator used for lab validation only
• Proper SSSD configuration validated against expected structure
• Clean username model implemented (no domain suffix required)
• Alignment with Module 03 access control model (group-based authorization)
• Screenshot paths aligned to repository structure

---

# NEXT MODULE

Module 03 — **Privileged Access Enforcement (PAM Tiering + Access Control)**

---

**E.E. Spence — Identity Engineering | IAMPAM.LAB**
