# Lab 03 — Active Directory: Domain Build & Account Lockout

> **Context:** Real domain build on my Windows Server 2022 VM, then a **simulated** Level 1 ticket ("my account is locked") worked end to end, with identity verification.

## Objective

Build an Active Directory domain from scratch, create a small set of staff accounts, and handle the single most common service desk ticket: a locked-out user — properly, including identity verification before any change.

## Environment

| Item | Detail |
|---|---|
| Server | `DC01` — Windows Server 2022 Standard Evaluation, VirtualBox VM, 4 GB RAM |
| Domain | `lab.local` (NetBIOS `LAB`), AD DS + DNS |
| Tools | PowerShell (`Install-WindowsFeature`, `Install-ADDSForest`, `Get-ADUser`, `Set-ADDefaultDomainPasswordPolicy`), Active Directory Users and Computers (ADUC) |

---

## Part A — Building the domain

The server already had the name `DC01` but had never been promoted — ADUC opened with a red X and no domain.

```powershell
# 1. Install the role + management tools
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools

# 2. Promote to Domain Controller (new forest) and install DNS
Install-ADDSForest -DomainName "lab.local" -DomainNetbiosName "LAB" -InstallDns
```

Two things worth noting from the build:

- The first attempt failed with *"The Directory Services Restore Mode password does not meet the password complexity requirements"* — the DSRM password must have upper, lower, number and symbol. Same policy users hit when a new password is rejected.
- The post-promotion reboot hung on "Restarting" for 20+ minutes. A forced reset (VirtualBox → Machine → Reset) brought it back with the promotion complete. Documented because in a real environment that reset would need a change approval.

**Verification:**

```powershell
Get-ADDomain | Select DNSRoot, PDCEmulator
# lab.local   DC01.lab.local
```

![00-get-addomain.png](screenshots/00-get-addomain.png)

### Staff accounts

Created an OU `Staff` and three users, each with **"User must change password at next logon"** — the standard way to hand out a temporary first password.

| User | Logon |
|---|---|
| Sarah Mitchell | `smitchell` |
| James Chen | `jchen` |
| Priya Patel | `ppatel` |

![04-aduc-staff-ou.png](screenshots/04-aduc-staff-ou.png)

---

## Part B — Ticket INC0002: "My account is locked"

### Setup (lab only)

A fresh domain never locks accounts (threshold = 0), so a typical corporate policy was applied first:

```powershell
Set-ADDefaultDomainPasswordPolicy -Identity lab.local `
  -LockoutThreshold 5 -LockoutDuration 00:30:00 -LockoutObservationWindow 00:30:00
```

Then six failed logons were generated for `smitchell` via LDAP binds with a wrong password.

> First simulation attempt used `net use` and **did not** lock the account — `Get-ADUser` still showed `LockedOut: False`. Useful lesson: always confirm the account state before acting; if AD says it's not locked, unlocking it fixes nothing and the real problem is elsewhere (wrong password, disabled account, Caps Lock, machine off the domain).

![01-lockedout-false-before-simulation.png](screenshots/01-lockedout-false-before-simulation.png)

### The call

> *"Hi, it's Sarah Mitchell from Accounts. I'm trying to log in and it says my account is locked. I have a payment run due in 20 minutes. Can you just unlock it?"*

### Diagnosis

1. **Identity verification first** — employee ID and manager's name, checked against the directory. No change is made on a caller's say-so, regardless of urgency.
2. ADUC → `Staff` → Sarah Mitchell → **Account** tab: *"This account is currently locked out on this Active Directory Domain Controller."*
3. PowerShell confirmation:
   ```powershell
   Get-ADUser smitchell -Properties LockedOut, BadLogonCount | Select Name, LockedOut, BadLogonCount
   # Sarah Mitchell   True   5
   ```
4. Account is **locked**, not **disabled** — two different states, two different actions.
5. Asked the user: recent password change? signed in on other devices (phone, tablet)? → No. (A saved old password on another device is the #1 cause of repeat lockouts.)

![03-aduc-account-tab-locked.png](screenshots/03-aduc-account-tab-locked.png)

### Action

ADUC → Account tab → tick **Unlock account** → OK.

### Verification

```powershell
Get-ADUser smitchell -Properties LockedOut | Select Name, LockedOut
# Sarah Mitchell   False
```

![02-lockedout-true-then-false.png](screenshots/02-lockedout-true-then-false.png)

### Resolution note

> **Issue:** User (Sarah Mitchell, Accounts) called reporting she couldn't log in — "account is locked" message. Urgent: payment run due.
> **Identity verification:** Confirmed employee ID and manager's name before making changes.
> **Diagnosis:** ADUC → Account tab showed "This account is currently locked out". `Get-ADUser` confirmed LockedOut = True, BadLogonCount = 5 (threshold reached). Account enabled, not disabled. User confirmed no recent password change and no other devices signed in.
> **Action:** Unlocked the account via ADUC → Account → "Unlock account".
> **Verification:** `Get-ADUser` showed LockedOut = False. User logged in successfully and confirmed access. Advised her to call back if it locks again (would indicate a stale credential on another device).

---

## Key takeaways

- **Verify identity before touching any account.** Urgency from the caller is not a reason to skip it — it's a classic social-engineering lever.
- **Confirm the state before acting.** Locked ≠ disabled ≠ expired password. Check which one it is.
- **Ask about other devices.** Otherwise the account locks again in 10 minutes and the user calls back.
- **Document the unlock** with the evidence: who, when, what was checked, what was done, how it was verified.

## What I learned

- Building the domain myself (role, promotion, DSRM password, a hung reboot) showed me what sits behind the ADUC console I will use every day.
- Identity verification comes before any account change, especially when the caller is in a hurry. Urgency is exactly what social engineering relies on.
- Locked, disabled and expired are three different states with three different fixes. Confirm which one it is before acting — my first simulation had not locked the account at all, and `Get-ADUser` showed it.
- Asking about other signed-in devices is the question that prevents the second call half an hour later.
