# INC-004: Printer Not Working

## 1. Incident Details
- **Incident ID:** INC-004
- **Category:** Basic IT Support
- **Incident Type:** Printer / Hardware Issue
- **Priority:** Medium (Initial)
- **Status:** Investigation in Progress
- **Operating System:** Windows
- **Affected Device:** Office Printer
- **Support Level:** L1 IT Support
- **Scenario:** Simulated IT Support Incident

## 2. Incident Description
An employee reports that the office printer is not printing documents. Print jobs remain in the queue or the printer does not respond when a document is sent for printing.

## 3. Business Impact
- Employees cannot print required documents.
- Office work may be delayed.
- Multiple users may be affected if the printer is shared.

## 4. Initial Investigation
The IT Support Engineer will:

1. Check whether the printer is powered on.
2. Check USB or network cable connectivity.
3. Check printer display for error messages.
4. Check paper and toner levels.
5. Check the Windows printer queue.
6. Verify the Print Spooler service.
7. Check whether other users are affected.

## 5. Troubleshooting Commands

### Command Prompt (CMD)

**Check Print Spooler service**
```cmd
sc query spooler
```

**Check printer configuration**
```cmd
wmic printer get name,default,workoffline
```

### PowerShell

**Check Print Spooler service**
```powershell
Get-Service -Name Spooler
```

**Check installed printers**
```powershell
Get-Printer
```

**Restart Print Spooler (only with authorization)**
```powershell
Restart-Service -Name Spooler
```

## 6. Technical Findings
- Printer power status: Pending investigation
- Cable/network connectivity: Pending investigation
- Printer queue status: Pending investigation
- Print Spooler status: Pending investigation
- Printer error message: Pending investigation
- Affected users: Pending investigation

## 7. Root Cause Analysis
**Status:** Pending investigation.

Possible causes:
- Print Spooler service stopped
- Printer offline
- Paper jam or low toner
- Connectivity issue
- Printer driver problem
- Stuck print queue

No root cause has been confirmed yet.

## 8. Resolution
**Status:** Pending investigation.

The appropriate resolution will be documented after practical troubleshooting.

## 9. Validation
1. Confirm the printer is online.
2. Confirm the Print Spooler service is running.
3. Print a test page.
4. Verify that the print queue clears.
5. Confirm with the user that printing works.

## 10. Preventive Measures
- Monitor printer status.
- Keep printer drivers updated.
- Check paper and toner regularly.
- Inspect printer connectivity.
- Monitor recurring Print Spooler errors.

## 11. Final Status
**Investigation in Progress**

This is a simulated IT Support training incident. Actual findings, command outputs, screenshots, root cause, and resolution will be added after practical testing.

## Prepared By
**Name:** Ritesh Bhojane

**Project:** IT Support & Application Support Practical Lab

**Role:** Aspiring IT Support / Application Support Engineer

**Purpose:** Hands-on troubleshooting practice, incident documentation, root cause analysis, and technical skill development.

**Note:** This project contains simulated IT support scenarios created for learning and portfolio demonstration.
