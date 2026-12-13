# Lab 05 — Domain-Joined Windows 11 Client + Group Policy

> **Context:** **Real build.** I added a Windows 11 client to my `lab.local` domain, applied a Group Policy to the Staff OU, and verified it from the user's side. This is the setup behind tickets like "a policy isn't applying" or "this PC can't find the domain".

## Objective

1. Network a domain controller and a client so they can talk to each other, while the DC keeps internet access.
2. Join a Windows 11 client to the domain (the client's DNS must point to the DC).
3. Create a GPO, link it to an OU, and **prove** it applies to a user, using `gpresult`.

## Environment

| Item | Detail |
|---|---|
| Domain controller | `DC01`, Windows Server 2022 Evaluation, `lab.local` |
| Client | Windows 11 Enterprise Evaluation VM (VM name `WIN11-CLIENT`, computer name `WIN11-PC01`), Guest Additions installed |
| Hypervisor | Oracle VirtualBox |
| Test user | James Chen (`LAB\jchen`), OU `Staff` |

---

## Part A — Networking the lab

The DC needs two network adapters:

| Adapter | Type | Purpose |
|---|---|---|
| Adapter 1 | **NAT** | Internet access for updates |
| Adapter 2 | **Host-only** | Private lab network shared with the client |

On the host-only adapter, `DC01` has a **static IP `192.168.56.10`**, and its DNS points to itself (`127.0.0.1`), because it is the DNS server for `lab.local`.

![01-dc01-adapter1-nat.png](screenshots/01-dc01-adapter1-nat.png)
![02-dc01-adapter2-host-only.png](screenshots/02-dc01-adapter2-host-only.png)

## Part B — Joining the client to the domain

The key step is **DNS**. A Windows client finds the domain by asking DNS where the domain controller is. If the client uses the router's or a public DNS server, the join fails with "domain could not be contacted", even if `ping` to the DC works.

1. Client on the same host-only network as `DC01`.
2. Client DNS set to **`192.168.56.10`** (the DC).
3. Renamed the PC to `WIN11-PC01`, joined it to `lab.local` with a domain admin account, and restarted.

> The VirtualBox window still says `WIN11-CLIENT` (the VM name). The computer name inside Windows is `WIN11-PC01`. Same machine, two different names: worth knowing when a ticket and the hypervisor don't match.

## Part C — Group Policy: "Staff – Block Control Panel"

In Group Policy Management on `DC01`:

1. Created the GPO **`Staff - Block Control Panel`**.
2. **User Configuration → Policies → Administrative Templates → Control Panel → Prohibit access to Control Panel and PC settings → Enabled.**
3. Linked the GPO to the **`Staff`** OU. It's a *User* setting, so it follows the users in that OU to any domain-joined PC.

![03-gpo-staff-block-control-panel.png](screenshots/03-gpo-staff-block-control-panel.png)

## Part D — Verifying from the user's side

On `DC01`, I reset `jchen`'s password with "change at next logon", then signed in on `WIN11-PC01` as `LAB\jchen`:

```powershell
gpresult /r
# Applied Group Policy Objects
# -----------------------------
#     Staff - Block Control Panel
```

![04-gpresult-jchen-gpo-applied.png](screenshots/04-gpresult-jchen-gpo-applied.png)

Opening Control Panel then shows: *"This operation has been cancelled due to restrictions in effect on this computer."* The policy works.

![05-control-panel-blocked.png](screenshots/05-control-panel-blocked.png)

---

## Troubleshooting checklist: "a GPO isn't applying"

1. Is the user or computer in the OU the GPO is linked to? (User settings follow the **user**, computer settings follow the **computer**.)
2. Is the PC on the network and able to reach the DC (DNS!)?
3. Run `gpupdate /force`, then sign out and back in.
4. `gpresult /r`: is the GPO under **Applied** or under **filtered out**? The reason is shown there.
5. Check security filtering and any WMI filter on the GPO.

## Key takeaways

- **DNS is the first thing to check** for anything Active Directory: domain join, logons, Group Policy.
- **Verify, don't assume.** `gpresult /r` shows exactly which policies applied and why others didn't.
- User vs computer configuration decides **where** a policy applies.
- I now understand what's behind "please restart and sign in again so the policy applies".
