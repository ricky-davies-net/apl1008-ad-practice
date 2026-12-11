# APL-1008 AD Practice — Administer Active Directory Domain Services

## What this project is

A free, lightweight, Chromebook-friendly practice project for Microsoft's
APL-1008 Administer Active Directory Domain Services Applied Skills assessment.

It helps you become capable of performing real junior Active Directory
administration tasks — not just memorise answers for an assessment.

## What this project is NOT

- It is NOT real Windows Server.
- It is NOT a copy, modification, or redistribution of WinLab.
- It is NOT a replacement for Microsoft's guided project.
- WinLab's PowerShell is NOT equivalent to genuine Microsoft ActiveDirectory PowerShell or genuine Microsoft GroupPolicy PowerShell.
- Reading about something does NOT count as practical completion.

## Who this is for

- HP Chromebook 15a-nb0005sa
- Intel N100 processor, 4 GB RAM
- ChromeOS with Debian Linux
- GitHub account
- No Windows PC available
- Budget: £0. No paid services, subscriptions, or cloud hosting.

Everything in this project must be free and Chromebook-compatible.
No paid services are used or required. No Windows VM is required.

## The two practice environments — keep them separate

### 1. This repo — apl1008-ad-practice

Markdown only. Objective map, study cards, scenario packs,
PowerShell exercises, verification steps, and a progress tracker.

This repo is completely separate from WinLab. It does not contain,
copy, modify, or redistribute WinLab source code.

### 2. WinLab — separate practice environment

WinLab is a separate, browser-based Active Directory simulator.
It is NOT included in this repo. We link to it only.

- GitHub: https://github.com/Flametossed/WinLab
- Do not copy, modify, or redistribute its source code.
- It has shared data between its ADUC, PowerShell, GPO, and DNS tools.
- It saves state in browser storage.
- Its behaviour is simulated, not real Windows Server behaviour.

See WINLAB-STATUS.md for provisional status and
docs/simulated-vs-real.md (Section 2, not yet created) for simulated vs real differences.

### 3. Microsoft Guided Project — additional official learning resource

Microsoft's Guided Project is an additional official learning resource
in the APL-1008 learning path. It walks through an integrated scenario
step by step.

This project does NOT claim that the Guided Project is necessarily
a genuine Windows Server environment, and does NOT claim that it
covers every assessment objective.

Use it as an additional learning reference across relevant objectives
in OBJECTIVE-MAP.md. Check its steps against each objective — do not
assume full coverage.

Completing the Guided Project does NOT automatically award Progress Level 5.
Level 5 requires the task to have actually been performed in a genuine
AD environment, with evidence you can describe. See Progress Level 5 below.

## Official source — exact objectives only

This project uses the exact official Microsoft assessment objectives
from the APL-1008 study guide. No extra tasks have been added.
No assessment requirements have been invented.

See OBJECTIVE-MAP.md for the full 22-task map.

Official study guide:
https://learn.microsoft.com/en-us/credentials/applied-skills/resources/study-guides/apl-1008

Microsoft Learn:
https://learn.microsoft.com/

Study guide version checked: last updated 6 November 2024.
This is the study guide date. It is not necessarily the date of the
current learning path, which may have been updated separately.

## How to use this project

1. Read OBJECTIVE-MAP.md — know what is actually tested.
2. Read WINLAB-STATUS.md — know what WinLab can and cannot do.
3. Work Scenario Pack 1 one exercise at a time.
   Attempt the exercise first. Do NOT open solutions/ before you have
   attempted it and written what you tried.
4. Record progress honestly in tracker/PROGRESS.md.
   Reading = Level 1. Practical completion needs evidence.
5. Use the Guided Project as an additional official learning reference.
   Do not treat completing it as proof of real AD performance.

## Project principles

1. Free only. £0 budget. No paid services, subscriptions, or cloud hosting.
2. Lightweight. Markdown only in this repo. No binaries, no large files.
3. Chromebook-compatible. Browser + GitHub only. No Windows VM required.
4. Do not invent. Do not claim WinLab does something it does not do.
   Do not invent assessment objectives, WinLab capabilities, test results,
   or learning-path coverage.
5. Simulated does not equal real. Always distinguish WinLab simulated behaviour
   from real Windows Server behaviour.
6. Do not claim testing we have not done. If a script has not been
   tested in real AD, say so.
7. Meaningful progress. Reading does not count as practical completion.

## Progress + confidence — how tracking works

Every objective has TWO separate ratings:

### Progress Level (0-5)

- 0 — Not started
- 1 — Read — you have read the exercise / Learn module.
  This is NOT completion.
- 2 — Attempted in WinLab — you tried it, with notes on what happened.
- 3 — Completed in WinLab + verified — you did it and ran the
  verification check in the exercise.
- 4 — Can explain + do without notes — you can do it again and
  explain why each step matters. Level 4 demonstrates competence in
  the practice environment used, not verified competence in genuine
  Windows Server AD.
- 5 — Real AD — only after the relevant task has actually been
  performed in a genuine AD environment, with evidence you can describe.
  WinLab alone can never give you a 5. Reading or completing a guided
  project alone does NOT automatically give you a 5.

### Confidence Rating (1-5) — separate from progress

- 1 — Not confident. Cannot explain it.
- 2 — Recognise terms. Need notes to do it.
- 3 — Can do it with notes. Can explain most steps.
- 4 — Can do it without notes. Can explain why.
- 5 — Could teach it / handle a variation / do it in real AD.

You can be Progress Level 3 but Confidence 2. That is normal.
Record both honestly. Do not raise confidence to match progress.

## Repository structure — planned, not already created

The structure below is the planned repository structure for
apl1008-ad-practice. It is not already created. Create these folders
and files as you build Section 1 and later sections.

    apl1008-ad-practice/
    ├── README.md
    ├── OBJECTIVE-MAP.md
    ├── WINLAB-STATUS.md
    ├── docs/
    │   ├── chromebook-setup.md
    │   ├── simulated-vs-real.md
    │   ├── how-to-use-winlab.md
    │   └── powershell-notes.md
    ├── scenario-packs/
    │   └── pack-01-helpdesk-fundamentals/
    ├── powershell/
    │   ├── exercises/
    │   └── verification/
    ├── study-cards/
    │   └── unsupported-tasks/
    ├── solutions/
    │   └── pack-01/
    └── tracker/
        └── PROGRESS.md

Section 1 = README.md + OBJECTIVE-MAP.md + WINLAB-STATUS.md only.
Scenario Pack 1 is NOT started in Section 1. No Section 2 files have been created.

## WinLab status — provisional, not independently verified

Totals below are Claude's reported tests, as reported to the project owner.
They have NOT been independently verified by this assistant.

- Fully supported: 12
- Partially supported: 2
- Unsupported: 8
- Total: 22

The detailed per-task breakdown is awaiting the owner's copy of
Claude's report. It is NOT filled in by guessing in Section 1.
Do NOT assign individual objectives to these categories until
Claude's detailed report is available.
See WINLAB-STATUS.md.

## PowerShell — two kinds, do not mix them

- Genuine Microsoft ActiveDirectory PowerShell — the real module
  used on Windows Server / RSAT for AD objects, domains, users,
  groups, and FSMO roles. Commands like Get-ADUser,
  New-ADUser, Set-ADUser in real AD.
- Genuine Microsoft GroupPolicy PowerShell — a separate real module
  for Group Policy Objects and links. Commands like New-GPO,
  New-GPLink, Get-GPO, Set-GPLink. It is not part of the
  ActiveDirectory module.
- WinLab simulated PowerShell — a simulator that accepts
  similar-looking commands in a browser. Useful for learning
  syntax and flow. NOT equivalent to real AD PowerShell.

Neither genuine module is automatically available on every Windows
computer. Appropriate Windows features / RSAT, domain connectivity,
and permissions may be required.

Every PowerShell exercise in this project must say which kind it is.
See OBJECTIVE-MAP.md and WINLAB-STATUS.md for the separation table.

## How to save this to GitHub

1. Create a new GitHub repo called apl1008-ad-practice.
2. Do NOT initialise it with a README from GitHub if you are pasting this one.
3. Create README.md, upload the contents of File 1.
4. Create OBJECTIVE-MAP.md, upload the contents of File 2.
5. Create WINLAB-STATUS.md, upload the contents of File 3.
6. Commit. No paid GitHub features needed.

## Corrections we will keep throughout

- Functional level: Windows Server 2016 remains the latest AD DS
  domain / forest functional level. There is no Windows Server 2022
  functional level.
- GPO creation is two separate commands: New-GPO then New-GPLink.
  New-GPO piped to New-GPLink is not a valid pipeline.
- gpupdate /force refreshes policy on a client. gpresult /r
  checks what applied. Neither creates or edits a GPO.
- Fine-grained password policies apply to users and global security
  groups, not to OUs.
- Recycle Bin must be enabled to restore deleted objects.
- LastLogonTimeStamp can be delayed up to 14 days.
- FSMO = 5 roles, one holder each. They are not all on one DC by default.

These are clarifications of the official objectives, not extra tasks.
