# Day 01 — Who's Home?

## Room overview

This room focuses on investigating Windows user accounts to determine who has access to a workstation, which accounts have administrative privileges, and whether account creation or logon activity is suspicious.

## Learning objectives

By completing this room, I practised how to:

- Explain the role of an operating system and why it maintains user accounts.
- Distinguish standard user accounts from administrator accounts.
- Understand how Windows groups determine account privileges.
- Use Local Users and Groups to review local accounts and group membership.
- Use Event Viewer to investigate account creation and successful logons.
- Disable an account when an investigation identifies it as malicious or unauthorised.

## Concepts and terminology

### Operating system

An operating system manages the interaction between applications and computer hardware. It also manages user identities, authentication, and access to system resources.

### Windows user accounts

A user account identifies a person or service accessing a computer. Accounts have usernames and authentication credentials, and Windows uses them to control access to files, settings, and applications.

### Standard users and administrators

- **Standard users** can run applications and manage their own files but generally cannot make system-wide configuration changes.
- **Administrators** have elevated privileges, including the ability to install software, change system settings, and manage other accounts.

Windows groups are used to assign permissions. The `Users` group is associated with standard access, while the `Administrators` group grants elevated administrative privileges. Built-in accounts such as `Administrator` and `Guest` should also be reviewed during an account audit.

## Tools used

- **Local Users and Groups (`lusrmgr.msc`)** — review local accounts, account properties, and group membership.
- **Event Viewer (`eventvwr.msc`)** — review Windows Security logs for account and logon activity.

## Investigation workflow

### 1. Inventory local accounts

Open **Local Users and Groups** and review the **Users** folder. Record the accounts present and note any unfamiliar, unexpected, or service-related accounts for further investigation.

![Local user account inventory](screenshots/01-local-user-inventory.png)

### 2. Review administrator group membership

Open the **Groups** folder, inspect **Administrators**, and review its members. Administrative membership should be justified by the user's or service's role.

![Administrators group membership](screenshots/02-administrators-group.png)

### 3. Identify account creation events

In Event Viewer, open the Windows **Security** log and filter for **Event ID 4720**, which records a user account being created. Review event details to identify the account involved and the context of its creation.

![Event Viewer account creation investigation](screenshots/03-account-creation-events.png)

### 4. Review successful logons

Filter the Security log for **Event ID 4624**, which records a successful logon. Correlate the account and timestamp with the expected activity window and other available evidence.

![Event Viewer successful logon investigation](screenshots/04-successful-logons-1.png)

![Event Viewer successful logon investigation](screenshots/05-successful-logons-2.png)

![Event Viewer successful logon investigation](screenshots/06-successful-logons-3.png)

### 5. Correlate activity with contextual evidence

Compare the accounts identified during account-creation and logon review with the contextual information available in the lab. Do not treat an unfamiliar account as malicious based on its name alone; validate its purpose and activity.

### 6. Contain an unauthorised account

Where the investigation supports the conclusion that an account is malicious or unauthorised, use the account's **Properties** in Local Users and Groups and select **Account is disabled**. Disabling an account prevents its use without deleting the account record, preserving it for further review.

## Key event identifiers

| Event ID | Meaning | Investigation value |
|---|---|---|
| `4720` | A user account was created | Helps identify newly created accounts |
| `4624` | An account successfully logged on | Helps establish account activity |

## Security observations

- Unexpected membership in the local **Administrators** group can indicate excessive privilege or privilege misuse.
- Newly created accounts should be checked against approved administrative or service activity.
- Successful logons should be correlated with the expected user, time, and operational context.
- Account names alone are not sufficient evidence of malicious activity.
- Disabling an account is a containment action; preserve relevant event details and follow the organisation's incident-response process.

## What I learned

- How Windows local accounts and groups relate to access control.
- Where to review local accounts and administrative membership.
- How to filter Security events using Event IDs 4720 and 4624.
- Why account inventory, event-log review, and contextual correlation should be used together.

## Further practice

- [ ] Repeat the account and group review in a Windows lab.
- [ ] Locate Event IDs 4720 and 4624 in a separate authorised Windows environment.
- [ ] Explain the difference between account creation and successful logon events.
- [ ] Practise documenting evidence and timestamps before making containment decisions.

## Publication note

This write-up is a learning summary, not a reproduction of the room's answer key. Challenge flags, direct answer keys, credentials, and restricted material have been excluded. Confirm TryHackMe's current event and room rules before redistributing screenshots or room-specific content.
