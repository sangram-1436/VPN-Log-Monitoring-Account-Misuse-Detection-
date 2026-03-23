# 🔐 VPN Log Monitoring & Account Misuse Detection (SOC Project)

## 📌 Overview
This project simulates a real-world **Security Operations Center (SOC)** use case where VPN authentication logs are monitored using **Splunk SIEM** to detect suspicious activities, account misuse, and credential-based attacks.

The project focuses on **behavioral detection engineering**, alerting, and incident response workflows.

---

## 🎯 Objectives
- Monitor VPN authentication logs using Splunk
- Detect account misuse and credential attacks
- Identify anomalous login behavior
- Simulate real-world SOC investigation workflow
- Perform severity classification and escalation

---

## 🏗️ Architecture
- VPN Logs (CSV dataset)
- Splunk SIEM
- Detection Rules & Alerts
- SOC Investigation Workflow
- Incident Escalation Process

---

## 📥 Log Ingestion
- Installed and configured Splunk Enterprise
- Ingested **15,000+ VPN authentication logs**
- Extracted key fields:
  - user
  - src_ip
  - country
  - action
  - session_id
- Validated successful & failed login events

---

## 🔍 Detection Use Cases
Implemented multiple SOC detection scenarios:

- 🚨 Brute-force login detection  
- 🌍 High-risk country login monitoring  
- ⏰ After-hours login detection  
- ✈️ Impossible travel detection (using streamstats)  
- 🔁 Concurrent session monitoring  

---

## ⚙️ Alert Configuration
- Created scheduled alerts in Splunk
- Implemented threshold-based detection logic
- Enabled real-time monitoring
- Applied risk-based severity classification

---

## 🧪 Incident Investigation
**Incident ID:** VPN-ACCT-001  
**Type:** Suspicious VPN Login Activity  
**Detected by:** Splunk Alert  

### Indicators:
- Multiple failed login attempts  
- Login from high-risk country  
- After-hours access  

---

## 🚨 Severity & Escalation
- Final Severity: **HIGH**
- Escalated to: SOC L2 / Incident Response Team
- Risk Impact: Potential account compromise

---

## 🛠️ Mitigation Actions
- Account temporarily locked  
- Password reset enforced  
- MFA enabled  
- Suspicious IP blocked  
- User awareness training recommended  

---

## 🧠 Skills Demonstrated
- Splunk SIEM
- Log Analysis & Correlation
- Behavioral Detection Engineering
- Streamstats (Impossible Travel Logic)
- Alert Creation & Tuning
- Incident Investigation & Documentation
- SOC Escalation Workflow

---

## 📊 Project Output
This project includes:
- Detection queries
- Alerts configuration
- Investigation evidence
- Incident report

👉 Full presentation: (Attach your PDF here)

---

## 👨‍💻 Author
**Sangram Rajput**  
📧 sangramrajput436@gmail.com  
🌐 https://sangramrajput.netlify.app/

---

## ⭐ Why This Project Matters
This project demonstrates **real SOC analyst skills** including detection, investigation, and response — making it highly relevant for **SOC Analyst / Cybersecurity roles**.
