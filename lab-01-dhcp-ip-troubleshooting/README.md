# Lab 01 — DHCP & IP Configuration Troubleshooting

> **Context:** Home lab exercise, part of my self-directed IT Service Desk (L1) training.
> Performed on my personal Windows 11 Pro laptop and (Part B) in a VirtualBox VM.
> This is practice, not enterprise work experience.

## Objective

Learn how to read a Windows IP configuration, identify the active network adapter,
and diagnose and fix a DHCP failure — the most common cause of "connected but no internet" tickets.

## Environment

| Item | Detail |
|---|---|
| Host | Windows 11 Pro 25H2, AMD Ryzen 7 PRO, 16 GB RAM |
| Network | Home router acting as gateway, DHCP server and DNS (192.168.1.1) |
| Lab software | Oracle VirtualBox (Windows Server 2022 VM) |
| Tools | PowerShell, `ipconfig`, `ipconfig /all`, `ipconfig /release`, `ipconfig /renew` |

---

## Part A — Reading the IP configuration (real host)

### 1. Identify the active adapter

`ipconfig /all` lists several adapters. Most of them are virtual and do **not** provide internet access:

| Adapter | Type | Default gateway? |
|---|---|---|
| VirtualBox Host-Only Adapter (192.168.56.1) | Virtual (VirtualBox) | No |
| vEthernet (Default Switch) (172.29.208.1) | Virtual (Hyper-V) — static IP, DHCP disabled | No |
| Wi-Fi 2 / 3 / 4 | Wi-Fi Direct virtual adapters — media disconnected | No |
| **Wireless LAN adapter Wi-Fi** | **Physical Wi-Fi card** | **Yes** |

**Rule:** the adapter providing internet access is the one with a default gateway.

### 2. Interpret the active adapter

```
Wireless LAN adapter Wi-Fi:
   Physical Address. . . . . : 10-E1-8E-XX-XX-XX   (masked)
   DHCP Enabled. . . . . . . : Yes
   IPv4 Address. . . . . . . : 192.168.1.4
   Subnet Mask . . . . . . . : 255.255.255.0
   Default Gateway . . . . . : 192.168.1.1
   DHCP Server . . . . . . . : 192.168.1.1
   DNS Servers . . . . . . . : 192.168.1.1
```

- **192.168.1.4 / 255.255.255.0** → the device is on the 192.168.1.x network.
  Any address starting with 192.168.1 is on the same local network.
- **Gateway, DHCP and DNS = 192.168.1.1** → in a home network the router does all three jobs.
  In a corporate network, DHCP and DNS are usually on servers (often a Domain Controller).
- **Physical Address** = MAC address.

![01-ipconfig-all-wifi.png](screenshots/01-ipconfig-all-wifi.png)

### 3. Release and renew the DHCP lease

| Step | Command | Result |
|---|---|---|
| 1 | `ipconfig /release` | Wi-Fi adapter lost its IPv4 address and default gateway → no internet. IPv6 link-local addresses remained (`/release` only affects IPv4). The Hyper-V adapter did not change because it uses a static IP. |
| 2 | `ipconfig /renew` | Adapter received **192.168.1.4** again (the router recognised the MAC address). |
| 3 | `ipconfig /all` | **Lease Obtained** updated to the time of the renew → new lease confirmed. Lease duration on this router: ~2 hours. |

![02-after-release.png](screenshots/02-after-release.png)
![03-after-renew.png](screenshots/03-after-renew.png)

**What happened behind the scenes: DHCP DORA**
Discover → Offer → Request → Acknowledge.

---

## Part B — Reproducing a DHCP failure (APIPA) in a VM

> ⏳ **Pending** — to be completed in VirtualBox.

Plan: connect the VM's network adapter to a network with no DHCP server, confirm it gets a
169.254.x.x (APIPA) address, then reconnect it to a working network and renew the lease.

![04-vm-apipa.png](screenshots/04-vm-apipa.png)
![05-vm-renewed.png](screenshots/05-vm-renewed.png)

---

## Simulated ticket — INC0001

**Scenario (simulated):** User connected to office Wi-Fi but no websites load and Teams shows offline.
Other users nearby are not affected. `ipconfig /all` shows `169.254.87.12`, mask `255.255.0.0`,
no default gateway, no DNS servers.

**Resolution note:**

> **Issue:** User reported being connected to the office Wi-Fi but unable to load websites or use Teams. Other users were not affected.
> **Diagnosis:** Asked the user to run `ipconfig /all`. The Wi-Fi adapter had a 169.254.x.x address with no default gateway or DNS servers — the device failed to obtain an IP from DHCP.
> **Action:** Ran `ipconfig /release` and `ipconfig /renew` to request a new DHCP lease.
> **Verification:** Device received a valid IP (192.168.1.x) with gateway and DNS. Ping to the gateway succeeded, websites loaded and Teams online. User confirmed issue resolved. Ticket closed.

---

## Key takeaways

- The active adapter is the one with a default gateway; ignore virtual adapters.
- `169.254.x.x` = Windows tried to get an IP from DHCP and failed (APIPA).
- No IPv4 after `/release` = the IP was released on purpose (different cause, same symptom).
- Always verify before closing a ticket: valid IP + gateway + DNS, ping the gateway, user confirms.

## What I learned

- `ipconfig /all` shows every adapter, including virtual ones. I got this wrong three times before I learned the rule: the adapter that matters is the one with a default gateway.
- A 169.254 address is not "a weird IP" — it is Windows telling you DHCP failed. Once I knew that, the next steps were obvious.
- Watching `/release` empty the IPv4 field and `/renew` bring it back, with the lease timestamp changing, made DHCP (DORA) real instead of theory.
- A ticket is not closed when the command runs. It is closed when the fix is verified and the user confirms.
