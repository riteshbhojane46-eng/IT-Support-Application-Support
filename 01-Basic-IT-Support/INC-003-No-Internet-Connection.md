# INC-003: No Internet Connection

## 1. Incident Details
- **Incident ID:** INC-003
- **Category:** Basic IT Support
- **Incident Type:** Network Connectivity Issue
- **Priority:** Medium (Initial)
- **Status:** Investigation in Progress
- **Operating System:** Windows
- **Affected Device:** Employee Desktop
- **Support Level:** L1 IT Support
- **Scenario:** Simulated IT Support Incident

## 2. Incident Description
An employee reports that their computer cannot access the internet. Websites are not opening in the browser, even though the computer appears to be connected to the network.

The user is unable to access online resources required for daily work.

## 3. Business Impact
- Employee cannot access internet-based applications.
- Online work and communication may be interrupted.
- Productivity may be affected.

## 4. Initial Investigation
The IT Support Engineer will investigate:

1. Check physical Ethernet cable or Wi-Fi connection.
2. Check the computer's IP address.
3. Verify the default gateway.
4. Test connectivity with the default gateway.
5. Test external IP connectivity.
6. Check DNS resolution.
7. Determine whether the issue affects one computer or multiple users.

## 5. Troubleshooting Commands

### Command Prompt (CMD)

**Check IP configuration**
```cmd
ipconfig
```

**View complete network configuration**
```cmd
ipconfig /all
```

**Test local network connectivity**
```cmd
ping 127.0.0.1
```

**Test internet connectivity using an IP address**
```cmd
ping 8.8.8.8
```

**Check default gateway connectivity**
```cmd
ping <default-gateway-IP>
```

Replace the placeholder with the actual default gateway shown by `ipconfig`.

**Check DNS resolution**
```cmd
nslookup google.com
```

**Clear DNS cache**
```cmd
ipconfig /flushdns
```

**Display network route**
```cmd
tracert google.com
```

## 6. Technical Findings
- IP address: Pending investigation
- Default gateway: Pending investigation
- Gateway connectivity: Pending investigation
- External IP connectivity: Pending investigation
- DNS resolution: Pending investigation
- Affected users/devices: Pending investigation

## 7. Root Cause Analysis
**Status:** Pending investigation.

Possible causes:
- Incorrect IP configuration
- DHCP issue
- DNS resolution failure
- Network cable or Wi-Fi problem
- Router or gateway connectivity issue
- ISP or upstream network issue

No root cause has been confirmed yet.

## 8. Resolution
**Status:** Pending investigation.

The resolution will be documented after practical troubleshooting and identification of the actual cause.

## 9. Validation
After resolution:
1. Confirm the computer has a valid IP address.
2. Test connectivity to the default gateway.
3. Test external IP connectivity.
4. Test DNS resolution.
5. Open a website in the browser.
6. Confirm internet access with the user.

## 10. Preventive Measures
- Monitor network connectivity.
- Check DHCP and DNS services.
- Inspect network cables and Wi-Fi connections.
- Document recurring connectivity problems.
- Escalate infrastructure issues to the network team.

## 11. Final Status
**Investigation in Progress**

This is a simulated IT Support training incident. Actual findings, command outputs, screenshots, root cause, and resolution will be added after practical testing.

## Prepared By
**Name:** Ritesh Bhojane

**Project:** IT Support & Application Support  Lab

**Role:**  IT Support / Application Support Engineer

**Purpose:** Hands-on troubleshooting practice, incident documentation, root cause analysis, and technical skill development.

**Note:** This project contains simulated IT support scenarios created for learning and portfolio demonstration.
