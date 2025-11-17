# 🛡️ Phishing Investigation – LetsDefend Case #86

**Analyst:** Jukuri Nithin Kumar  
**Platform:** LetsDefend SOC Analyst Platform  
**Case Type:** Phishing URL Detected  
**Severity:** High  
**Status:** Completed  
**Containment:** Performed  
**Final Verdict:** Malicious – Phishing Attempt

---

# 🚨 1. Alert Details

**Rule:** SOC141 – Phishing URL Detected  
**Event Time:** Mar 22, 2021, 09:23 PM  
**Event ID:** 86  
**Source Address:** `172.16.17.49` (User workstation – EmilyComp)  
**Source Hostname:** EmilyComp  
**Destination Address:** `91.189.114.8`  
**Destination Hostname:** `mogagrocool.ru`  
**Username:** `ellie`  
**Request URL:**  
`http://mogagrocool.ru/wp-content/plugins/akismet/fv/index.php?email=ellie@letsdefend.io`  
**User-Agent:**  
`Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/79.0.3945.88 Safari/537.36`  
**Device Action:** Allowed (Not Blocked)

---

# 📌 2. Overview

A high-severity alert indicated that a user accessed a phishing URL hosted on a malicious domain.  
This report documents the full investigation, analysis, and conclusion. It includes screenshots, logs, IOCs, and analyst notes to demonstrate an end-to-end SOC workflow.

---

# 📩 3. Email Analysis

**Email details found in Email Security:**

- **From:** `bill@microsoft.com` _(spoofed)_
- **To:** `ellie@letsdefend.io`
- **Date:** Apr 26, 2021 (example; the malicious link was accessed Mar 22, 2021)
- **Attachment:** HTML phishing login page

### 🔍 Phishing Attachment Analysis

The HTML attachment contains:

- HTML character entity encoding (`&#104;...`) to obfuscate real URLs
- Fake Microsoft branding (images and styling)
- A login form with pre-filled `ellie@letsdefend.io` in the email field
- A password input field and a "Sign In" button
- The form **POSTs** credentials to an external malicious domain:

```
https://tecyardit.com/wp-content/card/2/post.php
```

**Conclusion:** The email contained a credential harvesting page designed to steal user credentials.

---

# 🔗 4. URL & Domain Analysis

### VirusTotal / Threat Intel Summary:

- URL checked on VirusTotal: `http://mogagrocool.ru/wp-content/plugins/akismet/fv/index.php?email=ellie@letsdefend.io`
- **Detections:** Multiple AV/URL scanners flagged it (example: 10/98 for URL, 4/95 for domain in earlier checks)
- Several vendors labelled it **Phishing** or **Malicious**.

### Domain Details:

- **Domain:** `mogagrocool.ru`
- **Registrar:** RU-CENTER-RU (example info)
- **Reputation:** Poor; associated with phishing pages and credential harvesting
- **IP hosting domain:** `91.189.114.8`

**Conclusion:** Domain and URL are malicious and used for credential harvesting.

---

# 📚 5. Log Management Findings

Searched Proxy & Firewall logs around the alert timestamp.

### Key log entries (extracted):

- **Type:** Proxy / Firewall
- **source_address:** `172.16.17.49`
- **source_port:** `55662`
- **destination_address:** `91.189.114.8`
- **destination_port:** `80`
- **time:** Mar 22, 2021, 09:23 PM
- **Request URL:** `http://mogagrocool.ru/wp-content/plugins/akismet/fv/index.php?email=ellie@letsdefend.io`

**Observations:**

- The user’s machine successfully issued an HTTP GET to the phishing URL.
- There was **no POST** request recorded to the attacker’s credential collection endpoint (`tecyardit.com`) — indicating no credential submission was logged.
- Device action was recorded as **Allowed**; the request was not blocked by the proxy.

**Conclusion:** The user clicked the phishing link and accessed the page, but there is no log evidence of credential submission.

---

# 🖥 6. Endpoint Security (EDR) Analysis

Checked endpoint process logs and file activity for host `EmilyComp`.

### Observed activity:

- Browser processes present (Chrome.exe, IExplore.exe)
- No newly downloaded or suspicious executables (examined file hashes; common system executables like `iexplore.exe` were benign per VirusTotal)
- No unusual child process execution (no `powershell`, `wscript`, or other suspicious command-line activity)
- No persistence artefacts observed

**Conclusion:** Endpoint does not show signs of compromise or malware execution. Incident appears limited to web-based credential phishing attempt.

---

# 🔍 7. Threat Intelligence / IOCs

Collected indicators of compromise:

- **Malicious URL:**  
  `http://mogagrocool.ru/wp-content/plugins/akismet/fv/index.php?email=ellie@letsdefend.io` (Type: URL)
- **Malicious domain:** `mogagrocool.ru` (Type: Domain)
- **Malicious IP:** `91.189.114.8` (Type: IP)
- **Spoofed sender email:** `bill@microsoft.com` (Type: Email)
- **Phishing HTML file** (Type: File/HTML) — contains POST to `tecyardit.com`

All IOCs were validated with VirusTotal and internal logs. Add these to your block lists and detection rules.

---

# 🛡️ 8. Containment Actions

Per the investigation playbook, the following containment steps were performed:

1. **Endpoint Isolation:** The host `EmilyComp` (source IP `172.16.17.49`) was isolated via EDR containment (network isolation).
2. **Network Blocking (recommended):** Block `mogagrocool.ru` and `91.189.114.8` at proxy/firewall/waf.
3. **Account Precaution:** Recommend resetting `ellie@letsdefend.io` password and enforcing MFA if not already enabled.
4. **User Awareness:** Notify the user about the phishing attempt and provide training resources.

---

# 📝 9. Analyst Notes (Final)

**Investigation summary:**  
A high-severity phishing alert (SOC141) was triggered when user `ellie@letsdefend.io` accessed a known phishing URL hosted on `mogagrocool.ru`. Email analysis revealed a spoofed message containing an HTML credential harvesting page. Network logs confirmed the user accessed the phishing URL, but no evidence was found of credential submission (no POST to `tecyardit.com`) or malware execution. Endpoint analysis returned no signs of compromise. The machine was contained as a precaution.

**Final Verdict:**  
**Malicious – Phishing Attempt** — User clicked the phishing link but was not compromised.

**Recommendations:**

- Block domain/IP at network perimeter
- Reset user password and enforce MFA
- Deliver targeted phishing awareness training to user and team
- Monitor for related activity and watchlists for the domain/IP

---

# 🗂 Artifacts & Evidence

Include the following files/screenshots in the `Artifacts/` folder of the repo:

- `screenshots/alert_screenshot.png` — Alert detail showing source, destination, URL, UA
- `screenshots/virus_total_domain.png` — VirusTotal domain lookup screenshot
- `screenshots/email_html_preview.png` — HTML content of phishing email
- `screenshots/logmanagement_proxy_firewall.png` — Proxy & firewall log entries showing GET request
- `screenshots/endpoint_processes.png` — EDR process view showing browser activity

---

# 📌 Repository Structure (suggested)

```
/README.md
/Artifacts
    /screenshots
        alert_screenshot.png
        virus_total_domain.png
        email_html_preview.png
        logmanagement_proxy_firewall.png
        endpoint_processes.png
    ioc_list.txt
```

---

# 🧠 Skills Demonstrated

- SOC alert triage and prioritization
- Email phishing analysis and HTML decoding (HTML entity decoding)
- Log analysis (proxy/firewall/EDR)
- Threat intelligence correlation and VirusTotal analysis
- EDR containment and incident containment procedures
- IOC extraction and documentation
- Professional incident reporting

---

# 🎯 10. Closing Statement

This case demonstrates a full SOC workflow: alert validation → data collection → analysis → containment → reporting. Use this repository as part of your portfolio to showcase practical SOC incident handling skills.

---

# Contact

**Analyst:** Jukuri Nithin Kumar
