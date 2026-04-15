← [Back to Main README](../README.md)

![Red Hat](https://img.shields.io/badge/Red_Hat_Enterprise_Linux-9-red?style=flat\&logo=redhat\&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active_Directory-0078D4?style=flat\&logo=microsoft\&logoColor=white)
![Splunk](https://img.shields.io/badge/Splunk-000000?style=flat\&logo=splunk\&logoColor=white)

---

# Module 01 — RHEL System Baseline and Hardening

---

**Module**: 01 - RHEL System Baseline and Hardening
**Status**: ✅ COMPLETE (Baseline Configuration, Network, DNS, Time Sync & Core Services Validated)
**Built by**: Edward E. Spence
**Completed**: April 2026
**Purpose**: Establish a stable and secure baseline configuration for RHEL systems within the IAMPAM.LAB environment by implementing consistent network configuration, DNS alignment, time synchronization, identity prerequisites, and core service validation to support downstream Active Directory integration and PAM enforcement.

---

## Module Overview

This module establishes the foundational baseline configuration for RHEL systems within the IAMPAM.LAB environment. The goal is to ensure both RHEL01 and RHELAPP01 are deployed, configured, and validated to operate reliably within the enterprise identity and PAM architecture before enforcement controls are applied.

This phase focuses on system stability, network configuration, identity prerequisites, and baseline security configuration to eliminate common failure points that would impact authentication, logging, and access enforcement. 

---

## Module Dependencies

• Proxmox network bridge vmbrPAM configured
• Subnet 172.31.100.0/24 reachable
• DC01 (172.31.100.10) operational
• MGMT01 (172.31.100.20) operational
• DNS A records MUST exist on DC01 for:

* rhel01.iampam.lab → 172.31.100.90
* rhelapp01.iampam.lab → 172.31.100.91

---

## Systems in Scope

| System Name | Role                    | OS       | IP Address    |
| ----------- | ----------------------- | -------- | ------------- |
| RHEL01      | Privileged Linux Server | RHEL 9.4 | 172.31.100.90 |
| RHELAPP01   | Application Target Host | RHEL 9.4 | 172.31.100.91 |

---

## Module Objectives

• Deploy RHEL systems with stable configuration
• Configure network, DNS, and hostname alignment
• Establish time synchronization
• Install identity prerequisite packages
• Validate connectivity and persistence
• Prepare systems for domain integration

---

# IMPLEMENTATION

---

## Step 01 — Configure Network

```bash
nmcli con mod "System eth0" ipv4.addresses 172.31.100.90/24
nmcli con mod "System eth0" ipv4.gateway 172.31.100.1
nmcli con mod "System eth0" ipv4.dns 172.31.100.10
nmcli con mod "System eth0" ipv4.method manual
nmcli con up "System eth0"
```

⚠️ Adjust IP per system:

* RHEL01 → 172.31.100.90
* RHELAPP01 → 172.31.100.91

![RHEL01 Network](../screenshots/module-01/module-01_01_rhel01_network.png)
![RHELAPP01 Network](../screenshots/module-01/module-01_01_rhelapp01_network.png)

---

## Step 02 — Configure DNS

```bash
cat /etc/resolv.conf
```

![RHEL01 DNS](../screenshots/module-01/module-01_02_rhel01_dns.png)
![RHELAPP01 DNS](../screenshots/module-01/module-01_02_rhelapp01_dns.png)

---

## Step 03 — Enable SSH + Firewall Access

```bash
systemctl enable sshd
systemctl start sshd

firewall-cmd --permanent --add-service=ssh
firewall-cmd --reload
```

![RHEL01 SSH](../screenshots/module-01/module-01_03_rhel01_ssh.png)
![RHELAPP01 SSH](../screenshots/module-01/module-01_03_rhelapp01_ssh.png)

---

## Step 04 — Configure Hosts File

```bash
vi /etc/hosts
```

![RHEL01 Hosts](../screenshots/module-01/module-01_04_rhel01_hosts.png)
![RHELAPP01 Hosts](../screenshots/module-01/module-01_04_rhelapp01_hosts.png)

---

## Step 05 — Baseline System Validation

```bash
hostnamectl
ip a
```

![RHEL01 Baseline](../screenshots/module-01/module-01_05_rhel01_baseline.png)
![RHELAPP01 Baseline](../screenshots/module-01/module-01_05_rhelapp01_baseline.png)

---

## Step 06 — Configure Local Repository (DVD ISO)

```bash
mkdir -p /mnt/dvd
mount /dev/cdrom /mnt/dvd
```

```bash
vi /etc/yum.repos.d/rhel9-dvd.repo
```

```ini
[dvd-baseos]
name=RHEL9 BaseOS
baseurl=file:///mnt/dvd/BaseOS
enabled=1
gpgcheck=0

[dvd-appstream]
name=RHEL9 AppStream
baseurl=file:///mnt/dvd/AppStream
enabled=1
gpgcheck=0
```

```bash
dnf clean all
dnf makecache
```

---

## Step 07 — Install Identity Packages

```bash
dnf install -y realmd sssd sssd-tools oddjob oddjob-mkhomedir adcli krb5-workstation samba-common-tools chrony
```

![Packages Installed](../screenshots/module-01/module-01_06_rhel_packages.png)

---

## Step 08 — Configure Time Synchronization (CRITICAL)

```bash
vi /etc/chrony.conf
```

Add:

```text
server 172.31.100.10 iburst
maxdistance 16.0
```

```bash
systemctl restart chronyd
```

Validate:

```bash
chronyc sources
chronyc tracking
```

![Chrony Sync](../screenshots/module-01/module-01_07_rhel_chrony.png)

---

## Step 09 — Verify DNS Configuration

```bash
cat /etc/resolv.conf
```

![DNS Config](../screenshots/module-01/module-01_08_rhel_dns_config.png)

---

## Step 10 — Validate DNS Resolution

```bash
getent hosts dc01.iampam.lab
nslookup dc01.iampam.lab
```

![DNS Resolution](../screenshots/module-01/module-01_09_rhel_dns_resolution.png)

---

## Step 11 — Firewall Validation

```bash
systemctl status firewalld
firewall-cmd --list-all
```

![Firewall Status](../screenshots/module-01/module-01_10_rhel_firewall_ssh.png)

---

## Step 12 — SSH Validation from MGMT01

```bash
ssh localadmin@rhel01.iampam.lab
ssh localadmin@rhelapp01.iampam.lab
```

![SSH Validation](../screenshots/module-01/module-01_11_rhel_ssh_validation.png)

---

## Step 13 — Validate SELinux Enforcement

```bash
getenforce
cat /etc/selinux/config
```

![SELinux](../screenshots/module-01/module-01_12_rhel_selinux.png)

---

## Step 14 — Reboot and Persistence Validation

```bash
reboot
```

Post-reboot validation:

```bash
hostnamectl
ip a
chronyc tracking
systemctl status sshd
systemctl status firewalld
systemctl status chronyd
```

![Persistence Validation](../screenshots/module-01/module-01_13_rhel_core_system_validation.png)

---

# VALIDATION CHECKLIST

• Network configuration persists
• DNS resolves DC01 correctly
• Chrony synchronized to DC01
• SSH accessible from MGMT01
• Firewall allows SSH
• SELinux enforcing
• Identity packages installed via local repo
• System stable after reboot

---

# EXPECTED OUTCOME

RHEL systems are stable, reachable, properly configured, and ready for Active Directory integration.

---

# ENGINEERING NOTES

• Local DVD repo used due to non-registered RHEL systems
• Chrony configured directly to DC01 (authoritative source)
• Firewall explicitly allows SSH (required for MGMT01 access)
• DNS A records required for FQDN-based connectivity
• Screenshots embedded using relative path:
../screenshots/module-01/
• Structure aligned to repository layout for proper GitHub rendering

---

**E.E. Spence — Identity Engineering | IAMPAM.LAB**
