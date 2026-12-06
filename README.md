<!-- Draft. [Brackets] = fill in or confirm. Delete this comment before pushing. -->

# Active Directory Domain Lab

A small Windows domain I built at home to learn how enterprise identity works, and how to harden it.

## Setup

| Component | Details |
|---|---|
| Hypervisor | [VirtualBox / VMware Workstation / Proxmox / Hyper-V] |
| Domain controller | Windows Server [2019 / 2022], roles: AD DS, DNS |
| Client | Windows 11 [Pro / Enterprise], joined to the domain |
| Domain name | [lab.local] |

```
[ Windows 11 client ] ──── [ DC01: AD DS + DNS ]
        (domain-joined)        Windows Server [version]
```

## What I built

1. Installed Windows Server and promoted it to a domain controller with AD DS and DNS
2. Joined a Windows 11 client to the domain
3. Designed an OU structure, for example:
   ```
   [lab.local]
   ├── Departments
   │   ├── IT
   │   ├── HR
   │   └── Finance
   ├── Workstations
   └── Service Accounts
   ```
4. Created users and security groups per department
5. Applied Group Policies, for example: [confirm which you actually used]
   - Password and account lockout policy
   - Disable LLMNR (the same weakness I exploited in my [pen test capstone](https://github.com/22ihilton/pentest-capstone-report))
   - Restrict Control Panel / USB storage for standard users
   - Mapped drives per department

## Verification

- `gpresult /r` on the client to confirm policies applied
- [Screenshot of ADUC showing the OU tree, in `/images`]

## Next steps

- Turn on advanced audit policy and forward logs (Sysmon + Wazuh agent) so I can **detect** attacks against this domain, like password spraying (Event 4625) and Kerberoasting (Event 4769)
- Add a second DC / file server
