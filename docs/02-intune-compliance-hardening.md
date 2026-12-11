# 02. Device Security Rules & USB Blocking (Microsoft Intune)

## Objective
Create and assign Windows 10/11 security baselines in **Microsoft Intune** (`intune.microsoft.com`) to verify that company laptops meet minimum health requirements (`Corporate-Device-Compliance`) and block unauthorized USB storage devices (`Corporate-Workstation-Hardening`).

---

## Why This Matters in Real Companies
Unsecured laptops and unknown USB flash drives are two of the easiest ways malware enters an office network or sensitive company data walks out the door. Aligned with **ISO 27001** (Asset & Media Protection) and **NCSA NIA v2.1** endpoint controls, Intune ensures every Windows workstation has active antivirus, firewall, and disk encryption—while blocking removable USB storage before data theft or malware infection can happen.

---

## Step-by-Step Lab Configuration

### Step 1: Build a Windows 10/11 Compliance Baseline
1. Opened **Microsoft Intune admin center** (`intune.microsoft.com`) > **Devices** > **Compliance** > **Create policy**.
2. Selected **Platform:** `Windows 10 and later` and **Profile type:** `Windows 10/11 compliance policy`.
3. Named the policy **`Corporate-Device-Compliance`** and enabled core health checks:
   - **Device Health:** Require **BitLocker** drive encryption and **Secure Boot** enabled.
   - **System Security:** Require **Windows Defender Antivirus**, **Real-time protection**, and **Windows Firewall** turned on.
4. Assigned the policy to the **`Tier2-Helpdesk-Support`** security group and clicked **Create**.

### Step 2: Block Unauthorized Removable USB Storage (Hardening)
1. Went to **Devices** > **Configuration** > **Create** > **New policy**.
2. Selected **Platform:** `Windows 10 and later` and **Profile type:** `Settings catalog`.
3. Named the profile **`Corporate-Workstation-Hardening`**.
4. In the Settings picker, searched **`Removable Storage`** and configured:
   - **Removable Disks: Deny write access:** `Enabled` (prevents copying company files onto external USB drives).
   - **Removable Disks: Deny read access:** `Enabled` (prevents opening files or running malware from unknown USB drives).
5. Assigned the configuration profile to **`Tier2-Helpdesk-Support`** and clicked **Create**.

---

## Verification & Security Check
- **Policy Status:** Confirmed both `Corporate-Device-Compliance` and `Corporate-Workstation-Hardening` appear as **Active / Assigned** in the Intune portal.
- **Zero Trust Readiness:** Verified that the compliance state (`Compliant` vs. `Not compliant`) is ready to act as a gatekeeper for Conditional Access rules in Module 03.

![Microsoft Intune Windows 10/11 Device Compliance Policy](../screenshots/intune-compliance-usb.jpg)
