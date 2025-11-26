# Incident Analysis Report (Event ID: 77)

## Alert Details

- **Alert Name:** SOC138 – Detected Suspicious XLS File
- **Severity:** Medium
- **Source Address:** 172.16.17.56 (Host: Sofia)
- **File:** ORDER SHEET & SPEC.xlsm
- **Hash:** 7bcf88c0bbe3b29bf19d877c4596a8d4
- **Action:** File Downloaded
- **Date/Time:** Mar 13, 2021, 08:20 PM (Event ID: 77)

## Summary

A suspicious Excel file was downloaded and triggered further investigation.

## Investigation Details

### 1. File Analysis

- The XLSM file hash `7bcf88c0bbe3b29bf19d877c4596a8d4` was uploaded to VirusTotal.
- **48/66** vendors flagged the file as malicious.
- Indicators included obfuscated macros, auto-execution, and EXE drop behavior.

### 2. Endpoint Investigation

- Endpoint logs showed execution of a **Base64-encoded PowerShell command**.
- The decoded script attempted to download payloads from multiple malicious URLs.
- This confirmed that the malicious macro executed successfully.

### 3. Network Investigation

- Proxy logs showed access to a malicious URL:

  - `http://stylefix.co/guillotine-cross/CTRNOQ/`

- Destination IP: **35.189.10.17** (confirmed malicious).
- Additional suspicious encrypted outbound traffic to **177.53.143.89:443**.
- These match the URLs found in the decoded PowerShell script.

### 4. Threat Confirmation

- The malicious file executed PowerShell downloader activity.
- Host reached out to Command & Control (C2) servers.
- Multiple independent evidence sources confirmed malware execution.

## Conclusion

This alert is a **True Positive**. The host executed a malicious macro that launched a downloader script and communicated with external malicious servers.

A malicious Excel file (`ORDER SHEET & SPEC.xlsm`) was downloaded and executed on the host machine. Once opened, the file triggered a macro that launched an encoded PowerShell command. This script attempted to download and execute additional malware from external servers.

## Evidence Collected

### 1. Malicious File

- **File Name:** ORDER SHEET & SPEC.xlsm
- **File Hash:** 7bcf88c0bbe3b29bf19d877c4596a8d4
- **VirusTotal:** 48/66 vendors flagged it as malicious

### 2. Endpoint Activity

- PowerShell executed with a Base64-encoded command
- Command contained multiple malicious download URLs

### 3. Network Logs

- Host accessed malicious URL: `http://stylefix.co/guillotine-cross/CTRNOQ/`
- Destination IP: **35.189.10.17**
- Additional suspicious outbound traffic to **177.53.143.89:443**

## Conclusion

This event is classified as a **True Positive**. The Excel file executed a malicious PowerShell downloader and connected to external malicious servers, confirming active malware behavior on the host.

## Recommended Actions

- Isolate the affected host
- Remove the malicious XLSM file
- Terminate PowerShell processes
- Perform a full malware scan
- Block malicious domains and IPs
- Reset user credentials
- Check for persistence mechanisms

## Analyst Note

Malicious XLSM executed encoded PowerShell and reached out to C2 URLs. Logs confirm successful malware activity. True Positive.
