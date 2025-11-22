# 📄 Phishing Alert Investigation – Event ID 257

### **SOC282 – Phishing Alert: Deceptive Mail Detected**

---

## 🔔 Alert Overview

| Field                 | Value                                             |
| --------------------- | ------------------------------------------------- |
| **Alert Name**        | SOC282 – Phishing Alert – Deceptive Mail Detected |
| **Event ID**          | 257                                               |
| **Severity**          | Medium                                            |
| **Source Email**      | free@coffeeshooopp.com                            |
| **Destination Email** | Felix@letsdefend.io                               |
| **Subject**           | Free Coffee Voucher                               |
| **Device Action**     | Allowed (Email Delivered)                         |

The alert was triggered because a suspicious email with an attachment and URL was detected and delivered to the user.

---

# 🕵️‍♂️ Investigation Summary

This investigation aimed to determine whether the alert was malicious and whether the user executed the malware.

The investigation revealed:

- The sender domain was **unregistered** → _spoofing confirmed_
- The ZIP attachment contained **Coffee.exe**, identified as **VenomRAT**
- Endpoint logs confirmed **the malware was executed**
- This incident is a **True Positive (TP)** and the system was compromised

---

# 📑 Step-by-Step Investigation

## **1. Email Inspection**

The email included:

- A suspicious subject: **“Free Coffee Voucher”**
- Sender: **free@coffeeshooopp.com** (fake domain)
- Body contained a **“Redeem Now”** phishing URL
- Attachment: **free-coffee.zip** (password-protected)
- File inside ZIP: **Coffee.exe**

### 🚩 Red Flags

- Free reward scam
- Password-protected ZIP to bypass scanners
- Typosquatted sender domain

---

## **2. Domain & IP Reputation Checks**

### ✔ VirusTotal

- Domain scored **0/95 detections**, but this does not mean safe.

### ✔ DomainTools WHOIS

- Domain **coffeeshooopp.com** was **never registered**, proving **email spoofing**.

### ✔ SMTP IP Check

- SMTP Address: **103.80.134.63**
- Unknown and suspicious infrastructure.

**Conclusion:** Sender identity is entirely fake.

---

## **3. Attachment Analysis (Coffee.exe)**

Uploaded **Coffee.exe** to **Hybrid Analysis**.

### 🔥 Sandbox Results

- **Threat Score:** 100/100
- **AV Detection:** 90%
- **Malware Family:** Backdoor.Marte.VenomRAT
- **Tags:** #backdoor #RAT #evasive

### VenomRAT Capabilities:

- Remote control of the victim system
- Credential theft
- Keylogging
- Command execution via CMD/PowerShell
- Persistence creation
- C2 communication

**Conclusion:** The attachment is highly malicious.

---

## **4. Endpoint Log Investigation**

Using LetsDefend **Log Management**, we found:

### ✔ **Coffee.exe executed by user Felix**

"C:\Users\Felix\Downloads\Coffee.exe"
Parent: explorer.exe

### ✔ **Coffee.exe spawned cmd.exe**

Parent Process: Coffee.exe
Child Process: cmd.exe

### 🧠 Interpretation

- User manually opened the malicious file
- Malware executed and launched CMD → used for persistence or executing attacker commands
- This confirms an **active compromise**

---

# 🔧 Tools Used

| Tool                           | Purpose                                 |
| ------------------------------ | --------------------------------------- |
| **VirusTotal**                 | Domain & file reputation scanning       |
| **DomainTools WHOIS**          | Verified sender domain didn’t exist     |
| **Hybrid Analysis**            | Behavioral analysis of Coffee.exe       |
| **LetsDefend Log Management**  | Verified malware execution on endpoint  |
| **LetsDefend Case Management** | Documented and closed the investigation |

---

# 🧩 Indicators of Compromise (IOCs)

### 🔹 **File Hash (SHA256)**

cd903ad2211cf7d166646d75e57fb866000f4a3b870b5ec759929be2fd81d334

### 🔹 **Malicious Files**

- free-coffee.zip
- Coffee.exe

### 🔹 **Sender Email**

free@coffeeshooopp.com

### 🔹 **Malicious Domain**

coffeeshooopp.com

---

# 🚨 Final Conclusion

This case is classified as a:

# 🟢 **True Positive – Phishing (Malware Delivery)**

Malware: **Backdoor.Marte.VenomRAT**

### Key Findings:

- Spoofed sender domain
- Malicious ZIP + EXE
- Sandbox confirmed RAT malware
- Endpoint logs proved **the user executed Coffee.exe**
- Malware spawned cmd.exe → active compromise

---

# 🛡 Recommended Remediation

### ✔ Isolate affected endpoint

### ✔ Reset user credentials

### ✔ Block malicious domain & IP

### ✔ Add hash to blocklist (EDR/AV)

### ✔ Perform full malware removal

### ✔ Scan environment for persistence

---

# 📁 Repository Contents

- **README.md** (this file)
- IOC List
- Screenshot Evidence
- Analysis Notes
- Sandbox Reports (if included)

---

# ✅ End of Report

This write-up documents the full investigation steps, conclusions, and remediation actions for EventID 257 (SOC282 – Phishing Alert).
