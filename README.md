<p align="center">
  <img src="https://raw.githubusercontent.com/eespence/HYBRID-IDENTITY-ACCESS-MGMT/main/branding/FM-Horizontal-Cropped.png" width="650">
</p>

<h1 align="center">Linux Privileged Access Enforcement Lab</h1>

<p align="center">
  <strong>Enterprise Linux Identity Security | IAMPAM.LAB</strong>
</p>

<p align="center">
  <em>Fairmont Manufacturing — Precision. Security. Mission Success.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Red_Hat_Enterprise_Linux-9-red?style=flat&logo=redhat&logoColor=white">
  <img src="https://img.shields.io/badge/Active_Directory-0078D4?style=flat&logo=microsoft&logoColor=white">
  <img src="https://img.shields.io/badge/Splunk-000000?style=flat&logo=splunk&logoColor=white">
  <img src="https://img.shields.io/badge/Zero_Trust-Enforced-blue?style=flat">
</p>

---

Linux identity enforcement lab demonstrating Active Directory integration, SSSD and Kerberos authentication, SSH access controls, sudo governance, auditd monitoring, Splunk visibility, and Zero Trust-aligned privileged access enforcement across Red Hat Enterprise Linux systems.

---

← [Back to IAMPAM.LAB Ecosystem](https://github.com/eespence/HYBRID-IDENTITY-ACCESS-MGMT)


---

# RHEL-PRIVILEGED-ACCESS-ENFORCEMENT

---

## Repository Overview

The RHEL-PRIVILEGED-ACCESS-ENFORCEMENT repository represents the **system-level enforcement layer** of the IAMPAM.LAB architecture. This repository extends the HYBRID-IDENTITY-ACCESS-MGMT and IAM-PRIVILEGED-ACCESS-ENGINEERING environments, focusing on how identity and privileged access controls are enforced at the operating system level on RHEL systems.

This implementation demonstrates how enterprise Linux systems enforce identity-driven access, restrict administrative paths, and provide full audit visibility aligned with real-world IAM/PAM architectures.

---

## Relationship to Existing Architecture

This repository extends:

HYBRID-IDENTITY-ACCESS-MGMT
IAM-PRIVILEGED-ACCESS-ENGINEERING

Identity is established in the hybrid environment, privileged access control is defined in the PAM layer, and this repository enforces those controls at the operating system level.

This completes the full lifecycle:

**Identity → Access Control → Enforcement → Monitoring**

---

## Architecture Role — Enforcement Layer

This repository represents the **Execution / Enforcement Plane** within the IAMPAM.LAB environment.

• HYBRID → Identity (authentication and identity lifecycle)
• PAM → Access Control (vaulting, RBAC, privileged access governance)
• RHEL → Enforcement (system-level access control and execution)
• Splunk → Visibility (logging, monitoring, detection)

RHEL systems act as controlled entry points where access decisions are enforced, not just defined.

---

## Repository Structure

```bash
modules/
├── 01-rhel-baseline-hardening.md
├── 02-ad-integration-sssd-kerberos.md
├── 03-privileged-access-enforcement.md
├── 04-audit-logging-siem.md
└── 05-access-validation-detection.md

screenshots/
└── module-01 → module-05

README.md
```

---

## Target Systems — RHEL Enforcement Hosts

| System Name | Role                    | OS       | IP Address    |
| ----------- | ----------------------- | -------- | ------------- |
| RHEL01      | Privileged Linux Server | RHEL 9.4 | 172.31.100.90 |
| RHELAPP01   | Application Target Host | RHEL 9.4 | 172.31.100.91 |

These systems function as hardened Linux enforcement nodes within the privileged network.

---

## Enforcement Design Goals

The RHEL enforcement layer is designed to:

• Enforce centralized identity authentication through Active Directory
• Restrict administrative access paths to MGMT01
• Eliminate direct root access
• Enforce least privilege using sudo
• Ensure full auditability of privileged activity
• Provide centralized visibility through SIEM integration

All authentication is centralized. All privilege is controlled. All activity is logged.

---

## Final Configuration Summary

| Control                      | Status   |
| ---------------------------- | -------- |
| Domain Joined                | Enabled  |
| SSSD Integration             | Enabled  |
| Kerberos Authentication      | Enabled  |
| SSH Access Restriction       | Enforced |
| Root Login                   | Disabled |
| Sudo Enforcement             | Enforced |
| Administrative Path (MGMT01) | Enforced |
| Auditd Logging               | Enabled  |
| Splunk Forwarding            | Enabled  |
| NTP Synchronization          | Enabled  |
| DNS Control                  | Enforced |

---

## Core Enforcement Components

SSH serves as the controlled entry point into the system and is restricted to authorized users. PAM enforces authentication policies and integrates with Kerberos. SSSD provides centralized identity resolution from Active Directory. sudo enforces least privilege access and controls privilege escalation. auditd captures privileged activity and ensures traceability. Splunk Universal Forwarder enables centralized visibility and detection.

---

## Administrative Access Model

All administrative activity is designed to originate from MGMT01 (172.31.100.20). Direct administrative access from CLIENT01 is not part of the approved administrative path.

Credentials are managed through enterprise PAM systems documented in the IAM-PRIVILEGED-ACCESS-ENGINEERING repository and are not stored locally on RHEL systems.

---

## Logging and Monitoring Integration

RHEL systems forward logs to SIEM01 (Splunk Enterprise). Log sources include auditd, SSH authentication logs, sudo activity, and system events.

This provides centralized monitoring, detection capability, and full audit visibility across privileged operations.

---

## Module Breakdown

[Module 01 — RHEL System Baseline and Hardening](./modules/01-rhel-baseline-hardening.md)
Establishes operating system baseline configuration including networking, updates, services, and foundational security controls.

[Module 02 — Active Directory Integration (SSSD + Kerberos)](./modules/02-ad-integration-sssd-kerberos.md)
Implements centralized identity authentication and directory integration using Active Directory.

[Module 03 — Privileged Access Enforcement (SSH + sudo)](./modules/03-privileged-access-enforcement.md)
Enforces controlled access paths, disables root login, and implements least privilege access using sudo.

[Module 04 — Audit and Logging Configuration (auditd + Splunk)](./modules/04-audit-logging-siem.md)
Captures privileged activity and forwards logs to Splunk using the Splunk Universal Forwarder for centralized monitoring and analysis.

[Module 05 — Access Validation and Detection (Enforcement + SIEM Detection)](./modules/05-access-validation-detection.md)
Validates identity enforcement, privilege controls, audit logging, and SIEM detection by simulating real-world activity and confirming visibility of both authorized and unauthorized actions.

---

## Security Model Alignment

This implementation aligns with:

• Zero Trust principles
• NIST 800-53 access control and audit requirements
• DISA STIG guidance for RHEL systems
• CIS benchmark recommendations where applicable

Controls are implemented with enforcement, auditability, and operational integrity as primary objectives.

---

## Key Threat Mitigations

• Credential theft from endpoints
• Unauthorized SSH access
• Privilege escalation abuse
• Lateral movement across systems
• Unmonitored administrative activity

The enforcement layer ensures identity-based access is controlled, restricted, and fully observable.

---

## Engineering Notes and Incident Reference

During implementation, an identity resolution issue was encountered related to SSSD configuration and domain integration. This impacted group-based access enforcement and required validation of Kerberos, DNS, and SSSD settings.

This scenario reflects real-world IAM troubleshooting and reinforces the importance of identity dependency validation before enforcing access controls.

---

## Final Summary

The RHEL-PRIVILEGED-ACCESS-ENFORCEMENT repository demonstrates how identity and privileged access controls are enforced at the operating system level within an enterprise environment. This implementation validates the ability to integrate Linux systems with centralized identity platforms, enforce strict administrative access controls, implement least privilege execution, and provide full audit visibility through SIEM integration.

This represents the final enforcement layer required to transform identity and PAM design into real, operational security controls.

---

**E.E. Spence — Identity Engineering | IAMPAM.LAB**
