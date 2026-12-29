# INC-005: Disk Space Full

## 1. Incident Details
- **Incident ID:** INC-005
- **Category:** Basic IT Support
- **Incident Type:** Storage / Disk Space Issue
- **Priority:** Medium (Initial)
- **Status:** Investigation in Progress
- **Operating System:** Windows
- **Affected Device:** Employee Desktop
- **Support Level:** L1 IT Support
- **Scenario:** Simulated IT Support Incident

## 2. Incident Description
An employee reports that the computer displays a low disk space warning. The C: drive is almost full, and the user is unable to save new files or install applications.

## 3. Business Impact
- User cannot save new files.
- Application installation may fail.
- Computer performance may be affected.
- Daily work may be interrupted.

## 4. Initial Investigation
The IT Support Engineer will:

1. Check available space on the C: drive.
2. Identify which drives have low storage.
3. Check temporary files and unnecessary data.
4. Identify unusually large folders or files.
5. Check Recycle Bin usage.
6. Confirm whether storage is still decreasing.

## 5. Troubleshooting Commands

### Command Prompt (CMD)

**Check available disk space**
```cmd
wmic logicaldisk get caption,size,freespace
```

**Check disk usage**
```cmd
dir C:\
```

### PowerShell

**Display disk space in GB**
```powershell
Get-CimInstance Win32_LogicalDisk -Filter "DriveType=3" |
Select-Object DeviceID,
@{Name="TotalGB";Expression={[math]::Round($_.Size/1GB,2)}},
@{Name="FreeGB";Expression={[math]::Round($_.FreeSpace/1GB,2)}}
```

**Find large files in a selected folder (read-only example)**
```powershell
Get-ChildItem "C:\Users" -File -Recurse -ErrorAction SilentlyContinue |
Sort-Object Length -Descending |
Select-Object -First 10 FullName,
@{Name="SizeMB";Expression={[math]::Round($_.Length/1MB,2)}}
```

## 6. Technical Findings
- Total C: drive capacity: Pending investigation
- Available disk space: Pending investigation
- Large files identified: Pending investigation
- Temporary files: Pending investigation
- Storage usage: Pending investigation

## 7. Root Cause Analysis
**Status:** Pending investigation.

Possible causes:
- Large unnecessary files
- Temporary files accumulation
- Recycle Bin not emptied
- Old downloads or installation files
- Application logs consuming storage

No root cause has been confirmed yet.

## 8. Resolution
**Status:** Pending investigation.

Any cleanup will be performed only after reviewing the files and obtaining appropriate authorization.

## 9. Validation
1. Check available disk space again.
2. Confirm that free storage has increased.
3. Verify the user can save files.
4. Confirm normal application operation.

## 10. Preventive Measures
- Monitor available disk space.
- Remove unnecessary files after review.
- Store large files in approved locations.
- Monitor application log growth.
- Maintain regular storage checks.

## 11. Final Status
**Investigation in Progress**

This is a simulated IT Support training incident. Actual findings, command outputs, screenshots, root cause, and resolution will be added after practical testing.

## Prepared By
**Name:** Ritesh Bhojane

**Project:** IT Support & Application Support Practical Lab

**Role:** Aspiring IT Support / Application Support Engineer

**Purpose:** Hands-on troubleshooting practice, incident documentation, root cause analysis, and technical skill development.

**Note:** This project contains simulated IT support scenarios created for learning and portfolio demonstration.
