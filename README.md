# Active Directory Domain Lab

A small Windows domain I built in my home lab to learn how enterprise identity works and how to manage and harden it.

## Setup

| Component | Details |
|---|---|
| Domain controller | Windows Server 2025 VM with the AD DS and DNS roles |
| Client | Windows 11 VM joined to the domain |
| Host | Runs in my [virtualized home lab](https://github.com/22ihilton/home-lab) |

```
[ Windows 11 client ] ──── [ Domain controller: AD DS + DNS ]
     (domain-joined)            Windows Server 2025
```

## What I built

1. Installed Windows Server 2025 and promoted it to a domain controller with AD DS and DNS
2. Joined a Windows 11 client to the domain
3. Designed an organizational unit (OU) structure so users and computers can be managed in groups
4. Applied targeted Group Policies to those OUs for user management and security hardening:
   - **Blocked Control Panel and PC settings** for selected users, so standard users can't change system configuration
   - **Restricted access to specific computer settings** based on the user's OU
   - **Limited desktop customization** (personalization settings) to keep workstations consistent

   This is least privilege in practice: users get what they need for their role and nothing that lets them weaken the machine.

## Why it matters for security work

- Active Directory is the center of most corporate networks, so it's the first thing attackers go after and the first thing defenders need to understand.
- Group Policy is how fixes get rolled out at scale. For example, disabling LLMNR, a common credential-theft weakness, is one Group Policy setting.
- Knowing what normal looks like in a domain makes it easier to spot abnormal activity in the logs.

## Next steps

- Install Sysmon and a Wazuh agent on the domain controller and client, then run common attacks (password spraying, Kerberoasting, creating a rogue admin account) from Kali and document how each one shows up in the logs (Event IDs 4625, 4769, 4720 and 4732).
