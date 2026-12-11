# APL-1008 Objective Map — Exact Official Objectives

## Source

Exact official Microsoft assessment objectives from:
Microsoft Learn — Study guide for APL-1008 Administer Active Directory Domain Services
https://learn.microsoft.com/en-us/credentials/applied-skills/resources/study-guides/apl-1008

Microsoft Learn:
https://learn.microsoft.com/

Study guide version checked: last updated 6 November 2024.
This is the study guide date. It is not necessarily the date of the
current learning path, which may have been updated separately.
Do not treat 6 November 2024 as the learning-path date.

No extra tasks have been added. No assessment requirements have been invented.
The five assessed areas and 22 objectives have been checked against
Microsoft's published APL-1008 study guide. The 22-task structure is preserved.

## How to read this map

- ID — stable ID for tracking. Use this ID in tracker/PROGRESS.md.
- Official objective — exact wording from Microsoft, grouped under
  Microsoft's 5 evaluated areas.
- Your APL-1008 learning-path module — the module in the APL-1008
  learning path you completed. This is your learning-path mapping.
- Microsoft study-guide supporting module(s) — the supporting module(s)
  listed in Microsoft's study guide for that area. These are the
  study-guide supporting modules, not necessarily the same as your
  learning-path modules. Do not assume the two lists are identical.
- Guided Project — Microsoft's Guided Project is an additional official
  learning resource. It is listed as an additional reference. This project
  does NOT claim it covers every assessment objective. Check its steps
  against each objective.
- WinLab status — provisional only. See WINLAB-STATUS.md.
  Do NOT assume a task is supported in WinLab until it is verified.
  Do NOT assign individual objectives to Fully / Partially / Unsupported
  until Claude's detailed report is available.
- Progress (0-5) — see README.md. Reading does not equal completion.
- Confidence (1-5) — separate rating. See README.md.

## The 5 evaluated areas and 22 tasks at a glance

- A. Deploy and manage AD DS domain controllers — 2 tasks
- B. Configure Active Directory topology — 3 tasks
- C. Create and manage AD DS objects — 9 tasks
- D. Create and configure Group Policy Objects — 3 tasks
- E. Manage security in AD DS — 5 tasks
- Total: 22 tasks

---

## A. Deploy and manage AD DS domain controllers

Microsoft study-guide supporting module(s) for Area A:
Manage AD DS domain controllers and FSMO roles.

| ID | Official objective | Your APL-1008 learning-path module | Microsoft study-guide supporting module(s) | Guided Project | WinLab status (provisional) | Progress 0-5 | Confidence 1-5 |
|----|--------------------|------------------------------------|--------------------------------------------|----------------|-----------------------------|--------------|----------------|
| A1 | Deploy domain controllers | Deploy and manage AD DS domain controllers | Manage AD DS domain controllers and FSMO roles | Additional reference — check guided project steps; coverage not assumed for every task | Provisional — awaiting detailed Claude report. Do not assume. Do not assign to a category yet. |  |  |
| A2 | Transfer a Flexible Single Master Operations (FSMO) role | Deploy and manage AD DS domain controllers | Manage AD DS domain controllers and FSMO roles | Additional reference — check guided project steps; coverage not assumed for every task | Provisional — awaiting detailed Claude report. Do not assume. Do not assign to a category yet. |  |  |

Notes for A:

- FSMO = 5 roles, one holder each: PDCEmulator, RIDMaster,
  InfrastructureMaster, SchemaMaster, DomainNamingMaster.
- Genuine PowerShell example (real AD): Move-ADDirectoryServerOperationMasterRole
- WinLab simulated PowerShell: to be confirmed from Claude's detailed report.
  Do not assume WinLab supports the same command.

---

## B. Configure Active Directory topology

Microsoft study-guide supporting module(s) for Area B:
Introduction to AD DS.

| ID | Official objective | Your APL-1008 learning-path module | Microsoft study-guide supporting module(s) | Guided Project | WinLab status (provisional) | Progress 0-5 | Confidence 1-5 |
|----|--------------------|------------------------------------|--------------------------------------------|----------------|-----------------------------|--------------|----------------|
| B1 | Raise the functional level of a domain or forest | Deploy and manage AD DS domain controllers | Introduction to AD DS | Additional reference — check guided project steps; coverage not assumed for every task | Provisional — awaiting detailed Claude report. Do not assume. Do not assign to a category yet. |  |  |
| B2 | Create a new site and map it to a subnet | Deploy and manage AD DS domain controllers | Introduction to AD DS | Additional reference — check guided project steps; coverage not assumed for every task | Provisional — awaiting detailed Claude report. Do not assume. Do not assign to a category yet. |  |  |
| B3 | Move domain controllers between sites | Deploy and manage AD DS domain controllers | Introduction to AD DS | Additional reference — check guided project steps; coverage not assumed for every task | Provisional — awaiting detailed Claude report. Do not assume. Do not assign to a category yet. |  |  |

Notes for B — correction:

- Windows Server 2016 remains the latest AD DS domain / forest
  functional level. There is no Windows Server 2022 functional level.
- Raising the functional level is not reversible. In real AD, check
  current levels first: Get-ADDomain with DomainMode,
  Get-ADForest with ForestMode.

---

## C. Create and manage AD DS objects

Microsoft study-guide supporting module(s) for Area C:
Introduction to AD DS.

| ID | Official objective | Your APL-1008 learning-path module | Microsoft study-guide supporting module(s) | Guided Project | WinLab status (provisional) | Progress 0-5 | Confidence 1-5 |
|----|--------------------|------------------------------------|--------------------------------------------|----------------|-----------------------------|--------------|----------------|
| C1 | Create a user account | Create and manage AD objects | Introduction to AD DS | Additional reference — check guided project steps; coverage not assumed for every task | Provisional — awaiting detailed Claude report. Do not assume. Do not assign to a category yet. |  |  |
| C2 | Perform bulk management tasks for user accounts | Create and manage AD objects | Introduction to AD DS | Additional reference — check guided project steps; coverage not assumed for every task | Provisional — awaiting detailed Claude report. Do not assume. Do not assign to a category yet. |  |  |
| C3 | Manage disabled users accounts | Create and manage AD objects | Introduction to AD DS | Additional reference — check guided project steps; coverage not assumed for every task | Provisional — awaiting detailed Claude report. Do not assume. Do not assign to a category yet. |  |  |
| C4 | Reset user passwords | Create and manage AD objects | Introduction to AD DS | Additional reference — check guided project steps; coverage not assumed for every task | Provisional — awaiting detailed Claude report. Do not assume. Do not assign to a category yet. |  |  |
| C5 | Implement a group Managed Service Account (gMSA) | Create and manage AD objects | Introduction to AD DS | Additional reference — check guided project steps; coverage not assumed for every task | Provisional — awaiting detailed Claude report. Do not assume. Do not assign to a category yet. |  |  |
| C6 | Create groups | Create and manage AD objects | Introduction to AD DS | Additional reference — check guided project steps; coverage not assumed for every task | Provisional — awaiting detailed Claude report. Do not assume. Do not assign to a category yet. |  |  |
| C7 | Add users to groups, including privileged groups and the Protected Users group | Create and manage AD objects | Introduction to AD DS | Additional reference — check guided project steps; coverage not assumed for every task | Provisional — awaiting detailed Claude report. Do not assume. Do not assign to a category yet. |  |  |
| C8 | Create and manage organizational units | Create and manage AD objects | Introduction to AD DS | Additional reference — check guided project steps; coverage not assumed for every task | Provisional — awaiting detailed Claude report. Do not assume. Do not assign to a category yet. |  |  |
| C9 | Recover items from the AD DS recycle bin | Create and manage AD objects | Introduction to AD DS | Additional reference — check guided project steps; coverage not assumed for every task | Provisional — awaiting detailed Claude report. Do not assume. Do not assign to a category yet. |  |  |

Notes for C:

- Recycle Bin must be enabled to restore. If it was not enabled,
  deleted objects cannot be restored.
- LastLogonTimeStamp can be delayed up to 14 days. It is not an exact
  last logon time. Do not auto-disable on inactivity alone.
- Do not copy all groups from another user for a new starter.
  Use least privilege — only the groups the role needs.
- Do not auto-unlock every locked account. Investigate lockout cause first.

---

## D. Create and configure Group Policy Objects (GPOs) in AD DS

Microsoft study-guide supporting module(s) for Area D:
Implement Group Policy Objects.

| ID | Official objective | Your APL-1008 learning-path module | Microsoft study-guide supporting module(s) | Guided Project | WinLab status (provisional) | Progress 0-5 | Confidence 1-5 |
|----|--------------------|------------------------------------|--------------------------------------------|----------------|-----------------------------|--------------|----------------|
| D1 | Create and link a GPO | Create and configure Group Policy Objects | Implement Group Policy Objects | Additional reference — check guided project steps; coverage not assumed for every task | Provisional — awaiting detailed Claude report. Do not assume. Do not assign to a category yet. |  |  |
| D2 | Configure Group Policy settings | Create and configure Group Policy Objects | Implement Group Policy Objects | Additional reference — check guided project steps; coverage not assumed for every task | Provisional — awaiting detailed Claude report. Do not assume. Do not assign to a category yet. |  |  |
| D3 | Configure Group Policy scope and processing order | Create and configure Group Policy Objects | Implement Group Policy Objects | Additional reference — check guided project steps; coverage not assumed for every task | Provisional — awaiting detailed Claude report. Do not assume. Do not assign to a category yet. |  |  |

Notes for D — correction:

- Create and link is TWO separate steps in genuine PowerShell:
  New-GPO -Name "Example" then
  New-GPLink -Name "Example" -Target "OU=IT,DC=company,DC=local"
- Order: Local, Site, Domain, OU (LSDOU). OU wins on conflict.
- Block Inheritance stops parent GPOs applying, except Enforced GPOs.
- Enforced wins over Block Inheritance.
- gpupdate /force = refresh policy on a client.
- gpresult /r = check which GPOs applied.
- Neither command creates or edits a GPO.

---

## E. Manage security in AD DS

Microsoft study-guide supporting module(s) for Area E:
Implement Group Policy Objects; Monitor and troubleshoot AD DS.

| ID | Official objective | Your APL-1008 learning-path module | Microsoft study-guide supporting module(s) | Guided Project | WinLab status (provisional) | Progress 0-5 | Confidence 1-5 |
|----|--------------------|------------------------------------|--------------------------------------------|----------------|-----------------------------|--------------|----------------|
| E1 | Delegate permissions in AD DS | Manage security in AD DS | Implement Group Policy Objects; Monitor and troubleshoot AD DS | Additional reference — check guided project steps; coverage not assumed for every task | Provisional — awaiting detailed Claude report. Do not assume. Do not assign to a category yet. |  |  |
| E2 | Configure the domain password policy | Manage security in AD DS | Implement Group Policy Objects; Monitor and troubleshoot AD DS | Additional reference — check guided project steps; coverage not assumed for every task | Provisional — awaiting detailed Claude report. Do not assume. Do not assign to a category yet. |  |  |
| E3 | Configure and apply a fine-grained password policy | Manage security in AD DS | Implement Group Policy Objects; Monitor and troubleshoot AD DS | Additional reference — check guided project steps; coverage not assumed for every task | Provisional — awaiting detailed Claude report. Do not assume. Do not assign to a category yet. |  |  |
| E4 | Configure auditing, including advanced audit policy | Manage security in AD DS | Implement Group Policy Objects; Monitor and troubleshoot AD DS | Additional reference — check guided project steps; coverage not assumed for every task | Provisional — awaiting detailed Claude report. Do not assume. Do not assign to a category yet. |  |  |
| E5 | Configure user rights assignment by using Group Policy | Manage security in AD DS | Implement Group Policy Objects; Monitor and troubleshoot AD DS | Additional reference — check guided project steps; coverage not assumed for every task | Provisional — awaiting detailed Claude report. Do not assume. Do not assign to a category yet. |  |  |

Notes for E:

- Official study guide lists E3 as "fined-grained" — this is a
  Microsoft typo. The correct term is fine-grained password policy.
- Fine-grained password policies (Password Settings Objects / PSOs)
  apply to users and global security groups, not to OUs.
  Lower precedence number wins.
- Delegation = give one task in one OU, without making someone
  Domain Admin. Least privilege.
- Domain password policy in Default Domain Policy applies domain-wide.
  It is not set on a single OU.

---

## Guided Project — how it maps

The guided project is NOT a 23rd task. It is an additional official
learning resource that walks through an integrated scenario.

Guided Project objective coverage has not yet been individually checked. No objective should be marked as covered until the relevant Guided Project instructions have been examined.

Do NOT assume it covers every objective. Check its steps against each
objective in the tables above.

Possible touch points, to be checked, not assumed as full coverage:

- Deploy / move DCs and FSMO — A1, A2
- Sites, subnets, functional level — B1, B2, B3
- Users, groups, OUs, bulk, gMSA, Recycle Bin — C1 to C9
- GPO create, link, settings, scope — D1 to D3
- Delegation, password policies, auditing, user rights — E1 to E5

Progress Level 5 is NOT awarded for completing the Guided Project alone.
Level 5 requires the relevant task to have actually been performed
in a genuine AD environment, with evidence you can describe.
WinLab alone can only take you to Level 4 at most, and only for tasks WinLab
actually supports.

## PowerShell — genuine vs WinLab simulated

| Type | What it is | Where it runs | Status in this project |
|------|------------|----------------|------------------------|
| Genuine Microsoft ActiveDirectory PowerShell | Real AD module for AD objects, domains, users, groups, and FSMO roles. Commands like Get-ADUser, New-ADUser, Set-ADUser, Add-ADGroupMember, New-ADOrganizationalUnit, Move-ADDirectoryServerOperationMasterRole, Get-ADDomain, Get-ADForest | Windows Server / RSAT workstation with AD module | Reference commands in this repo. NOT claimed as tested in real AD unless stated. |
| Genuine Microsoft GroupPolicy PowerShell | Separate real module for Group Policy Objects and links. Commands like New-GPO, New-GPLink, Get-GPO, Set-GPLink | Windows Server / RSAT workstation with GroupPolicy module | Reference commands in this repo. NOT claimed as tested in real AD unless stated. It is not part of the ActiveDirectory module. |
| WinLab simulated PowerShell | Browser simulator that accepts similar-looking commands. Useful for syntax and flow. | WinLab in browser on Chromebook | NOT equivalent to real AD PowerShell. Detailed supported-command list awaiting Claude's detailed report. See WINLAB-STATUS.md. Do not assume a command works in WinLab because it works in real AD. |

Neither genuine module is automatically available on every Windows computer.
Appropriate Windows features / RSAT, domain connectivity, and permissions
may be required.

Every PowerShell exercise in later sections must label which kind it is.

## Progress + Confidence — fill in for each row

Copy the Progress and Confidence columns into tracker/PROGRESS.md
when you start. Do not fill Progress from reading alone.

- Progress 0 to 5: 0 Not started, 1 Read, 2 Attempted in WinLab,
  3 Completed in WinLab + verified, 4 Can explain + do without notes.
  Level 4 demonstrates competence in the practice environment used,
  not verified competence in genuine Windows Server AD.
  5 Real AD only — relevant task actually performed in a genuine AD
  environment, with evidence. Reading or completing a guided project alone does NOT give a 5.
- Confidence 1 to 5: 1 Not confident, 2 Recognise terms, need notes,
  3 Can do with notes, 4 Can do without notes, can explain,
  5 Could teach it / handle variation / do it in real AD

## What is NOT in this map

No extra tasks have been added. If a topic is not in the 22 tasks
above, it is not an APL-1008 assessed task, even if it is useful
general AD knowledge. Useful background will be marked as
"Background — not assessed" in later sections, never as an objective.
