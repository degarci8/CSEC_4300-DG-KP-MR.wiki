# Environment Setup  
### ShadowV2 Malware Analysis Lab

---

## 🧭 Overview

This section outlines the design and implementation of the **malware analysis lab environment** used to safely analyze the ShadowV2 malware.

The lab is built to simulate a controlled enterprise-style network while ensuring **strict isolation** to prevent unintended spread or external communication.

---

## 🎯 Objective

The primary goal of this environment is to:

- Safely execute and analyze ShadowV2 malware  
- Prevent malware from impacting trusted systems  
- Monitor system and network behavior in real time  
- Provide a repeatable and recoverable analysis setup  

---

## 🏗️ Lab Architecture

The malware analysis lab is hosted on a dedicated virtualization server using **:contentReference[oaicite:0]{index=0}**, connected to a managed switch that supports VLAN segmentation.

### 🔌 Network Layout

The environment is segmented into three primary networks:

- **Trusted LAN**: `192.168.50.0/24`  
- **SOC / Lab VLAN**: `192.168.70.0/24`  
- **Malware VLAN**: `192.168.80.0/24`  

### 🔥 Firewall & Routing

A virtualized **:contentReference[oaicite:1]{index=1}** firewall is used to:

- Route traffic between VLANs  
- Enforce strict access control policies  
- Block unauthorized communication between networks  

### 🛡️ Security Design

- Malware VLAN is **fully isolated** from the Trusted LAN  
- Outbound traffic is heavily restricted or blocked  
- Only controlled monitoring traffic is allowed  

---

## 🖥️ Virtual Environment Design

The analysis environment is deployed using virtual machines hosted on the Proxmox server.

### Key Components:

- **Remote home lab server (host system)**  
- **Dedicated malware analysis VM**  
- **SOC/monitoring VM (optional for traffic/log analysis)**  

### Design Considerations:

- Lightweight OS for performance efficiency  
- Snapshot capability for rapid rollback  
- Controlled execution environment  

---

## 🔒 Isolation Measures

To prevent the malware from affecting external systems or escaping the lab, the following safeguards are implemented:

- No direct connection to the home/Trusted LAN  
- Restricted or no internet access from the Malware VLAN  
- Firewall rules enforcing strict segmentation  
- Use of VM snapshots for quick recovery after infection  
- Controlled execution and monitoring at all times  

---

## 🧰 Tools Used

The following tools are installed within the analysis environment:

### 🔍 Analysis & Reverse Engineering
- **Ghidra** – Disassembly and code analysis  
- **Strings** – Extract readable data from binaries  
- **Hashing tools** – Generate MD5/SHA256 file hashes  

### 🌐 Network Monitoring
- **Wireshark** – Capture and analyze network traffic  

### ⚙️ System Monitoring
- **Process Monitor (Procmon)** – Track system activity  
- **Process Explorer** – Inspect running processes  

---

## 🧠 Key Design Takeaways

- VLAN segmentation is critical for safe malware analysis  
- Firewall enforcement prevents lateral movement and data exfiltration  
- Virtualization allows safe execution and rapid recovery  
- Monitoring tools provide visibility into both system and network behavior  

---

## 🔗 Next Step

➡️ Continue to **Static Analysis** to begin examining the ShadowV2 binary without execution.