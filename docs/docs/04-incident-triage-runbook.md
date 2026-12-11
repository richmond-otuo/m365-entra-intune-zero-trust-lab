# 04. Helpdesk Incident Triage & Security Response Runbook (Microsoft Entra ID & Sentinel)

## Objective
Establish a repeatable **Level 1 / Level 2 IT Support and SOC Triage Runbook** for **Microsoft Entra ID** (`OtuoEnterprise.onmicrosoft.com`) to diagnose user login lockouts, contain suspected account compromises, reset Multi-Factor Authentication (MFA), and document root-cause resolution notes within SLA targets.

---

## Why This Matters in Real Companies
When an employee is locked out of company email or clicks a phishing link, speed and consistency matter. A structured runbook aligned with **MITRE ATT&CK** (*T1078 – Valid Accounts*, *T1110 – Brute Force*), **ISO 27001** (Incident Management), and **NCSA NIA v2.1** ensures helpdesk and SOC analysts distinguish normal user mistakes from active account takeovers—containing threats in minutes while keeping clear audit records.

---

## Scenario A: Troubleshooting Blocked Sign-Ins & Conditional Access Lockouts

### 1. Inspect Entra ID Sign-In Logs
1. Open **Microsoft Entra admin center** (`entra.microsoft.com`) > **Identity** > **Monitoring & health** > **Sign-in logs**.
2. Filter by **User** (e.g., `kofi.mensah@OtuoEnterprise.onmicrosoft.com`) and **Status:** `Failure` or `Interrupted`.
3. Open the failed sign-in event and inspect three key tabs:
   - **Basic info:** Check the **Sign-in error code** (e.g., `53003` = blocked by Conditional Access; `50126` = invalid username or password; `50074` = MFA required).
   - **Device info:** Verify whether the device is **Compliant**, **Managed**, and running an approved OS.
   - **Conditional Access:** Identify which policy triggered (`Require-Compliant-Devices-For-Exchange`) and why the grant control failed.

### 2. Resolution Steps
- **If the user signed in from an unmanaged personal device:** Inform the user of company Zero Trust policy and guide them to sign in from their Intune-enrolled work workstation.
- **If a managed work laptop shows `Not compliant`:** Open **Microsoft Intune admin center** (`intune.microsoft.com`) > **Devices** > **All devices**, locate the device, check which setting failed under **Device compliance** (`Corporate-Device-Compliance`), remediate (e.g., enable BitLocker or update Defender definitions), and trigger **Sync**.

---

## Scenario B: Suspected Account Compromise & Phishing Containment

### 1. Immediate Containment (First 5 Minutes)
If sign-in logs reveal unfamiliar IP locations, impossible travel, or suspicious MFA prompts:
1. **Revoke Active Sessions:** Open **Entra ID > Users > All users** > select the affected user > click **Revoke sessions** on the Overview bar (invalidates all active refresh tokens across Outlook, Teams, and browsers).
2. **Reset Password:** Click **Reset password** to generate a strong temporary password and require immediate change at next sign-in.
3. **Reset MFA Methods:** Go to **Authentication methods** > click **Require re-register multifactor authentication** so any attacker-registered authenticator app or phone number is cleared.

### 2. Post-Incident Verification & SIEM Correlation
- Review **Audit logs** (`Reset user password`, `User registered security info`) and correlate sign-in IP addresses in **Microsoft Sentinel** using KQL (`SigninLogs | where UserPrincipalName == "kofi.mensah@OtuoEnterprise.onmicrosoft.com" | where ResultType != 0`) to confirm no further unauthorized attempts succeed.
- Check **Exchange Online** mailbox rules to ensure no unauthorized auto-forwarding rules were created during the session window.

---

## Standard Ticket Closure & SLA Documentation Template
Every resolved support or security ticket is logged using the following structured root-cause format:

```text
[TICKET SUMMARY]
- Affected User / Asset: <UPN / Device Hostname>
- Issue Category: <Identity & / Access Conditional Sign-In Suspicious>
- Root Cause: <e.g., Sign-in error 53003 triggered by Require-Compliant-Devices-For-Exchange from unmanaged endpoint>
- Actions Taken:
