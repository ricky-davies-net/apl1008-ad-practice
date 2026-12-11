# WinLab Status — Provisional, Not Independently Verified

## Provenance — read this first

Totals in this file are Claude's reported tests, as reported to the
project owner.

They have NOT been independently verified by this assistant.
Do NOT treat them as verified by this project.

The detailed per-task breakdown is awaiting the owner's copy of
Claude's report. It will be filled in when that report is provided.
Do NOT guess the breakdown. Do NOT assign individual objectives to
Fully / Partially / Unsupported until Claude's detailed report is available.

## What WinLab is

- A separate, browser-based Active Directory simulator.
- NOT real Windows Server.
- NOT genuine Active Directory.
- NOT included in this repo. Do not copy, modify, or redistribute
  its source code. Our repository is completely separate from WinLab.
- GitHub: https://github.com/Flametossed/WinLab
- It has shared data between its ADUC, PowerShell, GPO, and DNS tools.
- It saves state in browser storage.
- Its PowerShell is simulated, not genuine Microsoft ActiveDirectory PowerShell
  and not genuine Microsoft GroupPolicy PowerShell.

Use it as a separate practice environment. Use this repo to track
what it can and cannot teach you.

This project is free and Chromebook-compatible. No paid services,
subscriptions, cloud hosting, or Windows VM are required to use WinLab
via a browser on a Chromebook.

## Provisional totals — Claude's reported tests

| Status | Count | Meaning in this project |
|--------|-------|-------------------------|
| Fully supported | 12 | Claude reported the task could be completed in WinLab end-to-end. Awaiting detailed list. |
| Partially supported | 2 | Claude reported the task could be partly done, but with limits. Awaiting detailed list. |
| Unsupported | 8 | Claude reported the task could not be completed in WinLab. Awaiting detailed list. |
| Total | 22 | Matches the 22 official APL-1008 tasks. |

These totals are provisional. They will become verified only after:
1. Owner provides Claude's detailed report, AND
2. Owner re-tests the task in WinLab and records the result.

Until then, every task in OBJECTIVE-MAP.md stays as
"Provisional — awaiting detailed Claude report."

## Detailed breakdown — AWAITING CLAUDE'S REPORT

Do NOT fill this section by guessing.

When the owner provides Claude's report, fill in:

### Fully supported — 12 tasks (to be filled)

| Task ID | Official objective | What Claude reported | What to verify yourself in WinLab |
|---------|--------------------|----------------------|----------------------------------|
| To be filled 1 of 12 | To be filled | Paste from Claude's report | Your re-test + date |
| To be filled 2 of 12 | To be filled | Paste from Claude's report | Your re-test + date |
| To be filled 3 of 12 | To be filled | Paste from Claude's report | Your re-test + date |
| To be filled 4 of 12 | To be filled | Paste from Claude's report | Your re-test + date |
| To be filled 5 of 12 | To be filled | Paste from Claude's report | Your re-test + date |
| To be filled 6 of 12 | To be filled | Paste from Claude's report | Your re-test + date |
| To be filled 7 of 12 | To be filled | Paste from Claude's report | Your re-test + date |
| To be filled 8 of 12 | To be filled | Paste from Claude's report | Your re-test + date |
| To be filled 9 of 12 | To be filled | Paste from Claude's report | Your re-test + date |
| To be filled 10 of 12 | To be filled | Paste from Claude's report | Your re-test + date |
| To be filled 11 of 12 | To be filled | Paste from Claude's report | Your re-test + date |
| To be filled 12 of 12 | To be filled | Paste from Claude's report | Your re-test + date |

### Partially supported — 2 tasks (to be filled)

| Task ID | Official objective | What Claude reported as working | What Claude reported as missing / limited | Workaround for learning (study card) |
|---------|--------------------|--------------------------------|------------------------------------------|--------------------------------------|
| To be filled 1 of 2 | To be filled | Paste from Claude's report | Paste from Claude's report | Link to study card |
| To be filled 2 of 2 | To be filled | Paste from Claude's report | Paste from Claude's report | Link to study card |

### Unsupported — 8 tasks (to be filled)

| Task ID | Official objective | What Claude reported | How to learn it instead |
|---------|--------------------|----------------------|-------------------------|
| To be filled 1 of 8 | To be filled | Paste from Claude's report | Study card + Guided Project + Learn module |
| To be filled 2 of 8 | To be filled | Paste from Claude's report | Study card + Guided Project + Learn module |
| To be filled 3 of 8 | To be filled | Paste from Claude's report | Study card + Guided Project + Learn module |
| To be filled 4 of 8 | To be filled | Paste from Claude's report | Study card + Guided Project + Learn module |
| To be filled 5 of 8 | To be filled | Paste from Claude's report | Study card + Guided Project + Learn module |
| To be filled 6 of 8 | To be filled | Paste from Claude's report | Study card + Guided Project + Learn module |
| To be filled 7 of 8 | To be filled | Paste from Claude's report | Study card + Guided Project + Learn module |
| To be filled 8 of 8 | To be filled | Paste from Claude's report | Study card + Guided Project + Learn module |

## What "supported" means in this project

- Fully supported = You can do the task in WinLab from start to finish
  and verify it with WinLab's own checks. It still does NOT prove you can
  do it in real AD.
- Partially supported = You can do part of the task, but WinLab
  simplifies, skips, or simulates a step. You must note which step
  is simulated and learn the real step from a study card + Guided Project.
- Unsupported = You cannot do the task in WinLab. Use a study card
  + Microsoft Learn + Guided Project. Do NOT pretend WinLab practice
  covers it.

## How to verify a task yourself in WinLab

For each task you test:

1. Open WinLab in Chrome on your Chromebook.
2. Try the task using WinLab's ADUC / PowerShell / GPO / DNS tools.
3. Note exactly what worked, what was simulated, and what was missing.
4. Run WinLab's verification if it has one. Record the result.
5. Update the table above with date + what you saw.
6. Change status from "Provisional — Claude reported" to
   "Verified by owner on [date]" only after your own test.

Do NOT change a status based on reading alone.

## PowerShell — genuine vs WinLab simulated

### Genuine Microsoft PowerShell modules — ActiveDirectory and GroupPolicy

Both are genuine Microsoft modules, but they perform different functions.
Do not group Group Policy commands with the ActiveDirectory module.

**ActiveDirectory module**

Examples:
- Get-ADUser
- New-ADUser
- Set-ADUser
- Enable-ADAccount
- Disable-ADAccount
- Add-ADGroupMember
- Get-ADGroupMember
- New-ADOrganizationalUnit
- New-ADGroup
- Get-ADDomain
- Get-ADForest
- Move-ADDirectoryServerOperationMasterRole
- New-ADServiceAccount
- Get-ADObject
- Restore-ADObject

The ActiveDirectory module is for managing AD objects, domains, forests,
accounts, groups, organizational units, and FSMO roles.

**GroupPolicy module**

Examples:
- New-GPO
- New-GPLink
- Get-GPO
- Set-GPLink

The GroupPolicy module is for managing Group Policy Objects and links.
It is a separate module from the ActiveDirectory module.

Neither module is automatically available on every Windows computer.
Appropriate Windows features / RSAT, domain connectivity, and permissions
may be required. Behaviour in real AD is authoritative.

### WinLab simulated PowerShell

- Browser simulator. Accepts similar-looking commands.
- Useful for learning command shape, parameter names, and workflow.
- NOT equivalent to real AD PowerShell.
- It does not connect to a real domain controller.
- It does not enforce real AD permissions in the same way.
- It may accept a command but simulate the result, or reject a
  valid real-AD command.

### Detailed WinLab command support — awaiting Claude's report

The list of which genuine commands WinLab actually supports is
NOT filled in here, because it must come from Claude's detailed
report + your own re-test, not from guessing.

When the report is provided, add a table here:

| Command | Genuine AD PowerShell | WinLab simulated — Claude reported | WinLab simulated — verified by owner |
|---------|----------------------|------------------------------------|--------------------------------------|
| To be filled | Yes | To be filled | To be filled |

Until then, assume: If it is not in Claude's detailed report,
do not assume WinLab supports it.

## Simulated vs real — key differences to remember

These are general WinLab design differences, not per-task claims:

- No real Windows Server. No real promotion / demotion, no real DNS
  server, no real Kerberos.
- No real replication. WinLab does not replicate between real DCs.
- Browser storage. WinLab saves state in browser storage. Real AD
  saves in the AD database (NTDS.dit) and replicates.
- Simplified permissions. WinLab cannot fully simulate real AD
  delegation, Schema Admin, Enterprise Admin, and audit behaviour.
- Simplified GPO processing. WinLab can show GPO linking and settings,
  but real GPO processing (LSDOU, Block Inheritance, Enforced, WMI filtering,
  security filtering, gpupdate / gpresult on a real client) must be
  learned from Learn + Guided Project.
- Simplified gMSA / KDS. Real gMSA needs a KDS Root Key, SPNs,
  and principals allowed to retrieve the password. WinLab may simulate
  only part of this.

Full simulated-vs-real notes are in docs/simulated-vs-real.md (Section 2, not yet created).

## Guided Project — additional official learning resource

Microsoft's Guided Project is an additional official learning resource
in the APL-1008 learning path. It is NOT claimed here to be a genuine
Windows Server environment, and it is NOT claimed to cover every
assessment objective.

Guided Project objective coverage has not yet been individually checked. No objective should be marked as covered until the relevant Guided Project instructions have been examined.

Use it as an additional reference for unsupported tasks, alongside
study cards and Microsoft Learn. Completing it does NOT automatically
award Progress Level 5. Level 5 requires the relevant task to have
actually been performed in a genuine AD environment.

## How unsupported tasks will be covered

For each unsupported task (once the list is confirmed):

1. A study card in study-cards/unsupported-tasks/.
2. Microsoft Learn module reference.
3. Guided Project reference — as an additional official learning resource,
   with coverage checked, not assumed.
4. Genuine PowerShell commands + verification commands for real AD.
5. What to say in an interview / helpdesk scenario, even if you cannot
   practise it in WinLab.

Do NOT mark an unsupported task as "done" because you read its study card.
Reading = Progress Level 1. Practical completion must be recorded according to the project's progress scale. WinLab evidence can establish simulator competence (Levels 2–4), but only genuine AD evidence can establish Level 5.

## Updates

- When you provide Claude's detailed report, update this file first,
  then update OBJECTIVE-MAP.md to match.
- Keep the "Provisional — Claude reported" label until you have
  re-tested a task yourself.
- Keep the "Not independently verified by this assistant" label
  on the totals until you have verified them.
