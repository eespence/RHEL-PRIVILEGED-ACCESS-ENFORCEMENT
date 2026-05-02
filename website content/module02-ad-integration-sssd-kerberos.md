# Active Directory Integration via SSSD & Kerberos

**Lab:** IAMPAM.LAB | **Status:** ✅ Complete | **Completed:** April 2026

---

Local authentication on Linux systems creates an identity silo that is invisible to your enterprise IAM controls. Every password is managed separately, every access event is unaudited at the domain level, and there is no way to enforce centralized policy. Active Directory integration changes all of that.

This module integrates RHEL01 and RHELAPP01 into the IAMPAM.LAB Active Directory domain using SSSD and Kerberos — enabling centralized authentication, identity resolution, and group-based access control aligned with enterprise IAM and PAM practices.

---

## Systems in Scope

| System | Role | OS | IP Address |
|---|---|---|---|
| RHEL01 | Privileged Linux Server | RHEL 9.4 | 172.31.100.90 |
| RHELAPP01 | Application Target Host | RHEL 9.4 | 172.31.100.91 |

---

## What Was Built

Full Active Directory integration across both RHEL systems covering:

- Domain discovery and join via realmd
- SSSD configured for AD identity and authentication
- Kerberos ticket issuance and authentication validated
- Automatic home directory creation via oddjob-mkhomedir
- Domain login validated on both systems
- Identity resolution confirmed — AD users visible on Linux
- Full persistence validated after reboot

---

## Prerequisites Validated

Before domain join the following were confirmed on both systems:

- Hostname correctly set to FQDN
- DNS pointing to DC01 at 172.31.100.10
- Time synchronization within 5 minutes via Chrony
- Network connectivity to DC01 confirmed
- Identity packages installed from Module 01

[ SCREENSHOT: module-02_01_rhel_packages_verified ]

[ SCREENSHOT: module-02_04_rhel_time_validation ]

---

## Domain Discovery

Both systems discovered the IAMPAM.LAB domain using realmd — confirming DNS and network connectivity to the domain controller before the join was attempted.

[ SCREENSHOT: module-02_05_rhel_realm_discover ]

---

## Domain Join

Both systems were joined to the IAMPAM.LAB domain using the Administrator account.

> **Note:** Administrator account was used for lab simplicity and validation. In production a dedicated domain join account with least privilege should be used.

[ SCREENSHOT: module-02_06_rhel01_domain_join ]

[ SCREENSHOT: module-02_06_rhelapp01_domain_join ]

---

## Domain Membership Verified

Domain membership was confirmed on both systems using realm list — showing the IAMPAM.LAB domain as the active domain with configured access and login settings.

[ SCREENSHOT: module-02_07_rhel_realm_list ]

---

## Kerberos Configuration

Kerberos was validated on RHEL01 confirming the krb5.conf is correctly configured to use IAMPAM.LAB as the default realm and DC01 as the KDC.

[ SCREENSHOT: module-02_08_rhel_krb5_config ]

---

## SSSD Configuration

SSSD was configured and validated on RHEL01 with the following key settings:

- `id_provider = ad` — identity sourced from Active Directory
- `access_provider = ad` — access control enforced by AD
- `use_fully_qualified_names = False` — users log in as `username` not `username@iampam.lab`
- `cache_credentials = True` — offline authentication supported
- `fallback_homedir = /home/%u` — home directory path template

[ SCREENSHOT: module-02_09_rhel_sssd_config ]

---

## Home Directory Creation

Automatic home directory creation was enabled using authselect with the mkhomedir option — ensuring domain users receive a home directory on first login without manual intervention.

[ SCREENSHOT: module-02_10_rhel_mkhomedir_enabled ]

---

## Identity Resolution Validated

Active Directory users were resolved on both RHEL systems using the `id` command — confirming SSSD is successfully querying AD for user identity, UID, GID, and group membership.

[ SCREENSHOT: module-02_11_rhel01_id_lookup ]

[ SCREENSHOT: module-02_11_rhelapp01_id_lookup ]

---

## Domain Login Validated

Domain login was validated on both systems — an Active Directory user successfully authenticated on Linux with home directory automatically created confirming the full integration chain is operational.

[ SCREENSHOT: module-02_12_rhel01_domain_login ]

[ SCREENSHOT: module-02_12_rhelapp01_domain_login ]

---

## AD Port Connectivity Validated

Connectivity to all required Active Directory ports was confirmed from RHEL01 to DC01:

- Port 88 — Kerberos authentication
- Port 389 — LDAP
- Port 464 — Kerberos password change
- Port 3268 — Global Catalog

[ SCREENSHOT: module-02_13_rhel_port_connectivity ]

---

## Persistence Validated

Both systems were rebooted and domain integration was validated post-reboot — confirming SSSD starts automatically, domain membership persists, and identity resolution continues to function.

[ SCREENSHOT: module-02_14_rhel_persistence_validation ]

---

## Validation Checklist

- Domain successfully joined ✔
- DNS and time sync validated ✔
- Kerberos authentication working ✔
- SSSD running and configured ✔
- Domain login successful ✔
- Home directories created ✔
- Group membership visible ✔
- Connectivity to AD ports confirmed ✔
- Persistence after reboot verified ✔

---

## Engineering Notes

- Time synchronization to DC01 is a hard requirement — Kerberos will fail if clock skew exceeds 5 minutes
- Clean username model implemented — no domain suffix required for login
- Administrator account used for lab validation only — production deployments should use a dedicated least-privilege join account
- SSSD debug logging available via `debug_level = 7` for troubleshooting
- This module is a prerequisite for Module 03 — Privileged Access Enforcement

---

## Why This Matters

Without Active Directory integration, Linux systems are identity islands. Every privileged account is unaudited at the domain level and uncontrolled by enterprise IAM policy. This integration ensures that every user authenticating on RHEL01 and RHELAPP01 is a known, auditable, policy-controlled identity — the foundation of privileged access governance on Linux.

---

👉 **[View Full Module on GitHub](https://github.com/eespence/RHEL-PRIVILEGED-ACCESS-ENFORCEMENT)**

---

**E.E. Spence — Identity Engineering | IAMPAM.LAB**