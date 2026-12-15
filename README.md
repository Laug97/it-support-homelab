# IT Support Home Lab — Lautaro Gutierrez

Hands-on practice for **Service Desk / IT Support (Level 1)** roles in Sydney, Australia: on-prem Active Directory first, now Microsoft 365, Entra ID and Intune.

> **What this is:** a personal home lab where I practise real Level 1 tasks — Windows troubleshooting, networking, Active Directory and ticket documentation — and write each one up the way I would in a real ticketing system.
> **What this is not:** enterprise work experience. Every lab says whether the scenario was real (something that actually broke) or simulated.

## Environment

| Component | Detail |
|---|---|
| Host | Lenovo laptop — Windows 11 Pro 25H2, AMD Ryzen 7 PRO 8840U, 16 GB RAM |
| Hypervisor | Oracle VirtualBox 7.0.20 (Hyper-V disabled on host) |
| Server VM | Windows Server 2022 Standard Evaluation — `DC01`, Domain Controller for `lab.local`, DNS (NAT + host-only network) |
| Client VMs | Windows 11 Enterprise Evaluation — `WIN11-PC01` (domain-joined to `lab.local`) · `WIN11-INTUNE01` (Entra joined, Intune managed) |
| Cloud | Microsoft 365 Business Premium **trial** tenant — Entra ID, Intune, Exchange Online |
| Tools | PowerShell, ipconfig, `dsregcmd`, `gpresult`, Event Viewer, ADUC / AD Administrative Center, Group Policy Management, Microsoft 365 & Intune admin centers, ServiceNow developer instance, Jira Service Management |

## Labs

| # | Lab | Scenario | Key skills | Type |
|---|---|---|---|---|
| 01 | [DHCP & IP configuration troubleshooting](lab-01-dhcp-ip-troubleshooting/) | "Connected to Wi-Fi but no internet" | `ipconfig /all`, subnet mask, gateway, DHCP lease, APIPA, release/renew | Real commands, simulated ticket |
| 02 | [Windows troubleshooting: disk space & app crashes](lab-02-windows-troubleshooting/) | Low disk space on a laptop · Screen flickering / apps closing on a server | PowerShell folder sizing, `Remove-Item`, Event Viewer (Event 1000), Guest Additions | **Real incidents** |
| 03 | [Active Directory: domain build & account lockout](lab-03-ad-account-lockout/) | New domain from scratch · "My account is locked" | `Install-ADDSForest`, ADUC, OUs, user creation, lockout policy, identity verification, unlock | Real build, simulated ticket |
| 04 | [Active Directory: locked vs disabled vs expired](lab-04-account-states/) | "Account disabled" · "Forced to change password" | `Get-ADUser -Filter -SearchBase`, Event ID 4725, `Enable-ADAccount` with approval, `Set-ADAccountPassword -Reset` | Real commands, simulated tickets |
| 05 | [Domain-joined Windows 11 client + Group Policy](lab-05-domain-join-gpo/) | Join a client to `lab.local` · Block Control Panel for Staff | NAT + host-only networking, DNS for domain join, GPO link to OU, `gpresult /r` | **Real build** |
| 06 | [Low disk space on a VM host](lab-06-host-disk-space/) | C: drive red (33.6 GB free) | Measure before deleting, `VBoxManage list dvds`, keeping a live VM disk, `Get-PSDrive` (68.7 GB free) | **Real incident** |
| 07 | [Microsoft Entra join + Intune enrollment](lab-07-intune-entra-join/) | Device "registered" instead of "joined" | Licensing, automatic enrollment (MDM scope), `dsregcmd /status`, Entra registered vs joined vs hybrid, MFA registration | **Real build + real issue** |
| 08 | [Working incidents end to end in ServiceNow](lab-08-servicenow-incidents/) | "Printer not working for one user" · documenting the Lab 07 issue | Impact × urgency → priority, SLAs, work notes vs customer comments, resolution codes, assignment group + `itil` role | Real tool, simulated + real tickets |

### In progress

Intune compliance policy (BitLocker / password) · app deployment (Required vs Available) · Windows Autopilot

## How each lab is documented

Every ticket is closed with the same four-part note I would write in a real service desk:

**Issue → Diagnosis → Action → Verification**

## Series on LinkedIn

Each lab is also summarised as a post in my "IT Support Practice Journey" series — [linkedin.com/in/lautaro-gutierrez-it](https://www.linkedin.com/in/lautaro-gutierrez-it/)

---
*No credentials, real company data or personal identifiers are published here. MAC addresses, device IDs and serial numbers are masked in all screenshots.*
