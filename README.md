<h1 align="center">🛡️ SOAR-EDR Incident Response Automation Lab</h1>

<p align="center">
A Security Operations Center (SOC) automation workflow integrating  
<b>LimaCharlie EDR</b> with <b>Tines SOAR</b> for detection, investigation and automated containment.
</p>

<p align="center">

![SOAR](https://img.shields.io/badge/SOAR-Tines-blue)
![EDR](https://img.shields.io/badge/EDR-LimaCharlie-green)
![Automation](https://img.shields.io/badge/Security-Automation-orange)
![Status](https://img.shields.io/badge/Project-brightgreen)

</p>

---

# 📌 Project Overview

This project demonstrates a **Security Operations Center (SOC) automation workflow** where endpoint detections trigger a full **incident response pipeline**.

The system detects suspicious activity on endpoints and automatically initiates:

• Threat detection  
• Alerting  
• Analyst investigation  
• Automated containment  

The architecture combines **Endpoint Detection and Response (EDR)** with **Security Orchestration Automation and Response (SOAR)**.

---

# 🏗️ Architecture
EDR Detection (LimaCharlie)
↓
Webhook → Tines SOAR
↓
Slack Alert + Email Alert
↓
SOC Investigation Page
↓
Analyst Decision
├── Isolate Host
└── Mark False Positive


---

# ⚙️ Technologies Used

| Category | Technology |
|--------|------------|
| Endpoint Detection | LimaCharlie EDR |
| Security Automation | Tines SOAR |
| Notifications | Slack |
| Email Alerts | Tines Email |
| Containment | HTTP API Requests |

---

# 🚀 Key Features

## 🔎 Automated Detection

The system detects suspicious behavior such as:

- Encoded PowerShell execution
- Suspicious command execution
- Potential attacker obfuscation techniques

---

## 📢 Multi-Channel Alerting

Alerts are automatically delivered through:

- Slack SOC channel
- Security team email

This ensures rapid visibility for SOC analysts.

---

## 🧑‍💻 Analyst Investigation Interface

A **Tines Investigation Page** provides critical incident information:

- Hostname
- Username
- Process path
- Command line execution
- Detection severity
- Direct investigation link

---

## 🧠 Human-in-the-Loop Response

SOC analysts can choose to:

✔ Isolate the host  
✔ Mark the alert as false positive  

This balances **automation with analyst oversight**.

---

## 🚨 Automated Containment

If the analyst approves isolation:

The system sends an **API request to LimaCharlie** to isolate the endpoint from the network.

This prevents lateral movement and limits attack spread.

---

# 📸 Screenshots

## SOAR Workflow

<p align="center">
<img src="Screenshots/Tine workflow.png" width="900">
</p>

---

## Investigation Page

<p align="center">
<img src="Screenshots/Human Response Page.png" width="400">
</p>

---

# 📚 Learning Outcomes

This project strengthened knowledge in:

- Security Orchestration Automation and Response (SOAR)
- Endpoint Detection and Response (EDR)
- Incident Response Playbooks
- Security Automation using APIs
- SOC alert investigation workflows

---

# 🔮 Future Improvements

Possible enhancements include:

- Automatic decoding of encoded PowerShell commands
- Severity-based automated containment
- Threat intelligence enrichment
- SOC case management integration

---

# 👨‍💻 Author

**Raghvender Singh Shekhawat**

Cybersecurity Student | Blue Team Enthusiast | Security Automation Learner

---

# ⭐ Project Goal

This lab demonstrates how modern SOC teams combine:

Detection → Automation → Investigation → Containment
to build efficient **security incident response workflows**.
