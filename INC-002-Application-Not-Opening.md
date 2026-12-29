# INC-002: Application Not Opening

## 1. Incident Details
- Incident ID: INC-002
- Category: Basic IT Support
- Incident Type: Application Failure
- Priority: Medium (Initial)
- Status: Investigation in Progress
- Operating System: Windows
- Application: Microsoft Excel
- Support Level: L1 IT Support
- Scenario: Simulated IT Support Incident

## 2. Incident Description
A user reports that Microsoft Excel is not opening on their computer. When attempting to launch the application, it may fail to start or close unexpectedly.

The user is unable to access Excel spreadsheets, affecting daily work.

## 3. Business Impact
- User cannot access Excel files through the application.
- Daily work and productivity are affected.
- Spreadsheet-related tasks may be delayed.

## 4. Initial Investigation
The IT Support Engineer will investigate the following:

1. Check whether Microsoft Excel is installed.
2. Check whether Excel is already running in the background.
3. Check CPU and memory usage in Task Manager.
4. Try launching Excel in Safe Mode.
5. Check for application error messages.
6. Determine whether the issue affects one user or multiple users.

## 5. Troubleshooting Commands

### Command Prompt (CMD)

**Check running processes:**
```cmd
tasklist
```

**Check whether Excel is running:**
```cmd
tasklist /fi "imagename eq EXCEL.EXE"
```

### PowerShell

**Check Excel process:**
```powershell
Get-Process EXCEL -ErrorAction SilentlyContinue
```

**Check installed applications (where registered):**
```powershell
Get-ItemProperty "HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*" | Select-Object DisplayName, DisplayVersion
```

### Launch Excel in Safe Mode

```cmd
excel /safe
```

*Note: This requires Microsoft Excel to be installed and its command to be available.*

## 6. Technical Findings
- Excel installation status: Pending investigation
- Excel background process: Pending investigation
- Safe Mode test: Pending investigation
- Error message: Pending investigation
- Issue scope: Pending investigation

## 7. Root Cause Analysis
**Status:** Pending investigation.

Possible areas to investigate:
- Damaged Office installation
- Faulty Excel add-ins
- Corrupted application files
- User profile issues
- Application compatibility issues

No root cause has been confirmed yet.

## 8. Resolution
**Status:** Pending investigation.

The appropriate resolution will be documented after testing and identifying the actual cause.

## 9. Validation
After resolution:
1. Launch Microsoft Excel.
2. Open a test spreadsheet.
3. Verify that the application responds normally.
4. Confirm with the user that the issue is resolved.

## 10. Preventive Measures
- Keep Microsoft Office updated.
- Avoid installing untrusted add-ins.
- Monitor recurring application errors.
- Perform Office repair when necessary.
- Keep Windows updated.

## 11. Final Status
**Investigation in Progress**

This is a simulated IT Support training incident. Actual findings, command outputs, screenshots, root cause, and resolution will be added after practical testing.

---

## Prepared By
Name: Ritesh Bhojane

Project: IT Support & Application Support Lab

Role: IT Support / Application Support Engineer

Purpose: Hands-on troubleshooting practice, incident documentation, root cause analysis, and technical skill development.

Note: This project contains simulated IT support scenarios created for learning and portfolio demonstration.
