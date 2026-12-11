# 01. User Accounts, Security Groups & Safe Permissions (Microsoft Entra ID)

## Objective
Set up staff accounts, organize support teams into security groups, and assign **Role-Based Access Control (RBAC)** permissions in **Microsoft Entra ID** (`OtuoEnterprise.onmicrosoft.com`) so helpdesk technicians only have the exact permissions needed for their daily job—nothing more.

---

## Why This Matters in Real Companies
Giving every IT staff member full "Global Administrator" access is a major security risk. If one technician's password is stolen, an attacker could take over the entire company. By using **least-privilege permissions** (ISO 27001 & NCSA NIA v2.1 best practice), a Tier 2 Helpdesk technician can reset staff passwords and check sign-in errors without being able to delete company domains or change billing settings.

---

## Step-by-Step Lab Configuration

### Step 1: Create a Team Security Group
Instead of assigning permissions one person at a time, I created a security group to manage permissions cleanly:
1. Opened **Microsoft Entra admin center** (`entra.microsoft.com`) > **Identity** > **Groups** > **All groups**.
2. Clicked **New group** and configured:
   - **Group type:** `Security`
   - **Group name:** `Tier2-Helpdesk-Support`
   - **Group description:** `Tier 2 IT Support technicians authorized for user password resets and basic account troubleshooting.`
   - **Membership type:** `Assigned`
3. Clicked **Create**.

### Step 2: Create a Staff Account & Assign a License
1. Went to **Identity** > **Users** > **All users** > **New user** > **Create new user**.
2. Entered user details:
   - **User principal name:** `kofi.mensah@OtuoEnterprise.onmicrosoft.com`
   - **Display name:** `Kofi Mensah` *(Lab test profile)*
   - **Job title:** `Tier 2 IT Support Specialist`
   - **Department:** `IT Operations`
3. Under **Assignments**, assigned a **Microsoft 365 Business Premium** license and added the user to the **`Tier2-Helpdesk-Support`** security group.

### Step 3: Assign Least-Privilege Admin Role (RBAC)
1. Opened the user's profile > **Assigned roles** > **+ Add assignments**.
2. Selected **`Helpdesk Administrator`** (allows resetting passwords for non-admin users, managing service requests, and monitoring service health).
3. Verified that high-risk roles (`Global Administrator`, `Privileged Role Administrator`, `Security Administrator`) remained unassigned.

---

## Verification & Security Check
- **Group Membership:** Confirmed `kofi.mensah` appears under `Tier2-Helpdesk-Support` > **Members**.
- **Active Role Scope:** Confirmed `Helpdesk Administrator` is listed as **Active** at the directory scope.
- **Audit Trail:** Verified creation events in **Entra ID > Monitoring & health > Audit logs** (`Add user`, `Add member to group`, `Add member to role`).

![Entra ID Security Group and RBAC User Assignment](../screenshots/entra-rbac-group.jpg)
