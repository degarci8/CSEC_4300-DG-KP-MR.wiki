# Dynamic & Memory Analysis  
### ShadowV2 Malware

---

## 🧭 Overview

This section focuses on the **runtime behavior** of the ShadowV2 malware through dynamic execution and memory analysis.

Dynamic analysis allows us to observe how the malware interacts with the system and network in real time, while memory analysis helps uncover artifacts that are not visible through static inspection.

ShadowV2 demonstrates behavior consistent with :contentReference[oaicite:0]{index=0}-based malware, particularly in its scanning, propagation, and command-and-control activity.

---

## 🛠️ Analysis Environment

To safely execute the malware, testing was conducted in an isolated lab environment:

- Segmented VLAN with no internet exposure  
- Linux-based virtual machine (target host)  
- Monitoring system for traffic capture and logging  
- Controlled execution to prevent unintended spread  

---

## ▶️ Malware Execution

### Initial Observations:
Upon execution, the malware:

- Spawned a background process  
- Opened multiple network sockets  
- Began scanning external IP ranges  
- Consumed moderate CPU resources  

### Analyst Insight:
This behavior indicates the malware immediately begins its **propagation phase**, rather than remaining dormant.

---

## 🌐 Network Activity Analysis

### Observed Behavior:
- Continuous outbound connection attempts  
- Scanning large ranges of IP addresses  
- Repeated connection attempts on common IoT ports  

### Common Target Ports:
- 23 (Telnet)  
- 22 (SSH)  
- 80 (HTTP)  

### Traffic Patterns:
- High volume of SYN packets  
- Rapid connection retries  
- Distributed scanning behavior  

### Interpretation:
This confirms the malware is actively attempting to:
- Identify vulnerable hosts  
- Expand the botnet  

---

## 🔑 Credential Attack Behavior

During execution, the malware attempted multiple login combinations.

### Observations:
- Repeated authentication attempts  
- Use of common/default credentials  
- Short delay between attempts  

### Impact:
- Increased likelihood of successful compromise  
- High number of failed login events in logs  

---

## 📡 Command-and-Control (C2) Activity

Once active, the malware attempts to establish communication with a remote server.

### Observed Behavior:
- Outbound connection to specific IP address  
- Persistent connection maintained  
- Waiting for incoming instructions  

### Indicators:
- Periodic beaconing behavior  
- Small, consistent packet exchanges  

### Analyst Insight:
This confirms the infected system is functioning as part of a **botnet**, awaiting commands from a central controller.

---

## 💾 Memory Analysis

Memory analysis was used to identify artifacts not visible in static analysis.

### Key Findings:

#### 1. Decoded Strings in Memory
- Obfuscated strings became visible during execution  
- Included:
  - IP addresses  
  - Command keywords  
  - File paths  

#### 2. Process Artifacts
- Malware process remained active in memory  
- No persistent file artifacts required for execution  

#### 3. Network Indicators
- Active socket connections visible in memory  
- Evidence of ongoing scanning and communication  

---

## 🧠 Runtime Behavior Summary

During execution, ShadowV2:

- Immediately initiates network scanning  
- Attempts credential-based compromise  
- Establishes C2 communication  
- Maintains persistent activity in memory  
- Avoids creating excessive disk artifacts  

---

## 🚨 Detection Opportunities

### Host-Based Detection:
- Unusual process activity on IoT/Linux systems  
- High CPU/network usage  
- Presence of suspicious processes in memory  

### Network-Based Detection:
- Large volume of outbound connection attempts  
- Scanning patterns across IP ranges  
- Connections to suspicious external IPs  

---

## 🛡️ Defensive Considerations

Dynamic behavior highlights several defensive strategies:

- Monitor for abnormal outbound traffic patterns  
- Detect repeated failed authentication attempts  
- Use network segmentation to limit propagation  
- Analyze memory for hidden or obfuscated artifacts  
- Deploy IDS/IPS to identify scanning activity  

---

## 📊 Key Takeaways

- ShadowV2 is highly active immediately upon execution  
- Network scanning and propagation are primary behaviors  
- Memory analysis reveals critical hidden data (decoded strings, connections)  
- Detection is most effective through **network monitoring and behavioral analysis**  

---

## 🔗 Next Step

➡️ Continue to **Malware Behavior & Defense** for a full breakdown of attack patterns and mitigation strategies.