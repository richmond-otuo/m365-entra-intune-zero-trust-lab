# Microsoft 365, Entra ID & Intune Zero Trust Administration Lab

A hands-on IT support and cloud security lab built on **Microsoft 365 Business Premium** (`OtuoEnterprise.onmicrosoft.com`). This project shows how to set up company accounts, protect Windows computers, and block unauthorized access in line with **ISO 27001**, **NCSA NIA v2.1**, and **MITRE ATT&CK** security standards.

## What This Lab Covers
- **User Accounts & Permissions (Microsoft Entra ID):** Created staff accounts (`kofi.mensah`), organized teams into security groups (`Tier2-Helpdesk-Support`), and gave users only the specific admin permissions they need (`Helpdesk Administrator`).
- **Device Security & USB Blocking (Microsoft Intune):** Set up company device rules (`Corporate-Device-Compliance`) and Windows 10/11 security settings (`Corporate-Workstation-Hardening`) to block unauthorized USB drives and keep work laptops safe.
- **Smart Login Rules (Conditional Access):** Built security checks (`Require-Compliant-Devices-For-Exchange`) so only approved, secure company laptops can open company email (Exchange Online) and cloud apps.
- **Login Troubleshooting & Security Response:** Practiced step-by-step IT support fixes—checking sign-in logs to solve login issues, forcing compromised accounts to sign out (`Revoke sessions`), and resetting Multi-Factor Authentication (MFA) for staff.

## Repository Contents
| Module | Documentation | What It Shows |
| :--- | :--- | :--- |
| **01. Accounts & Permissions** | `docs/01-entra-id-rbac-identity.md` | Creating user accounts, security groups, and safe permission levels (RBAC) |
| **02. Device Protection** | `docs/02-intune-compliance-hardening.md` | Windows 10/11 security rules and blocking unauthorized USB drives |
| **03. Smart Login Rules** | `docs/03-conditional-access-zero-trust.md` | Blocking unapproved devices from opening company email |
| **04. IT Support Runbook** | `docs/04-incident-triage-runbook.md` | Investigating login errors, resetting MFA, and writing fix notes |

## Proof of Work
- Screenshots of all active policies and security settings are saved in the `/screenshots/` folder.
