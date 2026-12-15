# Lab 07 — Microsoft Entra Join + Intune Enrollment (and "registered" vs "joined")

> **Context:** **Real build** in a Microsoft 365 Business Premium **trial** tenant (`Lautaro IT Lab`), with a Windows 11 VM. Part of my endpoint-management lab. The "registered vs joined" problem below really happened during the build.

## Objective

Get a Windows 11 device **Microsoft Entra joined** and **automatically enrolled in Intune**, the way a company laptop is set up for a new starter, and understand the difference between the ways a device can be connected to Entra ID.

## Environment

| Item | Detail |
|---|---|
| Tenant | Microsoft 365 Business Premium trial (Entra ID P1 + Intune) |
| Device | VM `WIN11-INTUNE01`, Windows 11 Enterprise Evaluation, VirtualBox, NAT network, local account `localadmin` |
| Test user | Sarah Mitchell (`sarah@…onmicrosoft.com`), Business Premium licence |
| Tools | Microsoft 365 admin center, Intune admin center, Settings → Access work or school, `dsregcmd /status` |

---

## Part A — Preparing the tenant

1. Created the user **Sarah Mitchell** and assigned a **Business Premium** licence (this includes Intune).
2. In Intune → **Windows enrollment → Automatic enrollment**, set **MDM user scope = All**. Any licensed user who joins a device to Entra ID gets it enrolled in Intune automatically.
3. Before signing in as Sarah, reset her password in the admin center with "require change at next sign-in".

## Part B — The problem: the device was only "registered"

I signed in on the VM with Sarah's account through **Settings → Accounts → Access work or school → Connect** ("Add a work or school account"). Sarah's account appeared in the list, but the device did **not** show up in Intune as a company device.

![01-work-account-added-registered-only.png](screenshots/01-work-account-added-registered-only.png)

### Diagnosis

Instead of guessing, I checked the device state:

```text
dsregcmd /status

AzureAdJoined   : NO
WorkplaceJoined : YES
```

*(Output values taken from my notes at the time; the screenshot below is from after the fix.)*

**WorkplaceJoined = YES** means the device was only **Entra registered**. That is the "bring your own device" mode: a personal device with a work account added. **AzureAdJoined = NO** means it was not a company-owned, Entra-joined device. "Connect" adds a work account to a personal device; it doesn't join the device.

| State | What it means | Typical use |
|---|---|---|
| **Entra registered** | Personal device with a work account added | BYOD, phones |
| **Entra joined** | Device owned by the organisation, users sign in with work accounts | Cloud-only company laptops |
| **Hybrid joined** | Joined to on-prem AD **and** Entra ID | Companies that still have domain controllers |

### Action

1. **Disconnected** the work account from Access work or school.
2. Used **Settings → Accounts → Access work or school → Connect → "Join this device to Microsoft Entra ID"** (the option at the bottom of the window).
3. Signed in as Sarah and completed **MFA registration** on first sign-in.

### Verification

```text
dsregcmd /status

AzureAdJoined : YES
DomainJoined  : NO
DeviceAuthStatus : SUCCESS
TenantName    : Lautaro IT Lab
```

![04-dsregcmd-status-joined.png](screenshots/04-dsregcmd-status-joined.png)

*(Signed in as Sarah. Device ID, thumbprint and key container ID are masked; the output is cut before the tenant ID.)*

What I check in this output:

| Field | Why it matters |
|---|---|
| **AzureAdJoined / DomainJoined** | Which kind of join the device has (cloud, on-prem, or both = hybrid) |
| **DeviceAuthStatus : SUCCESS** | The device can authenticate to Entra ID |
| **TpmProtected : YES** | The device keys are stored in the TPM |
| **TenantName** | Which organisation the device belongs to |
| **AzureAdPrt** (SSO State section) | Whether the user has a Primary Refresh Token, needed for single sign-on to Microsoft 365 apps |

In the **Intune admin center → Devices → Windows**, the device appeared:

| Device | Managed by | Ownership | Compliance | Primary user |
|---|---|---|---|---|
| WIN11-INTUNE01 | Intune | **Corporate** | Compliant | Sarah Mitchell |

![02-intune-windows-devices.png](screenshots/02-intune-windows-devices.png)
![03-intune-device-overview.png](screenshots/03-intune-device-overview.png)

## Side issue: the VM hung on "Restarting"

After installing Guest Additions and Windows updates, the VM sat on "Restarting" with no progress. I took two screenshots a few minutes apart to confirm it was truly frozen (not just slow), then used **VirtualBox → Machine → Reset**. It booted normally. On a real machine, a forced restart during updates needs more care, but checking "frozen vs slow" before acting is the same idea.

## Open question I'm investigating next

The device shows **Compliant** even though I haven't assigned a compliance policy yet. My understanding so far: the tenant setting **"Mark devices with no compliance policy assigned as"** is set to *Compliant*. The device page also shows **Error: 1** under the built-in default compliance policy, which I'm checking after a sync.

## Resolution note

> **Issue:** Windows 11 device with a work account added was not enrolled in Intune as a corporate device.
> **Diagnosis:** `dsregcmd /status` → AzureAdJoined: NO, WorkplaceJoined: YES. The device was Entra *registered* (BYOD), not *joined*.
> **Action:** Removed the work account, re-joined with "Join this device to Microsoft Entra ID" using the licensed user; MFA registered on first sign-in.
> **Verification:** AzureAdJoined: YES. Device listed in Intune as Managed by Intune, Corporate, primary user Sarah Mitchell.

## Key takeaways

- **"Connect" ≠ "Join".** Adding a work account only registers the device. Joining makes it a company device.
- **`dsregcmd /status` is the first check** for any "device not in Intune / can't access company resources" ticket.
- Automatic enrollment only works if the user is **licensed** and inside the **MDM user scope**.
- Check what the tenant does by default before trusting a green "Compliant".

## Next steps in this lab

- [ ] Compliance policy (BitLocker + password) assigned to a security group
- [ ] App deployment: Required vs Available (Company Portal)
- [ ] Windows Autopilot: hardware hash upload and a fresh-device enrollment
