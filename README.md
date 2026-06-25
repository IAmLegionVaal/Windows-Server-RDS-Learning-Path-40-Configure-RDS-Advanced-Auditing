# Windows Server RDS Learning Path 40 — Configure RDS Advanced Auditing

**Level:** Advanced · **Module:** 40/70

## Goal
Apply advanced audit policy for RDS authentication, sessions, account management, policy change and system activity.

## Setup
1. Save the existing `auditpol` baseline.
2. Create or update the RDS server auditing GPO.
3. Enable subcategory settings to override legacy audit categories.
4. Configure required Logon/Logoff, Account Logon, Account Management, Policy Change, Object Access and System subcategories.
5. Set Security log size and retention.
6. Generate controlled RDS activity and verify events.

```powershell
auditpol.exe /get /category:*
gpupdate.exe /force
gpresult.exe /scope computer /r
wevtutil.exe gl Security
Get-WinEvent -LogName Security -MaxEvents 100
```

## Evidence
Store GPO settings, effective audit policy, log size/retention, sanitized event samples and event-forwarding result under `evidence/`.

## Troubleshooting
Missing events usually mean the wrong subcategory, wrong server or a GPO conflict. Confirm where authentication and session processing occurred.

## Security
Protect logs against alteration and forward them to a separate collector where possible. Auditing without review and retention is incomplete.

## Rollback
Restore the recorded audit baseline only through GPO and preserve required security visibility.

## Next
`Windows-Server-RDS-Learning-Path-41-Audit-RDS-Logon-and-Logoff-Events`
