# IT Support Home Lab — Lautaro Gutierrez

Hands-on practice for **Service Desk / IT Support (Level 1)** roles in Sydney, Australia.

> **What this is:** a personal home lab where I practise real Level 1 tasks — Windows troubleshooting, networking, Active Directory and ticket documentation — and write each one up the way I would in a real ticketing system.
> **What this is not:** enterprise work experience. Every lab says whether the scenario was real (something that actually broke) or simulated.

## Environment

| Component | Detail |
|---|---|
| Host | Lenovo laptop — Windows 11 Pro 25H2, AMD Ryzen 7 PRO 8840U, 16 GB RAM |
| Hypervisor | Oracle VirtualBox 7.0.20 (Hyper-V disabled on host) |
| Server VM | Windows Server 2022 Standard Evaluation — `DC01`, Domain Controller for `lab.local`, DNS |
| Tools | PowerShell, ipconfig, Event Viewer, Task Manager, Active Directory Users and Computers, Jira Service Management |

## Labs

| # | Lab | Scenario | Key skills | Type |
|---|---|---|---|---|
| 01 | [DHCP & IP configuration troubleshooting](lab-01-dhcp-ip-troubleshooting/) | "Connected to Wi-Fi but no internet" | `ipconfig /all`, subnet mask, gateway, DHCP lease, APIPA, release/renew | Real commands, simulated ticket |
| 02 | [Windows troubleshooting: disk space & app crashes](lab-02-windows-troubleshooting/) | Low disk space on a laptop · Screen flickering / apps closing on a server | PowerShell folder sizing, `Remove-Item`, Event Viewer (Event 1000), Guest Additions | **Real incidents** |
| 03 | [Active Directory: domain build & account lockout](lab-03-ad-account-lockout/) | New domain from scratch · "My account is locked" | `Install-ADDSForest`, ADUC, OUs, user creation, lockout policy, identity verification, unlock | Real build, simulated ticket |

## How each lab is documented

Every ticket is closed with the same four-part note I would write in a real service desk:

**Issue → Diagnosis → Action → Verification**

## Series on LinkedIn

Each lab is also summarised as a post in my "IT Support Practice Journey" series — [linkedin.com/in/lautaro-gutierrez-it](https://www.linkedin.com/in/lautaro-gutierrez-it/)

---
*No credentials, real company data or personal identifiers are published here. MAC addresses, device IDs and serial numbers are masked in all screenshots.*
