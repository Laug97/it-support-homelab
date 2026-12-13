# Lab 06 — Low Disk Space on a VM Host (Measure Before You Delete)

> **Context:** **Real incident** on my own laptop, the host that runs all my lab VMs. Similar to Lab 02, but here the risk was different: some of the big files belonged to virtual machines that were still in use.

## Ticket INC0005 — "My C: drive is red"

![01-c-drive-33gb-free.png](screenshots/01-c-drive-33gb-free.png)

- **C:** showed **33.6 GB free of 474 GB** (red bar).
- A network drive **S:** (`\\192.168.56.101`) showed a red X.

## Diagnosis

### 1. The red X on S: is not a fault

S: is a share inside a lab VM, reached over the VirtualBox host-only network. When that VM is off, the share is offline, so Windows shows a red X. **Expected behaviour, no action needed.** Explaining this to the user is part of the fix.

### 2. Measure first, delete second

The biggest items were in `Downloads`: installer ISOs, archives and virtual disks from building the lab.

Before deleting anything, I checked which disk images VirtualBox still **knows about** and whether any were **in use**:

```powershell
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" list dvds | Select-String "Location|In use"
```

The ISOs were registered but none showed **"In use"**, so they were safe to remove.

One large file in Downloads was a **live virtual disk** (my Kali Linux VM's `.vdi`). Deleting it would have destroyed a working VM, so **it was kept**. This is the main lesson of the ticket: a big file is not always junk.

## Action

Removed only the files I had confirmed were not needed: old ISOs, installers and zipped archives (Windows Server and Windows 11 evaluation ISOs, Ubuntu ISO, a Kali archive, old installers).

```powershell
cd "$env:USERPROFILE\Downloads"
Remove-Item "<ISO and installer files confirmed not in use>" -Verbose
```

## Verification

```powershell
Get-PSDrive C | Select-Object @{n='Free GB';e={[math]::Round($_.Free/1GB,1)}}
# Free GB
# 68.7
```

![02-vboxmanage-list-dvds-and-cleanup.png](screenshots/02-vboxmanage-list-dvds-and-cleanup.png)
![03-c-drive-68gb-free.png](screenshots/03-c-drive-68gb-free.png)

Free space went from **33.6 GB to 68.7 GB** (about 35 GB recovered).

## Resolution note

> **Issue:** C: drive low on space (33.6 GB free of 474 GB). S: drive showing a red X.
> **Diagnosis:** Space used mainly by ISOs and installers in Downloads. `VBoxManage list dvds` showed no ISO in use. One large file was a live VM disk (Kali `.vdi`), so it was kept. S: is a VM share that is offline while the VM is off: expected.
> **Action:** Deleted only the ISOs, installers and archives confirmed as unused.
> **Verification:** 68.7 GB free (`Get-PSDrive`); the live Kali VM disk was kept.

## Key takeaways

- **Measure before you delete.** The biggest file was the one that mattered most.
- **Check whether a file is in use** (here with `VBoxManage`) before removing it.
- A red X on a mapped drive often just means the target is offline. Explain it rather than "fix" it.
- Write down what was deleted, so it can be explained or restored later.
