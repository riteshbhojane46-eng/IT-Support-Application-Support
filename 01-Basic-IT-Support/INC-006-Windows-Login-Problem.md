# INC-006: Windows User Login Problem

## 1. Incident Details
- **Incident ID:** INC-006
- **Category:** Basic IT Support
- **Incident Type:** Windows Login / User Account Issue
- **Priority:** Medium (Initial)
- **Status:** Investigation in Progress
- **Operating System:** Windows
- **Affected Device:** Employee Desktop
- **Support Level:** L1 IT Support
- **Scenario:** Simulated IT Support Incident

## 2. Incident Description
An employee reports that they are unable to sign in to their Windows computer.

The login attempt fails, and the user cannot access the desktop or required work applications.

## 3. Business Impact
- Employee cannot access the computer.
- Work applications and files are unavailable.
- Daily business activities may be delayed.

## 4. Initial Investigation
The IT Support Engineer will:

1. Confirm the correct username.
2. Check whether Caps Lock or Num Lock is enabled.
3. Verify keyboard layout.
4. Check whether the user entered the correct password.
5. Identify whether the account is locked or disabled.
6. Check network connectivity if domain login is used.
7. Check whether other users can sign in.
8. Record any Windows login error messages.

## 5. Troubleshooting Commands

### Command Prompt (CMD)

**Display the current logged-in user**
```cmd
whoami
```

**Display computer and user information**
```cmd
hostname
```

**Check local user accounts**
```cmd
net user
```

**View details of a specific local account**
```cmd
net user username
```
Replace `username` with the actual local account name.

### PowerShell

**List local user accounts**
```powershell
Get-LocalUser
```

**Check a specific local account**
```powershell
Get-LocalUser -Name "username"
```

**Check account lockout information**
```powershell
Get-LocalUser -Name "username" | Select-Object Name,Enabled,LockedOut
```

Note: These PowerShell commands depend on Windows version and available modules. Some older Windows systems may not support them.

## 6. Technical Findings
- Username verification: Pending investigation
- Account status: Pending investigation
- Account enabled/disabled: Pending investigation
- Account lockout status: Pending investigation
- Network connectivity: Pending investigation
- Login error message: Pending investigation

## 7. Root Cause Analysis
**Status:** Pending investigation.

Possible causes:
- Incorrect password
- Account locked
- Account disabled
- Incorrect keyboard layout
- Domain connectivity issue
- User profile problem

No root cause has been confirmed yet.

## 8. Resolution
**Status:** Pending investigation.

The appropriate resolution will be documented after identifying the actual login issue.

Account unlocks, password resets, and permission changes must be performed only with proper authorization.

## 9. Validation
1. Confirm the user can sign in.
2. Verify the Windows desktop loads correctly.
3. Confirm access to required applications.
4. Confirm with the user that the issue is resolved.

## 10. Preventive Measures
- Follow company password policies.
- Avoid repeated incorrect password attempts.
- Keep account information updated.
- Monitor account lockout events.
- Report suspicious login activity to the IT team.

## 11. Final Status
**Investigation in Progress**

This is a simulated IT Support training incident. Actual findings, command outputs, screenshots, root cause, and resolution will be added after practical testing.

## Prepared By
**Name:** Ritesh Bhojane

**Project:** IT Support & Application Support Practical Lab

**Role:** Aspiring IT Support / Application Support Engineer

**Purpose:** Hands-on troubleshooting practice, incident documentation, root cause analysis, and technical skill development.

**Note:** This project contains simulated IT support scenarios created for learning and portfolio demonstration.
