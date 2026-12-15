# Mail Report Cleanup

![Power Automate](https://img.shields.io/badge/Power%20Automate-Premium-0066FF?logo=powerautomate&logoColor=white)
![Microsoft Graph](https://img.shields.io/badge/Microsoft%20Graph-v1.0-0078D4?logo=microsoft&logoColor=white)
![Version](https://img.shields.io/badge/version-1.0.0.3-2E7D32)
![Status](https://img.shields.io/badge/status-Proof%20of%20Concept-F9A825)

A scheduled Power Automate flow that removes old copies of a recurring report email from Exchange Online mailboxes. It keeps the newest copy and the last 7 days of reports, and logs every mailbox it processes.

> This repository contains a **proof of concept**. Read the [disclaimer](#disclaimer) before use.

---

## Contents

| Path | What it is |
| --- | --- |
| [`solution/`](solution/) | Power Automate solution to import (flow, environment variables, connection references) |
| [`CHANGELOG.md`](CHANGELOG.md) | Version history |
| [`LICENSE`](LICENSE) | MIT licence |
---

## What it does

| Rule | Default |
| --- | --- |
| Sender | `SenderAddress` (example: `reports@contoso.com`) |
| Subject contains | `SubjectContains` (example: `Daily Activity Report`) |
| Folders searched | All folders except Deleted Items and Junk Email |
| Kept | The newest copy, plus every copy from the last `HoursToKeep` hours (`168` = 7 days) |
| Excluded mailboxes | Direct members of an Entra ID security group |
| Schedule | Daily, 04:30 UTC |

All rule values are environment variables, so they change without editing the flow.

## How it works

```mermaid
flowchart TD
    A([Daily schedule]) --> B[Read all users<br/>Microsoft Graph]
    B --> C[Read exclusion group]
    C --> D{{For each mailbox<br/>20 in parallel}}
    D --> E{In exclusion group?}
    E -- Yes --> L[Log: Skipped]
    E -- No --> F[Search all folders<br/>by sender]
    F --> G[Keep matches on subject,<br/>outside Deleted Items and Junk]
    G --> H[Keep the newest and<br/>the last 7 days]
    H --> I{DeleteMode}
    I -- DryRun --> L2[Log only]
    I -- SoftDelete --> J[Move to Deleted Items]
    I -- HardDelete --> K[Delete permanently]
    J --> L3[Log result]
    K --> L3
    F -. access denied / error .-> L4[Log: Skipped or Error]
    L & L2 & L3 & L4 --> M[Run summary email]
```

- **Mailbox access** is granted through Exchange Online *RBAC for Applications*, limited to a management scope. The app has no mail permission in Entra ID.
- **Every mailbox** gets one row in the SharePoint list `CleanupRunLog`: status, emails found and deleted, and the received time and subject of each deleted email.
- **Every completed run** sends one summary email: green, or red with an errors table. If the run fails or `DeleteMode` is invalid, an alert is sent instead.

## Requirements

| Item | Detail |
| --- | --- |
| Licence | Power Automate **Premium** for the flow owner (a service account is recommended) |
| Environment | Power Platform environment with Dataverse |
| Admin roles | Global Administrator (consent), Exchange Administrator, environment maker |
| Tools | PowerShell 7 with the `ExchangeOnlineManagement` module |

## Setup

### 1. App registration (Entra admin center)

1. **App registrations → New registration** → name `MailCleanup`, single tenant. Copy the **Application (client) ID** and **Directory (tenant) ID**.
2. **Certificates & secrets → New client secret**. Copy the value now; it is shown only once.
3. **API permissions → Microsoft Graph → Application** → add `User.Read.All` and `GroupMember.Read.All` → **Grant admin consent**.
4. **Enterprise applications** → open the same app → copy its **Object ID**.

> [!WARNING]
> Do not add any `Mail.*` permission in Entra ID. It would apply to every mailbox and bypass the Exchange scope in step 2.

### 2. Mailbox access (PowerShell 7, Exchange Administrator)

```powershell
Connect-ExchangeOnline -Device

$appId    = "<Application (client) ID>"
$objectId = "<Enterprise application Object ID>"

New-ServicePrincipal -AppId $appId -ObjectId $objectId -DisplayName "MailCleanup"

New-ManagementScope -Name "MailCleanup-Scope" `
    -RecipientRestrictionFilter "RecipientTypeDetails -eq 'UserMailbox'"

New-ManagementRoleAssignment -App $appId -Role "Application Mail.ReadWrite" `
    -CustomResourceScope "MailCleanup-Scope"

# Check: InScope must be True
Test-ServicePrincipalAuthorization -Identity $appId -Resource "<user@yourdomain.com>" |
    Format-Table RoleName, InScope
```

Exchange can take up to about an hour to apply the permission.

### 3. Exclusion group (Entra admin center)

Create a **Security** group `MailCleanup-Excluded` with *Assigned* membership and copy its **Object ID**. Add users **directly**; nested groups are not read.

### 4. Run log (SharePoint)

Create a list `CleanupRunLog` on a site the flow owner can edit. Rename **Title** to **Mailbox** and add:

| Column | Type | Values |
| --- | --- | --- |
| RunId | Single line of text | |
| RunTime | Date and time | Include time |
| Mode | Choice | `DryRun` · `SoftDelete` · `HardDelete` |
| Status | Choice | `Success` · `Skipped - Excluded (group)` · `Skipped - Excluded (Exchange)` · `Skipped - No mailbox` · `Error` |
| Found, Deleted | Number | |
| Details, ErrorMessage | Multiple lines of text | Plain text |

Then **List settings → Indexed columns → RunId**. Without the index, lookups fail once the list passes 5,000 rows.

### 5. Import (Power Automate, as the flow owner)

1. **Solutions → Import solution** → upload the zip from [`solution/`](solution/).
2. Create the **SharePoint** and **Office 365 Outlook** connections.
3. Enter the [settings](#settings), with `DeleteMode = DryRun`.
4. Check the time on the flow's **Recurrence** trigger, then turn the flow **On** and run it once.
5. Confirm the run summary email and one log row per mailbox.

## Settings

| Environment variable | Purpose |
| --- | --- |
| `DeleteMode` | `DryRun`, `SoftDelete` or `HardDelete` (case-sensitive); any other value stops the run |
| `HoursToKeep` | Age limit in hours; `168` = 7 days. The newest match is always kept |
| `SenderAddress` | Sender of the report; must match the address exactly (not case-sensitive) |
| `SubjectContains` | Text in the report subject (not case-sensitive). Never blank |
| `ExclusionGroupId` | Object ID of the exclusion group |
| `AlertEmail` | Recipient of run emails |
| `LogSiteUrl`, `LogListName` | SharePoint site and list for the run log |
| `TenantId`, `ClientId`, `ClientSecret` | App registration details |

To change a setting, edit its current value, save, then turn the flow off and on.

## Delete modes

| Mode | Effect | Recovery |
| --- | --- | --- |
| `DryRun` | Logs what would be deleted; nothing changes | Not needed |
| `SoftDelete` | Moves emails to Deleted Items | The user moves them back |
| `HardDelete` | Deletes emails permanently | Not by the user; not guaranteed |

Move through the modes in this order, and only after reviewing the run log.

## Operations

| Email | Action |
| --- | --- |
| **Completed** | None |
| **Completed with errors** | Filter the log by Run ID and Status `Error`, read `ErrorMessage`, fix, run again |
| **Run failed** | Open the flow run and fix the first failed step (`Get users page` 401 = secret expired or wrong) |
| **Invalid DeleteMode** | Correct the setting, run again |
| No email | Check the flow is On and its connections have no errors |

- **Run again** at any time; the newest report is always kept.
- **Stop deletion** by setting `DeleteMode = DryRun`, or turning the flow off.
- **Rotate the secret** before it expires: create a new one, update `ClientSecret`, turn the flow off and on, run once, delete the old one.

## Security

- The client secret is stored in an environment variable. Restrict who can view the environment, and consider Azure Key Vault for production.
- Secure inputs and outputs hide the secret, email subjects and user list in run history.
- Never commit a solution export that contains real setting values.

## Known limitations

- Up to 250 emails from the sender are read per mailbox per run; a large first-run backlog clears over several runs.
- The exclusion group is read for direct members only (up to 999); nested groups are not expanded.
- Search uses Exchange's index, so a report that arrived minutes before the run may be handled on the next run.

## Disclaimer

> [!IMPORTANT]
> This is a **proof of concept**, written and maintained by Aakarsh Dhawan in a personal capacity. It is provided **as is**, without warranty of any kind. No organisation is responsible for it or for any outcome of its use.
>
> **Anyone who deploys it to production is responsible for that deployment**, including:
> - thorough functional testing in a non-production environment, starting in `DryRun`
> - their organisation's security review and approval processes, such as VAPT and permission review, before go-live
> - backup, retention and recovery arrangements, because `HardDelete` removes emails permanently

---

**Author:** Aakarsh Dhawan
