# Lab 02 — Windows Troubleshooting: Low Disk Space & Application Crashes

> **Context:** Two **real incidents** on my own equipment, handled as Level 1 tickets.
> Not a simulation — these actually happened while setting up the lab.

## Objective

Practise the two most common "my computer is misbehaving" tickets: a machine running out of disk space, and an application that keeps closing on its own. Both solved with built-in Windows tools only.

## Environment

| Item | Detail |
|---|---|
| Ticket 1 | Host laptop — Windows 11 Pro, 477 GB SSD |
| Ticket 2 | VirtualBox VM — Windows Server 2022, 4 GB RAM |
| Tools | PowerShell (`Get-ChildItem`, `Measure-Object`, `Remove-Item`, `Get-PSDrive`), Task Manager, Event Viewer, VirtualBox Guest Additions |

---

## Ticket 1 — Low disk space (INC0003)

**Symptom:** 73 GB free of 477 GB — not enough to run two VMs for the lab.

### Diagnosis: measure, then narrow down

Rule: **never delete anything before you know where the space went.** Three levels of measurement, same command each time, one folder deeper:

| Level | Scope | Biggest folder | Size |
|---|---|---|---|
| 1 | `C:\` | `Users` | 142 GB |
| 2 | `C:\Users\<me>` | `AppData` | 138 GB |
| 3 | `AppData\Local` + `Roaming` | `Local\Temp` | **80 GB** |

Command used (read-only, run at each level):

```powershell
Get-ChildItem <path> -Directory -Force |
  ForEach-Object {
    $s = (Get-ChildItem $_.FullName -Recurse -File -Force -ErrorAction SilentlyContinue |
          Measure-Object Length -Sum).Sum
    "{0,8:N1} GB  {1}" -f ($s/1GB), $_.FullName
  } | Sort-Object -Descending
```

![01-disk-level1-users.png](screenshots/01-disk-level1-users.png)
*console output reproduced from the session log — Temp was already cleared when screenshots were taken*
![02-disk-level3-temp-80gb.png](screenshots/02-disk-level3-temp-80gb.png)

> Note: Documents and Downloads reported inflated sizes because they are OneDrive-redirected and `-Force` counts cloud-only placeholders. Good reminder to cross-check numbers that don't add up.

### Action

```powershell
Remove-Item "$env:TEMP\*" -Recurse -Force -ErrorAction SilentlyContinue
```

Safe because `Temp` holds only disposable files created by applications. Files in use by open programs are skipped automatically. No user data touched. Docker, browser and npm caches were left alone (apps in use).

### Verification

```powershell
Get-PSDrive C
```

**Before: 73 GB free → After: 125 GB free (52 GB recovered).**

![03-disk-after-get-psdrive.png](screenshots/03-disk-after-get-psdrive.png)

### Resolution note

> **Issue:** Laptop running low on disk space (73 GB free of 477 GB).
> **Diagnosis:** Measured folder sizes with `Get-ChildItem` + `Measure-Object`, narrowing down level by level: `C:\` → `Users` (142 GB) → `AppData` → `Local\Temp` (80 GB).
> **Action:** Deleted the contents of the Temp folder with `Remove-Item`. Safe because Temp only holds disposable application files.
> **Verification:** `Get-PSDrive C` showed 125 GB free (52 GB recovered). No user data touched.

---

## Ticket 2 — Screen flickering, Server Manager closing (INC0004)

**Symptom:** On the Windows Server VM, the screen flickered every ~60 seconds and Server Manager and the Start menu closed on their own. Task Manager and Event Viewer stayed open.

### Diagnosis

| Step | Checked | Result |
|---|---|---|
| 1 | Task Manager → CPU / memory | Normal (CPU 4–9%) — not a resource problem |
| 2 | Host: `bcdedit /enum` → `hypervisorlaunchtype` | `Auto` → Hyper-V running under VirtualBox. Disabled it (`off`) and rebooted. **Flicker continued** — not the cause, but a worthwhile fix for VM stability |
| 3 | VM RAM | 4096 MB — sufficient |
| 4 | Event Viewer → **System** log | Only `Kernel-Power 41` / `EventLog 6008` from a previous unclean shutdown. Red herring |
| 5 | Event Viewer → **Application** log | **Event ID 1000, Application Error: `dwm.exe` crashing every minute**, exception `0x8898009b` (graphics/Direct3D error), followed each time by `Desktop Window Manager 9027` (restart) |

`dwm.exe` is the Desktop Window Manager — the process that draws windows. When it crashes, the screen goes black for an instant (the flicker) and any window depending on it at that moment is lost. A repeating graphics error inside a VM points at the **VM display drivers = VirtualBox Guest Additions**.

![04-eventvwr-event1000-dwm.png](screenshots/04-eventvwr-event1000-dwm.png)

### Action

1. VM menu → Devices → Insert Guest Additions CD image
2. Inside the VM: `D:\VBoxWindowsAdditions.exe` → Run as administrator → Install (Direct3D support **not** selected) → Reboot

### Verification

Monitored for 5+ minutes after reboot: no flicker, Server Manager stable, no new Event 1000 entries in the Application log.

![05-server-manager-stable.png](screenshots/05-server-manager-stable.png)

### Resolution note

> **Issue:** Windows Server 2022 VM screen flickering every ~60 seconds; Server Manager and Start menu closing on their own.
> **Diagnosis:** Task Manager showed normal CPU and memory. Event Viewer → System log showed only an old unclean shutdown (Kernel-Power 41). Application log showed **Event ID 1000: dwm.exe crashing repeatedly**, exception code 0x8898009b (graphics error). Pointed to the VM's display drivers.
> **Action:** Reinstalled VirtualBox Guest Additions 7.0.20 and rebooted the VM.
> **Verification:** Monitored for 5 minutes after reboot: no flickering, Server Manager stable, no new Event 1000 entries.

---

## Key takeaways

- **Measure before deleting.** Three read-only commands found 80 GB of safe-to-delete files; nothing of the user's was touched.
- **The System log is not the only log.** Application crashes live in the Application log. Event ID 1000 + the faulting process name + exception code is usually the whole answer.
- **Rule out, don't just rule in.** Hyper-V, CPU and RAM were all checked and eliminated before the real cause was found. That is still diagnosis.
- **A fix is not done until it's verified** — and "verified" means watched for a while, not "it opened once".

## What I learned

- Measure before deleting. Three read-only commands found 80 GB of safe-to-delete files, and I never had to touch anything of mine.
- The System log is not the only log. The answer to "an app keeps closing" was in the Application log: Event ID 1000, the process name and the exception code.
- Ruling things out (CPU, RAM, Hyper-V) is part of the diagnosis, even when none of them turns out to be the cause.
- Writing the resolution note forced me to name every tool and command I used. If I could not name it, I did not really know what I had done.
