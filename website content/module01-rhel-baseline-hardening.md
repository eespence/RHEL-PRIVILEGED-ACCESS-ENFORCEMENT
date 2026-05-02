# RHEL Baseline Hardening

**Lab:** IAMPAM.LAB | **Status:** ✅ Complete | **Completed:** April 2026

---

A secure identity and PAM architecture cannot be built on unstable infrastructure. Before Active Directory integration and access enforcement controls can be applied, the underlying Linux systems must be properly deployed, configured, and validated from the ground up.

This module establishes the foundational baseline configuration for both RHEL systems within the IAMPAM.LAB environment — ensuring network connectivity, DNS alignment, time synchronization, and core service stability are all confirmed before enforcement controls are layered on top.

---

## Systems in Scope

| System | Role | OS | IP Address |
|---|---|---|---|
| RHEL01 | Privileged Linux Server | RHEL 9.4 | 172.31.100.90 |
| RHELAPP01 | Application Target Host | RHEL 9.4 | 172.31.100.91 |

---

## What Was Built

A consistent and hardened baseline configuration across both RHEL systems covering:

- Static network configuration aligned to the IAMPAM.LAB subnet
- DNS resolution pointing to DC01 as the authoritative name server
- Time synchronization via Chrony synchronized to DC01
- SSH access enabled and firewall configured
- SELinux enforced
- Identity prerequisite packages installed — realmd, sssd, oddjob, krb5, adcli
- Full persistence validation after reboot

---

## Network Configuration

Static IP addresses were configured on both systems using nmcli to ensure stable and predictable network identity within the privileged PAM network.

[ SCREENSHOT: module-01_01_rhel01_network ]
[ SCREENSHOT: module-01_01_rhelapp01_network ]

---

## DNS Configuration

DNS was configured to point to DC01 at 172.31.100.10 — the authoritative name server for the IAMPAM.LAB domain. Correct DNS configuration is critical for domain join and Kerberos authentication.

[ SCREENSHOT: module-01_02_rhel01_dns ]
[ SCREENSHOT: module-01_02_rhelapp01_dns ]

---

## SSH and Firewall

SSH was enabled and validated on both systems. Firewall rules were configured to allow SSH access from MGMT01.

[ SCREENSHOT: module-01_03_rhel01_ssh ]
[ SCREENSHOT: module-01_03_rhelapp01_ssh ]

---

## Identity Package Installation

All identity prerequisite packages required for Active Directory integration were installed using the local DVD ISO repository — required for non-registered RHEL systems:

- `realmd` — domain discovery and join
- `sssd` and `sssd-tools` — system security services daemon
- `oddjob` and `oddjob-mkhomedir` — automatic home directory creation
- `adcli` — AD command line interface
- `krb5-workstation` — Kerberos authentication
- `samba-common-tools` — SMB integration utilities
- `chrony` — time synchronization

[ SCREENSHOT: module-01_06_rhel_packages ]

---

## Time Synchronization — Critical

Kerberos authentication requires time synchronization within 5 minutes between the Linux system and the domain controller. Chrony was configured to synchronize directly to DC01 at 172.31.100.10.

[ SCREENSHOT: module-01_07_rhel_chrony ]

---

## DNS Resolution Validation

DNS resolution was validated to confirm RHEL systems can resolve DC01 by fully qualified domain name — a hard requirement for domain join and Kerberos ticket issuance.

[ SCREENSHOT: module-01_09_rhel_dns_resolution ]

---

## SELinux Enforcement

SELinux was validated in enforcing mode on both systems — confirming mandatory access control is active and not disabled or permissive.

[ SCREENSHOT: module-01_12_rhel_selinux ]

---

## SSH Validation from MGMT01

SSH connectivity was validated from the privileged access workstation MGMT01 to both RHEL systems — confirming network reachability and SSH service availability.

[ SCREENSHOT: module-01_11_rhel_ssh_validation ]

---

## Core System Validation — Post Reboot

After all configuration was applied both systems were rebooted and fully validated to confirm all settings persist across restarts — hostname, IP address, DNS, Chrony sync, SSH, and firewall all confirmed operational.

[ SCREENSHOT: module-01_13_rhel_core_system_validation ]

---

## Validation Checklist

- Network configuration persists ✔
- DNS resolves DC01 correctly ✔
- Chrony synchronized to DC01 ✔
- SSH accessible from MGMT01 ✔
- Firewall allows SSH ✔
- SELinux enforcing ✔
- Identity packages installed ✔
- System stable after reboot ✔

---

## Engineering Notes

- Local DVD repository used due to non-registered RHEL systems — no internet access required
- Chrony configured directly to DC01 as the authoritative time source — eliminates Kerberos clock skew failures
- DNS A records for both RHEL systems must exist on DC01 before domain join can proceed
- Firewall explicitly allows SSH — required for MGMT01 PAW-based administration
- SELinux enforcing confirmed before domain integration — ensures MAC controls are active throughout

---

## Why This Matters

Every control applied in later modules — domain join, SSH access restriction, sudo enforcement, audit logging — depends on this baseline being correct. A misconfigured DNS entry or clock skew will silently break Kerberos authentication. Getting the foundation right before enforcement is applied is the difference between a reliable PAM deployment and one that fails unpredictably.

---

👉 **[View Full Module on GitHub](https://github.com/eespence/RHEL-PRIVILEGED-ACCESS-ENFORCEMENT)**

---

**E.E. Spence — Identity Engineering | IAMPAM.LAB**