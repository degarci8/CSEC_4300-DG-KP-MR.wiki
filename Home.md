# CSEC 4300 Malware Analysis Project  
### ShadowV2 IoT Botnet Analysis

---

## 👥 Team Members
- Kyle  
- Derek Garcia  
- Michael  

---

## 🦠 Malware Topic  
**ShadowV2** – A Mirai-based IoT botnet designed to exploit vulnerable embedded and Linux-based systems.

---

## 📌 Project Overview  
This project provides a comprehensive analysis of the ShadowV2 malware, focusing on reverse engineering, behavioral analysis, and defensive strategies. The analysis is conducted within a controlled and isolated lab environment to safely observe malware execution and system impact.

The primary objectives of this project are to:
- Understand how ShadowV2 infects and propagates across devices  
- Analyze command-and-control (C2) communication mechanisms  
- Identify Indicators of Compromise (IOCs)  
- Evaluate system and network-level impact  
- Develop detection and mitigation strategies  

---

## 🧠 Analysis Methodology  
This project follows a structured malware analysis methodology combining multiple techniques:

- **Static Analysis** – Examining the malware without execution  
- **Dynamic Analysis** – Observing runtime behavior in a sandbox  
- **Reverse Engineering** – Analyzing assembly-level instructions  
- **Memory Analysis** – Investigating artifacts in system memory  
- **Network Analysis** – Monitoring traffic and C2 communication  

---

## 🔬 Project Phases  

This analysis is organized into the following phases:

### 1. Environment Setup  
- Design and deployment of an isolated malware analysis lab  
- VLAN segmentation and firewall configuration  
- Secure VM provisioning  

### 2. Static Malware Analysis  
- File inspection (strings, imports, metadata)  
- Identification of obfuscation techniques  
- Initial IOC discovery  

### 3. Assembly-Level Code Analysis  
- Disassembly and debugging  
- Function tracing and execution flow analysis  
- Identification of malicious logic  

### 4. Dynamic & Memory Analysis  
- Controlled malware execution  
- Monitoring system behavior and changes  
- Memory artifact collection  

### 5. Malware Behavior & Defense  
- Behavioral profiling  
- IOC extraction and documentation  
- Detection and mitigation strategy development  

---

## 🏗️ Lab Environment Overview  

The malware analysis is conducted in a **secure, segmented virtual lab environment** designed to prevent unintended spread or external communication.

### 🔐 Key Characteristics:
- Isolated VLAN for malware execution  
- Restricted outbound network access  
- Traffic monitoring and logging enabled  
- Virtualized systems for safe analysis  
- Remote access via VPN for team collaboration  

---

## 📁 Repository & Wiki Structure  

This repository contains:
- Analysis documentation  
- Screenshots and supporting evidence  
- Phase-by-phase findings  
- Project deliverables  

📌 The **GitHub Wiki** is used as the primary documentation hub, with each phase broken down into detailed sections accessible via the sidebar.

---

## 📊 Key Findings (Summary)  
- ShadowV2 targets **IoT and Linux-based devices**  
- Uses **Mirai-based botnet architecture**  
- Performs **scanning and credential-based attacks**  
- Communicates with **command-and-control (C2) servers**  

---

## 🛡️ Detection & Mitigation  

Recommended defensive measures include:
- Network segmentation and strict firewall policies  
- Disabling default credentials on IoT devices  
- Continuous monitoring of outbound traffic  
- Use of IDS/IPS systems for anomaly detection  
- Regular patching and firmware updates  

---

## 📚 References  
All research materials, tools, and external resources used during this analysis will be documented in the **References** section of the Wiki.

---

## ⚠️ Security Disclaimer  
Malware binaries are **NOT stored in this repository** to prevent misuse or accidental distribution.

This project is intended strictly for **educational and research purposes** and was conducted in a controlled environment.