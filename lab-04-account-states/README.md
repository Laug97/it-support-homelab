# Lab 04 — Active Directory: Locked vs Disabled vs Expired

> **Context:** Real commands on my `lab.local` domain (Windows Server 2022 VM). The two tickets are **simulated**. This lab follows Lab 03, which covered a locked account. It handles the two states that look the same to the user ("I can't log in") but need different fixes.

## Objective

Recognise the three account states a Level 1 analyst meets every day, confirm which one applies before acting, and fix each one correctly:

| State | What the user sees | Correct fix | Needs approval? |
|---|---|---|---|
| **Locked** | "Your account has been locked" | Unlock (Lab 03) | No, after identity verification |
| **Disabled** | "Your account has been disabled" | Re-enable **only** if the business approves | **Yes**, manager / HR |
| **Password expired / must change** | Forced to set a new password | Reset with "change at next logon" | No, after identity verification |

## Environment

| Item | Detail |
|---|---|
| Server | `DC01`, Windows Server 2022 Standard Evaluation, domain `lab.local` |
| Users | OU `Staff`: Sarah Mitchell (`smitchell`), James Chen (`jchen`), Priya Patel (`ppatel`) |
| Tools | PowerShell (ActiveDirectory module), Event Viewer / `Get-WinEvent`, Active Directory Administrative Center |

---

## Setup (lab only)

```powershell
Disable-ADAccount jchen                            # simulate a disabled account
Set-ADUser ppatel -ChangePasswordAtLogon $true     # simulate "must change password"
```

Checking all three users at once, my first attempt failed:

```powershell
Get-ADUser smitchell,jchen,ppatel -Properties Enabled, LockedOut, PasswordExpired
# Get-ADUser : Cannot convert 'System.Object[]' to the type 'ADUser' required by parameter 'Identity'
```

`-Identity` takes **one** user. To check a group of users, filter by OU instead:

```powershell
Get-ADUser -Filter * -SearchBase "OU=Staff,DC=lab,DC=local" `
  -Properties Enabled, LockedOut, PasswordExpired |
  Select Name, Enabled, LockedOut, PasswordExpired
```

| Name | Enabled | LockedOut | PasswordExpired |
|---|---|---|---|
| Sarah Mitchell | True | False | True |
| James Chen | **False** | False | True |
| Priya Patel | True | False | True |

`PasswordExpired = True` means the user has to set a new password at next sign-in. All three test accounts were created with "User must change password at next logon" (Lab 03), so it shows on every row.

![01-disable-expire-and-check-states.png](screenshots/01-disable-expire-and-check-states.png)

---

## Ticket A — "My account has been disabled" (James Chen)

### Diagnosis

1. **Identity verification** first, as always.
2. `Enabled = False`, `LockedOut = False`: the account is **disabled**, not locked. Unlocking would do nothing.
3. **Who disabled it and when?** A disabled account is usually deliberate (leaver, security incident, HR request), so I checked the Security log for **Event ID 4725 – "A user account was disabled"**:

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4725} -MaxEvents 5 |
  Format-List TimeCreated, Message
# A user account was disabled.  Subject: Administrator  Target Account: jchen
```

### Action

Level 1 does **not** re-enable a disabled account on the user's request. I logged the ticket and asked the manager to confirm in writing (simulated approval). After approval:

```powershell
Enable-ADAccount jchen
Get-ADUser jchen -Properties Enabled | Select Name, Enabled
# James Chen   True
```

![02-event-4725-and-re-enable.png](screenshots/02-event-4725-and-re-enable.png)

### Resolution note

> **Issue:** James Chen reported "account disabled" at sign-in.
> **Identity verification:** Confirmed before any change.
> **Diagnosis:** `Get-ADUser` showed Enabled = False, LockedOut = False. Security log Event 4725 showed the account was disabled by Administrator.
> **Action:** Requested and received manager approval, then ran `Enable-ADAccount jchen`.
> **Verification:** Enabled = True; user signed in successfully.

---

## Ticket B — "It forces me to change my password and I don't know the old one" (Priya Patel)

### Diagnosis

`Enabled = True`, `LockedOut = False`, `PasswordExpired = True`. The account is fine; the user just needs a new password.

### Action

After identity verification, I reset to a temporary password and forced a change at next logon, so only the user knows the final password:

```powershell
Set-ADAccountPassword ppatel -Reset -NewPassword (ConvertTo-SecureString "<temporary password>" -AsPlainText -Force)
Set-ADUser ppatel -ChangePasswordAtLogon $true
```

The temporary password goes to the user through a verified channel, never by email to an unverified address.

![03-password-reset-change-at-logon.png](screenshots/03-password-reset-change-at-logon.png)

### Resolution note

> **Issue:** Priya Patel prompted to change password, doesn't remember the current one.
> **Identity verification:** Confirmed before any change.
> **Diagnosis:** Account enabled, not locked, password flagged as expired.
> **Action:** Reset to a temporary password with "change at next logon".
> **Verification:** User signed in with the temporary password and set her own.

---

## Key takeaways

- **Same complaint, three different causes.** Check `Enabled`, `LockedOut` and `PasswordExpired` before doing anything.
- **Disabled is a business decision, not a technical fault.** Find out who disabled it (Event 4725) and get approval before re-enabling.
- **Never set a permanent password for a user.** Always use a temporary one with "change at next logon".
- When a command fails, read the error. It told me exactly what was wrong (one identity at a time), and `-Filter -SearchBase` was the better tool anyway.
