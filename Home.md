# ShadowV2 Malware Analysis Wiki  
### CSEC 4300 – Technical Analysis Portal

---

## 🧭 Welcome

This Wiki serves as the **central analysis hub** for our investigation into the ShadowV2 malware.  
It is organized to reflect a real-world malware analysis workflow, allowing readers to follow the progression from initial setup to final defensive insights.

Rather than summarizing the project, this space documents:
- Detailed analysis steps  
- Technical findings  
- Screenshots and evidence  
- Reverse engineering notes  
- Indicators of compromise (IOCs)  

---

## 📚 How to Use This Wiki

Each section in the sidebar represents a phase of the malware analysis lifecycle.  
For best understanding, navigate in the following order:

1. **Environment Setup** – Lab design, VLANs, and isolation strategy  
2. **Static Analysis** – Initial binary inspection and findings  
3. **Assembly Analysis** – Reverse engineering and code behavior  
4. **Dynamic Analysis** – Runtime execution and monitoring  
5. **Memory Analysis** – Volatile data and artifact extraction  
6. **Behavior & Defense** – Final conclusions, IOCs, and mitigation  

---

## 🧪 Analysis Scope

This investigation focuses on ShadowV2, a Mirai-based IoT botnet.  
The analysis emphasizes:

- Infection and propagation methods  
- Credential scanning and exploitation behavior  
- Command-and-control (C2) communication  
- System and network impact  
- Detection opportunities  

---

## 🏗️ Lab Philosophy

All analysis was conducted in a **controlled, isolated environment** designed with security as the top priority.

Key principles:
- No direct internet exposure for infected systems  
- Strict VLAN segmentation  
- Controlled observation of malware behavior  
- Safe handling of malicious binaries  

---

## 📌 What You’ll Find Here

Throughout this Wiki, you will see:
- Step-by-step analysis procedures  
- Annotated screenshots from tools (debuggers, packet capture, etc.)  
- Extracted artifacts (strings, IPs, domains)  
- Observed behavioral patterns  
- Analyst notes and interpretations  

---

## ⚠️ Important Notes

- Malware samples are **NOT included** in this repository  
- All testing was performed in a **non-production, isolated lab**  
- This project is for **educational and research purposes only**  

---

## 🚀 Suggested Starting Point

👉 Begin with **Environment Setup** to understand how the lab was designed before diving into analysis.

---

## 📎 Contributors
- Kyle  
- Derek Garcia  
- Michael  