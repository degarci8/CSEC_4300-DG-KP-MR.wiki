# Assembly-Level Analysis  
### ShadowV2 Malware

---

## 🧭 Overview

This section documents the **assembly-level (low-level) analysis** of the ShadowV2 malware sample.  
The goal is to understand how the malware operates internally by examining its compiled instructions, control flow, and key routines.

Because ShadowV2 is derived from the Mirai botnet family, many of its behaviors align with known Mirai patterns, including:
- String obfuscation and decoding routines  
- Network scanning functions  
- Command-and-control (C2) communication logic  
- Process persistence mechanisms  

---

## 🛠️ Tools Used

- Disassembler: IDA / Ghidra  
- Debugger: GDB / x64dbg  
- Strings utility  
- Hex editor  

---

## 🔍 Initial Binary Inspection

At the assembly level, the binary exhibits characteristics common to stripped Linux malware:

- Minimal or no debugging symbols  
- Heavy use of system calls instead of high-level APIs  
- Obfuscated or encoded strings  
- Dense and non-linear control flow  

---

## 🔐 String Obfuscation & Decoding

One of the first observed behaviors is the use of a **string decoding function**, which is called before important strings are used.

### Observed Behavior:
- Encoded strings are stored in the binary  
- A decoding routine is called at runtime  
- Decoded strings appear temporarily in memory (stack or heap)  

### Analyst Insight:
This technique helps evade static detection by:
- Preventing readable strings from appearing in the binary  
- Hiding IP addresses, commands, and system paths  

---

## 🔁 Control Flow Analysis

The malware uses multiple conditional jumps and loops to control execution flow.

### Key Patterns:
- Conditional branching (`cmp`, `jne`, `je`)  
- Looping constructs for scanning and retry logic  
- Function calls to modular routines (e.g., scanning, communication)  

### Example Behavior:
- Infinite or long-running loops used for:
  - Network scanning  
  - Reconnection attempts to C2 servers  

---

## 🌐 Network Scanning Routine

A core function identified in the assembly is responsible for **scanning IP ranges**.

### Indicators:
- Repeated socket creation (`socket`, `connect`)  
- Iteration over IP address ranges  
- Hardcoded ports commonly targeted by IoT malware  

### Purpose:
- Identify vulnerable devices  
- Attempt brute-force login using credential lists  

---

## 🔑 Credential Brute-Force Logic

Similar to Mirai, ShadowV2 includes logic for attempting default credentials.

### Assembly Observations:
- Loops iterating through username/password pairs  
- Repeated connection attempts  
- Conditional checks for successful authentication  

---

## 📡 Command-and-Control (C2) Communication

The malware contains routines for connecting to a remote C2 server.

### Key Indicators:
- Hardcoded or dynamically resolved IP/domain  
- Use of `connect()` and `recv()` system calls  
- Parsing of incoming commands  

### Behavior:
Once connected, the malware:
- Waits for instructions  
- Executes commands such as DDoS attacks  
- Maintains persistent communication  

---

## 🧠 Persistence & Process Behavior

At the assembly level, the malware may include logic to:

- Prevent multiple instances from running  
- Kill competing processes  
- Rename or disguise itself  

### Observed Techniques:
- Checking process lists  
- Conditional termination of other processes  
- Self-replication or re-execution  

---

## ⚠️ Anti-Analysis Techniques

ShadowV2 employs basic evasion techniques:

- Obfuscated strings  
- Lack of symbols  
- Indirect function calls  
- Minimal error output  

These techniques are designed to:
- Slow down reverse engineering  
- Avoid signature-based detection  

---

## 📊 Key Takeaways

- ShadowV2 follows a **modular structure**, with separate routines for scanning, communication, and execution  
- String decoding is heavily used to hide critical data  
- Assembly-level analysis reveals clear similarities to Mirai-based malware  
- Network activity and credential attacks are central to its operation  

---

## 🔗 Next Step

➡️ Continue to **Dynamic Analysis** to observe how these assembly-level behaviors manifest during execution.