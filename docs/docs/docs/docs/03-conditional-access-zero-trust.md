# 03. Smart Login Rules & Zero Trust Access Control (Conditional Access)

## Objective
Build and activate a **Conditional Access** policy (`Require-Compliant-Devices-For-Exchange`) in **Microsoft Entra ID** (`entra.microsoft.com`) so only Intune-approved, compliant company devices can open company email (**Exchange Online**) and cloud resources.

---

## Why This Matters in Real Companies
A valid username and password—or even a stolen login session—should never be enough to access company email from an unmanaged personal laptop or infected computer. Aligned with **Zero Trust** principles ("Never trust, always verify"), **ISO 27001**, and **NCSA NIA v2.1** access controls, Conditional Access checks both **who** is signing in and **whether their device is healthy** before granting access to company data.

---

## Step-by-Step Lab Configuration

### Step 1: Build the Conditional Access Policy in Report-Only Mode
1. Opened **Microsoft Entra admin center** (`entra.microsoft.com`) > **Protection** > **Conditional Access** > **Policies** > **+ New policy**.
2. Named the policy **`Require-Compliant-Devices-For-Exchange`**.
3. Configured **Assignments**:
   - **Users:** Selected **Select users and groups** > **Users and groups** > **`Tier2-Helpdesk-Support`** (included a break-glass admin exclusion best practice so emergency admin access is never locked out).
   - **Target resources:** Selected **Cloud apps** > **Select apps** > **`Office 365 Exchange Online`**.
4. Configured **Access controls**:
   - **Grant:** Selected **Grant access** and checked **`Require device to be marked as compliant`** (linking directly to the `Corporate-Device-Compliance` Intune policy from Module 02).
5. Saved the policy initially in **`Report-only`** mode to verify impact before live enforcement.

### Step 2: Transition from Security Defaults to Custom Conditional Access
Because Microsoft Entra ID blocks custom Conditional Access enforcement while baseline **Security Defaults** are active:
1. Navigated to **Identity** > **Overview** > **Properties**.
2. Clicked **Manage security defaults** at the bottom of the page.
3. Switched **Security defaults** to **`Disabled`** (selecting *"My organization is using Conditional Access"* as the reason) and clicked **Save**.

### Step 3: Activate Live Zero Trust Enforcement
1. Returned to **Protection** > **Conditional Access** > **Policies** and opened **`Require-Compliant-Devices-For-Exchange`**.
2. Changed **Enable policy** from `Report-only` to **`On`** and clicked **Save**.

---

## Verification & Security Check
- **Policy State:** Confirmed `Require-Compliant-Devices-For-Exchange` displays **On** in the Conditional Access policies dashboard.
- **Sign-In Evaluation:** Tested login behavior in **Entra ID > Monitoring & health > Sign-in logs** under the **Conditional Access** tab to verify that access requests evaluate device compliance (`Success` for compliant managed devices; `Failure` / blocked for unmanaged or non-compliant devices).
