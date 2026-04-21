# Mini-EDR — Endpoint Detection & Response using Elastic SIEM and Sysmon (SOC Simulation)

---

## 📌 Project Overview

This project demonstrates the design and implementation of a custom Endpoint Detection and Response (EDR) system using Sysmon, Winlogbeat, and Elastic SIEM.

The Mini-EDR simulates real-world Security Operations Center (SOC) workflows including detection, alerting, investigation, and incident response against multi-stage attacks.

---

## 🎯 Objectives

• Build a custom EDR system  
• Collect endpoint telemetry using Sysmon  
• Forward logs using Winlogbeat  
• Detect attacker behavior using Elastic SIEM  
• Perform SOC-style investigations  
• Execute incident response actions  

---

## 🏗️ Lab Architecture

| Machine | Role |
|--------|------|
| Windows 10 | Victim Endpoint |
| Windows 11 | Elastic SIEM |
| Kali Linux | Attacker |

---

## ⚔️ Attack Simulation

• Payload generation and hosting  
• Payload download and execution  
• Reverse shell establishment  
• PowerShell abuse  
• Persistence simulation  
• Command & Control (C2) communication  

---

## 🔍 Logging & Telemetry

• Sysmon (Event ID 1 – Process Creation)  
• Sysmon (Event ID 3 – Network Connections)  
• PowerShell Logs  
• Windows Security Logs  

---

## ⚙️ Detection Engineering

Custom behavior-based detection rules:

• Suspicious execution from user directories  
• Suspicious parent-child process relationships  
• Suspicious PowerShell execution  
• Reverse shell detection  
• LOLBins abuse detection  
• Multi-stage execution chain detection  

---

## 🚨 Detection Alerts

SOC-EDR-01 — Suspicious Execution  
SOC-EDR-02 — Suspicious Child Process  
SOC-EDR-03 — Suspicious PowerShell  
SOC-EDR-04 — Suspicious Network Connection  
SOC-EDR-05 — LOLBins Detection  
SOC-EDR-06 — Execution Chain Detection  

---

## 🔎 Investigation Workflow

• Alert validation  
• Process tree analysis  
• Command-line inspection  
• Network activity analysis  
• Timeline reconstruction  
• IOC identification  

---

## 📊 Indicators of Compromise (IOCs)

• Suspicious executable (payload.exe)  
• PowerShell encoded commands  
• Reverse shell connection  
• Suspicious process chains  
• Outbound C2 communication  

---

## 🛡️ MITRE ATT&CK Mapping

Execution — T1059  
PowerShell — T1059.001  
Command Shell — T1059.003  
Defense Evasion — T1218  
Command & Control — T1071  

---

## 🛠️ Incident Response Actions

• Block attacker IP via firewall  
• Terminate malicious processes  
• Close reverse shell session  
• Check persistence mechanisms  
• Validate system integrity  

---

## 📈 Skills Demonstrated

• Detection Engineering  
• Threat Hunting  
• Incident Response  
• SIEM Analysis (Elastic)  
• Log Analysis (Sysmon)  
• SOC Investigation Workflow  

---

## 👨‍💻 Author

Pratham Tamboli  
Cybersecurity | SOC Analyst | Detection Engineering
