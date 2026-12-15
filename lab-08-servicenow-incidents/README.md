# Lab 08 — Working Incidents End to End in ServiceNow

> **Context:** ServiceNow **Personal Developer Instance** (free, Brazil release) with its built-in demo users. Ticket A is a **simulated** scenario; ticket B documents a **real** problem from [Lab 07](../lab-07-intune-entra-join/). The "can't assign the ticket to myself" issue below really happened.

## Objective

Work two incidents the way a service desk does: log, prioritise, assign, troubleshoot with notes, keep the user informed, and resolve with a proper resolution note.

## Environment

| Item | Detail |
|---|---|
| Platform | ServiceNow Personal Developer Instance (Brazil release) |
| My role | System Administrator, acting as a Service Desk agent |
| Callers | Demo users Beth Anglin and David Loo |
| Assignment group | Service Desk |

---

## Part A — Logging the ticket and how priority works

New instance, so the list only had the built-in demo incidents.

![01-incident-list-new-instance.png](screenshots/01-incident-list-new-instance.png)

I created **INC0010001**:

| Field | Value |
|---|---|
| Caller | Beth Anglin |
| Category | Hardware |
| Short description | Printer not working for one user – others can print |
| Impact / Urgency | 3 - Low / 3 - Low |
| **Priority** | **4 - Low** (calculated, not chosen) |
| Assignment group | Service Desk |

**Priority = Impact × Urgency.** Impact is how many people are affected; urgency is how fast it's needed. One user who can still print elsewhere is low on both.

As soon as the ticket was saved, ServiceNow attached two **SLAs**:

| SLA | Target |
|---|---|
| Priority 4 response | 8 hours |
| Priority 4 resolution | 2 days |

![02-inc0010001-created-slas.png](screenshots/02-inc0010001-created-slas.png)

## Part B — Real issue: I couldn't assign the ticket to myself

**Symptom:** "Assigned to" showed *No results found* for System Administrator. The lookup listed only 3 of the 4 Service Desk members.

![05-assigned-to-missing-itil-role.png](screenshots/05-assigned-to-missing-itil-role.png)

**Diagnosis:** "Assigned to" only offers users who are **members of the assignment group** **and** have the **`itil` role** (the agent/fulfiller role).

1. My user wasn't in the Service Desk group → added it under **Group Members**.
2. Still missing → the three users listed all had `itil`; mine didn't → added the **`itil`** role to my user.

![06-service-desk-group-members.png](screenshots/06-service-desk-group-members.png)

**Verification:** after a reload, System Administrator appeared in the lookup and I could assign the ticket.

## Part C — Working ticket A (simulated)

1. **Assigned to:** System Administrator · **State:** New → **In Progress**.
2. **Work note** (internal):
   > Called user. Issue only affects her account/PC – other users print fine to the same printer, so the printer and network are OK. Checking her print queue and printer driver.

![03-inc0010001-in-progress-work-note.png](screenshots/03-inc0010001-in-progress-work-note.png)

3. **Customer-visible comment** (emailed to the user):
   > Hi Beth, thanks for your patience. I've removed the stuck jobs from your print queue and reinstalled the printer driver on your PC. Could you please try printing a test page and let me know if it works?
4. **Resolved** with resolution code *Resolved – Permanent Fix Applied*:

> **Issue:** User unable to print to the 2nd floor printer; other users unaffected.
> **Diagnosis:** Problem isolated to the user's PC – several stuck jobs in her print queue and a corrupted printer driver.
> **Action:** Cleared the print queue, restarted the Print Spooler service, removed and reinstalled the printer driver.
> **Verification:** User printed a test page successfully and confirmed the issue is resolved.

![04-inc0010001-resolved.png](screenshots/04-inc0010001-resolved.png)

I left it **Resolved**, not Closed: it closes when the user confirms, or automatically after a few days, and the user can reopen it if the problem comes back.

## Part D — Ticket B: documenting a real issue (INC0010002)

The device problem from Lab 07, logged as a ticket.

| Field | Value |
|---|---|
| Caller | David Loo (standing in for the lab user) |
| Category | Software |
| Short description | New laptop not managed by Intune – device shows as registered, not joined |
| Impact / Urgency → Priority | 3 - Low / 2 - Medium → 4 - Low |

**Work note:**
> Ran dsregcmd /status on the device: AzureAdJoined : NO, WorkplaceJoined : YES. The work account was added with "Connect" (Entra registered / BYOD) instead of "Join this device to Microsoft Entra ID".

**Resolution note:**
> **Issue:** New Windows 11 device not managed by Intune; not receiving policies or apps.
> **Diagnosis:** dsregcmd /status showed AzureAdJoined : NO and WorkplaceJoined : YES – the device was only Entra registered, not Entra joined.
> **Action:** Disconnected the work account, re-joined the device via "Join this device to Microsoft Entra ID", user signed in, registered MFA and set a Windows Hello PIN.
> **Verification:** dsregcmd /status shows AzureAdJoined : YES; device appears in Intune as Corporate, managed by Intune, primary user assigned.

![07-inc0010002-resolved-fields.png](screenshots/07-inc0010002-resolved-fields.png)
![08-inc0010002-activity.png](screenshots/08-inc0010002-activity.png)

## Key takeaways

- **Priority is calculated** from impact and urgency, and it drives the **SLA** (response vs resolution).
- **Work notes** are for the team; **comments** are for the user. Technical detail and anything sensitive stays in work notes.
- **Resolved ≠ Closed.** Resolved = fixed by me; Closed = confirmed or auto-closed.
- If a technician can't be assigned a ticket, check **group membership** and the **`itil` role**.
- A good resolution note lets anyone understand the ticket later: **Issue → Diagnosis → Action → Verification**.
